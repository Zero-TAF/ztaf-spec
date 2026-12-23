# The Normative Model — Eight Trust Dimensions (ZT-NM)

**Version 0.1.0. Normative.** Conventions: RFC 2119; identifiers `ZT-NM-<AREA>-n` per ADR-ZTAF-0003; concepts cited by their `ZT-0xx` glossary identifiers in [ztaf-foundations](https://github.com/Zero-TAF/ztaf-foundations/blob/main/docs/zt-glossary.md).

The normative model is stated as eight trust dimensions. Together they carry the nine components of the framework (founding paper §4); the binding of per-decision authority, evidence, and assurance grade is expressed by ASM-2 and SEC-13, enforced at the decision point.

## Area register

The area register is fixed by this specification: **IDE** identity · **MAN** mandate · **AUT** authority · **ENF** enforcement · **CON** containment · **OVR** oversight · **EVD** evidence · **ASM** assurance. New areas are added by change request; identifiers are never reused.

---

## IDE — Identity

Carries component C1 (agent identity) and the identity face of C3 (zero standing privilege). Concepts: ZT-007 task identity, ZT-008 standing privilege.

| ID | Clause |
|---|---|
| ZT-NM-IDE-1 | Every acting agent SHALL hold a **task identity** (ZT-007) minted for the task under execution, bound to exactly one mandate instance. An action executed without a task identity bound to a verified mandate has no authority. |
| ZT-NM-IDE-2 | Task identity SHALL be minted by an issuer architecturally separated from the agent's reasoning process. The issuer MAY be the decision point or a service it calls; it MUST NOT be the agent runtime. |
| ZT-NM-IDE-3 | A task identity MUST NOT persist beyond its task. Relying systems MUST reject a task identity whose mandate has expired or been revoked, and MUST reject reuse of a task identity across tasks. |
| ZT-NM-IDE-4 | **Zero standing privilege.** No credential usable for a decision class SHALL persist beyond the action or task it was issued for. Long-lived secrets MUST be held by a broker outside the agent runtime and released per action. |
| ZT-NM-IDE-5 | Identity minting and credential release SHALL be recorded in the evidence plane (EVD-1). |
| ZT-NM-IDE-6 | The agent runtime MUST NOT be able to mint, extend, renew, or re-mint its own task identity, or influence the minting decision. |

## MAN — Mandate

Carries component C2 (delegation chain with signed mandate). Concepts: ZT-004 mandate, ZT-005 mandate chain, ZT-006 attenuation. The format is specified in the [mandate format document](zt-mandate-format-specification-scope.md).

| ID | Clause |
|---|---|
| ZT-NM-MAN-1 | Delegated authority exists only as a **signed mandate** (ZT-004). There is no implicit authority: an action whose authority cannot be traced to a verified mandate chain is unauthorised. |
| ZT-NM-MAN-2 | A mandate SHALL carry, at minimum: identifier; version; issuer; subject; chain link (parent mandate reference and hash, absent only at a chain root); intended outcomes; constraints; escalation threshold; validity window; required minimum grade; revocation method. The JSON Schema is the normative field reference. |
| ZT-NM-MAN-3 | Constraints SHALL be expressed in the registered constraint vocabulary (mandate format document §3). Rich Authorization Requests (RFC 9396) `authorization_details` objects MAY carry transaction-scope constraints. |
| ZT-NM-MAN-4 | **Attenuation.** A child mandate's authority MUST be strictly within its parent's: every constraint of the child is implied by a constraint of the parent, the child's validity window is contained in the parent's, and the child's required grade is greater than or equal to the parent's. A chain verifier MUST reject a non-attenuating link. |
| ZT-NM-MAN-5 | Chain verification MUST be performable offline against public keys. The verifier MUST check: every signature; every validity window; attenuation at every link (MAN-4); and revocation status at every link. |
| ZT-NM-MAN-6 | Revocation MUST propagate down-chain: revoking a mandate invalidates all mandates descended from it. Revocation state MUST be checkable by the decision point before each action. |
| ZT-NM-MAN-7 | The acting agent MUST NOT be able to modify, extend, re-sign, or re-delegate a mandate beyond its own constraints. Minting is an issuer-only operation (IDE-2). |
| ZT-NM-MAN-8 | A mandate SHALL be bound to the decision records it authorised: every decision record carries the mandate identifier and the hash of the verified mandate instance (EVD-2). |

## AUT — Authority

Carries the decision-rights content of C2 and the bridge into runtime enforcement. Concepts: ZT-002 decision, ZT-003 delegated authority, ZT-017 Tough Grade.

| ID | Clause |
|---|---|
| ZT-NM-AUT-1 | Every action executes under a declared **decision class**. Decision classes are enumerated by the operator before deployment. An action that matches no decision class has no authority and MUST be denied or escalated. |
| ZT-NM-AUT-2 | Each decision class SHALL carry an authority assignment scored on the five risk axes: reversibility; blast radius; data sensitivity; regulatory exposure; confidence in the observed evidence. The axes are inherited from the AOP programme's ADR-0006 and normative for Zero-TAF. |
| ZT-NM-AUT-3 | The five-axis score determines the **minimum Tough Grade** required for the decision class (grades document §2). The axis-to-grade mapping is SHOULD-level until a conformance profile fixes it for a deployment family. |
| ZT-NM-AUT-4 | The agent MUST NOT be able to alter its decision class, its authority assignment, its required grade, or its mandate at runtime. All four are operator- and issuer-controlled configuration. |
| ZT-NM-AUT-5 | Authority beyond a decision class boundary SHALL trigger escalation (ZT-018) at the threshold stated in the mandate. |
| ZT-NM-AUT-6 | **Cumulative authority.** Mandates SHALL bound cumulative effect, not only per-action effect: budgets, caps, and rate limits stated as constraints (MAN-3) are enforced by the decision point across the mandate's lifetime. |

## ENF — Enforcement

Carries components C4 (decision point outside the model) and C5 (per-action enforcement), and the enforcement face of C3. Concepts: ZT-009 decision point, ZT-010 per-action enforcement.

| ID | Clause |
|---|---|
| ZT-NM-ENF-1 | The decision point SHALL be architecturally separated from the model context. The agent MUST NOT be able to influence the outcome of the check that governs it: policy inputs MUST NOT include model-generated content as authority, and the decision point MUST NOT be reachable by prompting. |
| ZT-NM-ENF-2 | **Per-action enforcement.** Every action SHALL be evaluated against the mandate and the decision class before execution. No action executes without a permit from the decision point. |
| ZT-NM-ENF-3 | **Fail closed.** Enforcement MUST deny when: no mandate is present or the chain fails verification; the decision class is unresolvable; the policy engine errors; the grade-sufficiency check fails (ASM-2); or the evidence write fails (EVD-6). |
| ZT-NM-ENF-4 | **Determinism.** Identical inputs (mandate instance, action, policy state) SHALL yield identical decisions. Policy evaluation MUST NOT depend on stochastic or model-supplied judgment. |
| ZT-NM-ENF-5 | Credentials for an action SHALL be issued after authorisation, scoped to that action class, and single-use or short-lived. Pre-authorised or pre-scoped credentials violate IDE-4. |
| ZT-NM-ENF-6 | Decision-point policy and configuration are operator-controlled. The agent MUST NOT have write access to decision-point policy, configuration, or grade registers. |
| ZT-NM-ENF-7 | The decision point SHALL record every evaluation — permit, deny, and escalate — to the evidence plane, including the rule applied. |
| ZT-NM-ENF-8 | **Shadow mode.** A deployment MAY run observe-only. A shadow-mode deployment MUST be marked as such in its grade register (ASM-2), and MUST NOT be reported as enforced. Shadow mode cannot satisfy a grade above TG-1. |
| ZT-NM-ENF-9 | Where operator policy requires vulnerability-assessment evidence for an action, the decision point MUST resolve the AVA against the exact affected component identity and version and evaluate its assessment state, currency, provenance and required mitigation verification. Missing, unresolvable, stale, superseded, withdrawn, incomplete, provisional or misbound evidence MUST produce the configured fail-closed disposition; it MUST NOT be interpreted as low exposure. The decision record MUST bind every AVA materially consulted by reference and content hash (EVD-8). |

## CON — Containment

Carries component C6 (capability containment). Concepts: ZT-011 capability containment. This dimension has no counterpart in the NIST agent tenets; it is a Zero-TAF construct.

| ID | Clause |
|---|---|
| ZT-NM-CON-1 | **Declared capabilities.** The agent's reachable capabilities — tools, data sources, destinations, side-effecting operations — SHALL be enumerated and declared to the decision point. Undeclared capabilities are unreachable: deny by default. |
| ZT-NM-CON-2 | **Declared egress.** Network egress is deny-by-default with declared destinations per decision class. |
| ZT-NM-CON-3 | Containment SHALL be enforced by mechanisms outside the model context — sandbox, network policy, broker, filesystem boundary — never by instruction to the model. |
| ZT-NM-CON-4 | **Capability provenance.** Loadable capabilities SHALL resolve through a registry that verifies provenance (publisher identity, integrity, version pinning). Unregistered or unverifiable capabilities MUST NOT be loadable. |
| ZT-NM-CON-5 | **Data-flow containment.** Data originating from untrusted sources SHALL be marked, and marked data MUST NOT flow to sensitive sinks unless a policy permits the flow for the decision class. |
| ZT-NM-CON-6 | **Containment is model-independent.** Containment MUST hold under full model compromise — including when the model is wholly directed by injected instructions. Containment that fails when the model misbehaves is not containment. |

## OVR — Oversight

Carries component C7 (oversight with usable evidence). Concepts: ZT-012 oversight, ZT-013 evidence bundle, ZT-018 escalation.

| ID | Clause |
|---|---|
| ZT-NM-OVR-1 | Escalation at the mandate's threshold SHALL transfer the decision to a human carrying a **complete evidence bundle** (ZT-013): context, matched rule, proposed action, options, and provenance. |
| ZT-NM-OVR-2 | The approver rules on the case, not on a prompt. The bundle MUST be sufficient to decide without access to the model or the agent runtime. |
| ZT-NM-OVR-3 | The evidence bundle SHALL be assembled by the oversight path outside the model context. The agent MUST NOT be able to fabricate, alter, or narrate the bundle. |
| ZT-NM-OVR-4 | Approval decisions SHALL be recorded as decision records carrying the approver identity (EVD-1). |
| ZT-NM-OVR-5 | **Approval paths are agent-unreachable.** An approval surface the agent can narrate, influence, or present on its own behalf is not oversight and MUST NOT be relied on. |
| ZT-NM-OVR-6 | Oversight quality SHALL be measurable per decision class: escalation precision and false-block rate tracked and fed to behavioural verification (ASM-4). |

## EVD — Evidence

Carries component C9 (independent append-only evidence). Concepts: ZT-014 decision record, ZT-015 independent evidence. Format specified in the [decision-record document](zt-decision-record-specification-scope.md).

| ID | Clause |
|---|---|
| ZT-NM-EVD-1 | Every decision — permit, deny, escalate, approve — SHALL produce a decision record conforming to the normative schema. |
| ZT-NM-EVD-2 | Decision records are **append-only and tamper-evident**: hash-chained, each record binding the mandate hash, the task identity, and the rule applied. |
| ZT-NM-EVD-3 | **Independent verifiability.** Records SHALL be exportable and checkable by parties who do not trust the operator. For grades TG-3 and above, records SHALL be anchored to an independent transparency service (transparency document §4); anchoring is OPTIONAL below TG-3. |
| ZT-NM-EVD-4 | Records MUST NOT be mutable or deletable by the agent, the operator, or the decision point in normal operation. A correction is an appended correction that references the record it corrects. |
| ZT-NM-EVD-5 | Retention and erasure are profile concerns: a deployment profile MAY define erasure handling (for example, cryptographic abstraction of personal data in records), but MUST NOT weaken append-only integrity (EVD-2) or independent verifiability (EVD-3) for the record set as a whole. |
| ZT-NM-EVD-6 | Evidence emission is part of the enforcement loop: an evidence-write failure MUST fail the action closed (ENF-3). An action that cannot be evidenced does not execute. |
| ZT-NM-EVD-7 | Decision records SHOULD use W3C PROV-compatible relations (activity, agent, derivation) so that decision provenance interoperates with existing provenance tooling. |
| ZT-NM-EVD-8 | When one or more AVAs materially inform an action evaluation, its decision record MUST bind each AVA by stable identifier and canonical artifact hash and record the affected component references, assessment state, and currency status considered at decision time. The full AVA payload MUST remain a separately retained evidence artifact; later supersession or withdrawal MUST NOT rewrite the historical decision record. |
| ZT-NM-EVD-9 | Where operator policy requires historical trust binding for signed AVA provenance, each decision record admitting an AVA under that requirement MUST bind the exact issuer-trust configuration used for signature verification by its canonical fingerprint, stable trust-snapshot identifier, and hash of the containing trust-ledger entry. The snapshot MUST remain independently resolvable from an integrity-verifiable trust-ledger export. Later revocation or trust-configuration changes MUST NOT rewrite the historical decision record or its rooted identity; they govern subsequent admission and trigger reassessment of continued use. A ledger observation time MUST NOT be represented as independently trusted time unless supported by a trusted timestamping mechanism. |
| ZT-NM-EVD-10 | Where a decision record carries signed AVA provenance, the complete signed attestation envelope MUST be retained as a separate immutable evidence artifact, identified by the canonical hash recorded in ava_provenance. A conforming evidence registry MUST provide integrity-verifiable export and exact hash resolution. For records with historical trust binding, independent audit MUST re-verify the envelope signature against the exact historical issuer-trust snapshot and the exact AVA snapshot; it MUST NOT substitute current trust for historical trust. Missing, ambiguous, altered, or mismatched artifacts MUST fail the audit. The signed envelope MUST NOT be embedded in the decision record solely to satisfy this clause. |
| ZT-NM-EVD-11 | Evidence registries used to substantiate independent verifiability SHALL be exportable as canonical, integrity-verifiable artifacts. A deployment claiming external anchoring for AVA, signed-attestation, or issuer-trust evidence MUST create a canonical manifest binding the exact registry-export hashes and counts, and register that manifest with a transparency service independent of the operator. The returned receipt MUST be retained separately and MUST be validated by a provider-specific verifier before being represented as verified. A timestamp MAY be treated as trusted only to the extent that the receipt verifier validates the service's authenticated time assertion under a declared policy; caller-supplied creation or observation times MUST NOT be treated as trusted time. External anchoring does not replace durable local retention, registry integrity verification, or the decision-record evidence chain. |
| ZT-NM-EVD-12 | Deployments claiming durable evidence retention MUST retain immutable or equivalently tamper-resistant exports of the decision-record store, AVA assessment registry, signed-attestation registry, issuer-trust configuration ledger, and external anchor-receipt ledger. Recovery MUST verify the retention-package hash, each artifact hash, and each artifact's internal integrity before use. A recovered package MUST be compared with the latest independently available checkpoint to detect rollback or replacement; a self-consistent older package MUST NOT be represented as current. Immutable retention, read-back verification, replication and recovery controls MUST be evidenced by the storage adapter. Caller-supplied backup or restore times are not trusted time. Durable retention does not alter historical artifact identity or replace external anchoring. |

## ASM — Assurance

Carries component C8 (behavioural verification) and the grade machinery (ZT-017). This dimension carries the framework's central claim: the binding of authority, evidence, and grade at runtime. Grade definitions are in the [Tough Grades document](zt-tough-grades-specification-scope.md).

| ID | Clause |
|---|---|
| ZT-NM-ASM-1 | Tough Grades attach to mandates and decision classes — never to a model, a vendor, a product, or a management system. |
| ZT-NM-ASM-2 | **Grade sufficiency.** The decision point SHALL hold a grade register: the grade evidenced by the running configuration for each decision class. Before authorising an action, the decision point MUST verify that the class's required minimum grade (AUT-3) is less than or equal to the grade the deployment evidences. An action whose class requirement exceeds the evidenced grade MUST be denied or escalated. |
| ZT-NM-ASM-3 | **Grade honesty.** A grade MAY NOT be declared above what the running configuration evidences. Grade inflation is a conformance failure, not a reporting choice. |
| ZT-NM-ASM-4 | **Behavioural verification** (ZT-016) SHALL be operational for grades TG-3 and above: decision-level drift against the class baseline, off-mandate action rate, barrier-response discrimination, and canaries. Alarms MUST be actionable — routed to oversight, not merely logged. |
| ZT-NM-ASM-5 | **Must-fail.** A grade claim at TG-2 and above requires passing the grade's must-fail fixture set (owned by `ztaf-conformance`, Wave 5). Until fixtures exist for a grade, deployments self-assess at one grade below their claimed grade. |
| ZT-NM-ASM-6 | **Demotion on incident.** An incident within a decision class pulls its evidenced grade down until the class is re-proven through the grade's evidence requirements. |
| ZT-NM-ASM-7 | Grades are architectural assurance, not legal conformity: they grade the evidence regime, not compliance with any regulation (founding paper §5; ADR-ZTAF-0005). |
| ZT-NM-ASM-8 | **Independence at TG-4.** The top grade requires third-party attestation of the decision-point and evidence operations. Self-attestation never satisfies TG-4. |

---

## Component coverage table

| Component | Carried by |
|---|---|
| C1 agent identity | IDE-1..3, IDE-6 |
| C2 delegation chain with signed mandate | MAN-1..8, AUT-1, AUT-4 |
| C3 zero standing privilege | IDE-3, IDE-4, ENF-5 |
| C4 decision point outside the model | ENF-1, ENF-4, ENF-6, CON-3, SEC-1 |
| C5 per-action enforcement | ENF-2, ENF-3, ENF-7, ENF-9 |
| C6 capability containment | CON-1..6 |
| C7 oversight with usable evidence | OVR-1..6 |
| C8 behavioural verification | ASM-4, OVR-6 |
| C9 independent append-only evidence | EVD-1..11 |
| The binding (authority + evidence + grade at runtime) | ASM-1, ASM-2, SEC-13, AUT-3, EVD-2, EVD-8 |

No clause set shorter than this carries all nine components and the binding; that is the verified gap the framework exists to close (ztaf-landscape, coverage matrix).
| ZT-NM-EVD-13 | A deployment claiming operationally conformant evidence retention MUST demonstrate immutable write under a declared retention policy, stable object identity, exact primary read-back, direct read verification of every declared required replica, and retrieval of the latest package checkpoint from a source independent of the storage rollback domain. Provider-native receipts MUST be independently verified under provider-specific trust policies and MUST bind the provider, object/replica reference, exact package hash, retention policy/expiry, and checkpoint scope/sequence as applicable. A successful API response or self-asserted adapter capability is insufficient. Missing, unverifiable, mismatched, or unavailable evidence MUST fail closed for operations relying on the retention claim. Reference test doubles MUST NOT be represented as production provider conformance. This clause does not prescribe a vendor, trusted timestamp service, replication geography, or recovery-time objective; deployments MUST declare those profile choices. |
