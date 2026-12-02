<p align="center">
  <img src="Boundless_Logo black.png" alt="Boundless Logo" width="200">
</p>

# Boundless

This repository contains the core primitives for Boundless.

> [!IMPORTANT]
> **The Boundless protocol has been retired.** ZK proving operations are paused indefinitely, and the services that supported the market, including the explorer and indexers, have been shut down. See the Boundless Foundation announcement: [ZKC: Introducing Tokenized AI Inference](https://boundlessfdn.org/blog/zkc-introducing-tokenized-ai-inference/).
>
> ZKC staking remains available at [boundlessfdn.org/staking](https://boundlessfdn.org/staking). This repository is no longer maintained and will be archived.

## Repository Structure

The repository is structured as a monorepo and contains Rust crates and Solidity contracts. Some key components:

- **Boundless Core Contracts**: The core smart contracts for Boundless. [./contracts](./contracts)
- **Boundless SDK**: Rust SDK for interacting with Boundless. [./crates/boundless-market](./crates/boundless-market)
- **Boundless CLI**: Command-line interface for interacting with Boundless. [./crates/boundless-cli](./crates/boundless-cli)
- **Boundless Broker**: Our sample prover implementation. [./crates/broker](./crates/broker)
- **Boundless zkVM Guests**: The zkVM guests required for generating proofs on Boundless. [./crates/guest](./crates/guest) and [./crates/assessor](./crates/assessor)

## Developing

If you don't already have Rust installed, start by [installing Rust and rustup](https://doc.rust-lang.org/cargo/getting-started/installation.html).

### Required system packages (Linux)

`mold` is a required linker for this repository's Rust build configuration.
Install it before running `cargo build`:

```sh
sudo apt-get update
sudo apt-get install -y build-essential binutils lld mold
```

If `mold` (or linker tooling) is missing, builds can fail with linker errors like:
`collect2: fatal error: cannot find 'ld'`.

Then download the RISC Zero toolchain and install it using rzup:

```sh
curl -L https://risczero.com/install | bash
```

Next we can install the RISC Zero toolchain by running rzup install:

```sh
rzup install
```

You can verify the installation was successful by running:

```sh
cargo risczero --version
```

If you don't already have Forge installed, you can install it using Foundry:

```sh
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

To build the Solidity contracts, run:

```sh
forge build
```

To build the Rust crates, run:

```sh
cargo build
```

## Documentation

You can find the documentation in the [boundless-xyz/docs](https://github.com/boundless-xyz/docs) repo.

For the protocol sunset contract checks and local upgrade rehearsals, see the [fork runbook](contracts/fork-test/README.md).

## Audits

See https://github.com/boundless-xyz/boundless-security

## Migrating to Broker 2.0

The following `broker.toml` config field names have been removed. Update your config to use the new names:

| Old name                             | New name                             |
| ------------------------------------ | ------------------------------------ |
| `mcycle_price`                       | `min_mcycle_price`                   |
| `max_stake`                          | `max_collateral`                     |
| `stake_balance_warn_threshold`       | `collateral_balance_warn_threshold`  |
| `stake_balance_error_threshold`      | `collateral_balance_error_threshold` |
| `max_concurrent_locks`               | `max_concurrent_proofs`              |
| `batch_size`                         | `min_batch_size`                     |
| `expired_order_fulfillment_priority` | `order_commitment_priority`          |

## License

The [Boundless Contracts](./contracts), Boundless Assessor Library (./crates/assessor) and Boundless Assessor Guest (./crates/guest/assessor) in this repository are licensed under the Business Source License, with conversion to Apache-2.0 at a future date. See [LICENSE-BSL](./LICENSE-BSL) for a copy of the license.

Other source code within this repository is licensed under the Apache-2.0 license, unless otherwise stated at the file header. See [LICENSE-Apache-2.0][./LICENSE-Apache-2.0] for a copy of the license.
