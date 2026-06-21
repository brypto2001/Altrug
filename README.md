# ALTRUG Bot

A production-grade, **multi-tenant** Telegram bot for Solana memecoin communities.

Built for `$ALTRUG.EXE` ([`BE5iE1NKrwtKqQCG6hD22451F4AZLE3TSgAtadtZpump`](https://dexscreener.com/solana/BE5iE1NKrwtKqQCG6hD22451F4AZLE3TSgAtadtZpump)) — but the same bot instance works for *any* Solana token. Every group it's added to runs its own `/setup` and gets a completely independent configuration. Add it to one community and it's a memecoin bot; add it to a hundred communities and it's a product.

## What it does

| Command | Who | What |
|---|---|---|
| `/price` | everyone | Live price, market cap, liquidity, 24h volume, 1h/6h/24h change |
| `/chart` | everyone | Link to the live Dexscreener chart |
| `/holders` | everyone | Top 10 holders, on-chain, with % of supply |
| `/lp` | everyone | LP lock %, mint authority, freeze authority |
| `/rugcheck` | everyone | Full rug-risk score and flags (via rugcheck.xyz) |
| `/leaderboard` | everyone | Biggest bags + longest continuously-holding wallets |
| `/setup <mint>` | admins | Bind this group to a token |
| `/alerts on\|off` | admins | Toggle buy/sell + milestone alerts |
| `/minbuy <usd>` | admins | Minimum $ size to trigger a buy alert |
| `/scamfilter on\|off` | admins | Toggle the spam/phishing message filter |
| `/stats` | everyone | This group's current configuration |

Plus, running in the background:
- **Milestone alerts** — posts when market cap crosses round numbers ($10K, $100K, $1M, etc.) or hits a new ATH.
- **Buy/sell alerts** — real-time per-transaction whale alerts (with `HELIUS_API_KEY` configured) or aggregate "buying pressure" alerts (without it — works out of the box, no extra signup required).
- **Scam filter** — auto-deletes messages matching common phishing/pump-and-dump patterns (seed phrase requests, "guaranteed gains DM me", fake airdrop-claim links).

## Quick start (local)

```bash
git clone <this repo>
cd altrug-bot
cp .env.example .env
# Edit .env: paste your TELEGRAM_BOT_TOKEN from @BotFather

npm install
npm run prisma:generate
npm run prisma:push      # creates altrug.db (SQLite) — zero config
npm run dev
```

Add the bot to your Telegram group, promote it to admin (it needs delete-message rights for the scam filter and for editing its own status messages), and run `/setup BE5iE1NKrwtKqQCG6hD22451F4AZLE3TSgAtadtZpump`.

## Deploying for real

This is a long-running process (long polling + a small HTTP server for the optional Helius webhook), so it needs a host that keeps a process alive — **not** a serverless function. Good options: Railway, Render, Fly.io, or any VPS.

### Docker (recommended)

```bash
cp .env.example .env   # fill in TELEGRAM_BOT_TOKEN at minimum
docker compose up -d --build
```

The SQLite file persists in the `altrug_data` volume across restarts/redeploys.

### Bare metal / VPS

```bash
npm install --omit=dev
npm run prisma:generate
npm run build
npm run prisma:push
npm start
```

Put it behind `pm2` or a systemd unit so it restarts on crash/reboot.

### Scaling past SQLite

SQLite is fine for dozens of groups on one box. Once you're running this for many communities concurrently, switch `prisma/schema.prisma`'s datasource to `provider = "postgresql"`, point `DATABASE_URL` at a real Postgres instance (Railway/Render/Supabase all offer one-click Postgres), and re-run `npm run prisma:push`.

## Optional: real-time whale alerts via Helius

Without any extra setup, buy alerts already work via polling (checks every 2 minutes, posts when buying activity spikes). For instant, per-transaction alerts:

1. Create a free account at [helius.dev](https://www.helius.dev) and grab an API key.
2. Set `HELIUS_API_KEY` and a random `HELIUS_WEBHOOK_SECRET` in `.env`.
3. Deploy the bot somewhere with a public URL, set `PUBLIC_BASE_URL`.
4. In the Helius dashboard, create an **Enhanced Webhook**:
   - Webhook URL: `https://YOUR_DOMAIN/webhooks/helius?secret=YOUR_HELIUS_WEBHOOK_SECRET`
   - Transaction type: `SWAP`
   - Account addresses: add every token mint you're tracking (each group's `/setup` mint)
5. Restart the bot. The polling fallback automatically disables itself once `HELIUS_API_KEY` is set.

You'll need to keep the webhook's tracked-address list in sync as new groups run `/setup` for new tokens — for a handful of communities this is a one-time manual step in the Helius dashboard; at larger scale, call Helius's webhook-update API automatically inside `commands/setup.ts` (left as a clean extension point — see the `TODO` there... actually add one if you want this automated).

## Offering this to other communities

This is the entire point of the multi-tenant design: **one bot, unlimited groups.**

1. Get your bot listed/shared (Telegram deep link: `https://t.me/YourBotUsername`).
2. Any group admin adds it and runs `/setup <their mint address>` — done. No code changes, no redeploy, no per-customer infrastructure.
3. The `planTier` field on the `Group` model (`prisma/schema.prisma`) is a ready-made hook for a future paid tier — e.g. gate `/leaderboard` or real-time whale alerts behind `planTier === "pro"` and wire up a simple Stripe checkout that flips the field. Not built here since payments weren't asked for, but the data model already supports it.

## Known limitations / things to verify before relying on this in production

- **RugCheck API shape**: `src/services/rugcheck.ts` parses RugCheck's public report endpoint defensively (every field has a fallback), but I haven't been able to verify the exact current response shape against a live call in this environment. Test `/rugcheck` against a real token and adjust the field paths in that file if anything reads as "Unknown" that shouldn't.
- **Public Solana RPC rate limits**: the default RPC (`api.mainnet-beta.solana.com`) is free but rate-limited. If `/holders` or the leaderboard job start failing under load, set `HELIUS_API_KEY` (it's also used to upgrade your RPC endpoint automatically — see `src/config.ts`) or use another RPC provider via `RPC_URL`.
- **This sandbox has no network access**, so I wrote and reviewed every file carefully but could not run `npm install` / `tsc` / a live bot here. Before deploying, run:
  ```bash
  npm install && npm run prisma:generate && npm run build
  ```
  and fix anything that surfaces — I'd be surprised by major issues given the review pass, but a real compile is the real test.
- **Not financial advice tooling**: `/rugcheck` and `/lp` surface on-chain facts (authorities, lock %, concentration) — they don't and shouldn't claim to predict whether a token is safe. The bot says so in its own output; keep that framing if you customize the copy.

## Project structure

```
src/
  commands/        one file per Telegram command
  services/        external data: Dexscreener, RugCheck, Solana RPC, Helius webhook parsing
  jobs/             background cron jobs: milestones, holder snapshots, buy-pressure polling
  middleware/       per-update group context loading + scam filter
  config.ts         env validation (zod)
  bot.ts            grammY bot wiring
  server.ts         Express app: health check + Helius webhook receiver
  index.ts          entrypoint
prisma/schema.prisma  data model (this IS the multi-tenancy)
```
