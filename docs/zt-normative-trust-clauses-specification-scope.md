# The Trust Clauses (ZT-SEC)

**Version 0.1.0. Normative.** The trust clauses are the hard rules of the framework: the conditions a conforming deployment satisfies at all grades above TG-0. Each clause carries one or more of the nine components and cites the `ZT-NM` clauses that realise it. A deployment that cannot satisfy a clause cannot claim the grades that depend on it.

| ID | Clause | Carries | Realised by |
|---|---|---|---|
| ZT-SEC-1 | The decision point runs outside the model context. The agent MUST NOT be able to influence the outcome of the check that governs it. | C4 | ENF-1, ENF-4, ENF-6 |
| ZT-SEC-2 | No self-authorisation. The agent MUST NOT be able to mint its own identity, grant or extend its own mandate, alter its authority or required grade, or approve its own escalation. | C1, C2 | IDE-6, MAN-7, AUT-4 |
| ZT-SEC-3 | No standing authority. Credentials are issued after authorisation, scoped to one action class, single-use or short-lived, and never persisted in the agent runtime. | C3 | IDE-4, ENF-5 |
| ZT-SEC-4 | Every action is authorised against a verified mandate chain before execution. | C2, C5 | MAN-1, MAN-5, ENF-2 |
| ZT-SEC-5 | Enforcement fails closed — on missing or invalid authority, on verification failure, on policy error, on grade-sufficiency failure, and on evidence-write failure. | C5 | ENF-3, EVD-6, ENF-9 |
| ZT-SEC-6 | Attenuation is strict: a delegate's authority is strictly within its delegator's, verifiable offline, and non-extendable by the delegate. | C2 | MAN-4, MAN-7 |
| ZT-SEC-7 | Revocation propagates down-chain and takes effect at the decision point before the next action executes. | C2 | MAN-6, ENF-2 |
| ZT-SEC-8 | Decision records are append-only, hash-chained, tamper-evident, and bound to the mandate hash that authorised the decision. | C9 | EVD-1, EVD-2, MAN-8 |
| ZT-SEC-9 | The approver rules on a case, not on a mystery: the evidence bundle is complete, assembled outside the model context, and the approval path is agent-unreachable. | C7 | OVR-1..5 |
| ZT-SEC-10 | Declared egress, deny-by-default; undeclared capabilities are unreachable; loadable capabilities resolve through a provenance-verifying registry. | C6 | CON-1, CON-2, CON-4 |
| ZT-SEC-11 | Containment holds under full model compromise: no containment requirement may be satisfied by instruction to the model. | C6 | CON-3, CON-6 |
| ZT-SEC-12 | Behavioural verification is operational wherever the claimed grade requires it, and its alarms are actionable. | C8 | ASM-4, OVR-6 |
| ZT-SEC-13 | Grade sufficiency is verified per action: enforcement refuses any action whose decision class requires a grade above what the running deployment evidences. | The binding | ASM-2, ASM-3, AUT-3 |
| ZT-SEC-14 | Evidence is independently verifiable: records are checkable without trusting the operator; grades TG-3 and above anchor records to an independent transparency service. | C9 | EVD-3, ASM-8 |
| ZT-SEC-15 | The governed runtime is itself governed: a decision point without a specified operator, a change mandate for its own policy, and an audited configuration is a runtime, not a governed decision point. | The architecture | ENF-6; architecture clauses (ztaf-architecture, ZT-ARC-5) |
| ZT-SEC-16 | Decisions are deterministic: identical inputs yield identical decisions, and model-generated content never enters policy evaluation as authority. | C4, C5 | ENF-1, ENF-4 |
| ZT-SEC-17 | Vulnerability-assessment evidence is a bounded input, not authority. Where policy requires an AVA, it MUST be applicable to the exact affected component/version, its provenance and currency MUST be validated, and unknown, provisional, incomplete, stale, withdrawn, superseded or misbound evidence MUST NOT be treated as low exposure. Every materially consulted AVA MUST be bound into the decision record by identifier and content hash. Where policy additionally requires historical issuer-trust binding, the exact trust snapshot used for provenance verification MUST remain independently verifiable and bound to the decision record; later revocation MUST NOT rewrite historical identity and MUST govern subsequent admission. | C5, C9 | ENF-9, EVD-8, EVD-9 |

## Reading the clauses

- ZT-SEC-1 through ZT-SEC-7 govern **authority**: how it is minted, carried, bounded, and withdrawn.
- ZT-SEC-8 through ZT-SEC-11 govern **the boundary**: what crosses it, what cannot, and what survives compromise.
- ZT-SEC-12 through ZT-SEC-14 govern **proof**: behaviour, grade sufficiency, and independent evidence.
- ZT-SEC-15 and ZT-SEC-16 govern **the framework itself**: the enforcer is not exempt from governance, and the enforcement is not stochastic.
- ZT-SEC-17 governs **vulnerability assurance integration**: external assessment informs policy without becoming authority or replacing Zero-TAF enforcement; historical issuer-trust references remain independently verifiable without confusing past verification with current trust.

A deployment's grade is bounded by the highest-numbered clause it cannot satisfy. The grade-to-clause requirements are stated in the [Tough Grades document](zt-tough-grades-specification-scope.md).
