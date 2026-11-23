# The Mandate Format

**Version 0.1.0. Normative.** The mandate (ZT-004) is the artifact that carries delegated authority. This document specifies its fields, constraint vocabulary, chain linkage, verification algorithm, and revocation. The normative machine-readable reference is [`schemas/mandate.schema.json`](../schemas/mandate.schema.json). The reference implementation and test vectors land in `ztaf-mandate` (Wave 3).

## 1. Design commitments

- **Authority-first:** the mandate governs decisions, not resource access. Access tokens may carry it; they never replace it (founding paper, misconception ladder).
- **Offline-verifiable attenuation:** verification needs only public keys and the chain itself — no issuer round-trip (MAN-5). The semantics descend from macaroon-style contextual caveats (NDSS 2014) and their shipping descendant, Biscuit.
- **Standards-adjacent, not standards-duplicating:** where OAuth carries the chain on the wire, the mandate maps to existing claims (§6); the mandate remains the authority record of which those claims are a projection.

## 2. Fields

| Field | Req | Meaning |
|---|---|---|
| `zt_mandate_version` | ✔ | Format version (`0.1.0`). |
| `mandate_id` | ✔ | Globally unique identifier (`ZT-MND-…`). |
| `mandate_version` | ✔ | Integer version of this mandate; re-minting increments. |
| `issuer` | ✔ | The issuing principal (human or organisational role). Minting is issuer-only (MAN-7, IDE-2). |
| `issuer_key_id` | ✔ | Key identifier for the issuer's signature. |
| `subject` | ✔ | The agent or agent-class authorised to hold the mandate. |
| `parent` | ✔* | Chain link: `{parent mandate_id, parent mandate_hash}`. Present on every mandate except a chain root; a root's `originator` names the accountable human or organisational principal. |
| `originator` | ✔* | Required on chain roots; SHOULD be present on all mandates as the chain's apex of accountability. |
| `outcomes` | ✔ | One or more intended-outcome statements — what success looks like, in operator terms. |
| `constraints` | ✔ | One or more constraint objects (§3). |
| `authorization_details` | — | RFC 9396 objects carrying transaction-scope constraints when used (MAN-3). |
| `escalation` | ✔ | The boundary beyond which the agent must escalate: `{threshold, channel}` (AUT-5). |
| `validity` | ✔ | `{not_before, not_after}` — contained in the parent's window (MAN-4). |
| `required_grade` | ✔ | Minimum Tough Grade the decision classes under this mandate demand (AUT-3, ASM-2). |
| `revocation` | ✔ | `{method, endpoint}` — how revocation state is checked (§5). |

The whole structure is signed by the issuer (Ed25519 or COSE Sign1). The canonical hash of a mandate instance is the hash referenced by children and by decision records (MAN-8).

## 3. Constraint vocabulary (registered, v0.1)

Constraint objects are `{type, value}`. The registered types:

| Type | Value |
|---|---|
| `outcome-scope` | The decision classes or outcome statements in scope. |
| `resource-scope` | Tools, services, or data sources reachable under the mandate. |
| `data-class` | Data sensitivity classes the mandate may touch. |
| `egress-destination` | Declared network destinations (CON-2). |
| `budget` | Cumulative quantitative cap (count, amount, currency) enforced across the mandate's lifetime (AUT-6). |
| `rate-cap` | Maximum actions per window. |
| `temporal-window` | Additional time bounds beyond `validity`. |
| `parameter-bound` | Bounds on action parameters (amounts, targets, file paths). |

New types are added by change request. A verifier MUST reject a mandate whose constraint types it does not recognise (fail closed, ENF-3).

### 3a. Constraint comparison rules (registered, v0.1)

MAN-4 requires every child constraint to be implied by the parent's. The registered meaning of "implied" (⊑: child is at least as strict as parent):

| Type | Value shape | C ⊑ P holds when | Parent lacks the type |
|---|---|---|---|
| `outcome-scope`, `resource-scope`, `data-class`, `egress-destination` | array of strings | set(C) ⊆ set(P) | permitted refinement — child MAY add it |
| `budget` | `{unit, amount}` | same `unit` and C.amount ≤ P.amount | permitted refinement |
| `rate-cap` | `{window, max_actions}` | same `window` and C.max_actions ≤ P.max_actions; child MAY add new windows | permitted refinement |
| `temporal-window` | `{not_before?, not_after?}` | C.not_before ≥ P.not_before (both present) and C.not_after ≤ P.not_after (both present) | permitted refinement |
| `parameter-bound` | `{field, op, bound}`; ops: `max` (numeric, ≤), `min` (numeric, ≥), `set` (array, subset) | same `field` and same `op`, and the bound comparison holds; child MAY add new field/op pairs | — |

Violation rules: a constraint **type present in the parent but absent from the child** is an attenuation violation on that axis; a same-type comparison that fails is an attenuation violation. Grades order TG-0 < TG-1 < TG-2 < TG-3 < TG-4; the child's `required_grade` MUST be ≥ the parent's (MAN-4). Validity containment: child's `not_before` ≥ parent's, child's `not_after` ≤ parent's.

## 4. Chain verification algorithm

Given a mandate chain M₁ (root) → … → Mₙ (held by the acting agent), the verifier:

1. Checks every signature against the issuer's public key (retrieved via `issuer_key_id`).
2. Checks every `validity` window against verification time, and containment of each child's window in its parent's (MAN-4).
3. Checks attenuation at every link: every child constraint is implied by a parent constraint; the child's `required_grade` ≥ the parent's (MAN-4).
4. Checks each `parent.mandate_hash` against the recomputed canonical hash of the parent instance (chain integrity).
5. Checks revocation status for every link (§5) — the only step that may require network access; caching windows are a deployment profile concern and MUST be bounded.
6. Evaluates the subject binding: the held mandate's subject matches the task identity presented (IDE-1).

Any failure denies (ENF-3). Verification succeeds only for the whole chain.

## 5. Revocation

Revocation state is checked per link before each action (SEC-7). Registered methods: `status-list` (a signed, versioned revocation status structure the verifier fetches and caches within bounded windows) and `registry-query` (a registry lookup at decision time). Revoking a mandate invalidates all descendants (MAN-6): the status structure covers the subtree by chain position.

## 6. Protocol alignment (informative)

- **OAuth 2.0 Token Exchange (RFC 8693):** the `act` claim corresponds to the current chain link; `may_act` to the permitted next attenuation. A mandate chain MAY be projected into a token exchange flow; the mandate remains the authority record.
- **OAuth Identity and Authorization Chaining (draft-ietf-oauth-identity-chaining):** cross-domain carrying of the chain aligns with its subject-mapping and downscoping model.
- **IETF Transaction Tokens for Agents (draft-araut-oauth-transaction-tokens-for-agents):** the `agentic_ctx` claims (`proximate_agent`, `originator`, `chain_metadata`, `hop_count`) are a projection of mandate-chain state; `min_assurance_level` corresponds to `required_grade`. Zero-TAF feeds requirements to that draft rather than forking it (ADR-ZTAF-0004).
- **Biscuit / macaroons:** attenuation-by-construction; a mandate chain MAY be implemented with caveat-style tokens where the PEP supports offline caveat checking. The decision-record binding (MAN-8) remains mandatory either way.
