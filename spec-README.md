# Verifiable Credential Forgery Defense

An anti-forgery mechanism for Verifiable Credentials using indexed compact
hash witnesses.

## Overview

This specification defines a mechanism for issuers to publish an indexed list
of short cryptographic witnesses — one per issued credential — that allows
verifiers to confirm a credential is genuine even after the issuer's conventional
signing key has been compromised. Because the witness list is itself a
Verifiable Credential, it can be signed with a post-quantum algorithm independently
of the credentials it covers.

This work is complementary to the W3C
[Data Integrity Quantum-Resistant Cryptosuites](https://github.com/w3c/vc-di-quantum-resistant)
and is motivated by the same threat: compromise of a conventional signing key by a
cryptographically relevant quantum computer. Those cryptosuites secure *new* proofs with
post-quantum signatures; this mechanism lets an issuer establish post-quantum-backed
authenticity for credentials signed with conventional, quantum-vulnerable algorithms.

A witness is computed as the first *b* bits of
`SHA-256(seedBytes || credentialHash)`, where `seedBytes` is derived from a randomly
generated UUID seed and `credentialHash` is the hash of the canonicalized Verifiable Credential.
All witnesses for a batch are packed into a compact bit array encoded as
multibase-base64url and stored in the `encodedWitnesses` property.

## Three Usage Modes

**Implicit mode** — No change to the protected credential. The witness list
URL is discovered from issuer metadata (e.g., a well-known endpoint mapping status
list URLs to witness list URLs), and the existing Bitstring Status List index
is reused as the witness index. Suitable for retrofitting existing credential
deployments.

**Explicit mode** — The protected credential includes a `WitnessListEntry` in its
`credentialStatus` array. The `WitnessListEntry` references the witness
list credential via an explicit `witnessListCredential` property (the analogue of
`statusListCredential` in Bitstring Status List), and `witnessIndex` specifies the position. Can coexist with other `credentialStatus` entries.

**Standalone mode** — The witness list is used independently of any status
infrastructure. Index allocation is defined by the application.

## Repository Contents

```
index.html            Specification (ReSpec)
contexts/
  v1rc1.jsonld        JSON-LD context (release candidate 1)
README.md             This file
```

## Viewing the Specification

Open `index.html` in a browser. ReSpec processes it client-side. An internet
connection is required for the ReSpec scripts to load.

Hosted Editor's Draft: `TODO: add GitHub Pages URL`

## Data Model

### Witness List Credential

A Verifiable Credential of type `WitnessListCredential` whose
`credentialSubject` is of type `WitnessList` and carries the witness list
properties directly:

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://w3id.org/vc-forgery-defense/v1rc1"
  ],
  "type": ["VerifiableCredential", "WitnessListCredential"],
  "credentialSubject": {
    "type": "WitnessList",
    "witnessSeed": "26ea4078-968d-4d98-aba7-695610c0dfb6",
    "witnessLength": 64,
    "witnessCount": 100000,
    "encodedWitnesses": "u..."
  }
}
```

#### Witness list properties

| Property               | Type    | Description                                           |
|------------------------|---------|-------------------------------------------------------|
| `witnessSeed`      | string  | UUID v4 used as the hash salt                         |
| `witnessLength`    | integer | Bits per witness (default: 64, minimum: 32)       |
| `witnessCount`     | integer | Number of witnesses in the list                    |
| `encodedWitnesses`  | string  | Multibase-base64url packed bit array (prefix `u`)     |

> **Note:** The context defines no namespace prefixes; every term expands to an
> absolute IRI under the bare namespace `https://w3id.org/vc-forgery-defense#`.

### Witness Entry (explicit mode)

An object placed in `credentialStatus` of a protected credential. The entry
references the witness list credential via an explicit `witnessListCredential`
property, following the `statusListCredential` pattern from Bitstring Status List.

```json
{
  "type": "WitnessListEntry",
  "witnessListCredential": "https://issuer.example/witnesses/1",
  "witnessIndex": 94567
}
```

| Property           | Type    | Description                                            |
|--------------------|---------|--------------------------------------------------------|
| `type`                  | string  | `"WitnessListEntry"`                                            |
| `witnessListCredential` | URL     | URL of the witness list credential (cf. `statusListCredential`) |
| `witnessIndex`          | integer | 1-based position in the witness list                            |

## Security Properties

- **False positive rate**: 2<sup>-b</sup> where *b* is `witnessLength`
  (≈ 5.4 × 10<sup>-20</sup> at the 64-bit default)
- **Key compromise resilience**: Witnesses require both the signing key and
  the seed; compromise of the signing key alone is insufficient to forge them
- **Quantum resilience**: The witness list credential MAY be signed with a
  post-quantum scheme, providing continued assurance after a quantum break of
  the conventional signing key
- **Issuer repudiation**: Because the issuer authors the witness list, it can
  repudiate a previously issued credential by publishing a new list in which the
  credential's witness is absent or altered. Relying parties that need issuance
  evidence to survive repudiation should cache the signed witness lists they relied
  upon; a credential that verified against a list published *before* the repudiation
  remains provably genuine as of that earlier, signed list

## Context URL

```
https://w3id.org/vc-forgery-defense/v1rc1
```

The namespace defines no prefixes; every term expands to an absolute IRI under the bare
namespace `https://w3id.org/vc-forgery-defense#`. The context document itself remains
versioned at the URL above.

## Related Specifications

- [Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/)
- [Verifiable Credential Bitstring Status List](https://www.w3.org/TR/vc-bitstring-status-list/)
- [Verifiable Credential Data Integrity](https://www.w3.org/TR/vc-data-integrity/)
- [Data Integrity Quantum-Resistant Cryptosuites](https://github.com/w3c/vc-di-quantum-resistant)

## Contributing

Issues and pull requests are welcome. Please file issues for errors or ambiguities
in the specification text, missing security or privacy considerations, or proposed
changes to the data model or algorithms.

## License

TODO: add license
