+++
title = "How it works"
description = "Routes, hops, hashes, and timeouts."
weight = 2
+++

A Cassis payment is a chain of hash time-locked contracts (HTLCs) across two or more Bitcoin networks, all locked to the same `payment_hash` and settled atomically with one preimage.

In Cassis terminology, a **layer** is a protocol (like Fedimint or Cashu) while a **network** is a specific instance of it (like the "Orange Club Africa" federation or a particular mint). Singleton layers like Rootstock, Citrea, Liquid, and Bitcoin just have mainnet and testnet networks.

## Routers and wallets

Routing runs in a dedicated daemon, `cassis-routerd`. Its `config.toml` lists the networks it holds liquidity on and one `[[routes]]` entry per directed pair it offers, along with its [fees](@/docs/fees.md). Each router announces its routes on Nostr (see [path finding](@/docs/path-finding.md)) and listens for peer-to-peer connections over **Iroh**.

Wallets embed `cassis-core` alongside the crates for the layers they use (`cassis-cashu`, `cassis-arkade`, and so on). Wallets only send and receive; they don't route.

Instead of passing messages blindly down a chain of hops, **the payer connects directly over Iroh to every router on the route and to the receiver**. That keeps payments fast (bounded only by HTLC creation on each layer, which is usually instant) and surfaces dead hops right away. Iroh handles NAT hole-punching automatically, so routers and merchants can run from home without port forwarding, and supports relays, Tor, and Nym for IP [privacy](@/docs/privacy.md).

## Payment lifecycle

1. **Invoice.** The receiver generates a secret `preimage`, computes `payment_hash = sha256(preimage)`, and signs an invoice listing the amount, `payment_hash`, and accepted networks.
2. **Prepare.** The payer picks a route locally (say, Minibits Cashu → Liquid → Arkade) and sends `PREPARE` concurrently to every router and to the receiver. Each router checks whether it wants the trade and replies with its terms, claim target, any upfront fee quote, and the payer's remaining [credits](@/docs/fees.md#credits). Sending `DISCARD` releases reservations for unused attempts.
3. **Execute.** The payer locks its outgoing HTLC to the first router and sends `EXECUTE` hop by hop. Each router verifies its incoming HTLC on the ledger (claim target, hash, amount, and expiry), locks its outgoing HTLC to the next hop, and returns the HTLC descriptor.
4. **Commit and settle.** Once the last router locks the final HTLC, the payer sends `COMMIT` to the receiver. The receiver verifies and claims that HTLC, then returns the `preimage`. (If an incoming HTLC still needs confirmation, `EXECUTE` or `COMMIT` replies *pending* and the payer polls until it finalizes.)
5. **Fan-out.** The payer sends `SETTLE` with the `preimage` to every router so they can claim their incoming HTLCs immediately. If a router never receives `SETTLE`, it watches its outgoing network, extracts the `preimage` when the next hop claims, and claims upstream.

## Timeouts

Every HTLC has an expiry, decreasing from payer to payee. If a router learns the preimage at the last possible moment (when its outgoing HTLC expires, plus any clock lag before that network opens refunds), it still needs enough time to claim its incoming HTLC.

Payers give each hop its announced **incoming delta** (incoming claim margin plus outgoing clock lag; see [layers](@/docs/layers.md)) plus one extra minute for payment setup. The payee's leg uses the margin in its invoice or the network default.

Because deltas stack, the payer's lock time grows with each hop:

| Leg | Received on | Expires after |
|---|---|---|
| payer → router 1 | Arkade | 210 min |
| router 1 → router 2 | Cashu | 188 min |
| router 2 → router 3 | Rootstock | 122 min |
| router 3 → payee | Fedimint | 41 min |

Normal payments settle in seconds; expiries only matter when a payment stalls. Routers refuse `PREPARE` requests whose incoming lock would exceed `max_htlc_secs` (three days by default). Some layers add their own bounds: for example, an Arkade HTLC must expire before its batch does.

## Failures and refunds

{{<video name="failures" title="What if it breaks?" />}}

If a router drops offline, the payee never claims, or a claim transaction fails, nobody can steal the funds (claiming requires the preimage), and locked HTLCs wait out their timeouts:

- **Unclaimed outgoing HTLCs** are refunded by their sender once they expire, with no cooperation needed. Block-height timelocks may clear a few blocks after the target wall time.
- **Claimed outgoing HTLCs** reveal the preimage on the ledger, giving the router its incoming delta window to come back online and claim upstream.
- **Stateless CLI wallets** don't run in the background: run `cassis-wallet sync` to claim settled payments and refund expired HTLCs (`cassis-routerd` does this continuously).
- **Upfront fees** charged by routers that already locked their outgoing HTLC are not refunded, since they paid network fees to lock.
