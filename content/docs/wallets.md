+++
title = "For wallet developers"
description = "Embed Cassis payments and the Cassis Order Protocol into an existing Bitcoin wallet."
weight = 6
+++

Cassis embeds into single-layer wallets without taking custody: your wallet keeps its own keys, balance, and layer SDK while Cassis handles routing, invoices, and [COP](@/docs/cop.md) streams.

{{<video name="wallets" title="Add it to your wallet" />}}

Pick the package that fits your stack:

- **[`cassis-plugin`](#the-plugin):** bindings for Kotlin, Swift, Python, React Native, Flutter (`cassis-plugin-flutter`), and Rust.
- **[`cassis-node`](#rust-wallets-on-cassis-node):** lower-level Rust node API.
- **[`cassis-wasm`](#browser-and-typescript-wallets):** WebAssembly transport and invoice primitives for JS/TS wallets.

## The plugin

`cassis-plugin` manages pathfinding, Iroh connections, invoices, persistent payment journaling, offline gateways, and COP streams. Your wallet implements the seven methods of `HtlcWallet` for its network:

| Outgoing | |
|---|---|
| `fund` | lock an HTLC and return its descriptor |
| `check_outgoing` | report `Pending`, `Claimed(preimage)`, or `Refunded` |
| `refund_outgoing` | sweep an expired outgoing HTLC |

| Incoming | |
|---|---|
| `receive_target` | return a claim pubkey or BOLT11 hold invoice |
| `verify_incoming` | check on the ledger that the HTLC matches target, amount, hash, and expiry |
| `claim_incoming` | claim the HTLC using `preimage` |
| `cancel_receive` | clean up an unpaid invoice |

Register your `HtlcWallet` and start the plugin:

```rust
use cassis_plugin::{Cassis, CassisConfig, InvoiceRequest};

let cassis = Cassis::new(CassisConfig {
    data_dir,
    mnemonic,
    nostr_relays: vec![], // empty = defaults
})?;
cassis.set_listener(my_listener);
cassis.add_wallet("arkade".into(), my_htlc_wallet, None).await?;
cassis.start().await?;

let report = cassis.pay(invoice_json, "arkade".into(), None).await?;

let invoice = cassis
    .create_invoice(InvoiceRequest {
        amount_msat: 21_000_000,
        networks: vec![], // all registered wallets
        description: Some("lunch".into()),
        expires_in_secs: 3600,
    })
    .await?;
```

Other useful calls:

- **Mobile lifecycle:** `suspend` on background, `resume` on foreground, `shutdown` on exit.
- **Quotes:** `find_route` previews fees and hops before paying.
- **Offline receiving:** `register_gateway` + `gateway_link` (see [offline payments](@/docs/offline-payments.md)); pending HTLCs are claimed on next startup.
- **Orders:** `open_order` dials a `cop://` merchant and streams UI updates; `serve_portal` hosts one.

See the [`cassis-plugin` README](https://github.com/cassiscash/cassis/tree/master/cassis-plugin) for per-language build instructions.

## Rust wallets on cassis-node

Rust wallets that want direct control can depend on `cassis-core`, `cassis-node`, and their layer's helper crate under `networks/` (which exposes script builders and proof checks). Pass an empty `Vec::new()` of built-in wallets to `Node::start` and attach your own `HtlcFunder` and `HtlcReceiver`:

```rust
use std::sync::Arc;
use cassis_core::{keys::NodeKeys, NetworkId};
use cassis_node::{open_db, Node, NodeConfig, DEFAULT_SETTLE_INTERVAL};

let keys = NodeKeys::from_mnemonic(&mnemonic_words)?;
let db = open_db(&data_dir.join("cassis"))?;

let node = Node::start(
    NodeConfig {
        keys,
        db,
        span: tracing::info_span!("my-wallet"),
        serve: true,
        settle_interval: DEFAULT_SETTLE_INTERVAL,
    },
    Vec::new(),
)
.await?;

let network = NetworkId::parse("arkade")?;
let htlcs = Arc::new(MyWalletHtlcs::new(my_wallet));
node.set_funder(network.clone(), htlcs.clone());
node.set_receiver(network, htlcs);
```

The traits live in `cassis_core::network` and mirror `HtlcWallet` above:

```rust
#[async_trait]
pub trait OutgoingHtlcs: Send + Sync {
    fn network_id(&self) -> NetworkId;
    async fn check_outgoing(&self, htlc: &Htlc) -> Result<OutgoingState, NetworkError>;
    async fn refund_outgoing(&self, htlc: &Htlc) -> Result<(), NetworkError>;
}

#[async_trait]
pub trait HtlcFunder: OutgoingHtlcs {
    async fn fund(&self, request: &HtlcRequest) -> Result<HtlcDescriptor, NetworkError>;
}

#[async_trait]
pub trait HtlcReceiver: Send + Sync {
    fn network_id(&self) -> NetworkId;
    fn incoming_delta_secs(&self) -> u64;
    fn min_htlc_msat(&self) -> u64 { 0 }
    async fn incoming_target(&self, payment_hash: Bytes32, amount_msat: u64, expiry: u64)
        -> Result<InvoiceTarget, NetworkError>;
    async fn cancel_incoming(&self, payment_hash: Bytes32) -> Result<(), NetworkError>;
    async fn verify_incoming(&self, htlc: &Htlc) -> Result<(), NetworkError>;
    async fn claim_incoming(&self, htlc: &Htlc, preimage: Bytes32) -> Result<(), NetworkError>;
}
```

For stateless invoices whose terms live in `metadata` rather than the DB, register `node.set_preimage_releaser(...)` (`PreimageReleaser`).

Once wired up:

- **Pay:** `node.pay_retrying(&invoice, &network, &nostr_relays, DEFAULT_MAX_ROUTES).await` finds routes, journals the attempt, retries around `PREPARE` refusals, and settles in the background across restarts.
- **Receive:** `node.create_invoice(&[network], amount_msat, expires_at, description, metadata).await` signs and tracks an invoice so the node claims it automatically when paid.

## Browser and TypeScript wallets

`cassis-wasm` compiles Iroh transport and canonical invoice signing/parsing to WebAssembly:

- `CassisEndpoint.bind(secret, serve)`: opens a browser Iroh endpoint (via relays), accepting incoming requests when `serve` is `true`.
- `endpoint.hopRequest(peer, relay, requestJson)` / `endpoint.serveHop(handler)`: send or answer `PreparePayee` and `Commit`.
- `endpoint.openOrder(peer, relay, handshakeJson)`: open a bidirectional [COP](@/docs/cop.md) `OrderStream`.
- `parseInvoice` / `endpoint.signInvoice`: verify and sign invoices using `cassis-core` rules.

## Supporting the Cassis Order Protocol (COP)

Once basic invoice payments work, adding [COP](@/docs/cop.md) lets your wallet render merchant menus, carts, subscriptions, and refunds natively:

1. **Accept `cop://` and HTTPS links** in your scanner/send input, resolving `<link rel="cassis-order" href="cop://...">` from HTML `<head>` when given an `https://` URL.
2. **Open a `cassis-order` stream** (`open_order` in `cassis-plugin`, `endpoint.openOrder` in `cassis-wasm`) and send `hello` with the URI fragment params and a random ≥128-bit `session` token.
3. **Render [hypereffect](https://hypereffect.dev) elements** (`text`, `button`, `input`, `list`, `row`, `column`, `card`, `image`, `notice`) with native widgets, evaluate local signal bindings, and send `action` events.
4. **Handle `invoice` and `invoicerequest`:** confirm `invoice` strictly on your wallet's own payment sheet, and answer accepted `invoicerequest` offers (refunds/withdrawals) by issuing a fresh invoice on one of the merchant's listed networks.
5. **Persist sessions** (endpoint ID, relay, params, `session`, and invoices) so users can reopen past orders for receipts, status checks, or refunds.

Test your client locally against the built-in demo merchant:

```text
$ cassis-wallet order-demo --name "Test Coffee Shop"
```
