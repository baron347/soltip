# SolTip — Build Log (for the Race Update video)

Date: 11 Dec 2026. Builder: @ciripa. Product: SolTip v1, a one-page Solana
tip jar (Svelte + @solana/web3.js, devnet only).

## What I built today

- Scaffolded a Svelte 5 + Vite 8 app, installed `@solana/web3.js` v3.
- One-page flow: connect Phantom → see devnet balance → enter creator address,
  amount, message → send, or dry-run first.
- Two modes: **Simulated** (dry-run, no wallet needed) and **Live Devnet**
  (Phantom signs, real devnet SOL, Explorer link).
- Tip history saved in localStorage, with simulated/live tags.
- Clean dark UI in Solana purple/green, mobile-responsive.
- `npm run build` passes; dev server runs at http://127.0.0.1:5173/ (HTTP 200).

## What worked

- Scaffolding + install: fast, no issues (`npm create vite`, 37 + 58 packages).
- Production build on first try after writing the component.
- Devnet RPC is live: `getLatestBlockhash`, `getFeeForMessage` (5000 lamports),
  `getBalance`, and `simulateTransaction` all answer.
- Fee estimation works even for an unfunded fee payer — useful for the dry-run.

## Where I got stuck (and what I learned)

1. **web3.js v3 changed the APIs I assumed.** `Keypair.generate()` is async
   in v3 (my first test crashed: `generate()` returned a Promise, not a
   keypair), and `connection.getBalance()` returns a **BigInt** in v3 — my
   first balance code threw `Cannot mix BigInt and other types`. Fix:
   `await Keypair.generate()` and `Number(lamports) / LAMPORTS_PER_SOL`.
   Lesson: never assume a major-version library works like the docs I
   remember — check the installed version's actual return types first.
2. **The dry-run hit a real devnet limit.** My first simulated flow used the
   recipient as fee payer and `simulateTransaction` returned
   `InvalidAccountForFee`. Root cause, verified step by step: the demo
   recipient holds 0 devnet SOL, and the public devnet RPC no longer serves
   airdrops (`requestAirdrop` → HTTP 410 Gone — the faucet moved off-RPC).
   So no unfunded sender can be simulated. Fix: the app now builds the real
   transaction, shows the verified fee estimate, runs the simulation, and if
   it hits `InvalidAccountForFee` it says so plainly and tells the user to
   connect a funded Phantom wallet or use faucet.solana.com — instead of
   faking a success. Lesson: a dry-run that hides its own limits is worse
   than one that states them.
3. **Live mode can't be tested headless.** Sending real devnet SOL needs a
   browser + Phantom + devnet SOL, which this environment doesn't have. I
   left the code path standard (`signTransaction` → `sendRawTransaction` →
   `confirmTransaction`) and marked it untested in the README instead of
   claiming it works. Lesson: label untested paths as untested.

## Lesson for other builders (the 30% "useful learning" part)

- Pin your assumptions to the installed version: run a 5-line node script
  against the real RPC before writing the UI around it. My three test
  scripts caught the BigInt change, the async `generate()`, and the dead
  faucet in minutes — before any of them became a UI bug.
- When a simulation can't run, report the exact error and the exact reason
  (`InvalidAccountForFee` + 410 faucet), not a generic "failed". The next
  builder reading the log can act on it immediately.

## Video script (under 2 minutes)

1. (0:00–0:15) "I build SolTip — a tip jar for Solana creators — because
   tipping a creator should take 10 seconds, not a wallet tutorial."
2. (0:15–0:45) Screen record: open the app, simulated mode, 0.01 SOL,
   message, "Simulate tip" → dry-run result + fee, history entry appears.
3. (0:45–1:15) "What I got stuck on: web3.js v3 returns BigInt balances,
   and the devnet faucet is gone — so I made the dry-run say that out loud
   instead of faking it." Show the status message.
4. (1:15–1:50) "Next: Phantom live send in the browser, then USDC tips and
   a shareable creator link." Close with the repo + devnet-only note.

## Next steps

- [ ] Test live devnet send in a real browser with Phantom + faucet SOL.
- [ ] Join Office Hour Technical & Product Review, 15 Dec 13:00 (Luma).
- [ ] Record Race Update video #1 from this log (script above).
- [ ] v2: SPL-token (USDC) tips + shareable creator link.
