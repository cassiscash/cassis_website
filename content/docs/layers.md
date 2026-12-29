+++
title = "Layers"
description = "Supported Bitcoin layers and how each implements HTLCs."
weight = 5
+++

## Overview

Every hop in a Cassis route is a layer-native HTLC locked to `H = sha256(R)` with strictly decreasing expiries. Revealing `R` claims the hop; timeout opens a refund path.

Fields below:

- **HTLC descriptor:** wire payload returned from `EXECUTE` (including the claim `target`) so the next hop can verify the lock on the ledger.
- **Default incoming delta:** time a router needs to get its incoming claim confirmed if it learns `R` right as its outgoing HTLC expires.
- **Outgoing lag:** how long after nominal expiry an outgoing HTLC might still be claimable due to block-time or median-time lag. Routers add this to their announced delta (see [timeouts](@/docs/how-it-works.md#timeouts)).
- **Typical cost:** approximate layer/operator fees (in sats) to lock and claim one hop, excluding router fees and one-time setup like channel opens (see [cost assumptions](#cost-assumptions)).

## <span style="color:#eab308">●</span> Lightning

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://github.com/lightning/bolts">BOLT</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>lightning</code>, <code>lightning::signet</code>, <code>lightning::mutinynet</code>, <code>lightning::regtest</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">BOLT <code>update_add_htlc</code> with <code>payment_hash</code> and block-height <code>cltv_expiry</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">BOLT11 hold invoice (<code>payment_request</code>), paid verbatim to preserve the payment secret</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈1–2 sats routing fee to lock (capped at <code>max(1 sat, 1%)</code>); 0 off-chain to claim</dd>
</dl>

Connects through your own LND node, or node-less via the Breez Spark SDK (`enable lightning --spark-lightning`, which trusts the Spark operator with payments in flight). Hold invoices expire in Bitcoin blocks, which can arrive faster than 10 minutes.

## <span style="color:#5ab7ec">●</span> Liquid

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://liquid.net">Liquid</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>liquid</code>, <code>liquid::testnet</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">P2WSH <code>OP_HASH160 &lt;RIPEMD160(payment_hash)&gt;</code> claim with CLTV refund</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>lockup_txid</code>, <code>lockup_vout</code>, <code>refund_pubkey</code>, <code>refund_locktime</code>, and compressed secp256k1 <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈27 sats to lock (paid by sender) and ≈40 sats to claim (taken from the HTLC) at 0.1 sat/vB</dd>
</dl>

Fixed 1-minute blocks keep timing predictable; claims must confirm before `refund_locktime`.

## <span style="color:#a855f7">●</span> Arkade

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://arkadeos.com/">Arkade</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>arkade</code> (arkade.computer), <code>arkade::mutinynet</code>, <code>arkade::&lt;operator host&gt;</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>VhtlcScript</code> Taproot tree, <code>RIPEMD160(payment_hash)</code>, unix-seconds timelocks</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">x-only <code>sender</code> and <code>target</code> keys, <code>refund_locktime</code>, and unilateral CSV delays</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">20 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">0.2% per off-chain input &gt;29 days from batch expiry (0 when closer), so ≈0.4% across lock + claim</dd>
</dl>

- **Input-based fees:** The mainnet operator charges 0.2% on the *entire input VTXO* (when &gt;2,505,216s from expiry), not the payment amount, so split large VTXOs before funding small HTLCs. On-chain exits cost 200 sats; check each operator's `/v1/info`.
- **Batches & dust:** VTXOs inherit their batch expiry, after which they can't move off-chain. Receivers reject VHTLCs expiring within **20 minutes** of batch expiry, senders roll soon-expiring coins first, and expired wallet coins show as `0` until `cassis-wallet arkade --network <id> onboard` refreshes them. Outputs (including change) below the 330-sat dust floor are rejected.

## <span style="color:#1d4ed8">●</span> Cashu

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://cashu.space">Cashu</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>cashu::&lt;host[:port]&gt;</code> (one network per mint)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">NUT-14 spending conditions on a NUT-10 HTLC secret, timed by the mint's clock</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">base64 NUT-00 locked <code>Proof</code>s plus x-only claim <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">5 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">1 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈2 sats total at 100 ppk (≈1 sat lock swap + ≈1 sat over-locked for the claim), 0 on 0-ppk mints</dd>
</dl>

On mints with proof input fees, the sender over-locks enough to cover the claim swap so the receiver nets the exact amount.

## <span style="color:#ef4444">●</span> Fedimint

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://fedimint.org">Fedimint</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>fedimint::&lt;invite_code&gt;</code> (one network per federation)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">LNv2 direct <code>OutgoingContract</code> between two federation clients (no Lightning gateway)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>funding_txid</code>, <code>funding_out_idx</code>, consensus JSON contract, and x-only <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">40 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">A few sats per side (1 sat per e-cash note input/output, plus up to 0.1% if configured)</dd>
</dl>

Expiries are measured in Bitcoin blocks, so refunds can clear a few blocks earlier or later than wall time.

## <span style="color:#22c55e">●</span> Rootstock

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://rootstock.io">Rootstock</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>rootstock</code>, <code>rootstock::testnet</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><a href="https://explorer.rootstock.io/address/0x3612e393cA2fbB8874854B88fFCf04307a518239?tab=contract">EtherSwap v3</a> contract using the <code>sha256</code> precompile</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>amount_wei</code>, <code>refund_address</code>, block-height <code>timelock</code>, and compressed secp256k1 <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">20 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈80 sats to lock (~26k gas) and ≈140 sats to claim (~46k gas) at ~0.03 gwei</dd>
</dl>

~30s blocks with block-height timelocks. **Receivers (including final payees) must hold a small RBTC balance for claim gas**, or the claim fails and the route stays locked until expiry.

## <span style="color:#f97316">●</span> Citrea

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://citrea.xyz">Citrea</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>citrea</code>, <code>citrea::testnet</code> (testnet4)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">cBTC escrow in Atomiq's <code>EscrowManager</code> (SHA-256 claim, block-timestamp refund)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>amount_wei</code>, <code>refund_address</code>, <code>sequence</code>, <code>refund_after</code>, and compressed secp256k1 <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈10 sats to lock and ≈10 sats to claim (default estimates), paid in cBTC gas</dd>
</dl>

Fast sequencer blocks (~seconds). As on Rootstock, **both sender and receiver need a small cBTC balance for contract gas**.

## <span style="color:#2dd4bf">●</span> Licash

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://github.com/lichenbtc-org/licash">Licash</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>licash::&lt;host[:port]&gt;</code> (one network per hub)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">hub-certified hash lock on notes, claimable until a Bitcoin block height</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">32-byte hub <code>lock</code> ID and 99-byte <code>target</code> Licash address</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">40 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈1 sat to lock, 0 extra to claim, ≈1 sat on refund (hub-configurable)</dd>
</dl>

Unix expiries map to Bitcoin block heights with at least a 4-block (≥10 min) claim buffer. Hubs release expired locks automatically once confirmed at depth. Does not support [offline receiving](@/docs/offline-payments.md).

## <span style="color:#b45309">●</span> Bark

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://second.tech">Bark</a> (Second-style Ark)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>bark</code>, <code>bark::signet</code>, <code>bark::&lt;host[:port]&gt;</code> (with <code>esplora_url</code>)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">off-chain HTLC VTXOs cosigned by the Ark server, with Bitcoin block-height expiry</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">hex-serialized HTLC <code>vtxos</code> (with ancestor txs) and compressed secp256k1 <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">30 h (server exit delay + margin)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">30 h</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">0 off-chain; on-chain fees apply only if the server stops cooperating and forces a unilateral exit</dd>
</dl>

The 30-hour delta and lag come from the server's unilateral exit window (144 blocks by default). Whole-sat amounts only, with a 330-sat dust floor. Senders only lock VTXOs whose round expiry outlives the HTLC plus exit window.

## <span style="color:#64748b">●</span> Spark

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://spark.money">Spark</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>spark</code>, <code>spark::regtest</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">operator-held preimage swap transfer between two Spark users</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">operator <code>transfer_id</code> and Spark <code>target</code> address</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">5 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">5 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">0</dd>
</dl>

Spark operators release transfers on preimage reveal and refund ~1 minute after expiry (trusted, with no unilateral exit in Cassis). Because only the recipient can verify an incoming transfer, Spark cannot receive [offline](@/docs/offline-payments.md).

## <span style="color:#f7931a">●</span> Bitcoin

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://bitcoin.org">Bitcoin</a> (on-chain)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>bitcoin</code>, <code>bitcoin::mutinynet</code>, <code>bitcoin::regtest</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">unspendable-key-path P2TR with <code>OP_HASH160 &lt;RIPEMD160(payment_hash)&gt;</code> claim and unix CLTV refund</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>lockup_txid</code>, <code>lockup_vout</code>, <code>refund_pubkey</code>, <code>refund_locktime</code>, and x-only <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">120 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">250 sats default estimate per lock, claim, or refund; actual cost tracks the mempool</dd>
</dl>

Mainnet hops wait for 1 confirmation (~10 min; Mutinynet accepts 0-conf). Unix CLTV compares against 11-block median-time-past (~1 hour behind wall time), which accounts for the 120-minute outgoing lag. 330-sat dust minimum.

## Cost assumptions

Costs above reflect layer/operator fees only (not router spreads), sampled across live schedules (Blockstream Esplora, Arkade `/v1/info`, 0–100 ppk Cashu mints, Fedimint LNv2, Rootstock RPC, LND defaults) and Cassis's built-in defaults. A multi-hop route pays the lock/claim costs of each network it crosses. Re-check live fee markets before pricing routes.
