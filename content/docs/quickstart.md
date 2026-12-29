+++
title = "Quickstart"
description = "Get a wallet, grab some test sats and pay your first merchant across layers."
weight = 1
+++

> **Test money only, for now.** Everything on this page runs on bitcoin test
> networks (Mutinynet and Liquid testnet): the sats are free and worth
> nothing. Cassis is experimental software under active development.

{{<video name="demo" title="Buying a pizza, live on testnet" />}}

The quickest way to see Cassis at work is to pick a wallet that speaks it,
fill it from a faucet and spend those sats in the
[demo stores](https://demo-stores.cassis.cash/). The stores and the wallets
live on different layers; Cassis routes each payment between them.

## 1. Get a wallet

There are two, on two different layers. Pick either one, or both, to pay
one from the other.

- **Arkade, in the browser**:
  [arkade.mutinynet.cassis.cash](https://arkade.mutinynet.cassis.cash) is an
  [Arkade](https://arkadeos.com) web wallet on Mutinynet with Cassis built
  in. There is nothing to install: open it and you are in.
- **Crème, on desktop and Android**: [Crème](https://github.com/andunieee/creme)
  is a [Liquid](https://liquid.net) wallet whose main way to pay is Cassis.
  Get the **testnet** build from its
  [latest release](https://github.com/andunieee/creme/releases/latest)
  (the files with `testnet` in their name: `.deb`, `.rpm`, `.AppImage`,
  `.tar.gz` or the Android `.apk`; the Crème
  [README](https://github.com/andunieee/creme#install) has one-line installs).
  It lives beside the mainnet build with its own data and recovery phrase, so
  the two never mix.

<div class="shots">
  <figure><img src="/quickstart/arkade-home.webp" alt="The Arkade wallet home screen, with Receive, Send, Contacts and Scan buttons and two demo stores below" loading="lazy"><figcaption>Arkade, with two demo stores to try</figcaption></figure>
  <figure><img src="/quickstart/creme-wallet.webp" alt="The Crème wallet screen on mobile, showing balance and recent payments" loading="lazy"><figcaption>Crème, the wallet screen</figcaption></figure>
</div>

## 2. Get some test sats

Each wallet fills from its own network's faucet:

- **Arkade (Mutinynet)**: tap **Receive**, copy the `tb1…` address and paste
  it into the [Mutinynet faucet](https://faucet.mutinynet.com). Mutinynet
  mines a block every 30 seconds, so the sats show up in the balance within
  a minute or so.
- **Crème (Liquid testnet)**: open **Receive**, choose **Liquid address**,
  copy it and paste it into the
  [Liquid testnet faucet](https://liquidtestnet.com/faucet).

The demo stores also have a **Faucet** of their own, paid out over Cassis
to whichever layer your wallet is on: up to 500 sats a request and 2,000
per wallet a day.

<div class="shots">
  <figure><img src="/quickstart/arkade-faucet.webp" alt="The demo Faucet store open inside the Arkade wallet, with a field for up to 500 sats and a Request button" loading="lazy"><figcaption>The demo Faucet, opened in the Arkade wallet</figcaption></figure>
</div>

## 3. Shop at the demo stores

[demo-stores.cassis.cash](https://demo-stores.cassis.cash/) lists a few
toy merchants that take Cassis payments through the
[Cassis Order Protocol](@/docs/cop.md): a chat room at 1 sat a message, a
pixel wall, a pizzeria that bills by the ingredient, a casino and more.
Each has a `cop://` address and a QR code.

<div class="shots shots-wide">
  <figure><img src="/quickstart/demo-stores.webp" alt="The demo stores page listing Chat, Faucet, Pizzeria and Compute, each with Open and QR code links and a cop:// address" loading="lazy"><figcaption>The demo stores</figcaption></figure>
</div>

To open a store:

- **On the same device as your wallet**, click **Open**: the `cop://` link
  opens in Crème if it is installed. For the Arkade web wallet, copy the
  `cop://` address and paste it into **Send**.
- **From your phone**, click **QR code** on the computer and scan it with
  the wallet's **Scan** button.
- **In the Arkade wallet**, two of the stores are also right on the home
  screen.

<div class="shots shots-wide">
  <figure><img src="/quickstart/demo-store-qr.webp" alt="The Pizzeria page on the demo stores site, with a QR code and its cop:// address" loading="lazy"><figcaption>A store's QR code, ready to scan</figcaption></figure>
</div>

The store's page then opens inside your wallet, drawn with the wallet's own
widgets. Build your order there; when the store asks for payment, the
wallet shows its own payment screen with the amount, and once you confirm
it finds a route from your layer to the store's and pays. When a store
gives money back (a refund, the casino's winnings, the faucet) the wallet
makes the invoice for it on its own.

<div class="shots">
  <figure><img src="/quickstart/arkade-order.webp" alt="The Pizzeria order page inside the Arkade wallet, with pickers for base and ingredients" loading="lazy"><figcaption>The Pizzeria in the Arkade wallet</figcaption></figure>
  <figure><img src="/quickstart/creme-order.webp" alt="A pizza order page streamed by a merchant inside Crème on mobile" loading="lazy"><figcaption>The same in Crème</figcaption></figure>
</div>

With both wallets, you can also pay one from the other: make a **Cassis
link** on Crème's **Receive** screen (or the Arkade wallet's *Other
formats*) and scan it from the other wallet.

## From the command line

The rest of this page does the same with **cassis-wallet**, the reference
command-line wallet, and shows how to run a router of your own. It also
uses Mutinynet and its [faucet](https://faucet.mutinynet.com); swap the
network ids for their mainnet ones (see [layers](@/docs/layers.md)) once
you are comfortable.

### 1. Install cassis-wallet

The reference wallet is **cassis-wallet**:

```text
$ git clone https://github.com/cassiscash/cassis
$ cd cassis
$ cargo install --path cassis-wallet
```

You will need **two instances**, each on a different network &mdash; one to pay
and one to receive. They can run on the same machine with different node
directories (`--home`).

### 2. Enable a network on each instance

This example pays from the public mutinynet _Arkade_ operator to the
mutinynet _Cashu_ mint (see [layers](@/docs/layers.md) for every network
id):

```text
$ cassis-wallet --home ~/.cassis-sender enable arkade::mutinynet
$ cassis-wallet --home ~/.cassis-receiver enable cashu::cashu.mutinynet.com
```

`citrea` (or `citrea::testnet`), `licash::<hub host>`, `spark`, `bitcoin`
and `bark` are enabled the same way. `bark` uses Second's mainnet Ark server,
`bark::signet` uses its signet server, and any other server needs
`--esplora-url` for its chain.

### 3. Deposit into the sender wallet

Get a boarding address, send it some sats from the
[faucet](https://faucet.mutinynet.com) and, once it confirms, onboard it
into spendable funds:

```text
$ cassis-wallet --home ~/.cassis-sender arkade --network arkade::mutinynet address
$ cassis-wallet --home ~/.cassis-sender arkade --network arkade::mutinynet onboard
$ cassis-wallet --home ~/.cassis-sender arkade --network arkade::mutinynet balance
```

Arkade coins expire with their batch: if the balance reads 0 some hours
later, run `onboard` again to move them into a new one.

### 4. Check there is a route

Routers announce themselves on Nostr (see [path finding](@/docs/path-finding.md)).
Because this guide uses test money, tell the wallet to use the test relays
(with `--test-relays`). Make sure at least one route connects your two
networks:

```text
$ cassis-wallet --home ~/.cassis-sender --test-relays route \
    --from arkade::mutinynet \
    --to cashu::cashu.mutinynet.com \
    --amount-msat 21300000
```

A payment only works if some router bridges your networks, directly or
through other routers. If there is none, the command says so. You can then
[run a router](#run-a-router) yourself, or pick networks that are connected.

### 5. Create an invoice on the receiver wallet

On the receiving instance, ask for a payment:

```text
$ cassis-wallet --home ~/.cassis-receiver receive \
    --amount-msat 21300000 \
    --network cashu::cashu.mutinynet.com \
    --description "lunch"
```

This generates a fresh secret `R`, keeps it local, and prints an invoice
carrying only the hash `H = sha256(R)`. `receive` keeps the node running
until the invoice is paid, so it can claim the payment; with `--gateway` it
returns at once and you claim later with `redeem`.

### 6. Pay the invoice on the sender wallet

Hand the invoice to the sender and pay:

```text
$ cassis-wallet --home ~/.cassis-sender --test-relays pay \
    --invoice '{"...": "..."}' \
    --from arkade::mutinynet
```

The wallet finds a route through the router mesh, locks the source hop, and the
preimage cascades back as every leg settles. That's it.

If the payment fails midway, your funds stay locked until your HTLC
expires (usually a few hours, depending on the route; see
[failures and refunds](@/docs/how-it-works.md#failures-and-refunds)).
The wallet is stateless between commands: nothing runs in the background.
`sync` settles its payments and refunds expired HTLCs, and `payments` lists
what moved:

```text
$ cassis-wallet --home ~/.cassis-sender sync
$ cassis-wallet --home ~/.cassis-sender payments
```

## Run a router

{{<video name="router" title="Run a router" />}}

A router is its own daemon, **cassis-routerd**. It offers the directed
routes you configure between two or more networks, for a fee.

```text
$ cargo install --path cassis-routerd
```

Start it once, then stop it and add the networks and routes to the config
it wrote (keep its `mnemonic`):

```text
$ cassis-routerd --data-dir ~/.cassis-router
```

```toml
# ~/.cassis-router/config.toml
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

Each network's `mnemonic` is its wallet's BIP39 seed phrase (12 or 24 words),
and the network's keys derive from it the way that network's own wallets do.
The admin page writes a fresh one whenever it adds a network; by hand, use a
phrase you generated yourself. Back up the whole file: it holds the router's
mnemonic and every network's, and controls its funds. The
admin page (the console prints how to reach it; see `[admin]` in the
generated file) can add networks and routes for you, and asks each wallet
for its deposit addresses.

Fund each network's wallet, then start the daemon and keep it running:

```text
$ cassis-routerd --data-dir ~/.cassis-router
```

It announces each configured direction on Nostr every 3h and serves payers
over Iroh while it runs. It claims, and refunds after failures, on its own.
A direction is only announced while the router has at least 5,000 sats to
send on it.

`conditional_incoming_fee_msat` is a flat fee per payment and
`conditional_relative_fee_ppm` a share of the amount, both paid only when
the payment succeeds. Leave the first one out to charge what claiming on the
incoming network costs. The router also charges [upfront fees](@/docs/fees.md)
where locking or refunding costs it something; change them with
`upfront_always_outgoing_fee_msat`, `upfront_failure_fee_msat` and
`upfront_hold_fee_ppm_per_hour`. `test_money` marks the announcement as test money,
and this example uses the test relays so real nodes do not see it. See each
network's notes in [layers](@/docs/layers.md) before funding it: Rootstock
and Citrea wallets need gas for claims, and Arkade wallets must keep their
coins inside a live batch. `cassis-wallet <network kind> --help` lists each wallet's
commands; a router's wallets are managed from its admin page.

For a whole test network on one machine (local cashu mints, a fedimint
federation and an arkade operator on mutinynet, Rootstock and Citrea
testnets, and scripts for payments of up to five hops and failure tests), see
[`scripts/live`](https://github.com/cassiscash/cassis/tree/master/scripts/live)
in the repository.

## Next steps

- Read [how it works](@/docs/how-it-works.md) for the full mental model.
- See how routers announce themselves in [path finding](@/docs/path-finding.md),
  and what they charge in [fees](@/docs/fees.md).
- Browse the source on [GitHub](https://github.com/cassiscash/cassis).
