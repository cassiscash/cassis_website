+++
title = "FAQ"
description = "Common questions about Cassis."
weight = 10
+++

## What problem does Cassis solve?

Bitcoin is splitting across layers (Lightning, Liquid, Arkade, Bark, Spark, Cashu, Fedimint, Rootstock, Citrea, Licash) that can't natively pay each other. Today, cross-layer transfers rely on hardcoded swap services or centralized Lightning gateways.

Cassis turns cross-layer HTLC swaps into an open multi-hop routing protocol. A Liquid user can pay a Cashu mint directly, or hop across two Fedimints to reach Arkade, without either wallet implementing the other's protocol.

## Can a router steal my payment?

No. Every hop is enforced by its own network's HTLC rules and can only be claimed with `R` where `sha256(R) == payment_hash`. Only the payee holds `R`, so revealing it proves the payee was paid.

A broken or malicious ledger (like a rugging custodial mint) can still fail its own users, which is a risk routers opt into for the specific networks they choose to hold balances on.

## Does Cassis require a multi-layer wallet?

No. Single-layer wallets keep their existing keys and SDK and embed Cassis purely for routing and orders.

## Can merchants receive while offline?

Yes, on layers with async HTLCs (Cashu, Arkade, Fedimint, Rootstock, Liquid, Citrea, Bark, and Bitcoin). A gateway accepts incoming routes noncustodially while your wallet stays offline. See [offline payments](@/docs/offline-payments.md).

## Why not just use Lightning as the bridge?

Lightning works great as one hop in Cassis, and will likely carry plenty of volume. In practice, though, "bridging via Lightning" today usually means hardcoding a single swap provider (like Boltz) or relying on a mandatory operator gateway:

- Bark and Spark route Lightning through fixed operator gateways.
- Most Fedimints share the same handful of Lightning gateways.
- Running a Cashu mint today forces every mint operator to manage a Lightning node and channel liquidity.

Cassis replaces single-gateway bottlenecks with an open market of routers and doesn't force two non-Lightning layers to detour through Lightning when a direct router exists.

## How is Cassis different from Boltz, Atomiq, or Kaleidoswap?

{{<video name="swaps" title="One provider, or many?" />}}

Boltz and Atomiq are single-operator swap services; Kaleidoswap is a DEX app where users go to trade assets. Cassis is an open **payment routing protocol** embedded inside regular wallets: paying someone on another layer looks just like paying someone on your own.

## Is it ready for mainnet money?

Cassis is experimental software under active development. The core protocol is small, but the codebase is young, so only risk sats you're fine losing. Start on testnet via the [quickstart](@/docs/quickstart.md).

## What happens if a payment gets stuck?

Nobody can take your funds without the payee's preimage, so failed routes always refund after timeout. Depending on hop count and layers, that lock can last anywhere from minutes to several hours (see [timeouts](@/docs/how-it-works.md#timeouts)). Run `cassis-wallet sync` once expired to sweep refunds. Refusals during `PREPARE` lock nothing, cost nothing, and automatically fall over to the next route; failures *after* hops lock cost only small [upfront fees](@/docs/fees.md).
