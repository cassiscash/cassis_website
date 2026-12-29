+++
title = "Fees"
description = "What routers charge, when they charge it, and what a failed payment costs."
weight = 4
+++

Routers set their own prices. Each one announces, for every direction it offers, what it charges and when, so a payer knows what a route costs before contacting anyone (see [path finding](@/docs/path-finding.md)).

There are two kinds of fees: **conditional** ones, paid only if the payment succeeds, and **upfront** ones, which cover what an attempt costs the router even if it fails.

{{<video name="upfront-fees" title="Who pays for failure?" />}}

## Conditional fees

These are the usual routing fees. The router takes them out of the HTLCs: the one it receives is worth a little more than the one it sends, and it only gets either if the payment goes through.

| Fee | What it is | By default |
|---|---|---|
| `conditional_incoming_fee` | a flat amount per payment | what claiming on the incoming network costs |
| `conditional_relative_fee` | parts per million of the amount forwarded | set by the router |

For example, a router asking for 1 sat and 500 ppm keeps 6 sats of a 10,000 sat payment.

## Upfront fees

Locking an HTLC costs network fees on some layers, and so does taking it back when the payment fails. If routers were only paid on success, anyone could make them spend money with payments that never finish. So a router may also charge for the attempt itself:

| Fee | What it covers | When the payment succeeds | By default |
|---|---|---|---|
| `upfront_always_outgoing_fee` | locking the outgoing HTLC | kept | the network's cost to lock |
| `upfront_failure_fee` | refunding that HTLC | given back | the network's cost to refund |
| `upfront_hold_fee` | the time the router's funds are locked, in ppm per hour | the part for the time left is given back | none |

If the router fails before it locks anything, all three are given back. If it locks its HTLC and the payment then fails, it keeps them.

Most of the time this is little or nothing. The defaults depend on the network the router sends on:

| Network | Lock | Refund |
|---|---|---|
| Fedimint, Arkade, Bark, Spark | 0 | 0 |
| Cashu | 1 sat | 0 |
| Licash | 1 sat | 1 sat |
| Citrea | 10 sats | 10 sats |
| Liquid | 27 sats | 27 sats |
| Rootstock | 50 sats | 50 sats |
| Bitcoin | 250 sats | 250 sats |

A hop that touches Lightning charges nothing upfront by default: the cost of sending, 2 sats, goes in its conditional fee instead.

## Credits

Upfront fees are not part of the HTLCs. They come out of **credits**, a small prepaid balance the payer keeps with each router it uses. The wallet handles them on its own:

1. In its answer to `PREPARE`, the router says what it will charge upfront, at most what it announced, and how many credits the payer has left.
2. If they are not enough, the wallet buys more with a small payment to that router, on the network it is about to pay it on. It buys at least 20 sats, and larger amounts from routers that have proven reliable.
3. `EXECUTE` charges the fees, and what is owed back returns to the credits once the payment settles.

When credits run low, the wallet can also add up to 1% to a payment to top them up, which counts only if that payment succeeds.

Credits are money entrusted to the router, which is why wallets hold few of them. The wallet keeps its own accounts, and stops using a router whose numbers do not add up.

## Limits

By default, wallets leave out routers that charge more than 2% of the amount, more than three times the usual fixed fees for their two networks, or any hold fee. In `cassis-wallet` these are `max_fee_ppm`, `max_fixed_fee_multiple` and `max_hold_fee_ppm_per_hour`, under `[payer]` in its `config.toml`.
