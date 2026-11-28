# RD Station — Avatar Club 100 Base-only CosmWasm contract

Public contract source for independent review. This repository does not include
the RD Station application. **Review candidate; not audited or mainnet approved.**

## Reproduce the candidate

Use Linux x86_64, Git, Rustup, a C compiler and standard build tools. From the
repository root:

```bash
bash scripts/passavatar/build.sh
cargo +1.85.1 install cosmwasm-check --version 1.5.11 --locked
cosmwasm-check artifacts/passavatar/rd_passavatar.wasm
(cd artifacts/passavatar && sha256sum --check ../../release/checksums.txt)
```

Rust 1.85.1, Cargo.lock and compilation flags are pinned. The script normalizes
the checkout, Cargo registry, Rustup installation, Rust sysroot and temporary
target paths, including std built with `-Z build-std=std,panic_abort`. It also
sets `SOURCE_DATE_EPOCH=0` and fails if the resulting Wasm contains a
machine-specific absolute path. This is
the **path-normalization alternative**, not a claim to use the standard
cosmwasm/optimizer image. Do not compare an optimizer-produced binary against
this native recipe's hash.

The verified parser-fix candidate commit is
`89f5431e78e4f4830675a7f454790392d6ee3fc1` (tag
`review-89f5431e78e4`) and its Wasm SHA-256 is
`b8b155fd0424d90fab8b255e47e5c01d27dbaf2edc4a5a7cfc1e0bd161ca6df6`.
This checksum was reproduced byte-for-byte on Ubuntu 22.04 and Ubuntu 24.04;
that automated agreement does not replace independent third-party review.

Outputs: `artifacts/passavatar/rd_passavatar.wasm`, `checksums.txt`, and
`build.log`. CI builds on separate Ubuntu runners with different checkout,
Cargo and Rustup paths, then compares the bytes. The release workflow attaches
the exact Wasm, checksums and both build logs to a tagged prerelease only after
all jobs pass. Reviewers should reproduce the release tag on their own machine.
Automated CI agreement does not replace that independent verification. The
published checksum must be regenerated after any source or build-recipe change;
the build refuses to accept a stale checksum.

## Contract and authority

Read [Security and authority](docs/SECURITY-AND-AUTHORITY.md) before voting.
The contract contains only a self-serve Base claim for the current owner of an
eligible Pass 001–100. It has no paid execution path, quote key, marketplace,
evolution system, pause switch, admin execute message, transfer function or
funds-distribution logic. No independent third-party audit is supplied.

## Governance deployment model

The intended new proposal stores **only the reviewed Wasm** using governance
MsgStoreCode, without adding a developer wallet to code-upload permissions.
The payload must be checked against the live Terra Classic message schema,
limits and permissions and simulated before any deposit/signature request.
Instantiation is separate: the reviewed Founding Pass contract address and
approved image hash only. No Founder wallet, quote key, mint price or operational
admin is required by this Base-only module. The deployment must also specify no
chain-level migration admin.
No deployment is performed by this repository's build/release workflow.

The prior on-chain proposal #12238 is not changed by source or forum edits.
See [review notes](release/REVIEW-NOTES.md).

## Current deployment review data

The intended Founding Pass contract for this candidate is
`terra1ry5cu262ehyptdkyedx42uj6l3agd2yljenjjmmnnauuqp4mvlesa8jzrp`.
That address must still be checked against the live chain immediately before
any instantiation transaction. The exact instantiation message is:

```json
{
  "founders_contract": "terra1ry5cu262ehyptdkyedx42uj6l3agd2yljenjjmmnnauuqp4mvlesa8jzrp",
  "image_sha256": "f219c7ca963c30f626bbbd180f1673dc126e6a0a65438c275fec891048434318"
}
```

After instantiation, query `contract_info` and confirm that `admin` is empty.
The intended instantiator is the Founder NFT000 wallet
`terra1nv0g2ap3fmll0m29f8fqr8q5pz4hejjrkjne0j`; the address must be rechecked
against the live chain before signing. The governance proposal must use
`AnyOfAddresses` with that address, state that the Wasm is unaudited, and use
governance-only `MsgStoreCode`. It must not instantiate the contract, transfer
funds, change upload permissions, or assign a migration administrator.

The exact deployment and proposal text are recorded in
`release/PROPOSAL-DRAFT.md`.
