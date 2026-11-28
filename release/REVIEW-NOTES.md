# Review candidate: Avatar Club 100 Base-only

This candidate narrows the contract to the first governance module: a free,
self-serve Base claim for eligible Founding Pass holders. It is not audited or
mainnet-approved.

- The previous paid and administrative execution paths have been removed from
  the source: marketplace, evolutions, signed quotes, pause, secondary-market
  controls, transfers, approvals, burns and payout messages.
- The claimant must be the current owner of the requested Pass 001–100. The
  contract performs the owner query itself and does not trust a Founder wallet
  to submit claims on behalf of users.
- The contract receives no funds and emits no bank messages.
- Paths for the source checkout, Cargo registry, and rebuilt Rust standard
  library are normalized during compilation, as are the Rustup installation and
  temporary Cargo target directory.
- The build fails if runner, home, temporary or workspace paths remain embedded
  in the Wasm.
- Verified parser-fix candidate commit: `89f5431e78e4f4830675a7f454790392d6ee3fc1`.
- Verified review tag: `review-89f5431e78e4`.
- Verified Wasm SHA-256: `b8b155fd0424d90fab8b255e47e5c01d27dbaf2edc4a5a7cfc1e0bd161ca6df6`.
- GitHub Actions run: https://github.com/Presidente83/rd-passavatar-contract/actions/runs/46167184651
- Read `docs/SECURITY-AND-AUTHORITY.md` for the complete Base-only trust model.
- CI compares actual Wasm bytes from separate runners with separate paths.
  This is automated reproduction, **not independent third-party verification**.
- The comparison passed on Ubuntu 22.04 and Ubuntu 24.04; both runners also
  passed tests and `cosmwasm-check`.
- No governance submission, deposit, contract upload, or instantiation is made
  by publishing this release. Proposal #12238 is not modified.

## Follow-up parser fix

The previous review candidate accepted only the `owner` field from the
Founders Core `OwnerOf` response in its mock. The live response also includes
`token_id` and `locked_listing_id`; the parser now ignores unknown metadata and
the test uses that live response shape. This is a compatibility fix only: the
claim path still compares the returned owner with the transaction sender.

The intended Founding Pass contract for deployment review is
`terra1ry5cu262ehyptdkyedx42uj6l3agd2yljenjjmmnnauuqp4mvlesa8jzrp`, subject to
live-chain confirmation immediately before any instantiate transaction. The
instantiate payload must contain only that address and the fixed image hash.
The intended instantiator is
`terra1nv0g2ap3fmll0m29f8fqr8q5pz4hejjrkjne0j`; the new proposal must use
`AnyOfAddresses` with that address and state that `contract_info.admin` must be
empty after instantiation. The new proposal must remain governance-only
`MsgStoreCode`, unaudited, and separate from #12238.
