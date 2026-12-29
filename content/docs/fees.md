+++
title = "Fees"
description = "Conditional fees, upfront fees, and how wallets manage router credits."
weight = 4
+++

Routers set their own prices and announce them per direction on Nostr, so wallets know the cost of a route before dialing anyone (see [path finding](@/docs/path-finding.md)).

Fees split into **conditional** fees (paid only when a payment settles) and **upfront** fees (covering what an attempt costs the router even if it fails).

{{<video name="upfront-fees" title="Who pays for failure?" />}}

## Conditional fees

Taken out of the HTLC spread (the incoming HTLC is slightly larger than the outgoing one), so the router collects them only if the payment completes.

| Fee | Meaning | Default |
|---|---|---|
| `conditional_incoming_fee` | flat msat per payment | cost to claim on the incoming network |
| `conditional_relative_fee` | ppm of forwarded amount | set by the operator |

A router charging 1 sat + 500 ppm earns 6 sats on a 10,000-sat payment.

## Upfront fees

On some layers, locking and refunding an HTLC costs network fees. If routing were free to attempt, an attacker could drain routers by starting payments that never settle. Upfront fees cover those attempt costs:

| Fee | Covers | On success | Default |
|---|---|---|---|
| `upfront_always_outgoing_fee` | locking the outgoing HTLC | kept | outgoing network lock cost |
| `upfront_failure_fee` | refunding that HTLC | refunded | outgoing network refund cost |
| `upfront_hold_fee` | liquidity lock duration (ppm/hour) | unused time refunded | 0 |

If the router aborts before locking its outgoing HTLC, all three are refunded. Once it locks, it keeps them if the payment fails downstream.

Default upfront costs by outgoing network:

| Outgoing network | Lock | Refund |
|---|---|---|
| Fedimint, Arkade, Bark, Spark | 0 | 0 |
| Cashu | 1 sat | 0 |
| Licash | 1 sat | 1 sat |
| Citrea | 10 sats | 10 sats |
| Liquid | 27 sats | 27 sats |
| Rootstock | 50 sats | 50 sats |
| Bitcoin | 250 sats | 250 sats |

Lightning hops charge 0 upfront by default; the ~2-sat routing cost sits in the conditional fee instead.

## Credits

Upfront fees aren't encoded in the HTLCs. They are deducted from **credits**, a tiny prepaid balance the wallet keeps with each router it uses:

1. In its `PREPARE` reply, the router quotes the upfront charge (capped at its announcement) and reports the payer's credit balance.
2. If credits are short, the wallet buys a small top-up (at least 20 sats, more for routers with a good track record) on the incoming network before proceeding.
3. `EXECUTE` deducts the upfront charge, and any refundable portion returns to the credit balance once the payment settles.

Wallets can also tack up to 1% onto a normal payment to top up low credits conditionally on success. Because credits are custodial, balances stay small and wallets blacklist any router whose accounting disagrees with local records.

## Limits

By default, wallets ignore routers charging over 2% (`max_fee_ppm`), over 3× standard fixed fees for the network pair (`max_fixed_fee_multiple`), or any hold fee (`max_hold_fee_ppm_per_hour`). In `cassis-wallet`, configure these under `[payer]` in `config.toml`.
