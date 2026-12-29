+++
title = "Cassis Order Protocol (COP)"
description = "Native wallet checkouts, menus, fiat pricing, subscriptions, and refunds without webviews."
weight = 7

[extra]
scripts = ["cop-demos.js"]
+++

> **Draft v1.0.** Full specification at [cop.cassis.cash](https://cop.cassis.cash/).

**COP** lets wallets render merchant checkouts directly inside the wallet using native UI components. Scan a QR code or paste an address, pick items, fill in any details, and confirm payment on the wallet's own payment screen.

- **No browser in the wallet:** native buttons, lists, and inputs instead of a webview, JS engine, or cookies.
- **No website for the merchant:** an Iroh public key is the entire address, with no domain, web server, or TLS setup. Runs on a VPS, a vending machine, or a phone.
- **Two-way payments:** merchants can push refunds, cashback, or payouts back to the customer in the same session.
- **Resumable sessions:** reopening a past order reconnects to show receipts, delivery status, refunds, or subscription renewals.

## How it's built

COP runs **[hypereffect](https://hypereffect.dev)** (a small JSON-lines protocol for server-driven UI) over an encrypted **[Iroh](https://iroh.computer)** stream (`cassis-order` ALPN).

Elements, reactive signals, CEL expressions, and actions are standard hypereffect. COP adds three pieces:

1. **Discovery:** dialing an Iroh endpoint from a `cop://` [URI or HTTPS link](#connection-uris-and-web-addresses).
2. **Sessions:** a random ≥128-bit client `session` token in the `hello` handshake so orders can be resumed later.
3. **Payment messages:** `invoice` (merchant asks the wallet to pay) and `invoicerequest` (merchant offers money and asks the wallet to issue an invoice).

## Try it

The browser demo below runs a toy wallet (left) against a toy restaurant server, logging every JSON line on the `cassis-order` stream (right).

Drag the camera over either QR code on the table:

- **Menu flyer** (`cop://…#name=Luigi%27s%20Pizza`): full ordering flow with toppings, delivery address, payment, and cancellation refund.
- **Checkout terminal** (`cop://…#register=2`): skips the UI and sends an `invoice` immediately for an order already rung up at the counter.

{{<cop_demo />}}

Notice in the stream log: button taps only send item IDs (the server computes all prices), typing updates a local `signal` without network traffic until the next `action`, and closing an order lets you reopen the same `session` under *Recent orders*.

## Connection URIs and web addresses

Merchants share endpoints as `cop://` URIs, typically in QR codes:

{{<cop_uri />}}

Wallets also accept regular HTTPS URLs like `example.com/order/123` by fetching the HTML and reading `<head>`:

```html
<link rel="cassis-order" href="cop://5f1c9d0a27e4b6c38d2f71a09e4b5c6d8a3f2e1b0c9d8e7f6a5b4c3d2e1f0a9b#table=12">
```

The wallet never renders the HTML, executes scripts, or follows links; Iroh still authenticates the merchant by the endpoint key in the resolved `cop://` URI.

## Identity and security

- **Trusted payment sheet:** the merchant controls all text on the order page, including displayed prices. Wallets build their payment confirmation sheet strictly from the signed `invoice` (`amount_msat`, `payee`, `expires_at`).
- **No URI hijacking:** money moves only via `invoice` and `invoicerequest`. Page links must never trigger `bitcoin:`, `lightning:`, or `cassis:` handlers.
- **Untrusted client input:** servers treat `action` payloads and signals as untrusted, accepting only item IDs/quantities and pricing orders server-side.
- **Endpoint key rotation:** servers see the client's Iroh public key. Wallets can use a fresh key per order (unlinkable), one key per merchant (returning-customer recognition without cross-site tracking), or a single global key.
- **Remote images:** external `image` URLs expose the user's IP to the image host. Wallets should allow blocking remote media and must never load it over `.onion` Tor relays.
