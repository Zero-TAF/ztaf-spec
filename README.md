# ztaf-spec

The normative specification of the Zero-Trust Agent Framework: the eight trust dimensions and their clauses (`ZT-NM`), the trust clauses (`ZT-SEC`), the conformance clauses (`ZT-CC`), the mandate-chain format with its schema, the decision-record schema, the Agentic Vulnerability Assessment (AVA) schema, historical issuer-trust binding for AVA provenance, and the Tough Grades semantics.

| Field | Value |
|---|---|
| Authority | Normative — the single source of Zero-TAF clause text and normative artifact schemas |
| Tier | T2 (normative) |
| Wave | W2 |
| Version | 0.1.0 |
| Status | Active |
| Licence | MIT |

## What this repository owns

- `docs/zt-normative-model-specification-scope.md` — clause conventions, eight trust dimensions, `ZT-NM-<AREA>-n` clauses, and component coverage.
- `docs/zt-normative-trust-clauses-specification-scope.md` — `ZT-SEC-n` hard rules for conforming deployments.
- `docs/zt-conformance-clauses-specification-scope.md` — `ZT-CC-n` conformance clauses and profile checks.
- `docs/zt-mandate-format-specification-scope.md` — mandate fields, constraints, chain linkage, verification, and revocation.
- `docs/zt-decision-record-specification-scope.md` — decision-record fields, hash chain, AVA and provenance references, historical issuer-trust binding, and transparency anchoring.
- `docs/zt-durable-evidence-retention-specification-scope.md` — immutable retention, read-back, replica recovery, independent checkpoints and historical evidence semantics (EVD-12).
- `docs/zt-ava-attestation-artifact-specification-scope.md` — immutable signed-envelope retention and independent historical-signature verification (EVD-10).
- `docs/zt-agentic-vulnerability-assessment-specification-scope.md` — AVA content, provenance, method preservation, lifecycle, currency, mitigation verification, and decision binding.
- `docs/zt-tough-grades-specification-scope.md` — TG-0..TG-4 evidence requirements, grade sufficiency, and demotion.
- `schemas/mandate.schema.json`, `schemas/decision-record.schema.json`, `schemas/agentic-vulnerability-assessment.schema.json` — normative machine-readable references (JSON Schema draft 2020-12).

## What this repository does not own

- The definition and glossary — [ztaf-foundations](https://github.com/Zero-TAF/ztaf-foundations). Clause text cites `ZT-0xx` concepts; it does not redefine them.
- The architecture that realises the clauses — [ztaf-architecture](https://github.com/Zero-TAF/ztaf-architecture).
- Evidence-plane intake, storage, lifecycle services, and reference implementation — [ztaf-evidence](https://github.com/Zero-TAF/ztaf-evidence).
- Conformance profiles, fixtures, and certification — `ztaf-conformance` (Wave 5). Clause identifiers here are the normative references those profiles cite.
- The mandate reference implementation and test vectors — `ztaf-mandate` (Wave 3).

## Clause conventions

Clauses use MUST, MUST NOT, SHOULD, MAY in the sense of RFC 2119. Identifier scheme per ADR-ZTAF-0003: `ZT-NM-<AREA>-n` (normative model), `ZT-SEC-n` (trust clauses), `ZT-CC-n` (conformance), `ZT-ARC-n` (architecture, owned by `ztaf-architecture`). Identifiers are never reused; superseded clauses are retired, not renumbered.

## Status

Version 0.1.0 — first normative release, landed by CR-ZTAF-002. CR-ZTAF-012 extends the specification with vulnerability-assessment semantics and AVA evidence binding. CR-ZTAF-021 adds optional historical issuer-trust binding for signed AVA provenance. CR-ZTAF-023 specifies separate immutable retention of signed attestation envelopes and independent historical-signature verification. CR-ZTAF-024 specifies external anchoring of canonical AVA, attestation and issuer-trust registry manifests, with provider-verified receipts and explicit trusted-time boundaries. CR-ZTAF-025 specifies durable evidence retention, read-back verification, recovery integrity and independently checkpointed rollback detection. CR-ZTAF-026 specifies operational storage-adapter conformance, provider receipt verification, direct replica recovery and independent latest-checkpoint evidence. CR-ZTAF-025 specifies durable evidence retention, read-back verification, recovery integrity and independently checkpointed rollback detection. These changes do not implement or alter OWASP AIVSS scoring.
