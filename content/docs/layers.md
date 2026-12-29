+++
title = "Layers"
description = "The bitcoin layers Cassis routes across, and how each one expresses an HTLC."
weight = 5
+++

## Overview

A Cassis payment is a route with any number of hops, each of which is an HTLC,
all bound to the same hash `H` and honoring strictly decreasing timeouts.
Each network expresses that HTLC in its own idiom, the preimage `R` (with
`H = sha256(R)`) is the only key that settles a hop, and a timeout always
opens a refund path.

For each layer below:

- **HTLC descriptor** is what describes a locked HTLC on the wire: the
  sender returns it in reply to `EXECUTE`, and the receiver checks it
  against the ledger before going on. Every descriptor also carries the
  **target** it pays: the claim key (or hold invoice) that can settle it on
  that network.
- **Default incoming delta** is how long a router needs, after learning the
  preimage at the last possible moment (when its outgoing HTLC expires), to
  get the claim of its incoming HTLC through on that network before the
  HTLC can be refunded.
- **Outgoing lag** is how long after its expiry an HTLC sent on that network
  can still be claimed, because the refund path opens by the network's own
  clock and can lag behind wall time. A router adds this lag to the default
  incoming delta it announces, so each hop's gap depends on both the network
  it receives on and the one it sends on (see
  [how it works](@/docs/how-it-works.md#timeouts)).
- **Typical cost** is what the lock and the claim pay in network or operator
  fees, in sats, for an ordinary payment. It leaves out the amount locked,
  Cassis router fees, and one-off on-chain costs such as opening a
  Lightning channel or boarding a Fedimint; fixed fees dominate small
  payments and percentage fees scale with the amount (see
  [cost assumptions](#cost-assumptions)).

## <span style="color:#eab308">●</span> Lightning

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://github.com/lightning/bolts">BOLT</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>lightning</code> (mainnet), <code>lightning::signet</code>, <code>lightning::mutinynet</code>, <code>lightning::regtest</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">native BOLT <code>update_add_htlc</code> with <code>payment_hash</code> and <code>cltv_expiry</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">BOLT11 hold invoice (<code>payment_request</code>), sent as the outgoing target the payer pays verbatim to preserve the payment secret</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈1–2 sats to lock, paid as the Lightning routing fee on the hold invoice (Cassis allows up to max(1 sat, 1%)); nothing to claim offchain. A force-close is a separate on-chain cost.</dd>
</dl>

The hold invoice must be settled before its CLTV runs out, and that is
counted in bitcoin blocks, which can come early.

Cassis reaches Lightning through an LND node of yours, or through a Spark
wallet run by Breez's SDK (`enable lightning --spark-lightning`), which needs
no node but trusts Spark's service provider with the payments in flight.

## <span style="color:#5ab7ec">●</span> Liquid

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://liquid.net">Liquid</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>liquid</code> (mainnet), <code>liquid::testnet</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">P2WSH script, <code>OP_HASH160 &lt;RIPEMD160(payment_hash)&gt;</code> claim path with CLTV refund</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">lockup outpoint (<code>lockup_txid</code> + <code>lockup_vout</code>) pinning the broadcast lockup tx, <code>refund_pubkey</code>, <code>refund_locktime</code>, and the compressed-secp256k1 <code>target</code>; the claim side is rebuilt from the route hash</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈27 sats to lock at Cassis's 0.1 sat/vB (the relay floor), and ≈40 sats to claim. The sender pays the lock; the claim fee comes out of the HTLC.</dd>
</dl>

Liquid has regular one-minute blocks; the claim must confirm before the
refund path opens.

## <span style="color:#a855f7">●</span> Arkade

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://arkadeos.com/">Arkade</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>arkade</code> (arkade.computer, mainnet), <code>arkade::mutinynet</code> (the public mutinynet operator), <code>arkade::&lt;operator host&gt;</code> (each operator is a separate network)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>VhtlcScript</code> taproot tree, <code>RIPEMD160(payment_hash)</code>, seconds-based timelocks</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">VHTLC options — <code>sender</code> x-only key, <code>refund_locktime</code>, three unilateral CSV delays (<code>unilateral_claim_delay</code>, <code>unilateral_refund_delay</code>, <code>unilateral_refund_without_receiver_delay</code>), and the x-only <code>target</code> (the receiver). The operator is the network's server, and <code>payment_hash160</code> follows from the route hash</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">20 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">No on-chain fee. The mainnet operator charges 0.2% of each offchain input more than ~29 days from batch expiry (0 when it is nearer), and nothing on offchain outputs, so a lock and claim usually cost about 0.4% of the coins spent between them.</dd>
</dl>

**Fees.** The mainnet operator charges no transaction fee and nothing on
offchain outputs. Its only per-transfer charge is 0.2% of the value of each
offchain input whose batch expires more than 29 days away
(`2,505,216` seconds); inputs closer to expiry cost nothing to spend. An
HTLC therefore normally costs 0.2% to lock and 0.2% to claim, but nothing
at all when its coins are near the end of their batch. The charge is on
the input's value, not the payment: a small HTLC funded from a large VTXO
pays 0.2% of the whole coin, so split coins before locking small amounts.
An onchain exit output costs 200 sats. Every operator sets its own
schedule, published at `/v1/info`; check the one you use.

**Batch expiry.** Arkade VTXOs live in *batches*, and every VTXO expires
with the batch it descends from (VTXOs created offchain inherit their
inputs' expiry). After that the operator may sweep it, and it can no
longer be spent offchain: a VHTLC still running then could neither be
claimed nor refunded. So:

- An HTLC must be over at least **20 minutes before** the batch of its
  VHTLC expires. Receivers reject VHTLCs that are not.
- Before locking an HTLC, a sender moves coins that would expire too
  early into a new batch.
- A router caps how long an incoming HTLC may run with `max_htlc_secs` in
  its config (three days by default) and refuses longer ones.
- Wallet coins older than a batch read as 0 until
  `cassis-wallet arkade --network <id> onboard` settles them into a new one.

**Dust.** Operators refuse outputs below their dust limit (330 sats by
default), including change: a payment smaller than that, or one that
would leave less change than that, is refused before anything is
locked.

## <span style="color:#1d4ed8">●</span> Cashu

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://cashu.space">Cashu</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>cashu::&lt;host[:port]&gt;</code> (each mint is a separate network)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">NUT-14 spending conditions on a NUT-10 HTLC secret</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">NUT-14 locked ecash proofs, one base64-encoded NUT-00 <code>Proof</code> per element, plus the x-only <code>target</code> that can claim them</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">5 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">1 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈2 sats in total at 100 ppk, paid by the payer: about 1 sat for the lock swap and 1 sat more locked in to cover the claim. Mints with a 0 ppk input fee are free.</dd>
</dl>

Claims are a single request to the mint, timed by the mint's clock. Real
mints may charge input fees (e.g. 100 ppk) per proof: the payer locks a
little extra to cover the claim's fee, so the payee still nets the
invoiced amount.

## <span style="color:#ef4444">●</span> Fedimint

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://fedimint.org">Fedimint</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>fedimint::&lt;invite_code&gt;</code> (each fedimint is a separate network)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">LNv2 direct HTLC: an <code>OutgoingContract</code> funded between two clients of the federation, with no Lightning gateway involved</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">where the contract was funded (<code>funding_txid</code> + <code>funding_out_idx</code>), the contract itself as consensus JSON, and the x-only <code>target</code> that can claim it</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">40 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">A few sats per side. Consensus fees are 1 sat per input and output, so they grow with the number of e-cash notes touched, plus up to 0.1% per side if the federation sets the maximum relative fee.</dd>
</dl>

Contracts expire after a number of bitcoin blocks, which can come early
or late: refunds may only go through a few blocks after the time the
HTLC was planned to expire. Consensus fees are per input and output, so a
payment that touches several e-cash notes costs a few sats on each side.

## <span style="color:#22c55e">●</span> Rootstock

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://rootstock.io">Rootstock</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>rootstock</code> (mainnet), <code>rootstock::testnet</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><a href="https://explorer.rootstock.io/address/0x3612e393cA2fbB8874854B88fFCf04307a518239?tab=contract">EtherSwap v3</a> contract, <code>sha256</code> precompile matches <code>H</code> byte-for-byte</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>amount_wei</code>, <code>refund_address</code>, block-height <code>timelock</code>, and the compressed-secp256k1 <code>target</code> (the claim address)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">20 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈80 sats to lock and ≈140 sats to claim at ~0.03 gwei (about 26k and 46k gas); roughly double at 0.065 gwei and triple at 0.1 gwei. Paid in RBTC gas by the sender and the claimer.</dd>
</dl>

Rootstock has ~30 s blocks with some variance, and its timelocks are
block heights. Claiming is a contract call, so **the receiver needs a
little RBTC for gas**, the payee included: without it the claim fails
and the whole route stays locked until it expires. Both calls are paid in
RBTC, which is pegged 1:1 to BTC, so the gas figures above convert
directly to sats.

## <span style="color:#f97316">●</span> Citrea

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://citrea.xyz">Citrea</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>citrea</code> (mainnet), <code>citrea::testnet</code> (testnet4)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">cBTC escrow in atomiq's <code>EscrowManager</code>, with a SHA-256 hashlock claim handler and a block-timestamp timelock refund handler</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>amount_wei</code>, <code>refund_address</code>, <code>sequence</code> (salts the escrow), block-timestamp <code>refund_after</code>, and the compressed-secp256k1 <code>target</code> (the claimer's key; its Ethereum address is the escrow's claimer)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">10 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈10 sats to lock and ≈10 sats to claim (Cassis's default estimates), paid as cBTC gas by the sender and the claimer.</dd>
</dl>

Citrea produces blocks every few seconds from a single sequencer, and its
timelocks are block timestamps. Locking and claiming are contract calls, so
**the sender and the receiver each need a little cBTC for gas**, the payee
included: without it a claim fails and the route stays locked until it
expires.

## <span style="color:#2dd4bf">●</span> Licash

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://github.com/lichenbtc-org/licash">Licash</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>licash::&lt;host[:port]&gt;</code> (each hub is a separate network)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">hash lock at the hub: notes locked to the payee's licash address, claimable with the preimage of the payment hash until a bitcoin height</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">the hub's 32-byte lock id (<code>lock</code>) and the 99-byte <code>target</code> licash address (spend root, scan key and hold root); the hub certifies the lock</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">40 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">≈1 sat to lock and ≈1 sat if refunded (Cassis's defaults); claiming costs nothing extra, paid out of the locked notes. Each hub sets its own fees.</dd>
</dl>

Licash locks expire at a bitcoin height held by the hub: unix expiries are
turned into heights at the chain's block time, as Fedimint does. Because
heights can come early, Cassis keeps a four-block claim margin, at least 10
minutes on fast chains. The hub refunds an expired lock by itself once it
is expired at depth, and wallets follow their locks to pick the refund up
and to resume a lock whose funding a restart interrupted.

## <span style="color:#b45309">●</span> Bark

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://second.tech">Bark</a> (Ark at a Second-style Ark server)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>bark</code> (Second's mainnet server), <code>bark::signet</code> (Second's signet server), <code>bark::&lt;host[:port]&gt;</code> (any other server, with <code>esplora_url</code>)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">bark HTLC VTXOs at the Ark server, between two users with the server as a neutral cosigner: the sender locks its VTXOs offchain, the receiver claims by revealing the preimage to the server, and the server cosigns the claim and hands the preimage to the sender. Once the chain passes the HTLC's expiry, a bitcoin height, the server cosigns the refund</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">the HTLC VTXOs whole, each serialized in hex with the transactions leading to it (<code>vtxos</code>), and the compressed-secp256k1 <code>target</code> claim key</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">30 h (Cassis's default; the adapter uses the server's exit delay plus margin, in blocks)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">30 h</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">No per-transfer fee in Cassis's defaults: locking and claiming are offchain and cosigned by the server. If the server stops cooperating, exiting publishes the HTLC VTXOs on-chain, with the fees paid from the wallet's on-chain balance.</dd>
</dl>

HTLC VTXOs live in the server's rounds and expire with them, so a sender
only locks coins that leave enough time to exit after the HTLC's expiry.
A receiver can only exit with a claim if it starts the server's exit delay
before that expiry, 144 blocks by default; that exit window is where
Bark's 30 h incoming delta comes from. The outgoing lag is the same: a
receiver can publish the HTLC just as it expires, and then claim it until
the refund's own exit delay is over. Claims and refunds move whole sats,
with a 330 sat dust floor, and bark takes refunds by itself when it syncs
after a bitcoin-height expiry. When the server does not cosign in time,
the wallet publishes the HTLC VTXOs on-chain and its maintenance sweeps
them once they can be spent.

## <span style="color:#64748b">●</span> Spark

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://spark.money">Spark</a></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>spark</code> (mainnet), <code>spark::regtest</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">Spark's preimage swap, directly between two users: a transfer the operators hold until they see the preimage</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">the transfer's id at the operators (<code>transfer_id</code>) and the Spark address it pays (<code>target</code>)</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">5 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">5 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">Cassis's defaults assume no fee to lock, claim or refund.</dd>
</dl>

The operators complete the transfer once the receiver reveals the
preimage, and return it by themselves within about a minute of the expiry.
They are trusted to do both, as by any Spark user, and Cassis makes no
unilateral exits here. Only the receiver can check that an HTLC pays it, so
a payee cannot be paid on Spark while [offline](@/docs/offline-payments.md).

## <span style="color:#f7931a">●</span> Bitcoin

<dl class="my-6 grid grid-cols-[12rem_1fr] border-[3px] border-ink bg-card shadow-m">
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase first:border-t-0">Protocol</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem] first:border-t-0"><a href="https://bitcoin.org">Bitcoin</a>, on-chain</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">NetworkId</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]"><code>bitcoin</code> (mainnet), <code>bitcoin::mutinynet</code>, <code>bitcoin::regtest</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">P2TR output with a single script leaf: an <code>OP_HASH160 &lt;RIPEMD160(payment_hash)&gt;</code> claim path and a CLTV refund at a unix time. The key path cannot be spent</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">HTLC descriptor</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">lockup outpoint (<code>lockup_txid</code> + <code>lockup_vout</code>), <code>refund_pubkey</code>, <code>refund_locktime</code>, and the x-only <code>target</code></dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Default incoming delta</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">60 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Outgoing lag</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">120 min</dd>
  <dt class="border-t-2 border-ink bg-alt px-4 py-2.5 font-space text-[0.72rem] font-extrabold tracking-[0.1em] uppercase">Typical cost</dt>
  <dd class="m-0 border-t-2 border-ink px-4 py-2.5 text-[0.9rem]">250 sats each to lock, claim and refund in Cassis's defaults; the real cost follows the fee market.</dd>
</dl>

A lockup needs one confirmation on mainnet before the receiver relies on it,
so a hop over Bitcoin takes about ten minutes instead of seconds. On
Mutinynet it is accepted unconfirmed. The refund locktime is held against
the median time of the last 11 blocks, about an hour behind the clock, which
is where most of the outgoing lag comes from. Amounts below the 330 sat dust
limit are refused.

## Cost assumptions

The cost rows are network and operator fees only, in sats; they are not
quotes. The rows for Lightning, Liquid, Arkade, Cashu, Fedimint and
Rootstock were checked on 23 November 2026, while Citrea, Licash, Bark,
Spark and Bitcoin use Cassis's built-in defaults. They use Cassis's own settings where it has them
(0.1 sat/vB on Liquid, a max(1 sat, 1%) limit on Lightning) and each
network's live schedule otherwise. Fixed fees dominate small payments;
percentage fees scale with the amount, and mint and operator fees can
change without notice. Each hop pays the fees of the network it locks on,
so a route's total is the sum over its hops.

The figures come from Blockstream Esplora (Liquid), the Arkade mainnet
operator's published fee schedule, sampled Cashu mint keysets (0–100 ppk),
Fedimint's LNv2 consensus fee schedule, Rootstock's public RPC and
Blockscout gas statistics, LND's routing defaults, and Cassis's built-in
cost defaults for Citrea, Licash, Bark, Spark and Bitcoin. Re-check them before pricing a
route.
