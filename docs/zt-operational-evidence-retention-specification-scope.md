# Operational Evidence Retention and Storage Adapter Conformance

**CR-ZTAF-026.** This profile operationalises ZT-NM-EVD-12. It defines evidence required to substantiate a deployment's retention and recovery claims; it does not prescribe a storage vendor or itself provide a durable service.

## Required operational evidence

A deployment claiming operational retention conformance MUST demonstrate:

1. **Immutable write:** provider evidence proves that the exact package hash is stored at a stable object reference under the declared immutable/WORM retention mode and expiry.
2. **Primary read-back:** the retained object is read back from that exact object version and its bytes and canonical package hash match the submitted package.
3. **Replica recovery:** every replica included in the declared minimum replica set is read directly and independently reproduces the exact package bytes/hash. Provider receipts bind each replica to the parent object and package hash.
4. **Independent latest checkpoint:** the latest checkpoint is retrieved from a source outside the storage provider's rollback domain. Its provider-authenticated receipt binds the checkpoint scope, exact package hash and sequence. A stale checkpoint or a checkpoint supplied only by the storage adapter is insufficient.
5. **Independent verification:** provider-specific verifiers validate receipt authenticity and all required bindings. Missing verifier configuration, failed signatures, wrong scope, mismatched hashes, missing replicas or read failures MUST fail closed.

## Deployment profile declarations

The deployment MUST declare the provider identities and trust policies, object immutability mode, retention expiry, minimum replica count and failure domains, checkpoint provider and scope, access/key recovery controls, and the operational availability/recovery objectives it claims. The clause does not infer trusted time from a caller's clock or an adapter's timestamp field.

## Reference implementation boundary

The evidence-plane reference implementation supplies provider protocols, an orchestration runner and independently re-verifiable operation records. It does not include production provider SDKs, credentials, object-store deployment, geographic replication, trusted timestamping or a transparency-service client. In-memory test doubles demonstrate contract behavior only and MUST NOT be represented as production provider conformance.
