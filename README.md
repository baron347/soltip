# SolTip — Solana Tip Jar (Devnet)

A one-page Svelte tip-jar for Solana creators, built for the **Superteam Vietnam
Build Station — Winter Challenge | Race Updates** bounty.

Creator flow in under 2 minutes: connect Phantom (devnet) → pick an amount →
send a SOL tip to a creator → see it in history with an Explorer link. A
**Simulated (dry-run) mode** works with no wallet at all.

> **Devnet only. No mainnet, no real money.** Live mode sends real devnet SOL
> (free from the faucet). Simulated mode signs and broadcasts nothing.

## Run it

```bash
cd vietnam-product
npm install
npm run dev        # http://127.0.0.1:5173/
npm run build      # production build into dist/
npm run preview    # serve the production build
```

Requirements: Node 20+ and npm. No API keys, no secrets, no backend.

## How it works

| Piece | Detail |
|---|---|
| Stack | Svelte 5 (runes) + Vite 8, `@solana/web3.js` v3 |
| Network | Solana devnet — `https://api.devnet.solana.com` |
| Wallet | Phantom via `window.solana` (`connect`, `signTransaction`) |
| Tip | `SystemProgram.transfer` — sender → recipient, amount in lamports |
| Simulated mode | Builds the real transaction, fetches a fresh blockhash + fee estimate (`getFeeForMessage`, verified 5000 lamports), runs `simulateTransaction`. No signing, no broadcast. |
| Live mode | Builds the same transaction, Phantom signs, `sendRawTransaction`, confirms on devnet, links to Solana Explorer (devnet). |
| History | Last 20 tips in `localStorage` (`soltip-history`), with amount, message, mode, time, and Explorer link for live tips. |
| Default recipient | Demo creator `5APmuakKkDBpKsuBXPdumtUsuaGqHVCDwXueyHnT8v38` (editable in the UI). |

## Architecture

```
src/
  App.svelte   — everything: wallet connect, tip form, simulate/live send, history
  main.js      — Svelte mount
  app.css      — base styles (component styles live in App.svelte)
index.html     — title + mount point
```

One component on purpose for v1: the whole flow is a single form + history list,
so the 2-minute demo video can show it end-to-end without navigation. If v2
grows (multi-creator profiles, SPL-token tips), split into `lib/Wallet.svelte`,
`lib/TipForm.svelte`, `lib/History.svelte` and a `lib/solana.js` helper.

## What was built (v1) vs what is next

Built in v1 (verified 11 Dec 2026):
- [x] Svelte + Vite scaffold, production build passes
- [x] Phantom connect/disconnect + devnet SOL balance display
- [x] Recipient address validation, amount validation (0.001–10 SOL), quick amounts
- [x] Simulated dry-run: real tx build + blockhash + fee estimate + `simulateTransaction`
- [x] Live devnet send via Phantom (code path written; needs Phantom + devnet SOL in a browser — not testable headless here)
- [x] Tip history in localStorage with Explorer links
- [x] Clean dark UI (Solana purple/green), mobile-responsive

Next (v2, if the Race Update continues):
- [ ] SPL-token tips (USDC on devnet) alongside SOL
- [ ] Creator profile page: shareable link `soltip.app/t/<address>` with a preset message
- [ ] Persisted public tip feed (needs a tiny backend or on-chain memo)
- [ ] Deploy the production build to a public URL for the demo video

## Known limits (honest)

- **Simulated mode cannot fully simulate without a funded fee payer.** The
  public devnet RPC no longer serves airdrops (`requestAirdrop` → HTTP 410
  Gone) and the demo recipient holds 0 devnet SOL, so `simulateTransaction`
  returns `InvalidAccountForFee` for an unfunded sender. The app detects this
  and reports it plainly, with the fee estimate — it does not fake a success.
  With Phantom connected and funded with devnet SOL, simulation runs for real.
- **Live mode is untested end-to-end in this environment** (no browser wallet
  here). The code path uses the standard Phantom `signTransaction` +
  `sendRawTransaction` + `confirmTransaction` flow.
- **History is local only** (localStorage) — tips are not shared between devices.

## Challenge context

- Bounty: Superteam Vietnam — Build Station: Winter Challenge | Race Updates
  (`https://superteam.fun/earn/listing/build-station-winter-challenge-race-updates`)
- Prize: 1,000 USDC across 15 winners (5× $100 Standout, 10× $50 Highlights)
- Deadline: 19 Jan 2027, 23:59 Vietnam time (UTC+7)
- This repo is the product being built; progress videos go to the Race Updates entry.
- Next session to join: Office Hour Technical & Product Review, 15 Dec 13:00
  (https://luma.com/superteam-vietnam)
