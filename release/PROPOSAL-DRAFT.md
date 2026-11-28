# Avatar Club 100 — governance-only store-code proposal draft

Status: technical draft only. No deposit, upload, instantiation or execution
has been submitted. The Wasm is unaudited.

## Purpose

Store exactly the reviewed Avatar Club 100 Base-only Wasm through the Terra
Classic governance module. This proposal does not add a personal wallet to
`code_upload_access`, transfer funds, instantiate the contract, or execute any
contract message. Proposal #12238 is rejected and remains separate.

## Reviewed candidate

- Repository: `Presidente83/rd-passavatar-contract`
- Commit: `89f5431e78e4f4830675a7f454790392d6ee3fc1`
- Release tag: `review-89f5431e78e4`
- Wasm SHA-256: `b8b155fd0424d90fab8b255e47e5c01d27dbaf2edc4a5a7cfc1e0bd161ca6df6`
- CI run: `46167184651`
- Review status: independently rebuilt byte-for-byte; not independently audited

## Governance message

The final proposal message must use the exact base64 bytes of
`rd_passavatar.wasm` from the release artifact. The chain-specific structure is:

```json
{
  "@type": "/cosmwasm.wasm.v1.MsgStoreCode",
  "sender": "terra10d07y265gmmuvt4z0w9aw880jnsr700juxf95n",
  "wasm_byte_code": "<base64 of the exact release Wasm>",
  "instantiate_permission": {
    "permission": "AnyOfAddresses",
    "addresses": [
      "terra1nv0g2ap3fmll0m29f8fqr8q5pz4hejjrkjne0j"
    ]
  }
}
```

Before signing, verify the Wasm checksum, the governance sender, the
instantiator address and the live chain parameters. After the proposal passes,
the stored code checksum must be checked against the SHA-256 above.

## Separate instantiate message

Instantiation is a later transaction, not part of the store-code proposal. Use
this exact contract message:

```json
{
  "founders_contract": "terra1ry5cu262ehyptdkyedx42uj6l3agd2yljenjjmmnnauuqp4mvlesa8jzrp",
  "image_sha256": "f219c7ca963c30f626bbbd180f1673dc126e6a0a65438c275fec891048434318"
}
```

Instantiate without a chain-level admin (`--admin` omitted). Query
`contract_info` afterwards and require an empty `admin` field. Do not proceed
until the instantiation permission and address have been independently checked.
