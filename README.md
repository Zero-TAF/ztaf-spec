# ztaf-spec

The normative specification of the Zero-Trust Agent Framework: the eight trust dimensions and their clauses (`ZT-NM`), the trust clauses (`ZT-SEC`), the conformance clauses (`ZT-CC`), the mandate-chain format with its schema, the decision-record schema, and the Tough Grades semantics.

| Field | Value |
|---|---|
| Authority | Normative — the single source of Zero-TAF clause text |
| Tier | T2 (normative) |
| Wave | W2 |
| Version | 0.1.0 |
| Status | Active |
| Licence | MIT |

## What this repository owns

- `docs/zt-normative-model-specification-scope.md` — the clause conventions, the eight trust dimensions, and the `ZT-NM-<AREA>-n` clauses; the component-coverage table.
- `docs/zt-normative-trust-clauses-specification-scope.md` — the `ZT-SEC-n` trust clauses: the hard rules every conforming deployment satisfies.
- `docs/zt-conformance-clauses-specification-scope.md` — the `ZT-CC-n` conformance clauses and what profiles check.
- `docs/zt-mandate-format-specification-scope.md` — the mandate artifact: fields, constraint vocabulary, chain linkage, verification algorithm, revocation, protocol alignment.
- `docs/zt-decision-record-specification-scope.md` — the decision record: fields, hash chain, transparency anchoring.
- `docs/zt-tough-grades-specification-scope.md` — TG-0..TG-4: evidence requirements per grade, the grade-sufficiency rule, demotion.
- `schemas/mandate.schema.json`, `schemas/decision-record.schema.json` — normative machine-readable references (JSON Schema draft 2020-12).

## What this repository does not own

- The definition and glossary — [ztaf-foundations](https://github.com/Zero-TAF/ztaf-foundations). Clause text cites `ZT-0xx` concepts; it does not redefine them.
- The architecture that realises the clauses — [ztaf-architecture](https://github.com/Zero-TAF/ztaf-architecture).
- Conformance profiles, fixtures, and certification — `ztaf-conformance` (Wave 5). Clause identifiers here are the normative references those profiles cite.
- The mandate reference implementation and test vectors — `ztaf-mandate` (Wave 3).

## Clause conventions

Clauses use MUST, MUST NOT, SHOULD, MAY in the sense of RFC 2119. Identifier scheme per ADR-ZTAF-0003: `ZT-NM-<AREA>-n` (normative model), `ZT-SEC-n` (trust clauses), `ZT-CC-n` (conformance), `ZT-ARC-n` (architecture, owned by `ztaf-architecture`). Identifiers are never reused; superseded clauses are retired, not renumbered.

## Status

Version 0.1.0 — first normative release, landed by CR-ZTAF-002. The clause set is complete at the level of the nine components; deployment-grade detail (profiles, per-industry constraint vocabularies) accumulates through change requests.
