+++
title = "Quickstart"
description = "Try a testnet wallet against the demo stores, or run the CLI wallet and a router."
weight = 1
+++

> **Testnet only.** Everything below uses Mutinynet and Liquid testnet. Cassis is experimental software.

{{<video name="demo" title="Buying a pizza, live on testnet" />}}

The fastest way to try Cassis is to grab a testnet wallet, fund it from a faucet, and buy something in the [demo stores](https://demo-stores.cassis.cash/). The wallets and stores live on different layers; Cassis routes between them automatically.

## 1. Pick a wallet

- **Arkade (browser):** [arkade.mutinynet.cassis.cash](https://arkade.mutinynet.cassis.cash) is a Mutinynet [Arkade](https://arkadeos.com) web wallet with Cassis built in. Nothing to install.
- **Crème (desktop & Android):** [Crème](https://github.com/andunieee/creme) is a [Liquid](https://liquid.net) wallet built around Cassis. Grab a `testnet` build (`.deb`, `.rpm`, `.AppImage`, `.tar.gz`, or `.apk`) from the [latest release](https://github.com/andunieee/creme/releases/latest) or use the one-liners in its [README](https://github.com/andunieee/creme#install). Testnet builds keep separate data and seed phrases from mainnet.

<div class="shots">
  <figure><img src="/quickstart/arkade-home.webp" alt="Arkade wallet home screen with Receive, Send, Contacts, Scan, and two demo stores" loading="lazy"><figcaption>Arkade web wallet</figcaption></figure>
  <figure><img src="/quickstart/creme-wallet.webp" alt="Crème wallet screen on mobile showing balance and recent payments" loading="lazy"><figcaption>Crème on mobile</figcaption></figure>
</div>

## 2. Fund it

- **Arkade (Mutinynet):** tap **Receive**, copy the `tb1…` address, and paste it into the [Mutinynet faucet](https://faucet.mutinynet.com) (~30s block times).
- **Crème (Liquid testnet):** tap **Receive → Liquid address** and paste it into the [Liquid testnet faucet](https://liquidtestnet.com/faucet).

You can also top up from the **Faucet** inside the demo stores over Cassis itself (up to 500 sats per request, 2,000 sats/day).

<div class="shots">
  <figure><img src="/quickstart/arkade-faucet.webp" alt="Demo Faucet store inside the Arkade wallet" loading="lazy"><figcaption>The demo Faucet inside Arkade</figcaption></figure>
</div>

## 3. Spend at the demo stores

[demo-stores.cassis.cash](https://demo-stores.cassis.cash/) hosts several toy merchants speaking the [Cassis Order Protocol](@/docs/cop.md): a 1-sat/message chat, a pixel wall, a build-your-own pizzeria, a casino, and more.

<div class="shots shots-wide">
  <figure><img src="/quickstart/demo-stores.webp" alt="Demo stores listing Chat, Faucet, Pizzeria, and Compute with Open and QR links" loading="lazy"><figcaption>The demo stores</figcaption></figure>
</div>

Open any store by clicking **Open** (launches Crème directly), pasting its `cop://` URI into **Send** in the Arkade wallet, or scanning its **QR code** from your phone. Two stores are also pinned on Arkade's home screen.

<div class="shots shots-wide">
  <figure><img src="/quickstart/demo-store-qr.webp" alt="Pizzeria QR code and cop:// address" loading="lazy"><figcaption>Scanning a store's QR code</figcaption></figure>
</div>

The merchant's UI renders natively inside the wallet. Build an order and confirm on the wallet's payment sheet to route across layers. Refunds, casino payouts, and faucet requests flow back the same way: the wallet generates an invoice automatically.

<div class="shots">
  <figure><img src="/quickstart/arkade-order.webp" alt="Pizzeria order page inside the Arkade wallet" loading="lazy"><figcaption>Pizzeria in Arkade</figcaption></figure>
  <figure><img src="/quickstart/creme-order.webp" alt="Pizzeria order page inside Crème" loading="lazy"><figcaption>Pizzeria in Crème</figcaption></figure>
</div>

If you have both wallets, you can pay directly between them: generate a **Cassis link** on Crème's **Receive** screen (or under *Other formats* in Arkade) and scan it with the other wallet.

## Command-line walkthrough

You can run the same flow with **cassis-wallet**, the reference CLI wallet. Swap the testnet network IDs below for mainnet ones from [layers](@/docs/layers.md) when ready.

### 1. Install and configure two instances

```text
$ git clone https://github.com/cassiscash/cassis
$ cd cassis
$ cargo install --path cassis-wallet
```

Use two `--home` directories on different networks (here, Mutinynet Arkade paying Mutinynet Cashu):

```text
$ cassis-wallet --home ~/.cassis-sender enable arkade::mutinynet
$ cassis-wallet --home ~/.cassis-receiver enable cashu::cashu.mutinynet.com
```

Other layers (`citrea::testnet`, `licash::<host>`, `spark`, `bitcoin::mutinynet`, `bark::signet`) work the same way. Custom `bark` servers take `--esplora-url`.

### 2. Fund the sender

Grab a boarding address, send sats from the [Mutinynet faucet](https://faucet.mutinynet.com), and onboard once confirmed:

```text
$ cassis-wallet --home ~/.cassis-sender arkade --network arkade::mutinynet address
$ cassis-wallet --home ~/.cassis-sender arkade --network arkade::mutinynet onboard
$ cassis-wallet --home ~/.cassis-sender arkade --network arkade::mutinynet balance
```

Arkade VTXOs expire with their batch; if the balance later shows `0`, re-run `onboard` to roll them into a fresh batch.

### 3. Check for a route

Pass `--test-relays` so the wallet queries the test Nostr relays (see [path finding](@/docs/path-finding.md)):

```text
$ cassis-wallet --home ~/.cassis-sender --test-relays route \
    --from arkade::mutinynet \
    --to cashu::cashu.mutinynet.com \
    --amount-msat 21300000
```

If no route bridges your pair yet, pick connected networks or [run a router](#run-a-router).

### 4. Create and pay an invoice

Start `receive` on the receiver (it stays online to claim the incoming HTLC; pass `--gateway` for [offline receiving](@/docs/offline-payments.md) and claim later with `redeem`):

```text
$ cassis-wallet --home ~/.cassis-receiver receive \
    --amount-msat 21300000 \
    --network cashu::cashu.mutinynet.com \
    --description "lunch"
```

Pay the printed JSON invoice from the sender:

```text
$ cassis-wallet --home ~/.cassis-sender --test-relays pay \
    --invoice '{"...": "..."}' \
    --from arkade::mutinynet
```

`cassis-wallet` has no background daemon. If an attempt fails midway, run `sync` after the HTLC timeout to sweep refunds, and `payments` to inspect history:

```text
$ cassis-wallet --home ~/.cassis-sender sync
$ cassis-wallet --home ~/.cassis-sender payments
```

## Run a router

{{<video name="router" title="Run a router" />}}

Install **cassis-routerd** and run it once to initialize `--data-dir` (including its root `mnemonic` and `[admin]` web UI settings):

```text
$ cargo install --path cassis-routerd
$ cassis-routerd --data-dir ~/.cassis-router
```

Stop it and configure networks and directed routes via the admin UI (printed in the console) or directly in `~/.cassis-router/config.toml`:

```toml
nostr_relays = ["wss://nos.lol", "wss://relay.primal.net", "wss://relay.damus.io"]

[networks."arkade::mutinynet"]
mnemonic = "<12 or 24 words>"

[networks."cashu::cashu.mutinynet.com"]
mnemonic = "<12 or 24 words>"

[[routes]]
from = "arkade::mutinynet"
to = "cashu::cashu.mutinynet.com"
conditional_incoming_fee_msat = 1000
conditional_relative_fee_ppm = 500
test_money = true

[[routes]]
from = "cashu::cashu.mutinynet.com"
to = "arkade::mutinynet"
conditional_incoming_fee_msat = 1000
conditional_relative_fee_ppm = 500
test_money = true
```

Back up `config.toml`: it holds the BIP39 seed phrases controlling the router's funds. Fund each wallet (deposit addresses are shown in the admin UI; remember gas on Rootstock/Citrea and live batches on Arkade, see [layers](@/docs/layers.md)) and start the daemon again.

While running, `cassis-routerd` serves peers over Iroh, settles claims and expired refunds automatically, and announces any route with at least 5,000 sats of outgoing liquidity on Nostr every 3 hours. Omit `conditional_incoming_fee_msat` to default to the incoming network's claim cost, and tune upfront charges with `upfront_always_outgoing_fee_msat`, `upfront_failure_fee_msat`, and `upfront_hold_fee_ppm_per_hour` (see [fees](@/docs/fees.md)).

To spin up an entire multi-hop local test mesh on one machine, see [`scripts/live`](https://github.com/cassiscash/cassis/tree/master/scripts/live).
