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

## Isn't this perilous for routers?

Can someone make routers lock HTLCs and then vanish?

They can try, but routers have a few defenses:

- **Upfront fees per HTLC:** routers can charge for [creating and refunding an HTLC](@/docs/fees.md#upfront-fees), even if the payment fails. By default this only covers the network's own cost, which is zero or about a sat on many layers.
- **Upfront fees for locked time:** routers can also charge for how long their funds stay locked. This is zero by default, but might become important in the future.
- **Asking first:** the payer asks every router before locking anything, and any router can refuse.
- **Stable identities:** each payer has a permanent key with each router, so more sophisticated routers could learn to filter out bad actors.

## Why not just use Lightning as the bridge?

Lightning works great as one hop in Cassis, and will likely carry plenty of volume. In practice, though, "bridging via Lightning" today usually means hardcoding a single swap provider (like Boltz) or relying on a mandatory operator gateway:

- Bark and Spark route Lightning through fixed operator gateways.
- Most Fedimints share the same Lightning gateway.
- Running a Cashu mint today forces every mint operator to manage a Lightning node and channel liquidity.

And some networks aren't connected to Lightning at all: Rootstock and Citrea wallets generally have no Lightning integration, and Arkade has had trouble with its own and remains with no easy way to pay or receive over Lightning at the time of writing.

Cassis replaces single-gateway bottlenecks with an open market of routers and doesn't force two non-Lightning layers to detour through Lightning when a direct router exists.

It borrows HTLCs and multi-hop routing from Lightning, but generalizes them to any network and improves on some weak spots:

- **Fewer failed payments:** payers check with every router before locking anything.
- **Fewer liquidity concerns:** on most layers a router just has a balance, not funds split across channels.
- **Simpler routes:** most networks are flat, so a router is only needed to cross from one to another.
- **Easier to run a router:** it just accepts [Iroh](https://iroh.computer) connections and creates HTLCs, with no public server needed.
- **Offline receiving:** most layers let you [get paid while your wallet is offline](@/docs/offline-payments.md).

## How is Cassis different from Boltz, Atomiq, or Kaleidoswap?

{{<video name="swaps" title="One provider, or many?" />}}

Boltz and Atomiq are single-operator swap services; Kaleidoswap is a DEX app where users go to trade assets. Cassis is an open **payment routing protocol** embedded inside regular wallets: paying someone on another layer looks just like paying someone on your own.

## Can Cashu mints benefit from Cassis if they're already Lightning gateways anyway?

Cashu has recently merged support for on-chain deposits and withdrawals, so it's possible now to run a Cashu mint with no attached Lightning node. Mints ran this way can be much safer than those that expose Lightning payments, and are a great match for Cassis.

But of course Cassis can operate in any other mint without the mint operator not even knowing, as long as the mint supports HTLCs.

## Is Cassis ready for mainnet money?

Cassis is experimental software under active development. The core protocol is small, but the codebase is young, so only risk sats you're fine losing. Start on testnet via the [quickstart](@/docs/quickstart.md).

## What happens if a payment gets stuck?

Nobody can take your funds without the payee's preimage, so failed routes always refund after timeout. Depending on hop count and layers, that lock can last anywhere from minutes to several hours (see [timeouts](@/docs/how-it-works.md#timeouts)). Run `cassis-wallet sync` once expired to sweep refunds. Refusals during `PREPARE` lock nothing, cost nothing, and automatically fall over to the next route; failures *after* hops lock cost only small [upfront fees](@/docs/fees.md).
