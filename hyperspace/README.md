# Hyperspace Relayer

Rust implementation of the IBC relayer algorithm. Named after a fictional technology in Star Wars for [relaying deep space messages](https://starwars.fandom.com/wiki/Hyperspace_relay).

## Goals

 ✅ Event driven architecture.
 <br />
 ✅ Fully stateless with no caching, and instead relies on full nodes for data storage as a source of truth.
  <br />
 ✅ Chain agnostic, so it can be extended to support new chains with little no changes to the core framework.

## Architecture
The relayer is designed to be:

### 1. Stateless
This means that the relayer does not perform any form of data caching. The relayer, therefore, relies heavily on
the nodes it's connected to for sourcing data as needed. This design choice eliminates a class of bugs that could come from cache invalidation.

### 2. Event Driven
The relayer follows an event-driven model, where it waits idly until it receives a finality notification from any of the chains it's connected to. The finality notification represents new IBC messages and events that have been finalized and are ready to be sent to the connected counterparty chain.

## Relayer Loop

The relayer has a single entry point, which is the [`relay`](core/src/lib.rs#L20) function, this function takes two [`Chain`](primitives/src/lib.rs#L346) implementations
alongside optional metric handlers and starts the relayer loop.

The relayer loops awaits finality events from the finality subscription of the chain handlers.
Whenever a finality event is received, the latest IBC events are queried using `query_latest_ibc_events`.
These events are then parsed into the appropriate outgoing IBC messages, and sent off to the counterparty chain.
The `query_ready_and_timed_out_packets` queries a chain and
produces all packet messages that have passed the connection delay check.
It also returns timed-out packet messages that have passed the connection delay check.

### Connection delay and Packet Timeout

The relayer needs to submit packets with a proof fetched at a height where the equivalent client consensus state on the
counterparty chain has satisfied the connection delay.
Since the relayer has no cache of the block heights at which packet events were emitted, it has to go through a more rigorous process to identify when the connection delay has been satisfied for some arbitrary consensus height.
The following pseudocode describes how connection delays and packet timeouts are handled:

```rust
    let mut ready_messages = vec![];
    let mut timeout_messages = vec![];
    // query undelivered send packet sequences from the source chain
    let seqs = query_undelivered_send_packet_sequences(source, sink, channel_id, port_i);

    // The `PacketInfo` type returned by `query_send_packets` must contain a height field, which represents the block height
    // at which the packet was created
    let send_packets: Vec<PacketInfo> = source.query_send_packets(channel_id, port_id, seqs);
    for send_packet in send_packets {
        let packet = packet_info_to_packet(&send_packet);
        // Check if packet has timed out
        if packet.timed_out(&sink_timestamp, sink_height) {
            // Find a suitable consensus height for sink chain's light client consensus height on source chain to prove packet timeout
            let proof_height = if let Some(proof_height) = get_timeout_proof_height(source, sink, send_packet) {
                proof_height
            } else {
               continue
            };

            // Check if connection delay is satisfied for this proof height
            if !verify_delay_passed(source, sink, send_packet, proof_height) {
                continue
            }

            // lets construct the timeout message to be sent to the source
            let msg = construct_timeout_message(source, sink, packet, proof_height)
            timeout_messages.push(msg);
            continue
        }

        // If packet has not timed out find a suitable client consensus height for source chain on the sink that can be used to prove packet existence
        let proof_height = if let Some(proof_height) = find_suitable_proof_height_for_client(source, sink, send_packet) {
            proof_height
        } else {
            continue
        };
        // verify that the connection delay is satisfied
        if !verify_delay_passed(source, sink, send_packet, proof_height) {
            continue
        }
        let msg = construct_msg_recv_packet(source, sink, packet, proof_height);
        ready_messages.push(msg)
    }

    // Query undelivered acknowledgement sequences from the source chain
    let seqs = query_undelivered_acknowledgement_sequences(source, sink, channel_id, port_id);
    // The `PacketInfo` type returned by `query_recv_packets` must contain a height field, which represents the block height at
    // which the acknowledgement of the packet was written on chain(for the majority of chains which execute IBC callbacks synchronously, this
    // would be equivalent to the height at which the packet was received on chain).
    let recv_packets: Vec<PacketInfo> = source.query_recv_packets(channel_id, port_id, seqs);
    for recv_packet in recv_packets {
        // If acknowledgement is not defined then skip packet
        if recv_packet.ack.is_none() {
            continue
        }
       // Find a suitable client consensus height for source chain on the sink that can be used to prove packet acknowledgement
        let proof_height = if let Some(proof_height) = find_suitable_proof_height_for_client(source, sink, recv_packet) {
            proof_height
        } else {
            continue
        };
        // verify that the connection delay is satisfied
        if !verify_delay_passed(source, sink, recv_packet, proof_height) {
            continue
        }
        let msg = construct_msg_ack_packet(source, sink, packet, proof_height);
        ready_messages.push(msg)
    }
```

For timeouts due to channel close, since there's no way to know the exact height at which the channel closed on the sink chain,
the timeouts are only processed when the packets eventually timeout.

## Using the relayer

Using the relayer requires having a [`Chain`](primitives/src/lib.rs#L346) implementation for the chain types
that packets would be relayed between.

```rust
    // Naive example of how to use the relayer
    pub struct ChainA { ... }

    impl hyperspace_primitives::IbcProvider for ChainA { ... }
    impl hyperspace_primitives::KeyProvider for ChainA { ... }
    impl hyperspace_primitives::LightClientSync for ChainA { ... }
    impl hyperspace_primitives::Chain for ChainA { ... }

    pub struct ChainB { ... }

    impl hyperspace_primitives::IbcProvider for ChainB { ... }
    impl hyperspace_primitives::KeyProvider for ChainB { ... }
    impl hyperspace_primitives::LightClientSync for ChainB { ... }
    impl hyperspace_primitives::Chain for ChainB { ... }

    async fn main() -> Result<(), anyhow::Error>{
        let chain_a = ChainA::default();
        let chain_b = ChainB::default();
        hyperspace_core::relay(chain_a, chain_b, None, None).await?;
        Ok(())
    }
```

**Note**: When `hyperspace_core::relay` is executed the relayer automatically tries to sync the light clients on both chains to the latest
block height before starting the core relayer loop.
**Note** Correct functioning of the relayer is dependent on correct implementation of the trait methods, read documentation
for each of the trait methods for implementation details.

## Gas Awareness

The relayer is gas aware when submitting IBC messages. Messages whose execution cost would exceed block gas limits
are split into chunks.
The gas limit tuning is performed by [`flush_message_batch`](core/src/queue.rs#L6), it achieves this by estimating the weight of the message batch
using [`estimate_weight`](primitives/src/lib.rs#L354) and comparing it with the maximum block gas limit provided by [`block_max_weight`](primitives/src/lib.rs#L351),
if the estimate exceeds the latter then the ibc messages are split into smaller chunks that fit within the gas limit and
these chunks are then submitted as individual transactions.

## Running the relayer

### How to build Hyperspace

```
make build-release-hyperspace
```

The binary will leave in the root directory of `centauri` repository,
on:
```
./target/release/hyperspace
```

### Running Hyperspace - CLI Interface

The CLI interface can be used to start the relayer from a config file and also perform the IBC setup on both chains. It assumes that `hyperspace` was already built.

A template configuration file (which is needed to run the CLI) can be found
[here](config.toml)

- [`relay`](core/src/command.rs#L24)
  This command accepts a path to a config file and spawns the relayer alongside a Prometheus server for monitoring.
  The config file must have all the parameters necessary for the chain clients to work correctly.
- [`create-clients`](core/src/command.rs#L26)
  This command takes a path to a config file and attempts to create a light client of each chain on its counterparty.
- [`create-connection`](core/src/command.rs#L28)
  This command takes a path to a config file and delay period in seconds and attempts to complete the connection
  handshake between both chains.
  The config file must have a valid client id
- [`create-channel`](core/src/command.rs#L30)
  This command takes a path to a config file, a port id and a version, it attempts to complete the channel handshake
  between both chains.
  The config file must have a valid client and connection id.

## Metrics

The relayer can be spawned with metrics enabled. The [`metrics`](metrics/README.md) crate provides a Prometheus server that collects data
about the relayer's operation.

Metrics collected are centered around packets and light client states on either chain and also the cost of transactions submitted on both chains.

## Troubleshooting

Update this section with feedback!

---

# Composable IBC Guide

A guide to using Inter-Blockchain Communication (IBC) between Substrate parachains using the Hyperspace relayer.

## Overview

### What is IBC?

**Inter-Blockchain Communication (IBC)** is a protocol that enables trustless communication between independent blockchains. Unlike centralized bridges that rely on trusted intermediaries, IBC uses cryptographic proofs verified by light clients to ensure security.

### What is Composable-IBC?

This repository implements the **Centauri Bridging Protocol**, a concrete implementation of IBC for the Polkadot/Substrate ecosystem. It enables:

- **Trustless token transfers** between Substrate chains (parachain or solochain)
- **Arbitrary data packets** for custom cross-chain applications
- **Multi-hop routing** through intermediate chains
- **Light client verification** using GRANDPA or BEEFY finality

### Why IBC (not XCM) for Solochains?

XCM assumes a relay-chain environment for routing and security. If you want two independent Substrate solochains to communicate without a shared relay chain, you need a protocol that works directly between them. IBC fits that model because:

- Security comes from on-chain light clients verifying the counterparty chain, not from a relay chain.
- The transport is generic (packets + proofs), so you can define your own application logic.
- A relayer is just an off-chain process; it does not need to be trusted.

Note: This repo includes light clients (GRANDPA/BEEFY) and `pallet-ibc` for on-chain verification. The Hyperspace relayer currently ships a parachain-focused chain adapter; for solochains you need to add a chain adapter that matches your node's RPCs and finality proofs.

## Key Components

| Component | Description |
|-----------|-------------|
| **Hyperspace Relayer** | Off-chain process that shuttles IBC messages between chains |
| **pallet-ibc** | Substrate pallet implementing IBC protocol on-chain |
| **Light Clients** | On-chain verification of counterparty chain state (GRANDPA/BEEFY) |
| **ICS20 Module** | Standard for fungible token transfers |

## Architecture

```mermaid
flowchart LR
    Relayer["Hyperspace relayer<br/>(off-chain)"]:::relayer

    subgraph ChainA[Chain A (Substrate)]
        AIBC[pallet-ibc]
        ALight[Light client of Chain B]
        AApp[ICS20 + custom IBC modules]
    end

    subgraph ChainB[Chain B (Substrate)]
        BIBC[pallet-ibc]
        BLight[Light client of Chain A]
        BApp[ICS20 + custom IBC modules]
    end

    Relayer -->|finality events + proofs| ChainA
    Relayer -->|finality events + proofs| ChainB
    ChainA <-->|IBC packets + proofs| ChainB

    classDef relayer fill:#f2f2f2,stroke:#333,stroke-width:1px;
```

Notes:
- For parachains, the light clients verify parachain headers against relay-chain finality.
- For solochains (no relay chain), the light clients verify the counterparty chain directly (e.g., GRANDPA or BEEFY).

## Setting Up the Hyperspace Relayer

### Prerequisites

- Rust toolchain matching `rust-toolchain.toml` (pinned nightly) and the `wasm32-unknown-unknown` target
- Access to chain RPC endpoints (parachain + relay chain for parachains, or direct RPCs for solochains)
- Funded accounts on both chains for transaction fees

### Building the Relayer

```bash
# Clone the repository
git clone https://github.com/composable-finance/composable-ibc.git
cd composable-ibc

# Build in release mode (Makefile lives under hyperspace/)
make -C hyperspace build-release-hyperspace

# Or directly via cargo
cargo build -p hyperspace --release

# Binary location
./target/release/hyperspace --help
```

### Configuration Files

The relayer CLI expects three configuration files. The schema shown here matches the built-in parachain adapter (`ParachainClientConfig`) in `parachain/src/lib.rs`.

#### Chain A Configuration (`chain_a.toml`)

```toml
[chain_a]
type = "parachain"
name = "parachain-a"
para_id = 2000
parachain_rpc_url = "ws://127.0.0.1:9988"
relay_chain_rpc_url = "ws://127.0.0.1:9944"
commitment_prefix = "0x6962632f"
private_key = "//Alice"
ss58_version = 49
key_type = "sr25519"
finality_protocol = "Grandpa"

# These are populated after setup
# client_id = "10-grandpa-0"
# connection_id = "connection-0"
# channel_whitelist = []
```

#### Chain B Configuration (`chain_b.toml`)

```toml
[chain_b]
type = "parachain"
name = "parachain-b"
para_id = 2001
parachain_rpc_url = "ws://127.0.0.1:9989"
relay_chain_rpc_url = "ws://127.0.0.1:9944"
commitment_prefix = "0x6962632f"
private_key = "//Bob"
ss58_version = 49
key_type = "sr25519"
finality_protocol = "Grandpa"

# These are populated after setup
# client_id = "10-grandpa-0"
# connection_id = "connection-0"
# channel_whitelist = []
```

#### Core Configuration (`core.toml`)

```toml
[core]
prometheus_endpoint = "127.0.0.1:9615"
```

Note: A combined template exists at `config.toml` with `[chain_a]`, `[chain_b]`, and `[core]` sections. The CLI does not accept that single file directly, so copy each section into its own file.

### Configuration Parameters Reference

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Chain type: `"parachain"` or `"cosmos"` |
| `name` | string | Human-readable chain name |
| `para_id` | u32 | Parachain ID |
| `parachain_rpc_url` | string | WebSocket URL to parachain node |
| `relay_chain_rpc_url` | string | WebSocket URL to relay chain node (parachains only) |
| `commitment_prefix` | hex | ICS-23 commitment prefix (default: `0x6962632f` = "ibc/") |
| `private_key` | string | Signing key (`//Alice`, seed phrase, or hex) |
| `ss58_version` | u8 | SS58 address format version |
| `key_type` | string | `"sr25519"`, `"ed25519"`, or `"ecdsa"` |
| `finality_protocol` | string | `"Grandpa"` or `"Beefy"` |
| `client_id` | string | Light client ID (e.g., `"10-grandpa-0"`) |
| `connection_id` | string | Connection ID (e.g., `"connection-0"`) |
| `channel_whitelist` | array | Filter channels: `[["channel-0", "transfer"]]` |

## Step-by-Step Setup

### Step 1: Create Light Clients

Creates a light client of each chain on the counterparty:

```bash
hyperspace create-clients \
  --config-a chain_a.toml \
  --config-b chain_b.toml \
  --config-core core.toml \
  --out-config-a chain_a.toml \
  --out-config-b chain_b.toml
```

**Output:**
```
ClientId for Chain parachain-b on Chain parachain-a: 10-grandpa-0
ClientId for Chain parachain-a on Chain parachain-b: 10-grandpa-0
```

### Step 2: Create Connection

Establishes a connection between the two chains:

```bash
hyperspace create-connection \
  --config-a chain_a.toml \
  --config-b chain_b.toml \
  --config-core core.toml \
  --delay-period 0 \
  --out-config-a chain_a.toml \
  --out-config-b chain_b.toml
```

**Output:**
```
ConnectionId on Chain parachain-a: connection-0
ConnectionId on Chain parachain-b: connection-0
```

### Step 3: Create Channel

Creates a channel for token transfers (port: `transfer`):

```bash
hyperspace create-channel \
  --config-a chain_a.toml \
  --config-b chain_b.toml \
  --config-core core.toml \
  --port-id transfer \
  --version ics20-1 \
  --order unordered \
  --out-config-a chain_a.toml \
  --out-config-b chain_b.toml
```

**Output:**
```
ChannelId on Chain parachain-a: channel-0
ChannelId on Chain parachain-b: channel-0
```

### Step 4: Start Relaying

Run the relayer to begin processing packets:

```bash
hyperspace relay \
  --config-a chain_a.toml \
  --config-b chain_b.toml \
  --config-core core.toml
```

The relayer will now:
- Monitor finality events on both chains
- Relay packets, acknowledgements, and timeouts
- Update light clients as needed

## Solochain Support (No Relay Chain)

IBC works between solochains, but Hyperspace does not ship a solochain adapter out of the box. To use solochains, you need to add a chain adapter that speaks your node RPCs and can produce finality proofs for GRANDPA/BEEFY.

### What is the adapter?

The adapter is the glue between Hyperspace’s generic relayer logic and your concrete chain implementation. It translates relayer intent (fetch finalized headers, build proofs, submit IBC messages) into the specific RPC calls, proof formats, and signing behavior your solochain uses.

With GRANDPA solochains, the adapter’s core job is to:

- Subscribe to GRANDPA finality on the solochain (no relay chain).
- Fetch finalized headers and construct the proof artifacts required by the GRANDPA light client on the counterparty chain.
- Query IBC state with membership/non-membership proofs (ICS23-compatible) from the solochain.
- Submit IBC transactions with the correct signing scheme and nonce handling.

### What you need to build

At a minimum, implement the following traits in `primitives/src/lib.rs`:

- `IbcProvider`: stream finalized IBC events and query proofs/state.
- `LightClientSync`: fetch and submit client updates for GRANDPA headers.
- `KeyProvider`: manage signing keys and address formats.
- `MisbehaviourHandler`: detect and submit misbehaviour evidence.
- `Chain`: the aggregate trait Hyperspace uses for relaying.

Then:

1. Create a config struct (serde-friendly) for solochains with fields like `rpc_url`, `private_key`, `ss58_version`, `key_type`, `finality_protocol`, `commitment_prefix`, etc.
2. Implement a `SolochainClient` that uses your node’s RPCs to fulfill the trait methods.
3. Register the adapter in `chains!` in `core/src/chain.rs` so CLI config deserialization works.
4. Provide TOML configs matching your adapter fields (these will differ from the parachain example).

Once the adapter exists, the client/connection/channel setup and the relayer loop are identical to the parachain flow.

### Adapter responsibilities (sequence)

```mermaid
sequenceDiagram
    participant Relayer
    participant SoloA as Solochain A
    participant SoloB as Solochain B

    Note over Relayer: Adapter provides chain-specific RPC glue

    Relayer->>SoloA: Subscribe to GRANDPA finality
    SoloA-->>Relayer: Finalized header + justification

    Relayer->>SoloA: Query IBC events + proofs at finalized height
    SoloA-->>Relayer: IBC events + ICS23 proofs

    Relayer->>SoloB: Submit MsgUpdateClient(header, justification)
    SoloB-->>Relayer: UpdateClient event

    Relayer->>SoloB: Submit MsgRecvPacket/MsgAck/MsgTimeout
    SoloB-->>Relayer: Packet events + acknowledgements
```

### Adapter build flow (overview)

```mermaid
flowchart TD
    Start([Need solochain support]) --> DefineConfig[Define Solochain config struct]
    DefineConfig --> ImplementClient[Implement SolochainClient adapter]
    ImplementClient --> Traits[Implement relayer traits]
    Traits --> Register[Register in chains! macro]
    Register --> Config[Create chain_a.toml/chain_b.toml]
    Config --> Run[Run create-clients/connection/channel + relay]
```

## Additional Commands

```bash
# Upload WASM light client code
hyperspace upload-wasm \
  --config chain_a.toml \
  --wasm-path ./light-client.wasm

# Monitor for misbehaviour
hyperspace fish \
  --config-a chain_a.toml \
  --config-b chain_b.toml \
  --config-core core.toml
```

---

# Integrating the IBC Pallet into Substrate

## Step 1: Add Dependencies

Add to your runtime's `Cargo.toml`:

```toml
[dependencies]
# IBC Core
pallet-ibc = { git = "https://github.com/composable-finance/composable-ibc", default-features = false }
ibc-primitives = { git = "https://github.com/composable-finance/composable-ibc", default-features = false }
ibc-runtime-api = { git = "https://github.com/composable-finance/composable-ibc", default-features = false }

# Light Clients (choose based on your needs)
ics10-grandpa = { git = "https://github.com/composable-finance/composable-ibc", default-features = false }
ics11-beefy = { git = "https://github.com/composable-finance/composable-ibc", default-features = false }

# Required for asset management
pallet-assets = { git = "https://github.com/paritytech/substrate", branch = "polkadot-v0.9.43", default-features = false }

[features]
std = [
    "pallet-ibc/std",
    "ibc-primitives/std",
    "ics10-grandpa/std",
    # ... other std features
]
```

## Step 2: Define Parameter Types

```rust
use pallet_ibc::{
    light_client_common::RelayChain,
    routing::ModuleRouter,
    DenomToAssetId,
    LightClientProtocol,
};
use sp_runtime::Perbill;

parameter_types! {
    // Block time in milliseconds
    pub const ExpectedBlockTime: u64 = 12_000;

    // Your relay chain
    pub const RelayChainId: RelayChain = RelayChain::Rococo;

    // Deposit required for creating clients/connections/channels
    pub const SpamProtectionDeposit: Balance = 1_000_000_000_000;

    // Native asset ID
    pub const NativeAssetId: AssetId = 1;

    // Connection delay (0 for testing, higher for production)
    pub const MinimumConnectionDelay: u64 = 0;

    // Light client protocol
    pub const GRANDPA: LightClientProtocol = LightClientProtocol::Grandpa;

    // IBC trie prefix
    pub IbcTriePrefix: &'static [u8] = b"ibc/";

    // Packet cleanup frequency
    pub const CleanUpPacketsPeriod: BlockNumber = 100;

    // Service charge (0.4% = 4/1000)
    pub IbcServiceCharge: Perbill = Perbill::from_rational(4_u32, 1000_u32);
}
```

## Step 3: Implement Required Traits

### DenomToAssetId Conversion

```rust
pub struct IbcDenomToAssetIdConversion;

impl DenomToAssetId<Runtime> for IbcDenomToAssetIdConversion {
    type Error = DispatchError;

    fn from_denom_to_asset_id(denom: &str) -> Result<AssetId, Self::Error> {
        // Check if denom is already registered
        let denom_bytes = denom.as_bytes().to_vec();
        if let Some(asset_id) = IbcDenoms::<Runtime>::get(&denom_bytes) {
            return Ok(asset_id);
        }

        // Create new asset for this denom
        let asset_id = AssetRegistry::next_asset_id()?;

        // Store mappings
        IbcDenoms::<Runtime>::insert(&denom_bytes, asset_id);
        IbcAssetIds::<Runtime>::insert(asset_id, &denom_bytes);

        // Create the asset
        Assets::create(asset_id, pallet_account(), true, 1)?;

        Ok(asset_id)
    }

    fn from_asset_id_to_denom(asset_id: AssetId) -> Option<String> {
        IbcAssetIds::<Runtime>::get(asset_id)
            .and_then(|bytes| String::from_utf8(bytes).ok())
    }

    fn ibc_assets(start_key: Option<Either<AssetId, u32>>, limit: u64) -> IbcAssets<AssetId> {
        // Implement pagination for querying IBC assets
        // ...
    }
}
```

### Module Router

```rust
use pallet_ibc::routing::{ModuleRouter, Module};
use ibc::core::ics26_routing::context::ModuleId;
use ibc::core::ics24_host::identifier::PortId;

#[derive(Clone, Debug, Eq, PartialEq, Default)]
pub struct Router {
    // Add custom IBC modules here
    // ping: pallet_ibc_ping::IbcModule<Runtime>,
}

impl ModuleRouter for Router {
    fn get_route_mut(&mut self, module_id: &ModuleId) -> Option<&mut dyn Module> {
        match module_id.as_ref() {
            // "PalletIbcPing" => Some(&mut self.ping),
            _ => None,
        }
    }

    fn has_route(module_id: &ModuleId) -> bool {
        matches!(module_id.as_ref(),
            // "PalletIbcPing" |
            _ => false
        )
    }

    fn lookup_module_by_port(port_id: &PortId) -> Option<ModuleId> {
        match port_id.as_str() {
            // "ping" => ModuleId::from_str("PalletIbcPing").ok(),
            _ => None,
        }
    }
}
```

## Step 4: Configure the Pallet

```rust
impl pallet_ibc::Config for Runtime {
    type RuntimeEvent = RuntimeEvent;
    type TimeProvider = Timestamp;
    type NativeCurrency = Balances;
    type Balance = Balance;
    type AssetId = AssetId;
    type NativeAssetId = NativeAssetId;
    type IbcDenomToAssetIdConversion = IbcDenomToAssetIdConversion;
    type AccountIdConversion = ibc_primitives::IbcAccount<AccountId>;
    type Fungibles = Assets;
    type ExpectedBlockTime = ExpectedBlockTime;
    type Router = Router;
    type MinimumConnectionDelay = MinimumConnectionDelay;
    type ParaId = parachain_info::Pallet<Runtime>;
    type RelayChain = RelayChainId;
    type WeightInfo = ();
    type AdminOrigin = EnsureRoot<AccountId>;
    type FreezeOrigin = EnsureRoot<AccountId>;
    type SpamProtectionDeposit = SpamProtectionDeposit;
    type TransferOrigin = EnsureSigned<Self::AccountId>;
    type RelayerOrigin = EnsureSigned<Self::AccountId>;
    type MemoMessage = RawMemo;
    type IsReceiveEnabled = ConstBool<true>;
    type IsSendEnabled = ConstBool<true>;
    type HandleMemo = ();
    type PalletPrefix = IbcTriePrefix;
    type LightClientProtocol = GRANDPA;
    type IbcAccountId = Self::AccountId;
    type FeeAccount = FeeAccount;
    type CleanUpPacketsPeriod = CleanUpPacketsPeriod;
    type ServiceChargeOut = IbcServiceCharge;
    type FlatFeeConverter = ();
    type FlatFeeAssetId = ();
    type FlatFeeAmount = ();
    type SubstrateMultihopXcmHandler = ();
}
```

## Step 5: Add to Runtime

```rust
construct_runtime!(
    pub enum Runtime where
        Block = Block,
        NodeBlock = opaque::Block,
        UncheckedExtrinsic = UncheckedExtrinsic,
    {
        // ... other pallets

        Assets: pallet_assets = 50,
        Ibc: pallet_ibc = 255,
    }
);
```

## Step 6: Implement Runtime API

Add to your node's RPC:

```rust
impl ibc_runtime_api::IbcRuntimeApi<Block, AssetId> for Runtime {
    fn para_id() -> u32 {
        ParachainInfo::parachain_id().into()
    }

    fn child_trie_key() -> Vec<u8> {
        <Runtime as pallet_ibc::Config>::PalletPrefix::get().to_vec()
    }

    fn query_balance_with_address(addr: Vec<u8>, asset_id: AssetId) -> Option<u128> {
        Ibc::query_balance_with_address(addr, asset_id).ok()
    }

    // ... implement other methods
}
```

---

# IBC Capabilities Between Substrate Nodes

When using IBC exclusively between Substrate parachains (without XCM), you can perform the following operations:

## 1. Token Transfers (ICS20)

Transfer fungible tokens between parachains:

```rust
// Initiate transfer via extrinsic
Ibc::transfer(
    origin,
    TransferParams {
        to: recipient_address,      // Address on destination chain
        source_channel: 0,          // Channel ID
        timeout: IbcTimeout::Offset {
            timestamp: Some(3600),  // 1 hour timeout
            height: Some(1000),     // Or block height offset
        },
    },
    asset_id,                       // Local asset ID
    amount,                         // Amount to transfer
    Some(memo),                     // Optional memo
)?;
```

**What happens:**
1. Tokens are escrowed on the source chain
2. Packet commitment is stored
3. Relayer picks up the packet
4. Destination chain mints wrapped tokens
5. Acknowledgement is relayed back
6. Source chain processes acknowledgement

## 2. Arbitrary Data Packets (Custom Modules)

Create custom IBC modules for any data:

```rust
// Example: Ping module sends arbitrary bytes
pallet_ibc_ping::Pallet::<Runtime>::send_ping(
    origin,
    SendPingParams {
        data: b"Hello from Chain A!".to_vec(),
        timeout_height_offset: 100,
        timeout_timestamp_offset: 0,
        channel_id: 0,
    },
)?;
```

## 3. Multi-Hop Token Routing

Route tokens through intermediate chains using memos:

```json
{
  "forward": {
    "receiver": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
    "port": "transfer",
    "channel": "channel-1",
    "timeout": 3600,
    "next": {
      "forward": {
        "receiver": "final_destination_address",
        "port": "transfer",
        "channel": "channel-2",
        "timeout": 3600
      }
    }
  }
}
```

## 4. Fee Collection on Transfers

Configure service charges on transfers:

```rust
// In runtime configuration
pub IbcServiceCharge: Perbill = Perbill::from_rational(4_u32, 1000_u32); // 0.4%

// Or flat fees
pub FlatFeeAmount: Balance = 1_000_000_000;
pub FlatFeeAssetId: AssetId = 1; // USDT or similar
```

## 5. Feeless Channel Configuration

Mark specific channels as fee-exempt:

```rust
// Via extrinsic (root origin)
Ibc::add_channels_to_feeless_channel_list(
    origin,
    source_channel,
    destination_channel,
)?;
```

## Capabilities Summary

| Capability | Port | Description |
|------------|------|-------------|
| **Token Transfers** | `transfer` | ICS20 fungible token transfers |
| **Ping/Pong** | `ping` | Test connectivity with arbitrary data |
| **Custom Modules** | custom | Build any request/response protocol |
| **Multi-Hop** | `transfer` | Route through intermediate chains |
| **Fee Collection** | `transfer` | Charge percentage or flat fees |

## Limitations (IBC-Only, No XCM)

- Transfers are limited to IBC-connected chains only
- No direct interaction with relay chain assets
- Cross-chain calls require custom IBC modules
- Governance actions require separate IBC modules

---

# Sequence Diagrams

## Client Creation

```mermaid
sequenceDiagram
    participant Relayer
    participant ChainA as Chain A (pallet-ibc)
    participant ChainB as Chain B (pallet-ibc)

    Note over Relayer: Create light clients on both chains

    Relayer->>ChainA: Query latest finalized header
    ChainA-->>Relayer: Header + GRANDPA proofs

    Relayer->>ChainB: MsgCreateClient(ChainA header, GRANDPA client)
    ChainB->>ChainB: Store ClientState for Chain A
    ChainB->>ChainB: Store ConsensusState
    ChainB-->>Relayer: ClientId: "10-grandpa-0"

    Relayer->>ChainB: Query latest finalized header
    ChainB-->>Relayer: Header + GRANDPA proofs

    Relayer->>ChainA: MsgCreateClient(ChainB header, GRANDPA client)
    ChainA->>ChainA: Store ClientState for Chain B
    ChainA->>ChainA: Store ConsensusState
    ChainA-->>Relayer: ClientId: "10-grandpa-0"

    Note over ChainA,ChainB: Both chains now have light clients of each other
```

## Connection Handshake

```mermaid
sequenceDiagram
    participant Relayer
    participant ChainA as Chain A
    participant ChainB as Chain B

    Note over Relayer: 4-step connection handshake

    Relayer->>ChainA: MsgConnectionOpenInit
    ChainA->>ChainA: Store connection (STATE_INIT)
    ChainA-->>Relayer: Event: OpenInitConnection

    Relayer->>ChainA: Query connection proof
    ChainA-->>Relayer: Connection state + Merkle proof

    Relayer->>ChainB: MsgConnectionOpenTry(proof)
    ChainB->>ChainB: Verify proof via light client
    ChainB->>ChainB: Store connection (STATE_TRYOPEN)
    ChainB-->>Relayer: Event: OpenTryConnection

    Relayer->>ChainB: Query connection proof
    ChainB-->>Relayer: Connection state + Merkle proof

    Relayer->>ChainA: MsgConnectionOpenAck(proof)
    ChainA->>ChainA: Verify proof via light client
    ChainA->>ChainA: Update connection (STATE_OPEN)
    ChainA-->>Relayer: Event: OpenAckConnection

    Relayer->>ChainA: Query connection proof
    ChainA-->>Relayer: Connection state + Merkle proof

    Relayer->>ChainB: MsgConnectionOpenConfirm(proof)
    ChainB->>ChainB: Verify proof via light client
    ChainB->>ChainB: Update connection (STATE_OPEN)
    ChainB-->>Relayer: Event: OpenConfirmConnection

    Note over ChainA,ChainB: Connection established!
```

## Channel Handshake

```mermaid
sequenceDiagram
    participant Relayer
    participant ChainA as Chain A
    participant ChainB as Chain B

    Note over Relayer: 4-step channel handshake (port: transfer)

    Relayer->>ChainA: MsgChannelOpenInit(port=transfer, version=ics20-1)
    ChainA->>ChainA: Store channel (STATE_INIT)
    ChainA-->>Relayer: Event: OpenInitChannel

    Relayer->>ChainA: Query channel proof
    ChainA-->>Relayer: Channel state + proof

    Relayer->>ChainB: MsgChannelOpenTry(proof)
    ChainB->>ChainB: Verify proof
    ChainB->>ChainB: Store channel (STATE_TRYOPEN)
    ChainB-->>Relayer: Event: OpenTryChannel

    Relayer->>ChainB: Query channel proof
    ChainB-->>Relayer: Channel state + proof

    Relayer->>ChainA: MsgChannelOpenAck(proof)
    ChainA->>ChainA: Verify proof
    ChainA->>ChainA: Update channel (STATE_OPEN)
    ChainA-->>Relayer: Event: OpenAckChannel

    Relayer->>ChainA: Query channel proof
    ChainA-->>Relayer: Channel state + proof

    Relayer->>ChainB: MsgChannelOpenConfirm(proof)
    ChainB->>ChainB: Verify proof
    ChainB->>ChainB: Update channel (STATE_OPEN)
    ChainB-->>Relayer: Event: OpenConfirmChannel

    Note over ChainA,ChainB: Channel ready for packets!
```

## Token Transfer (ICS20)

```mermaid
sequenceDiagram
    participant User as User
    participant ChainA as Chain A
    participant Relayer as Relayer
    participant ChainB as Chain B
    participant Recipient as Recipient

    User->>ChainA: transfer(to, channel, asset, amount)

    ChainA->>ChainA: Deduct service fee (if configured)
    ChainA->>ChainA: Escrow tokens to channel address
    ChainA->>ChainA: Create packet with transfer data
    ChainA->>ChainA: Store packet commitment
    ChainA-->>User: Event: TokenTransferInitiated
    ChainA-->>Relayer: Event: SendPacket(seq=1)

    Note over Relayer: Wait for finality

    Relayer->>ChainA: Query packet + proof at finalized height
    ChainA-->>Relayer: Packet data + Merkle proof

    Relayer->>ChainB: MsgRecvPacket(packet, proof)
    ChainB->>ChainB: Verify proof via Chain A light client
    ChainB->>ChainB: Parse ICS20 transfer data

    alt Token is native to Chain A
        ChainB->>ChainB: Mint wrapped tokens (ibc/HASH/denom)
    else Token originated from Chain B
        ChainB->>ChainB: Unescrow original tokens
    end

    ChainB->>Recipient: Credit tokens to recipient
    ChainB->>ChainB: Write acknowledgement (success)
    ChainB-->>Relayer: Event: WriteAcknowledgement

    Relayer->>ChainB: Query acknowledgement + proof
    ChainB-->>Relayer: Ack data + Merkle proof

    Relayer->>ChainA: MsgAcknowledgePacket(ack, proof)
    ChainA->>ChainA: Verify proof
    ChainA->>ChainA: Delete packet commitment
    ChainA-->>User: Event: TokenTransferCompleted
```

## Token Transfer Timeout

```mermaid
sequenceDiagram
    participant User as User
    participant ChainA as Chain A
    participant Relayer as Relayer
    participant ChainB as Chain B

    User->>ChainA: transfer(to, channel, asset, amount, timeout=100 blocks)
    ChainA->>ChainA: Escrow tokens
    ChainA->>ChainA: Store packet commitment
    ChainA-->>Relayer: Event: SendPacket(seq=1)

    Note over ChainA,ChainB: Time passes... timeout height reached

    Relayer->>ChainB: Query proof that packet NOT received
    ChainB-->>Relayer: Non-membership proof at height > timeout

    Relayer->>ChainA: MsgTimeoutPacket(packet, proof)
    ChainA->>ChainA: Verify timeout proof
    ChainA->>ChainA: Refund escrowed tokens to sender
    ChainA->>ChainA: Delete packet commitment
    ChainA-->>User: Event: TokenTransferTimeout

    Note over User: Tokens returned to sender
```

## Light Client Update

```mermaid
sequenceDiagram
    participant Relayer
    participant RelayChain as Relay Chain (GRANDPA)
    participant ChainA as Chain A
    participant ChainB as Chain B

    Note over Relayer: Periodic client updates

    loop Every finalized block
        Relayer->>RelayChain: Subscribe to GRANDPA justifications
        RelayChain-->>Relayer: New justification for block N

        Relayer->>ChainA: Query header at block N
        ChainA-->>Relayer: Header + parachain proof

        Relayer->>ChainB: MsgUpdateClient(header, justification)
        ChainB->>ChainB: Verify GRANDPA justification
        ChainB->>ChainB: Verify parachain header inclusion
        ChainB->>ChainB: Update ConsensusState
        ChainB->>ChainB: Store ClientUpdateTime/Height
        ChainB-->>Relayer: Event: UpdateClient
    end
```

---

# Flow Charts

## Relayer Main Loop

```mermaid
flowchart TD
    Start([Start Relayer]) --> Init[Initialize Chain Clients]
    Init --> Subscribe[Subscribe to Finality Events]

    Subscribe --> WaitA{Finality on Chain A?}
    Subscribe --> WaitB{Finality on Chain B?}

    WaitA -->|Yes| QueryA[Query IBC Events from Chain A]
    WaitB -->|Yes| QueryB[Query IBC Events from Chain B]

    QueryA --> ParseA[Parse Events into Messages]
    QueryB --> ParseB[Parse Events into Messages]

    ParseA --> ProcessA{Has Messages?}
    ParseB --> ProcessB{Has Messages?}

    ProcessA -->|Yes| ProofA[Build Proofs for Chain B]
    ProcessB -->|Yes| ProofB[Build Proofs for Chain A]

    ProcessA -->|No| WaitA
    ProcessB -->|No| WaitB

    ProofA --> SubmitB[Submit Messages to Chain B]
    ProofB --> SubmitA[Submit Messages to Chain A]

    SubmitB --> CheckB{Submission OK?}
    SubmitA --> CheckA{Submission OK?}

    CheckB -->|Yes| WaitA
    CheckB -->|No| RetryB[Log Error & Retry]
    RetryB --> WaitA

    CheckA -->|Yes| WaitB
    CheckA -->|No| RetryA[Log Error & Retry]
    RetryA --> WaitB
```

## Packet Processing Flow

```mermaid
flowchart TD
    Start([Packet Received]) --> Verify{Verify Proof}

    Verify -->|Invalid| Reject[Reject Packet]
    Verify -->|Valid| CheckTimeout{Timeout Expired?}

    CheckTimeout -->|Yes| Timeout[Process Timeout]
    CheckTimeout -->|No| CheckReceipt{Already Received?}

    CheckReceipt -->|Yes| Duplicate[Skip Duplicate]
    CheckReceipt -->|No| Route[Route to Module]

    Route --> Execute[Execute on_recv_packet]

    Execute --> Result{Execution Result}

    Result -->|Success| WriteAck[Write Success Ack]
    Result -->|Error| WriteErr[Write Error Ack]

    WriteAck --> StoreReceipt[Store Packet Receipt]
    WriteErr --> StoreReceipt

    StoreReceipt --> EmitEvent[Emit ReceivePacket Event]
    EmitEvent --> Done([Done])

    Timeout --> Refund[Refund Sender]
    Refund --> DeleteCommit[Delete Commitment]
    DeleteCommit --> Done

    Reject --> Done
    Duplicate --> Done
```

## Token Transfer Decision Flow

```mermaid
flowchart TD
    Start([Transfer Request]) --> ValidateParams{Valid Parameters?}

    ValidateParams -->|No| Error1[Return Error]
    ValidateParams -->|Yes| CheckEnabled{Send Enabled?}

    CheckEnabled -->|No| Error2[Return SendDisabled Error]
    CheckEnabled -->|Yes| CheckBalance{Sufficient Balance?}

    CheckBalance -->|No| Error3[Return InsufficientFunds]
    CheckBalance -->|Yes| CheckFeeless{Feeless Channel?}

    CheckFeeless -->|Yes| SkipFee[Skip Fee Calculation]
    CheckFeeless -->|No| CalcFee[Calculate Service Fee]

    CalcFee --> DeductFee[Deduct Fee from Amount]
    DeductFee --> CheckSource
    SkipFee --> CheckSource

    CheckSource{Token Source?}

    CheckSource -->|Native to This Chain| Escrow[Escrow Tokens]
    CheckSource -->|From Other Chain| Burn[Burn Wrapped Tokens]

    Escrow --> CreatePacket[Create ICS20 Packet]
    Burn --> CreatePacket

    CreatePacket --> StoreCommit[Store Packet Commitment]
    StoreCommit --> EmitEvent[Emit SendPacket Event]
    EmitEvent --> Success([Transfer Initiated])

    Error1 --> Failed([Transfer Failed])
    Error2 --> Failed
    Error3 --> Failed
```

## ICS20 Receive Flow

```mermaid
flowchart TD
    Start([Receive ICS20 Packet]) --> Parse[Parse Transfer Data]

    Parse --> ValidateAmt{Amount Valid?}
    ValidateAmt -->|No| ErrAck1[Return Error Ack]
    ValidateAmt -->|Yes| CheckReceive{Receive Enabled?}

    CheckReceive -->|No| ErrAck2[Return Disabled Error Ack]
    CheckReceive -->|Yes| CheckDenom[Analyze Denom Trace]

    CheckDenom --> IsSource{Receiver is Source?}

    IsSource -->|Yes| Unescrow[Unescrow Original Tokens]
    IsSource -->|No| CheckAsset{Asset Exists?}

    CheckAsset -->|No| CreateAsset[Create New Asset Entry]
    CheckAsset -->|Yes| MintTokens
    CreateAsset --> MintTokens[Mint Wrapped Tokens]

    Unescrow --> Credit[Credit to Receiver]
    MintTokens --> Credit

    Credit --> CheckMemo{Has Memo?}

    CheckMemo -->|Yes| ExecMemo[Execute Memo Handler]
    CheckMemo -->|No| SuccessAck

    ExecMemo --> MemoResult{Memo Success?}

    MemoResult -->|Yes| SuccessAck[Return Success Ack]
    MemoResult -->|No| ErrAck3[Return Memo Error Ack]

    SuccessAck --> EmitRecv[Emit TokenReceived Event]
    EmitRecv --> Done([Done])

    ErrAck1 --> EmitFail[Emit OnRecvPacketError]
    ErrAck2 --> EmitFail
    ErrAck3 --> EmitFail
    EmitFail --> Done
```

## Connection Delay Check

```mermaid
flowchart TD
    Start([Check Connection Delay]) --> GetDelay[Get Connection Delay Period]

    GetDelay --> HasDelay{Delay > 0?}

    HasDelay -->|No| Proceed([Proceed with Packet])
    HasDelay -->|Yes| GetUpdateTime[Get Client Update Time]

    GetUpdateTime --> CalcElapsed[Calculate Elapsed Time]

    CalcElapsed --> CheckTime{Elapsed >= Delay?}

    CheckTime -->|Yes| Proceed
    CheckTime -->|No| Wait[Wait for Delay Period]

    Wait --> CheckTime
```

---

# API Reference

## Extrinsics

| Extrinsic | Parameters | Description |
|-----------|------------|-------------|
| `deliver` | `messages: Vec<Any>` | Execute IBC protocol messages |
| `transfer` | `params, asset_id, amount, memo` | Initiate ICS20 token transfer |
| `upgrade_client` | `params: UpgradeParams` | Upgrade light client |
| `freeze_client` | `client_id, height` | Freeze misbehaving client |
| `add_channels_to_feeless_channel_list` | `source, destination` | Mark channel as feeless |
| `remove_channels_from_feeless_channel_list` | `source, destination` | Remove feeless marking |
| `substitute_client_state` | `client_id, height, states` | Emergency client replacement |

## RPC Methods

| Method | Description |
|--------|-------------|
| `ibc_queryClientState` | Query client state with proof |
| `ibc_queryConnection` | Query connection with proof |
| `ibc_queryChannel` | Query channel with proof |
| `ibc_querySendPackets` | Query outgoing packets |
| `ibc_queryRecvPackets` | Query received packets |
| `ibc_queryPacketCommitments` | Query all packet commitments |
| `ibc_queryUnreceivedPackets` | Query unreceived packet sequences |
| `ibc_queryDenomTrace` | Get IBC denom for asset |
| `ibc_queryBalanceWithAddress` | Query IBC balance by address |

## Events

| Event | Description |
|-------|-------------|
| `TokenTransferInitiated` | Transfer started, tokens escrowed |
| `TokenTransferCompleted` | Transfer confirmed via acknowledgement |
| `TokenReceived` | Tokens received from another chain |
| `TokenTransferFailed` | Transfer failed (error ack) |
| `TokenTransferTimeout` | Transfer timed out, refunded |
| `ChannelOpened` | New channel established |
| `SendPacket` | Packet sent, awaiting relay |
| `ReceivePacket` | Packet received and processed |
| `WriteAcknowledgement` | Acknowledgement written |

---

# Troubleshooting

## Common Issues

**1. "Client not found" error**
- Ensure clients are created before creating connections
- Check `client_id` in configuration matches created client

**2. "Connection delay not elapsed"**
- Wait for the configured delay period
- For testing, set `--delay-period 0`

**3. "Packet timeout" on all transfers**
- Ensure relayer is running and connected
- Check timeout values are reasonable
- Verify light clients are being updated

**4. "Insufficient balance" for fees**
- Ensure relayer account has sufficient funds
- Check fee configuration in chain config

**5. Light client not updating**
- Verify relay chain RPC is accessible
- Check GRANDPA/BEEFY finality is working
- Ensure parachain is producing blocks

## Debug Commands

```bash
# Check relayer connectivity
hyperspace relay --config-a chain_a.toml --config-b chain_b.toml --config-core core.toml

# Query client state
# Use RPC: ibc_queryClients

# Query pending packets
# Use RPC: ibc_queryPacketCommitments
```

---

# Additional Resources

- [IBC Specification](https://github.com/cosmos/ibc)
- [ICS20 Token Transfer](https://github.com/cosmos/ibc/tree/main/spec/app/ics-020-fungible-token-transfer)
- [Composable IBC Repository](https://github.com/composable-finance/composable-ibc)
