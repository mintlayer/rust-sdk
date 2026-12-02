# Security Policy

## Component

- **Mintlayer Rust SDK** — https://github.com/mintlayer/rust-sdk
  (crates `mintlayer-sdk` and `mintlayer-wallet-bindings`).

## Bug bounty scope

Only [mintlayer-core](https://github.com/mintlayer/mintlayer-core)
(latest stable release) is currently part of the Mintlayer Bug Bounty
Program: https://www.mintlayer.org/bug-bounty-program

**This repository is not part of the bug bounty program.** Reports
about this component are not eligible for monetary bounty rewards.

## Non-critical bugs

For non-critical or non-exploitable bugs, please open a regular
[Pull Request](https://github.com/mintlayer/rust-sdk/pulls) or
[GitHub Issue](https://github.com/mintlayer/rust-sdk/issues) on this
repository instead of sending a bug bounty report.

## Critical security issues

For a genuinely critical, exploitable security issue affecting this
component, email **security@mintlayer.org**
(PGP key: https://www.mintlayer.org/assets/keys/security.asc) with:

1. A working, locally reproduced Proof of Concept (PoC).
2. The observed output of the PoC.

Such issues are out of scope for monetary bounty rewards — the bounty
program covers mintlayer-core only.

Purely theoretical issues, automated static-analysis findings, or
unverified LLM reports without a working, reproducible PoC will be
closed without triage or response.
