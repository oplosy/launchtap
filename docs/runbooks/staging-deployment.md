# Staging deployment (Robinhood Chain Testnet)

A staging host runs the production Compose package against a reviewed **testnet** deployment
(chain 46630), so the live rehearsals can run on a public HTTPS host before mainnet. Decisions:
`docs/specs/2026-11-30-staging-target-preflight.md`.

Staging is not a relaxed production. The image is built with `RELEASE_TARGET=staging`, and its
preflight accepts only a manifest reviewed with `"environment": "testnet"`. Every other
production check still applies, except counsel approval of the legal documents. A staging image
can never serve a mainnet deployment, and a production image can never serve a testnet one.

## What it unlocks

| Rehearsal | Runbook / evidence |
| --- | --- |
| Engine-2 journey through graduation and LP-fee claims (gap G2) | `robinhood-testnet-user-journey.md` |
| Pause and unpause drill (gap G8) | `incident-response.md` §8 |
| Signed-in UX pass with real Privy and a wallet | scorecard "UX and interface" |
| Load probe and reconciliation against a live chain | `cmd/loadprobe`, scorecard "Indexer" and "Tests" |
| Telegram bot and CoinGecko Demo feed | `deploy/README.md` "Required inputs" |

## Prerequisites (operator)

1. **Contracts.** A reviewed engine-2 testnet deployment: `robinhood-testnet-deployment.md`,
   section "Engine 2 on testnet". Its manifest must be committed, listed in
   `web/scripts/generate-contracts.mjs`, and present in `web/src/contracts/generated.ts`.
2. **Host.** One Linux VM with Docker Engine and the Compose plugin (2 vCPU / 4 GB is enough for
   staging), TCP 80 and 443 open, and two DNS names pointing at it, e.g.
   `staging.<domain>` and `api-staging.<domain>`.
3. **Accounts, staging-only.**
   - A Privy app whose allowed origin is `https://<WEB_DOMAIN>`.
   - Optional: a CoinGecko Demo key, a Telegram bot from BotFather.
   - Never reuse a production secret on staging.

## Deploy

On the host, from a clean checkout of the reviewed commit:

```sh
cd deploy
cp staging.env.example .env          # fill every value; RELEASE_TARGET stays "staging"
cp backend.env.example /srv/launchpad/backend.env   # fill it; mode 0600, outside the checkout
# one password per file, mode 0600, outside the checkout
docker compose --env-file .env build
docker compose --env-file .env up -d
docker compose --env-file .env logs preflight   # "staging container configuration matches its reviewed build."
```

Compose passes `CHAIN_ID`, `DEPLOYMENT_ID` and `PRIVY_APP_ID` from `.env` to the backend. In
`backend.env`, set `RPC_URL` to the testnet RPC and `PRIVY_VERIFICATION_KEY` to the staging Privy
app's key. Optional: `ETH_USD_SOURCE=coingecko` with `COINGECKO_API_KEY` and
`COINGECKO_API_PLAN=demo`; `TELEGRAM_BOT_TOKEN` and `TELEGRAM_BOT_USERNAME`, then
`docker compose --profile telegram up -d`.

Before building, the same checks can run from a development machine with the staging public
values exported:

```sh
node scripts/verify-release.mjs --target=staging
```

## After the deployment

1. Open `https://<WEB_DOMAIN>`, confirm the network banner shows chain 46630 and
   `GET https://<API_DOMAIN>/v1/status` reports a fresh indexer heartbeat.
2. Run the rehearsals in the table above and record each one with its evidence (transaction
   hashes, screenshots, measurements) in `docs/audits/`.
3. Re-score `docs/quality-scorecard.md` only on that recorded evidence.

## Stop conditions

Stop and take the stack down (`docker compose down`) if the preflight fails, the RPC is not
chain 46630, the manifest is not reviewed as testnet, or any production secret was used.
