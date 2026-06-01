# Verifiable Credential Forgery Defense

An anti-forgery mechanism for Verifiable Credentials using indexed compact
hash fingerprints.

## Overview

This specification defines a mechanism for issuers to publish an indexed list
of short cryptographic fingerprints — one per issued credential — that allows
verifiers to confirm a credential is genuine even after the issuer's conventional
signing key has been compromised. Because the fingerprint list is itself a
Verifiable Credential, it can be signed with a post-quantum algorithm independently
of the credentials it covers.

A fingerprint is computed as the first *b* bits of
`SHA-256(seedBytes || credentialHash)`, where `seedBytes` is derived from a randomly
generated UUID seed and `credentialHash` is the hash of the canonicalized Verifiable Credential.
All fingerprints for a batch are packed into a compact bit array encoded as
multibase-base64url and stored in the `encodedFingerprints` property.

## Three Usage Modes

**Implicit mode** — No change to the protected credential. The fingerprint list
URL is discovered from issuer metadata (e.g., a well-known endpoint mapping status
list URLs to fingerprint list URLs), and the existing Bitstring Status List index
is reused as the fingerprint index. Suitable for retrofitting existing credential
deployments.

**Explicit mode** — The protected credential includes a `FingerprintListEntry` in its
`credentialStatus` array. The `FingerprintListEntry`'s `id` encodes the fingerprint
list credential URL as its base URL (fragment stripped), and `fingerprintIndex`
specifies the position. Can coexist with other `credentialStatus` entries.

**Standalone mode** — The fingerprint list is used independently of any status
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

### Fingerprint List Credential

A Verifiable Credential of type `FingerprintListCredential` whose
`credentialSubject` is of type `FingerprintList` containing a `fingerprintData`
object:

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://w3id.org/vc-forgery-defense/v1rc1"
  ],
  "type": ["VerifiableCredential", "FingerprintListCredential"],
  "credentialSubject": {
    "type": "FingerprintList",
    "fingerprintData": {
      "fingerprintSeed": "26ea4078-968d-4d98-aba7-695610c0dfb6",
      "fingerprintLength": 64,
      "fingerprintCount": 100000,
      "encodedFingerprints": "u..."
    }
  }
}
```

#### `fingerprintData` properties

| Property               | Type    | Description                                           |
|------------------------|---------|-------------------------------------------------------|
| `fingerprintSeed`      | string  | UUID v4 used as the hash salt                         |
| `fingerprintLength`    | integer | Bits per fingerprint (default: 64, minimum: 32)       |
| `fingerprintCount`     | integer | Number of fingerprints in the list                    |
| `encodedFingerprints`  | string  | Multibase-base64url packed bit array (prefix `u`)     |

> **Note:** The JSON term `fingerprintLength` maps to the IRI `fl:fingerprintBits`
> in the v1rc1 context. A future version may align the term name with its IRI.

### Fingerprint Entry (explicit mode)

An object placed in `credentialStatus` of a protected credential. The fingerprint
list credential URL is derived from the entry's `id` by stripping any fragment
identifier.

```json
{
  "id": "https://issuer.example/fingerprints/1#94567",
  "type": "FingerprintListEntry",
  "fingerprintIndex": 94567
}
```

| Property           | Type    | Description                                            |
|--------------------|---------|--------------------------------------------------------|
| `type`             | string  | `"FingerprintListEntry"`                                   |
| `id`               | URL     | Entry URL; base URL (no fragment) is the list cred URL |
| `fingerprintIndex` | integer | 1-based position in the fingerprint list               |

## Security Properties

- **False positive rate**: 2<sup>-b</sup> where *b* is `fingerprintLength`
  (≈ 5.4 × 10<sup>-20</sup> at the 64-bit default)
- **Key compromise resilience**: Fingerprints require both the signing key and
  the seed; compromise of the signing key alone is insufficient to forge them
- **Quantum resilience**: The fingerprint list credential MAY be signed with a
  post-quantum scheme, providing continued assurance after a quantum break of
  the conventional signing key

## Context URL

```
https://w3id.org/vc-forgery-defense/v1rc1
```

Namespace prefix `fl`: `https://w3id.org/vc-forgery-defense/v1rc1#`

## Related Specifications

- [Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/)
- [Verifiable Credential Bitstring Status List](https://www.w3.org/TR/vc-bitstring-status-list/)
- [Verifiable Credential Data Integrity](https://www.w3.org/TR/vc-data-integrity/)

## Contributing

Issues and pull requests are welcome. Please file issues for errors or ambiguities
in the specification text, missing security or privacy considerations, or proposed
changes to the data model or algorithms.

## License

TODO: add license
