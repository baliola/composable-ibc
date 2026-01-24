## Centauri: Trustless Bridging Protocol

This is the concrete implementation of the Centauri bridging protocol, based on IBC and powered by light clients.

### Repository components

### [beefy-light-client](algorithms/beefy/verifier/src/lib.rs)
This is a `no_std` compatible crate that contains functions for verifying BEEFY commitments and Parachain headers which have been finalized by the BEEFY protocol.

### [beefy-prover](algorithms/beefy/prover/src/lib.rs)
This contains utility functions for assembling BEEFY proofs as well as parachain proofs from a running node, that can then be verified by the light-client crate.

### [beefy-primitives](algorithms/beefy/primitives/src/lib.rs)
A `no_std` compatible crate which contains primitive types which are shared by both crates.

### [grandpa-light-client](algorithms/grandpa/verifier/src/lib.rs)
This is a `no_std` compatible crate that contains functions for verifying GrandPa commitments and Parachain headers which have been finalized by the GrandPa protocol.

### [grandpa-prover](algorithms/grandpa/prover/src/lib.rs)
This contains utility functions for assembling Grandpa proofs as well as parachain proofs from a running node, that can then be verified by the light-client crate.

### [grandpa-primitives](algorithms/grandpa/primitives/src/lib.rs)
A `no_std` compatible crate which contains primitive types which are shared by both crates.

---

## Hyperspace Documentation

All relayer architecture, setup, and IBC guide material lives in `hyperspace/README.md`.

---

## PLAN: Local IBC Between Two Identical Parachains (Zombienet + Hyperspace)

This plan uses the existing build of Hyperspace, runs the relayer first (as requested), then boots two identical parachains via Zombienet, and finally performs the IBC handshake and keeps the relay running.

### Status notes (what I tried + current blockers)
I attempted to run the full flow on **January 23, 2026** and hit a Hyperspace client-creation failure. These notes are here so you can reproduce and debug quickly.

Update: The EVM template is now confirmed to include `pallet-ibc`. Treat the metadata blocker below as historical context only.

#### What I ran / changed
- Started Zombienet via `mac-parachain-node-template/evm-template/scripts/zombienet.sh devnet` (it launched successfully).
- Derived actual RPC ports from the Zombienet output:
  - Relay chain (alice) RPC: `ws://127.0.0.1:63381`
  - Parachain A RPC (collator01): `ws://127.0.0.1:9933`
  - Parachain B RPC (collator02): `ws://127.0.0.1:9822`
- Created Hyperspace config files:
  - `composable-ibc/hyperspace/chain_a.toml`
  - `composable-ibc/hyperspace/chain_b.toml`
  - `composable-ibc/hyperspace/core.toml`
- Tried to run:
  - `hyperspace relay ...` (backgrounded)
  - `hyperspace create-clients ...`

#### Failure observed
`create-clients` repeatedly failed with:
```
Invalid params: invalid length 48, expected a (both 0x-prefixed or not) hex string or byte array containing 20 bytes
```
This was thrown by the chain RPC while submitting an extrinsic, which suggests the account ID/signature type expected by the runtime does not match what Hyperspace is sending.

#### Signer debug output (after adding logs)
The new signer logs show Hyperspace is still producing 32-byte account IDs (SS58), which confirms it’s still using the `DefaultConfig` (AccountId32), not an EVM/AccountId20 config:
```
relayer signer account: len=32, hex=0x...
relayer signer ss58=...
```

#### Root cause hypothesis
The EVM template runtime uses **AccountId20 (H160)**, but Hyperspace’s parachain adapter returns an **SS58** address string in its `KeyProvider` implementation. For AccountId20 chains, the RPC expects a 20-byte hex string, not SS58. Hence the “invalid length 48” error.

#### Patch I made locally to test (requires your approval to keep)
I modified Hyperspace to emit a 20-byte hex string when the account ID is 20 bytes, and SS58 otherwise:
- File: `composable-ibc/hyperspace/parachain/src/key_provider.rs`
- Change: if `account.as_ref().len() == 20`, format as `0x` hex; else use SS58.

I then rebuilt Hyperspace:
```
cargo build -p hyperspace --release
```
Build succeeded. However, the RPC error persisted. So the issue might be deeper (e.g., wrong key type, mismatched signing scheme, or runtime expectations in the IBC extrinsic itself).

#### Current state
- Zombienet runs successfully.
- Hyperspace relayer starts but cannot proceed to `create-clients` due to invalid account format.
- I stopped short of `create-connection` / `create-channel` since client creation failed.

#### Metadata/Subxt work (for EVM template config)
To fix the AccountId20 mismatch, I tried generating a new Subxt config from the EVM template runtime metadata:
- Generated `utils/subxt/generated/src/evm_template/*` using the codegen tool.
- Needed a patch to `subxt-codegen` to handle `BinaryHeap` in metadata.
- Added a vendor override in `composable-ibc/Cargo.toml` to use the patched `subxt-codegen` and `subxt-metadata`.
- Updated the codegen CLI to allow parachain wasm + relay WS (mixed sources), so we can generate from the local wasm.

**Blocker:** The generated metadata does not include the IBC pallet (no `Ibc`, no `pallet_ibc`, no `TransferParams`), even when using the local `evm_runtime_template.wasm`. That means the current wasm (and likely the running node) does not include the IBC pallet, so Hyperspace cannot work against it yet.

I attempted to rebuild the EVM runtime wasm with:
```
cargo build -p evm-runtime-template --release
```
but the wasm build failed with:
```
cannot find macro `format` in this scope
use of undeclared type `String`
```
in `sp-authority-discovery` during the wasm build step.

Until the wasm rebuild is fixed and the runtime metadata includes the IBC pallet, the new Subxt config can’t be wired in.

### 0) Quick context
- Hyperspace docs: `composable-ibc/hyperspace/GUIDE.md` and `composable-ibc/hyperspace/README.md`
- Zombienet docs: `mac-parachain-node-template/evm-template/zombienet-config/README.md`
- Hyperspace binary should already be built at: `composable-ibc/target/release/hyperspace`

---

### 1) Prepare Hyperspace config files (before any network is running)
Hyperspace CLI expects three separate files: `chain_a.toml`, `chain_b.toml`, `core.toml`.

1. Copy the template and split it into three files:
   - Start from `composable-ibc/hyperspace/config.toml`
   - Create:
     - `composable-ibc/hyperspace/chain_a.toml`
     - `composable-ibc/hyperspace/chain_b.toml`
     - `composable-ibc/hyperspace/core.toml`

2. Use the same values shown in `composable-ibc/hyperspace/GUIDE.md` (parachain adapter), and ensure RPC URLs match Zombienet. A typical local layout is:
   - Relay chain RPC: `ws://127.0.0.1:63381` (from Zombienet output)
   - Parachain A RPC: `ws://127.0.0.1:9933`
   - Parachain B RPC: `ws://127.0.0.1:9822`

3. Make sure you set:
   - `para_id = 1000` for chain A
   - `para_id = 1000` for chain B (same ID in devnet.toml)
   - `commitment_prefix = "0x6962632f"`
   - `finality_protocol = "Grandpa"`
   - `private_key` values (e.g. `//Alice` and `//Bob`)
   - `channel_whitelist = []`
   - `key_type` should match the runtime (likely `ecdsa` for AccountId20)

---

### 2) Start the Hyperspace relayer first
Open Terminal 1:

```bash
cd ~/composable-ibc
./target/release/hyperspace relay \
  --config-a hyperspace/chain_a.toml \
  --config-b hyperspace/chain_b.toml \
  --config-core hyperspace/core.toml
```

Notes:
- The relayer may fail or idle until chains are live and clients/connections/channels exist. If it exits early, just restart it after Steps 3-5.

---

### 3) Start Zombienet with two identical parachains
Open Terminal 2:

```bash
cd ~/mac-parachain-node-template/evm-template
scripts/zombienet.sh build
scripts/zombienet.sh devnet
```

This spawns the local relay chain and two parachains using the config in `zombienet-config/`.

---

### 4) Create IBC clients, connection, and channel (after chains are running)
Open Terminal 3:

```bash
cd ~/composable-ibc
./target/release/hyperspace create-clients \
  --config-a hyperspace/chain_a.toml \
  --config-b hyperspace/chain_b.toml \
  --config-core hyperspace/core.toml \
  --out-config-a hyperspace/chain_a.toml \
  --out-config-b hyperspace/chain_b.toml

./target/release/hyperspace create-connection \
  --config-a hyperspace/chain_a.toml \
  --config-b hyperspace/chain_b.toml \
  --config-core hyperspace/core.toml \
  --delay-period 0 \
  --out-config-a hyperspace/chain_a.toml \
  --out-config-b hyperspace/chain_b.toml

./target/release/hyperspace create-channel \
  --config-a hyperspace/chain_a.toml \
  --config-b hyperspace/chain_b.toml \
  --config-core hyperspace/core.toml \
  --port-id transfer \
  --version ics20-1 \
  --order unordered \
  --out-config-a hyperspace/chain_a.toml \
  --out-config-b hyperspace/chain_b.toml
```

These commands populate `client_id`, `connection_id`, and `channel` in the config files.

---

### 5) Ensure the relayer is running
If the relayer in Terminal 1 exited earlier, restart it now with the same `relay` command in Step 2.

You should see it streaming finality events and relaying packets once traffic exists.

---

### 6) (Optional) Test a basic ICS20 transfer
Once channels are open, submit an IBC transfer on chain A and verify it arrives on chain B. Use your preferred tooling (polkadot.js, RPCs, or custom scripts).

---

### 7) Shutdown
- Stop Hyperspace (Terminal 1)
- Stop Zombienet (Terminal 2)

---

### Troubleshooting pointers
- If Hyperspace fails to connect, verify the RPC URLs and ports match Zombienet output.
- If `create-connection` or `create-channel` fails, make sure `create-clients` succeeded and that the chain configs were updated with the returned IDs.
- If relaying is idle, ensure the channel is open and send a packet (e.g., an ICS20 transfer) to generate events.
