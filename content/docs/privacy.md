+++
title = "Privacy"
description = "What routers and counterparties see, and how to hide your IP with Iroh relays, Tor, or Nym."
weight = 9
+++

{{<video name="privacy" title="Who sees what?" />}}

All peer-to-peer traffic in Cassis runs over [Iroh](https://iroh.computer), where peers are addressed by Ed25519 public keys rather than IPs or domains. Neither router announcements on Nostr nor payee invoices expose IP addresses.

## Protocol-level visibility

- **Routers** only see their own hop: incoming/outgoing networks, amounts, timeouts, `payment_hash`, and the payer's connection key. They don't see the invoice, other hops, or COP order details.
- **Route correlation:** every hop in a payment shares one `payment_hash`, so colluding routers on the same path can tell they forwarded the same payment.
- **Per-peer payer keys:** a wallet derives a distinct, stable connection key for each peer. Two routers can't link a payer by key, while an individual router recognizes returning payers to track [credits](@/docs/fees.md#credits). Invoices use a separate receiving key.
- **Layer privacy:** each ledger keeps its own properties. Chaumian mints hide balances, while on-chain Bitcoin, Liquid, Rootstock, and Citrea transactions are public.

## Network-level IP privacy

By default, Iroh coordinates a handshake via a relay (operated by [number 0](https://iroh.computer)) and then **hole-punches a direct peer-to-peer connection**, which reveals IP addresses between the two endpoints on that leg.

You can tighten network privacy at three levels:

- **Relay-only mode:** disable direct hole-punching so all encrypted traffic stays on the Iroh relay. Counterparties only see the relay's IP, never yours.
- **Self-hosted or community relays:** run your own Iroh relay for independence, though a relay used only by you still ties that relay's IP to your node. Shared relays give a better anonymity set.
- **Tor or Nym transports:** route Iroh traffic over [Tor](https://docs.iroh.computer/transports/tor) or the [Nym mixnet](https://docs.iroh.computer/transports/nym) so neither relays nor counterparties learn your IP.
