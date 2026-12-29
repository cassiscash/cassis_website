+++
title = "Path finding"
description = "How routers announce routes on Nostr, and how wallets pick and filter them."
weight = 3
+++

{{<video name="path-finding" title="Finding the way" />}}

There is no central router directory. Routers publish their routes to **Nostr**, and wallets build a routing graph locally.

A router publishes one **kind `35515`** event per directed pair it serves, signed by its Nostr node key:

```json
{
  "kind": 35515,
  "pubkey": "<router nostr pubkey>",
  "tags": [
    ["d", "liquid->arkade"],
    ["iroh", "<iroh peer id>", "<iroh relay url>"],
    ["iroh_proof", "<signature by the iroh key>"],
    ["conditional_incoming_fee", "27000"],
    ["conditional_relative_fee", "500"],
    ["incoming_delta_secs", "4200"],
    ["min_htlc_msat", "330000"]
  ]
}
```

Bridging both directions means publishing two events. Tags:

- `d`: directed pair `<from>-><to>` using [layer network IDs](@/docs/layers.md).
- `iroh`: router's Iroh peer ID and optional relay URL.
- `iroh_proof`: signature by that Iroh key over `pubkey`. Wallets drop events without a valid proof so nobody can hijack another node's endpoint.
- `conditional_incoming_fee` / `conditional_relative_fee`: flat fee (msat) and proportional fee (ppm), paid only on success.
- `upfront_always_outgoing_fee`, `upfront_failure_fee`, `upfront_hold_fee`: prepaid fees, omitted when zero. See [fees](@/docs/fees.md).
- `incoming_delta_secs`: seconds this hop needs between its outgoing and incoming HTLC expiries (see [timeouts](@/docs/how-it-works.md#timeouts)). Defaults to the pair's network defaults if omitted.
- `min_htlc_msat`: minimum forwarded amount (such as a dust limit), omitted when zero.
- `testmoney`: marks test-network routes, which publish to separate test relays.

From these tags alone, a wallet knows the exact fees and HTLC expiries for a route before dialing any hop.

## Building the graph

Wallets fetch kind `35515` events from their configured relays and keep the newest event per `(pubkey, d)` pair, forming a directed graph with **networks** as nodes and **routers** as edges.

Search runs backwards from the payee (where the final amount is known) and ranks routes by cost:

- conditional fees across every hop;
- fixed upfront fees weighted at **1.2×**, since they are paid ahead of time and lost on failed locks;
- expected settlement time priced at **0.3 sats/second**, so slower hops only win when they save real money.

Routes never repeat a network or router. Hops are skipped if the amount is below `min_htlc_msat` or their fees exceed the wallet's [limits](@/docs/fees.md#limits) (by default: >2%, >3× standard network fixed fees, or any hold fee).

Working backwards from the payee's expiry margin, the wallet adds each hop's `incoming_delta_secs` plus 60 seconds to set the amount and expiry for every leg. If a router refuses `PREPARE` (for instance, if the lock exceeds its `max_htlc_secs`), nothing has been locked yet and the wallet tries the next route (up to three by default).

## Filtering bad nodes

Announcements are unverified claims: nodes go offline, stall payments, or try to spam relays with Sybil identities. Wallets defend against this locally:

- **Freshness.** Routers re-announce every 3 hours (and only while holding at least 5,000 sats on the outgoing side). Wallets ignore announcements older than ~6 hours.
- **Local scoring.** Wallets track every router they interact with. Failures after funds are locked, or misreporting prepaid credits, carry heavy penalties compared to a fast refusal at `PREPARE`. Scores decay over time; repeat offenders are blacklisted for a day, doubling on further failures.

Local blacklists only stick if throwing away a Nostr pubkey costs something. By default, Cassis reads mainnet routes from [`nostr.wine`](https://nostr.wine/), a paid relay, and uses free public relays (`nos.lol`, `relay.primal.net`, `relay.damus.io`) only for test money. Peer attestations or Bitcoin fidelity bonds could supplement or replace paid relays as the network grows.
