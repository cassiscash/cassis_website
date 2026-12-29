+++
title = "Offline payments"
description = "Receive payments noncustodially while offline using a gateway and a preimage server."
weight = 8
+++

{{<video name="offline" title="Offline payments" />}}

Standard Cassis payments require the receiver to be online to verify the last hop and return the preimage. That's inconvenient for phones in pockets, and merchants shouldn't have to keep an exposed hot wallet on a server just to take orders 24/7.

On layers with asynchronous HTLCs, where anyone can lock funds to a recipient's public key while they're offline ([Cashu](@/docs/layers.md#cashu), [Arkade](@/docs/layers.md#arkade), [Fedimint](@/docs/layers.md#fedimint), [Bitcoin](@/docs/layers.md#bitcoin), [Liquid](@/docs/layers.md#liquid), [Rootstock](@/docs/layers.md#rootstock), [Citrea](@/docs/layers.md#citrea), and [Bark](@/docs/layers.md#bark)), Cassis delegates receiving to two noncustodial helpers:

- **Gateway:** acts as the route's online destination and shares a network with the payee.
- **Preimage server:** holds the `preimage` and releases it to the gateway *only* after verifying on the ledger that the gateway locked a long-lived HTLC to the payee's own key.

This isn't supported on [Licash](@/docs/layers.md#licash), [Lightning](@/docs/layers.md#lightning), or [Spark](@/docs/layers.md#spark), where only an online recipient can verify an incoming HTLC.

## How settlement works

Suppose the payee and gateway share a Cashu mint:

1. An incoming Cassis payment arrives at the gateway locked to `payment_hash` (whose preimage the gateway doesn't know).
2. The gateway locks a new HTLC on that mint directly to the **payee's public key** with the same `payment_hash` and a long expiry (e.g. two weeks).
3. The gateway shows that HTLC to the preimage server. The preimage server verifies the lock against the mint, stores the HTLC descriptor for the payee, and hands the `preimage` to the gateway.
4. The gateway uses `preimage` to claim the incoming Cassis payment immediately, recovering its liquidity right away instead of waiting two weeks.
5. Whenever the payee comes back online before expiry, their wallet fetches stored descriptors from the preimage server and claims the funds.

The two-week refund path on the payee's HTLC is purely a fallback for the gateway in case the preimage server disappears before step 3 completes.

## Authorization modes

In both modes, the payee signs a **receive authorization** naming the gateway and preimage server, bounded by validity window, amount range, allowed networks/claim keys, optional description, and minimum final timeout:

1. **Pre-created invoices:** the payee signs an individual invoice ahead of time (co-signed by the gateway), with its hash issued by the preimage server. Payers can verify both signatures directly on the invoice.
2. **Standing delegation:** the payee signs one standing authorization before going offline. On each incoming buyer request, the gateway asks the preimage server for a fresh `payment_hash` within the authorization's bounds and serves a delegated invoice carrying the payee's signed authorization.

## Setup and usage

Pick a gateway and preimage server run by **different operators** (colluding together, they could steal an incoming payment; alone, neither can). Wallets accept each service as an HTTPS domain, a `cassis-gateway://` or `cassis-preimage-server://` URI, or a raw 64-char hex key. Domains are resolved once at registration and pinned by key.

Once registered, you get a reusable `cop://` payment link (fixed amount, fiat-converted, or open-amount). With the CLI wallet:

```text
$ cassis-wallet authorize \
    --gateway gateway.example.com \
    --preimage-server preimage-server.example.com \
    --max-amount-msat 100000000
$ cassis-wallet redeem
```

### Operator discovery

`cassis-gateway` and `cassis-preimage-server` listen on `127.0.0.1:8081` and `127.0.0.1:8082` by default (`[web].listen` in `config.toml`). Proxy them over HTTPS, or publish their tags on any page served with `Access-Control-Allow-Origin: *` (required for browser wallets):

```html
<link rel="cassis-gateway" href="cassis-gateway://<key>?_relay=<relay>">
<link rel="cassis-preimage-server" href="cassis-preimage-server://<key>?_relay=<relay>">
```

## Trust model

- **Payee ↔ Gateway:** trustless. The gateway never holds spendable payee funds.
- **Gateway ↔ Preimage server:** the gateway trusts the preimage server to hand over the preimage once the payee's HTLC is locked.
- **Payee ↔ Preimage server:** noncustodial, but trusted not to release the preimage to the gateway without a valid payee HTLC (collusion) and to retain descriptors until the payee syncs.

The wire protocol and `authorize` CLI already support threshold groups (`--preimage-server` repeated with `--preimage-threshold`). Today `cassis-preimage-server` runs single-node; future MPC or secret-shared preimage servers can eliminate single-operator collusion risk without protocol changes.
