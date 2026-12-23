# The Decision Record

**Version 0.1.0. Normative.** The decision record (ZT-014) is the evidence atom of the framework: one record per decision (EVD-1), bound to the mandate that authorised it (MAN-8). The normative machine-readable reference is [`schemas/decision-record.schema.json`](../schemas/decision-record.schema.json).

## 1. Fields

| Field | Req | Meaning |
|---|---|---|
| `zt_record_version` | ✔ | Schema version (`0.1.0`). |
| `record_id` | ✔ | Unique identifier. |
| `timestamp` | ✔ | Decision time (UTC). |
| `task_identity` | ✔ | The task identity under which the action was proposed (IDE-1). |
| `mandate_id`, `mandate_hash` | ✔ | The verified mandate instance authorising this decision — the authority-to-evidence binding (MAN-8, SEC-8). |
| `decision_class` | ✔ | The class the action was evaluated under (AUT-1). |
| `action` | ✔ | The proposed action as evaluated: `{tool, operation, parameters_hash}` — parameters by hash, so sensitive payloads stay out of the record while remaining provable. |
| `rule_applied` | ✔ | Identifier of the policy rule that decided (ENF-7). |
| `decision` | ✔ | `permit` | `deny` | `escalate` | `approve` (approvals record the approver). |
| `approver` | — | Approver identity, required when `decision` is `approve` (OVR-4). |
| `required_grade`, `evidenced_grade` | ✔ | The class's minimum grade and the grade the deployment evidenced at decision time — the grade-sufficiency check made durable (ASM-2, SEC-13). |
| `evidence_bundle_hash` | — | Hash of the escalation evidence bundle when `decision` is `escalate` (OVR-1). |
| `vulnerability_assessments` | — | AVA references consulted by this evaluation. Required whenever one or more AVAs materially inform the decision (EVD-8, ENF-9). Each entry binds the AVA identifier and hash to the component references, assessment state and currency status considered at decision time. The full AVA is not embedded. |
| `ava_provenance` | — | Successful signed assessor-provenance verification references. Each entry binds the AVA ID/hash to the attestation-envelope hash, issuer/key identity, signature/trust/scope verification outcomes and assessment scope. Where historical trust binding is required, it additionally carries the trust-configuration fingerprint, snapshot ID, trust-ledger entry hash, observation assertion and `verified_under_recorded_trust` status (EVD-9). The signed envelope and trust-ledger export remain separately retained. The envelope MUST resolve by its exact attestation_hash from an integrity-verifiable attestation-artifact registry; for historical-trust-bound records, independent audit re-verifies the signature against the recorded trust snapshot and AVA snapshot (EVD-10). |
| `record_hash` | ✔ | Canonical hash of this record. |
| `previous_record_hash` | ✔ | Hash-chain link to the prior record in the store (EVD-2). |
| `transparency` | — | Anchoring receipt when registered with an independent transparency service (EVD-3; mandatory at TG-3+). |

## 2. The hash chain

Each record carries `previous_record_hash`, forming an append-only, tamper-evident sequence per evidence store (EVD-2, EVD-4). Corrections are new records referencing the record they correct; nothing is edited or deleted (EVD-4). An evidence write that fails fails the action closed (EVD-6, ENF-3) — an unrecorded decision is an unauthorised decision.

## 3. Vulnerability-assessment references

When an AVA materially informs an evaluation, the record MUST include its `ava_id`, `ava_hash`, affected component references, assessment state, and currency status. These fields capture the assessment snapshot actually considered. If no AVA is consulted, the field MAY be omitted. A record MUST NOT point only to a mutable "latest assessment" alias.

The record binds the AVA by content hash, not by copying its full payload. The referenced AVA remains independently retained and verifiable in the evidence plane. Later supersession, withdrawal or reassessment MUST NOT alter the record's historical meaning.

## 4. Historical issuer-trust binding

Where operator policy requires historical trust binding, a successful AVA provenance reference MUST identify the exact trust configuration used at admission. The record carries the canonical trust-configuration fingerprint, stable snapshot ID, hash of the containing ledger entry, and the ledger's observation assertion. The referenced snapshot MUST be resolvable in an independently supplied, integrity-verified trust-ledger export. The observation assertion is not a trusted timestamp unless independently timestamped.

A later key revocation or trust-store change MUST NOT rewrite the historical decision record or break its rooted identity. Current trust governs subsequent runtime admission; historical audit verifies the trust snapshot recorded at the earlier decision. Historical verification is not a declaration that the key remains trusted now. The record stores the attestation-envelope hash and verification outcomes; the signed envelope remains a separately retained evidence artifact if signature re-verification is required.

## 5. Provenance alignment (informative)

Records SHOULD map to W3C PROV relations (EVD-7): the decision is an Activity; the agent, the approver, and the issuer are Agents; the mandate is an Entity with `wasAttributedTo` the issuer; `actedOnBehalfOf` expresses the delegation the mandate chain encodes. AVA references MAY be represented as Entities used by the decision Activity. This keeps decision provenance interoperable with existing provenance tooling without weakening the record's own integrity model.

## 6. Transparency anchoring (TG-3+)

For grades TG-3 and above, records (or their Merkle roots, batched) are registered as Signed Statements with an independent transparency service in the style of the IETF SCITT architecture (RFC 9943): the service returns verifiable transparency receipts, carried in `transparency`. Receipts make the record set checkable by parties who do not trust the operator (EVD-3, SEC-14). Anchoring below TG-3 is optional. Loss of the anchor drops the affected classes to TG-2 by operation of the grade-sufficiency rule (grades document §3).
