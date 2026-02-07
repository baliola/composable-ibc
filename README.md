# Composable IBC / Hyperspace

Centauri is the trustless bridge stack in this repo. It is based on IBC and light clients.

## Repository components

### [beefy-light-client](algorithms/beefy/verifier/src/lib.rs)
`no_std` verifier for BEEFY commitments and finalized parachain headers.

### [beefy-prover](algorithms/beefy/prover/src/lib.rs)
Builds BEEFY and parachain proofs from a running node for the verifier.

### [beefy-primitives](algorithms/beefy/primitives/src/lib.rs)
Shared `no_std` primitive types used by BEEFY prover/verifier crates.

### [grandpa-light-client](algorithms/grandpa/verifier/src/lib.rs)
`no_std` verifier for GRANDPA commitments and finalized parachain headers.

### [grandpa-prover](algorithms/grandpa/prover/src/lib.rs)
Builds GRANDPA and parachain proofs from a running node for the verifier.

### [grandpa-primitives](algorithms/grandpa/primitives/src/lib.rs)
Shared `no_std` primitive types used by GRANDPA prover/verifier crates.

---

## Hyperspace docs

- Main relayer docs: `hyperspace/README.md`
- Guide: `hyperspace/GUIDE.md`

---

## Local run (A/B with Hyperspace)

### Binary

Hyperspace binary path:

```bash
./composable-ibc/target/release/hyperspace
```

If needed:

```bash
cd composable-ibc
cargo build --release -p hyperspace
```

### Config files used from repo root

- `chain-a.toml`
- `chain-b.toml`
- `core.toml`

Output files:

- `chain-a.out.toml`
- `chain-b.out.toml`

### Standard sequence

Run from repository root.

### 1) Create clients

```bash
./composable-ibc/target/release/hyperspace create-clients \
  --config-a chain-a.toml --config-b chain-b.toml --config-core core.toml \
  --out-config-a chain-a.out.toml --out-config-b chain-b.out.toml
```

Expected key lines:

- `ClientId for Chain evm_template_b on Chain evm_template_a: 10-grandpa-0`
- `ClientId for Chain evm_template_a on Chain evm_template_b: 10-grandpa-0`

### 2) Create connection

```bash
./composable-ibc/target/release/hyperspace create-connection \
  --config-a chain-a.out.toml --config-b chain-b.out.toml --config-core core.toml \
  --delay-period 12 --out-config-a chain-a.out.toml --out-config-b chain-b.out.toml
```

Expected key lines:

- handshake progression (`OpenInit`, `OpenTry`, `OpenAck`, then `OpenConfirm` submit)
- final:
  - `ConnectionId on Chain evm_template_a: connection-0`
  - `ConnectionId on Chain evm_template_b: connection-0`

### 3) Run relay

```bash
./composable-ibc/target/release/hyperspace relay \
  --config-a chain-a.out.toml --config-b chain-b.out.toml --config-core core.toml
```

Expected behavior:

- periodic finality notifications
- periodic `MsgUpdateClient` submissions both directions

### Optional: create ICS20 channel

```bash
./composable-ibc/target/release/hyperspace create-channel \
  --config-a chain-a.out.toml --config-b chain-b.out.toml --config-core core.toml \
  --port-id transfer --order unordered --version ics20-1 \
  --out-config-a chain-a.out.toml --out-config-b chain-b.out.toml
```

### Troubleshooting

### `No connections found for client`

This means that specific `create-connection` run did not finish handshake. Re-run after confirming both chains are still producing blocks.

### `OpenAckConnection` seen but no `OpenConfirmConnection` on A

Normal. `OpenConfirmConnection` appears on the counterparty chain (B).

### Could not find client creation event (RPC warning)

Transient warnings can appear while indexing catches up. If final connection IDs are printed on both sides, handshake completed.

---

## Historical debug notes (kept for reference)

These notes are from the earlier AccountId20 debugging phase and are not the current happy path:

- Earlier runs hit `invalid length 48` when creating clients.
- Hypothesis at that time: runtime expected AccountId20/H160 while relayer path still emitted SS58/AccountId32 style values.
- There was also a temporary metadata/codegen investigation (`subxt` generated files and local patch attempts).
- Current local path in this repo no longer uses that old blocked state; follow the Standard sequence above.
