<script>
  import { Connection, PublicKey, SystemProgram, Transaction, LAMPORTS_PER_SOL } from '@solana/web3.js';

  const RPC_URL = 'https://api.devnet.solana.com';
  const EXPLORER = 'https://explorer.solana.com/tx/';
  // Demo creator = the user's Solana wallet (devnet tips go here by default)
  const DEFAULT_RECIPIENT = '5APmuakKkDBpKsuBXPdumtUsuaGqHVCDwXueyHnT8v38';

  const connection = new Connection(RPC_URL, 'confirmed');

  let mode = $state('simulate'); // 'simulate' | 'live'
  let recipient = $state(DEFAULT_RECIPIENT);
  let amount = $state('0.01');
  let message = $state('');
  let wallet = $state(null); // { publicKey: string }
  let balance = $state(null);
  let status = $state('');
  let statusKind = $state(''); // '', 'ok', 'err', 'busy'
  let history = $state(loadHistory());
  let recipientValid = $derived(isValidAddress(recipient));
  let amountNum = $derived(parseFloat(amount));
  let amountValid = $derived(!isNaN(amountNum) && amountNum > 0 && amountNum <= 10);
  let canTip = $derived(
    recipientValid && amountValid && (mode === 'simulate' || wallet !== null)
  );

  function loadHistory() {
    try {
      return JSON.parse(localStorage.getItem('soltip-history') || '[]');
    } catch {
      return [];
    }
  }
  function saveHistory() {
    localStorage.setItem('soltip-history', JSON.stringify(history));
  }
  function isValidAddress(s) {
    try {
      new PublicKey(s.trim());
      return true;
    } catch {
      return false;
    }
  }
  function setStatus(msg, kind = '') {
    status = msg;
    statusKind = kind;
  }

  async function connectWallet() {
    const provider = window.solana;
    if (!provider || !provider.isPhantom) {
      setStatus('Phantom wallet not found. Install Phantom, or stay in Simulated mode — it works without a wallet.', 'err');
      return;
    }
    try {
      setStatus('Connecting to Phantom…', 'busy');
      const res = await provider.connect();
      wallet = { publicKey: res.publicKey.toString() };
      await refreshBalance();
      setStatus(`Connected: ${wallet.publicKey.slice(0, 4)}…${wallet.publicKey.slice(-4)} (devnet)`, 'ok');
    } catch (e) {
      setStatus('Connection cancelled or failed: ' + (e?.message || e), 'err');
    }
  }

  async function disconnectWallet() {
    try { await window.solana?.disconnect(); } catch {}
    wallet = null;
    balance = null;
    setStatus('Wallet disconnected. Simulated mode still works.', '');
  }

  async function refreshBalance() {
    if (!wallet) return;
    try {
      const lamports = await connection.getBalance(new PublicKey(wallet.publicKey));
      balance = Number(lamports) / LAMPORTS_PER_SOL; // v3 getBalance returns BigInt
    } catch (e) {
      setStatus('Could not fetch balance (devnet RPC busy). Try again.', 'err');
    }
  }

  function addHistory(entry) {
    history = [entry, ...history].slice(0, 20);
    saveHistory();
  }

  function buildTipTx(fromPubkey) {
    const tx = new Transaction().add(
      SystemProgram.transfer({
        fromPubkey: new PublicKey(fromPubkey),
        toPubkey: new PublicKey(recipient.trim()),
        lamports: Math.round(amountNum * LAMPORTS_PER_SOL),
      })
    );
    return tx;
  }

  async function sendTip() {
    if (!canTip) return;
    try {
      if (mode === 'simulate') {
        setStatus('Building the real transfer transaction and dry-running it on devnet (nothing is sent)…', 'busy');
        // Sender for the dry-run: the connected wallet when available, else the
        // recipient as a stand-in so the flow works with no wallet at all.
        const sender = wallet ? wallet.publicKey : recipient.trim();
        const tx = buildTipTx(sender);
        tx.feePayer = new PublicKey(sender);
        const { blockhash } = await connection.getLatestBlockhash();
        tx.recentBlockhash = blockhash;
        // Fee estimate works even for an unfunded fee payer (verified: 5000 lamports).
        const feeRes = await connection.getFeeForMessage(tx.compileMessage());
        const feeSol = Number(feeRes.value) / LAMPORTS_PER_SOL;
        const sim = await connection.simulateTransaction(tx);
        const entry = {
          id: Date.now(),
          amount: amountNum,
          message: message.trim(),
          recipient: recipient.trim(),
          mode: 'simulated',
          sig: null,
          time: new Date().toISOString(),
        };
        addHistory(entry);
        if (!sim.value.err) {
          setStatus(`Dry-run OK — ${amountNum} SOL to ${recipient.slice(0, 4)}…${recipient.slice(-4)} would succeed. Est. fee ${feeSol} SOL. No funds moved.`, 'ok');
        } else if (JSON.stringify(sim.value.err).includes('InvalidAccountForFee')) {
          // Honest limit, verified against devnet: the public RPC no longer serves
          // airdrops (requestAirdrop → 410 Gone) and the demo recipient holds 0 devnet
          // SOL, so the chain cannot simulate a fee-paying sender without a funded
          // wallet. The transaction itself is built and fee-estimated correctly.
          setStatus(`Dry-run built — ${amountNum} SOL to ${recipient.slice(0, 4)}…${recipient.slice(-4)}, est. fee ${feeSol} SOL. Full on-chain simulation needs a funded fee payer: connect Phantom with devnet SOL and retry, or get devnet SOL at faucet.solana.com. No funds moved.`, 'ok');
        } else {
          throw new Error('Simulation failed: ' + JSON.stringify(sim.value.err));
        }
      } else {
        // Live devnet: needs Phantom
        if (!wallet) { await connectWallet(); if (!wallet) return; }
        setStatus('Waiting for Phantom signature…', 'busy');
        const tx = buildTipTx(wallet.publicKey);
        const { blockhash } = await connection.getLatestBlockhash();
        tx.recentBlockhash = blockhash;
        tx.feePayer = new PublicKey(wallet.publicKey);
        const signed = await window.solana.signTransaction(tx);
        const sig = await connection.sendRawTransaction(signed.serialize());
        setStatus('Sent! Confirming on devnet…', 'busy');
        await connection.confirmTransaction(sig, 'confirmed');
        const entry = {
          id: Date.now(),
          amount: amountNum,
          message: message.trim(),
          recipient: recipient.trim(),
          mode: 'live-devnet',
          sig,
          time: new Date().toISOString(),
        };
        addHistory(entry);
        await refreshBalance();
        setStatus(`Tip sent — ${amountNum} SOL on devnet. Signature: ${sig.slice(0, 12)}…`, 'ok');
      }
      message = '';
    } catch (e) {
      setStatus('Failed: ' + (e?.message || e), 'err');
    }
  }

  function resetRecipient() { recipient = DEFAULT_RECIPIENT; }
  function clearHistory() { history = []; saveHistory(); }
</script>

<main>
  <header class="hero">
    <div class="badge">Solana Devnet · No real money</div>
    <h1>SolTip <span>🪙</span></h1>
    <p class="tagline">A one-page tip jar for Solana creators. Connect a wallet, pick an amount, send a tip — or dry-run it first, free.</p>
  </header>

  <section class="card">
    <div class="mode-row" role="group" aria-label="Mode">
      <button class:active={mode === 'simulate'} onclick={() => { mode = 'simulate'; setStatus('Simulated mode: dry-run only, no wallet needed.', ''); }}>
        🧪 Simulated (dry-run)
      </button>
      <button class:active={mode === 'live'} onclick={() => { mode = 'live'; setStatus('Live devnet mode: needs Phantom + devnet SOL. No mainnet, no real money.', ''); }}>
        ⚡ Live Devnet
      </button>
    </div>
    <p class="hint">
      {#if mode === 'simulate'}
        Simulated builds the real transfer transaction, fetches a fresh blockhash and fee estimate from devnet, and runs it through on-chain simulation when a funded sender is available. Nothing is signed or broadcast.
      {:else}
        Live sends real devnet SOL via Phantom. Get free devnet SOL from the Solana faucet — never use mainnet here.
      {/if}
    </p>

    <div class="wallet-row">
      {#if wallet}
        <span class="wallet-pill">👛 {wallet.publicKey.slice(0, 4)}…{wallet.publicKey.slice(-4)}</span>
        <span class="balance">{balance === null ? 'balance…' : `Balance: ${balance.toFixed(4)} SOL`}</span>
        <button class="ghost" onclick={refreshBalance}>↻ Refresh</button>
        <button class="ghost" onclick={disconnectWallet}>Disconnect</button>
      {:else}
        <span class="wallet-pill muted">No wallet connected</span>
        <button class="primary small" onclick={connectWallet}>Connect Phantom</button>
      {/if}
    </div>

    <label>
      Creator address (recipient)
      <input type="text" bind:value={recipient} spellcheck="false" placeholder="Solana address…" />
    </label>
    {#if !recipientValid}
      <p class="field-err">That doesn't look like a valid Solana address.</p>
    {/if}
    <button class="linklike" onclick={resetRecipient}>Reset to demo creator</button>

    <div class="row2">
      <label>
        Amount (SOL)
        <input type="number" min="0.001" max="10" step="0.001" bind:value={amount} />
      </label>
      <label>
        Message (optional)
        <input type="text" bind:value={message} maxlength="120" placeholder="Thanks for the build! 🙏" />
      </label>
    </div>
    <div class="quick">
      {#each [0.01, 0.05, 0.1, 0.5] as q}
        <button class="chip" onclick={() => (amount = String(q))}>{q} SOL</button>
      {/each}
    </div>
    {#if !amountValid}
      <p class="field-err">Amount must be between 0.001 and 10 SOL.</p>
    {/if}

    <button class="primary big" disabled={!canTip} onclick={sendTip}>
      {#if mode === 'simulate'}
        🧪 Simulate tip of {amountValid ? amountNum : '—'} SOL
      {:else}
        ⚡ Send {amountValid ? amountNum : '—'} SOL on devnet
      {/if}
    </button>
    {#if mode === 'live' && !wallet}
      <p class="hint">Live mode needs Phantom connected first.</p>
    {/if}

    {#if status}
      <p class="status {statusKind}">{status}</p>
    {/if}
    {#if history.length > 0 && history[0].sig}
      <p class="hint">Last tx: <a href={EXPLORER + history[0].sig + '?cluster=devnet'} target="_blank" rel="noreferrer">view on Solana Explorer (devnet) ↗</a></p>
    {/if}
  </section>

  <section class="card">
    <div class="section-head">
      <h2>Tip history</h2>
      {#if history.length > 0}<button class="ghost" onclick={clearHistory}>Clear</button>{/if}
    </div>
    {#if history.length === 0}
      <p class="hint">No tips yet. Run a simulated tip above — it lands here instantly, with no wallet and no funds moved.</p>
    {:else}
      <ul class="history">
        {#each history as h (h.id)}
          <li>
            <div class="h-top">
              <strong>{h.amount} SOL</strong>
              <span class="tag {h.mode === 'simulated' ? 'sim' : 'live'}">{h.mode === 'simulated' ? '🧪 simulated' : '⚡ live devnet'}</span>
              <time>{new Date(h.time).toLocaleString()}</time>
            </div>
            {#if h.message}<p class="h-msg">“{h.message}”</p>{/if}
            <p class="h-to">→ {h.recipient.slice(0, 6)}…{h.recipient.slice(-4)}
              {#if h.sig} · <a href={EXPLORER + h.sig + '?cluster=devnet'} target="_blank" rel="noreferrer">explorer ↗</a>{/if}
            </p>
          </li>
        {/each}
      </ul>
    {/if}
  </section>

  <footer>
    <p>SolTip v1 · Built for Superteam Vietnam Build Station — Winter Challenge · Svelte + @solana/web3.js · Devnet only · <a href="https://faucet.solana.com" target="_blank" rel="noreferrer">Devnet faucet</a></p>
  </footer>
</main>

<style>
  :global(body) { margin: 0; background: #0d0b1e; color: #f2f0ff; font-family: system-ui, -apple-system, 'Segoe UI', sans-serif; }
  main { max-width: 640px; margin: 0 auto; padding: 32px 16px 48px; }
  .hero { text-align: center; margin-bottom: 24px; }
  .badge { display: inline-block; font-size: 12px; letter-spacing: .08em; text-transform: uppercase; color: #14f195; border: 1px solid #14f19555; border-radius: 999px; padding: 4px 12px; margin-bottom: 12px; }
  h1 { font-size: 44px; margin: 0; }
  h1 span { font-size: 32px; }
  .tagline { color: #b9b3d9; max-width: 480px; margin: 8px auto 0; line-height: 1.5; }
  .card { background: #1a1733; border: 1px solid #ffffff14; border-radius: 16px; padding: 20px; margin-bottom: 16px; }
  .mode-row { display: flex; gap: 8px; }
  .mode-row button { flex: 1; padding: 10px; border-radius: 10px; border: 1px solid #ffffff22; background: #0d0b1e; color: #f2f0ff; cursor: pointer; font-size: 14px; }
  .mode-row button.active { background: linear-gradient(135deg, #9945ff, #14f195); border-color: transparent; font-weight: 700; }
  .hint { color: #b9b3d9; font-size: 13px; line-height: 1.5; }
  .wallet-row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin: 16px 0; }
  .wallet-pill { background: #14f19522; border: 1px solid #14f19555; color: #14f195; border-radius: 999px; padding: 4px 10px; font-size: 13px; }
  .wallet-pill.muted { background: transparent; border-color: #ffffff22; color: #b9b3d9; }
  .balance { font-size: 13px; color: #b9b3d9; }
  label { display: block; font-size: 13px; color: #b9b3d9; margin: 12px 0 4px; }
  input { width: 100%; box-sizing: border-box; background: #0d0b1e; border: 1px solid #ffffff22; border-radius: 10px; color: #f2f0ff; padding: 10px 12px; font-size: 14px; font-family: monospace; }
  input:focus { outline: 2px solid #9945ff; border-color: transparent; }
  .row2 { display: grid; grid-template-columns: 1fr 2fr; gap: 12px; }
  .quick { display: flex; gap: 8px; margin: 10px 0; }
  .chip { background: #ffffff10; border: 1px solid #ffffff22; color: #f2f0ff; border-radius: 999px; padding: 5px 12px; cursor: pointer; font-size: 13px; }
  .chip:hover { border-color: #14f195; }
  .primary { background: linear-gradient(135deg, #9945ff, #14f195); color: #0d0b1e; border: none; border-radius: 10px; font-weight: 700; cursor: pointer; padding: 10px 16px; }
  .primary.small { padding: 8px 14px; font-size: 13px; }
  .primary.big { width: 100%; padding: 14px; font-size: 16px; margin-top: 12px; }
  .primary:disabled { opacity: .45; cursor: not-allowed; }
  .ghost { background: transparent; border: 1px solid #ffffff22; color: #b9b3d9; border-radius: 8px; padding: 6px 10px; cursor: pointer; font-size: 13px; }
  .linklike { background: none; border: none; color: #14f195; cursor: pointer; font-size: 12px; padding: 4px 0; }
  .field-err { color: #ff6b81; font-size: 13px; margin: 4px 0 0; }
  .status { padding: 10px 12px; border-radius: 10px; font-size: 14px; line-height: 1.5; word-break: break-word; }
  .status.ok { background: #14f1951a; border: 1px solid #14f19555; color: #a9f5d2; }
  .status.err { background: #ff6b811a; border: 1px solid #ff6b8155; color: #ffc2cc; }
  .status.busy { background: #9945ff1a; border: 1px solid #9945ff55; color: #d9c2ff; }
  .section-head { display: flex; justify-content: space-between; align-items: center; }
  h2 { font-size: 18px; margin: 0; }
  .history { list-style: none; margin: 12px 0 0; padding: 0; }
  .history li { border-top: 1px solid #ffffff14; padding: 12px 0; }
  .h-top { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
  .tag { font-size: 11px; border-radius: 999px; padding: 2px 8px; }
  .tag.sim { background: #9945ff22; color: #d9c2ff; }
  .tag.live { background: #14f19522; color: #14f195; }
  time { font-size: 12px; color: #b9b3d9; margin-left: auto; }
  .h-msg { margin: 6px 0 0; font-style: italic; color: #e6e2ff; }
  .h-to { margin: 4px 0 0; font-size: 13px; color: #b9b3d9; font-family: monospace; }
  a { color: #14f195; }
  footer { text-align: center; color: #8a84ad; font-size: 12px; line-height: 1.6; }
  @media (max-width: 520px) { .row2 { grid-template-columns: 1fr; } h1 { font-size: 36px; } }
</style>
