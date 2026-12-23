# Signed AVA Attestation Artifact Profile

**CR-ZTAF-023 reference profile.** This document specifies separate retention of the complete signed assessor-attestation envelope so an independent auditor can reproduce signature verification without embedding the envelope in each decision record.

## Artifact identity

The artifact is the complete JSON attestation envelope, including its `signature` field. Its identifier is the canonical SHA-256 hash of the complete envelope using sorted object keys, compact separators, UTF-8 encoding, and no ASCII escaping:

`zt-sha256:<64 lowercase hexadecimal characters>`

This is the same hash carried as `attestation_hash` in the decision record's `ava_provenance` reference. The signature itself is verified over the canonical payload with the `signature` field excluded; the artifact hash covers the full envelope including the signature.

## Registry requirements

An attestation-artifact registry MUST:
- retain the complete envelope as an immutable artifact;
- reject malformed envelopes and duplicate artifact hashes;
- export artifacts in a deterministic, integrity-verifiable structure;
- verify each artifact hash and export head during import/audit;
- resolve an artifact only by its exact canonical hash;
- preserve the original envelope fields without rewriting signed content.

The registry is an evidence-retention mechanism. It does not establish assessor identity, issuer legitimacy, signature validity, AVA admissibility, current trust, authority, Tough Grade, or permit/deny outcomes.

## Independent verification

For a historical-trust-bound decision record, an independent auditor:
1. verifies the AVA registry export and resolves the exact `ava_id`/`ava_hash`;
2. verifies the trust-configuration ledger and resolves the exact `trust_configuration_hash`, `trust_snapshot_id`, and `trust_ledger_entry_hash`;
3. resolves exactly one signed envelope by `attestation_hash` from the attestation-artifact registry;
4. verifies that envelope's AVA, issuer, key and scope identities match the decision record;
5. re-verifies the Ed25519 signature using the public key in the recorded historical trust snapshot, including issuer, active-at-snapshot status, key validity interval and authorised scope;
6. reports a conformance failure for any missing, duplicate, altered, substituted or mismatched reference.

The auditor MUST use the historical trust snapshot recorded for the decision, not the current trust store. A later revocation does not invalidate the historical signature verification or rewrite the decision record. It does govern subsequent runtime admissions.

## Boundaries

The decision record retains the artifact hash, not the complete signed envelope. The artifact registry and trust ledger are separately supplied evidence exports. Registry integrity is not a trusted timestamp or external transparency anchor; deployments remain responsible for durable storage, access controls, authenticated intake, retention, independent anchoring and trusted time where required.