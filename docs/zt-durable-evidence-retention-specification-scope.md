# Durable Evidence Retention and Recovery Profile

**CR-ZTAF-025.** This profile defines the minimum assurance contract for retaining and recovering Zero-TAF evidence-plane exports. It supplements ZT-NM-EVD-1..11; it does not change decision authority, Tough Grades, AVA scoring, or historical record identity.

## 1. Retention obligations

A deployment claiming durable evidence retention MUST retain, as immutable or equivalently tamper-resistant objects, the complete decision-record store export, AVA assessment registry export, signed-attestation registry export, issuer-trust configuration ledger export, and external anchor-receipt ledger export. Reassessment-signal exports MUST be retained when used by the deployment. Related manifests, schemas, verification metadata, and provider receipts MUST be retained with sufficient context to reproduce verification.

Retention MUST define an accountable owner, retention period, legal-hold and disposition process, access controls, encryption/key recovery arrangements, replication objectives, and availability monitoring. Retention and deletion controls MUST NOT silently rewrite or truncate a historical evidence chain. Any lawful disposition MUST be explicit, authorised, recorded, and reflected in subsequent assurance claims.

## 2. Immutable write and read-back

A storage adapter MUST expose a stable object reference and MUST enforce immutable retention for the declared retention period (for example, provider object-lock/WORM controls). A successful write response alone is insufficient. The adapter MUST read the object back from the retained location and verify its canonical content hash and the package's internal registry integrity before reporting retention success.

Where replication is claimed, the deployment MUST identify the replica set and independently verify that each required replica can return the same package hash. Replication metadata or provider status alone is not proof of recoverability.

The reference package format is storage-neutral. It does not claim that a local filesystem, a hash chain, or an in-memory registry provides immutable or durable storage.

## 3. Recovery and independent checkpoints

Recovery MUST verify the package hash, each included artifact hash, and each artifact's own integrity rules before making restored evidence available to audit or runtime consumers. A failed or incomplete recovery MUST fail closed for any operation that depends on the unavailable evidence.

To detect rollback or wholesale replacement, a verifier MUST compare the recovered package hash with the latest independently available checkpoint (for example, a transparency-service statement or separately protected checkpoint register). A self-consistent older package is still a valid historical snapshot; it MUST NOT be represented as the latest state when it differs from the independently supplied latest checkpoint. Local hash chains alone cannot establish freshness or prevent wholesale replacement.

A previously anchored registry manifest proves the identity of the registry exports it names. It does not automatically anchor later exports or the encompassing retention package. A new package checkpoint MUST be registered whenever the deployment claims a newer retained state.

## 4. Historical semantics and trust boundaries

Recovery MUST preserve original artifact bytes/fields and rooted identities. Restoring an old snapshot MUST NOT rewrite a historical decision, AVA, signed attestation, trust snapshot, or receipt. Later issuer revocation and AVA reassessment signals continue to govern current admission and continued-use evaluation; they do not invalidate historical integrity verification.

Caller-supplied creation, observation, backup, or restore times are assertions, not trusted time. Trusted time requires independent authenticated evidence under a declared provider policy. External anchoring does not replace durable retention.

## 5. Conformance evidence

A conforming recovery test MUST demonstrate: successful export and restore; exact hash preservation; rejection of altered or incomplete packages; rejection of an artifact whose internal registry integrity fails; rejection of an older package when the independently supplied latest checkpoint differs; and failure when a required evidence artifact is unavailable.

The reference implementation is a deterministic package builder and verifier. It does not implement a production object-store adapter, object lock, replication, trusted timestamping, checkpoint service, encryption/key custody, or monitoring. Those remain deployment responsibilities.
