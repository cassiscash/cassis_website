+++
title = "Path finding"
description = "How routers announce themselves, and how payers decide which nodes to use."
weight = 3
+++

{{<video name="path-finding" title="Finding the way" />}}

There is no central directory of routers. Each routing node announces its routes on **Nostr**, and payers build a local graph from those announcements.

A router publishes one **kind `35515`** event per direction it offers. The event is signed with the router's node key (`pubkey`) and carries the hop parameters in its tags:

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

Each event announces a single directed edge `from -> to` in the `d` tag. A router that bridges both directions publishes two events. Tags:

- `d` &mdash; the directed route `<from>-><to>`, e.g. `liquid->arkade`. Network IDs follow the format in [Layers](@/docs/layers.md).
- `iroh` &mdash; the router's Iroh peer ID (value 1) and optional relay URL (value 2).
- `iroh_proof` &mdash; the signature of that Iroh peer over the router's node key. Payers ignore announcements without a valid one, so nobody can announce somebody else's endpoint.
- `conditional_incoming_fee` &mdash; flat fee in millisatoshis, taken only when the payment succeeds.
- `conditional_relative_fee` &mdash; the same, in parts per million of the forwarded amount.
- `upfront_always_outgoing_fee`, `upfront_failure_fee`, `upfront_hold_fee` &mdash; fees charged from prepaid credits, each omitted when zero. See [fees](@/docs/fees.md).
- `incoming_delta_secs` &mdash; the gap in seconds this hop needs between its outgoing and incoming HTLC expiries: enough time to claim on the incoming network if it learns the preimage at the last moment, plus any clock lag on the outgoing network's refund path. It includes all the slack the hop needs; payers add one minute to it for the time spent setting the payment up. By default it is computed from the two networks (or falls back to the incoming network's default margin if omitted; see [layers](@/docs/layers.md)), and operators can override it.
- `min_htlc_msat` &mdash; the smallest amount the hop forwards, such as a dust limit. Omitted when there is none.
- `testmoney` &mdash; marks the hop as moving test money. Test routers publish to separate test relays.

From these tags alone, a payer can calculate the total fee and every HTLC expiry across a route before contacting any node (see [timeouts](@/docs/how-it-works.md#timeouts)).

## Building the graph

A payer fetches kind `35515` events from its configured relays, parses each into a `RouteAnnouncement`, and keeps the latest announcement per `(pubkey, d)` pair. This forms a directed graph where nodes are **networks** and edges are **routers**.

Routes are searched backwards from the payee, where the amount is known, and come out best first. A route's cost adds up:

- the conditional fees of every hop, each on the amount it forwards;
- the fixed upfront fees, counted at 1.2 times their value, since they are paid ahead and also when an attempt fails;
- the time the payment is expected to take, at 0.3 sats per second. A slower route only wins if it saves at least that much.

No route passes the same network or the same router twice. Hops the amount is too small for are left out, and so are those that charge too much: by default, more than 2% or more than three times the usual fixed fees for their two networks (see [fees](@/docs/fees.md#limits)).

The payer then works backwards from the payee's expiry delta, adding each hop's `incoming_delta_secs` and a minute more, to compute the amount and expiry for every leg. If a router refuses at `PREPARE`, nothing was locked yet, so the wallet goes on to the next best route (up to three by default). A router can still refuse at `PREPARE` if the resulting HTLC would exceed its `max_htlc_secs`.

## Filtering out bad nodes

An announcement is just a claim. Routes can go stale, nodes can go offline or misbehave (wasting time and HTLC creation fees), and an attacker could try to flood relays with fake identities.

Payers filter the graph in these ways:

- **Freshness.** Routers re-announce every 3 hours, and payers ignore announcements older than about 6 hours. A router only announces a direction while it has at least 5,000 sats to send on it.
- **Blacklisting bad nodes.** Each payer keeps its own record of every router it used. Failures count against a router, much more so once funds were locked than at `PREPARE`, and so does misreporting the payer's credits; old ones fade with time. A router with too many is left out for a day, and for longer each time it happens again.

Blacklisting only works if identities are expensive to replace &mdash; which holds as long as payers read routes from Nostr relays that charge an upfront fee to publish. By default, Cassis reads real-money routes from [`nostr.wine`](https://nostr.wine/), a paid relay, while test-money routes use free public relays (`nos.lol`, `relay.primal.net` and `relay.damus.io`). Over time, other relays may become canonical places to publish routes, and some could even vet or run quality checks on routers before listing them.

Two further mechanisms can be layered on top as the network grows, though neither is built yet:

- **Peer attestations.** Known peers could publish Nostr events attesting to a router's reliability (or warning against bad ones) to help others decide which nodes to avoid or prefer.
- **Trustless identity costs.** If there is appetite for avoiding reliance on paid relays, identities can also be made expensive through cryptographic proof of Bitcoin ownership (such as JoinMarket-style fidelity bonds).
