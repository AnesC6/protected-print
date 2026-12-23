# Proposed .pjob Container Format

**Status: draft concept only.** This document is not a stable specification and no parser or writer is implemented.

## Goals

- one portable file that can be shared through ordinary file-transfer tools;
- versioned and extensible structure;
- authenticated encryption of the G-code payload;
- signed authorization metadata;
- strict parsing and bounded resource use;
- no plaintext decryption key stored in the package.

## Conceptual contents

A future package may contain:

- fixed magic identifier and format version;
- bounded metadata section;
- encrypted payload section;
- authenticated-encryption nonce and tag (or a construction-specific equivalent);
- signed creator/license metadata;
- signature algorithm and key identifier;
- optional compatibility hints.

Metadata should be minimized because unencrypted fields may reveal creator identity, job names, printer model, or other information. Geometry previews should be disabled by default because they may reveal the design.

## Cryptographic building blocks

Potential building blocks for review:

- authenticated encryption, for example AES-256-GCM;
- digital signatures, for example Ed25519;
- password-based key derivation, for example Argon2id;
- an explicit key-wrapping or key-delivery mechanism.

These are candidates, not a finalized protocol. Do not implement a format by simply concatenating these primitives without a complete design for key derivation, nonce uniqueness, authentication boundaries, signature coverage, key rotation, and error handling.

## Versioning and parsing

The eventual format should:

- reject unknown mandatory features;
- reject truncated, oversized, duplicate, or inconsistent sections;
- define maximum metadata and payload sizes;
- authenticate all security-relevant metadata;
- define canonical serialization for signed data;
- permit future format versions without ambiguous parsing;
- avoid unsafe deserialization formats.

## Key questions before implementation

1. How is the payload key created and delivered to an authorized recipient?
2. How does password authentication relate to recipient identity and key wrapping?
3. Which metadata is signed, and in what canonical byte representation?
4. How are signing keys identified, rotated, revoked, and trusted offline?
5. How are permit identifiers bound to a specific package and recipient?
6. How can a reader safely process large payloads in authenticated chunks?
7. What compatibility guarantees exist across format versions?

A format specification should be reviewed before the first implementation is treated as interoperable or secure.
