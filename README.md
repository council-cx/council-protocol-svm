# Council protocol for the SVM

## Important 🚨

This codebase is still Work In Progress (WIP). Currently it only contains boilerplate code. If you are interested in the Council protocol please check the [EVM implementation](https://github.com/council-cx/council-protocol-evm)

## Prerequisites

- Rust 1.89.0
- Anchor CLI 1.1.2
- Solana CLI 3.1.10

Install the Rust, Anchor, and Solana toolchains by following the
[Anchor installation guide](https://www.anchor-lang.com/docs/installation).

## Run locally

Sync the program ID and build the SBF artifact:

```bash
anchor keys sync
anchor build
```

Run the LiteSVM integration test:

```bash
cargo test --workspace --all-targets
```

Run the complete project test command:

```bash
anchor test
```

The test configuration uses LiteSVM and does not start a local Solana validator.

## Lint and format

Check formatting and run Clippy with warnings treated as errors:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
```

Apply Rust formatting:

```bash
cargo fmt --all
```
