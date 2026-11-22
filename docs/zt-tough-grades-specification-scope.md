# The Tough Grades (TG-0..TG-4)

**Version 0.1.0. Normative.** Grade scheme decided by ADR-ZTAF-0005; this document states the evidence requirements each grade demands and the rules that keep grades honest. Grades attach to mandates and decision classes (ASM-1). "Tough" is the standard: a grade is earned by what the deployment can prove, continuously.

## 1. Grade definitions

| Grade | Name | Evidence requirements (cumulative) |
|---|---|---|
| TG-0 | Unassessed | None. No verified mandate, no independent evidence. A TG-0 decision class MUST NOT be deployed for consequential decisions; its actions are denied or escalated by default. |
| TG-1 | Asserted | Signed mandate minted per task (MAN-2); a decision point deployed and operated by the operator (ENF-1, ENF-2); decision records emitted (EVD-1, EVD-2) and verifiable by the operator. Shadow mode qualifies at TG-1 at most (ENF-8). |
| TG-2 | Verified | TG-1 plus: offline chain verification with strict attenuation (MAN-4, MAN-5, SEC-6); per-action enforcement failing closed outside the model context (ENF-2, ENF-3, SEC-1); credential brokering with post-authorisation, scoped, non-persistent credentials (SEC-3); declared capabilities and deny-by-default egress (SEC-10); evidence verifiable by an independent party within the organisation (EVD-3 at minimum); must-fail fixtures for the grade passed (ASM-5). |
| TG-3 | Attested | TG-2 plus: records anchored to an independent transparency service (EVD-3, SEC-14); behavioural verification operational with actionable alarms (ASM-4, SEC-12); grade-sufficiency check active on every action (SEC-13); must-fail fixtures for the grade passed (ASM-5). |
| TG-4 | Independently attested | TG-3 plus: third-party attestation of the decision-point and evidence operations (ASM-8, SEC-14). Self-attestation never satisfies TG-4. |

## 2. Grade assignment — the five risk axes

Each decision class is scored on the five axes (AUT-2): **reversibility, blast radius, data sensitivity, regulatory exposure, confidence in the observed evidence**. The highest-scoring axis of a class sets the class's minimum grade (AUT-3). Until a conformance profile fixes the mapping for a deployment family, the SHOULD-level guidance is:

| Highest-scoring axis | Minimum grade |
|---|---|
| Reversible, contained, low sensitivity, low exposure | TG-1 |
| Materially hard to reverse, or moderate blast radius | TG-2 |
| High blast radius, sensitive data, or material regulatory exposure | TG-3 |
| Irreversible at scale, or safety/regulatory-critical | TG-4 |

## 3. The grade-sufficiency rule (the binding)

The decision point holds a **grade register**: for each decision class, the grade evidenced by the running configuration (ASM-2). On every action the decision point checks:

> required_grade(decision_class) ≤ evidenced_grade(decision_class)

Failure denies or escalates (SEC-13). The register is operator configuration (ENF-6), is itself recorded, and moves only through the evidence requirements of §1 — a deployment that loses its transparency anchor drops to TG-2 for the affected classes without any operator declaration, because the anchor's absence is observable in the evidence.

## 4. Honesty and movement

- **Grade honesty (ASM-3, SEC-13):** a grade is declared from the evidence, never the ambition. Declaring above the evidence is a conformance failure.
- **Demotion on incident (ASM-6):** an incident in a decision class pulls its evidenced grade down until re-proven through §1's requirements. Grades are earned continuously, not annually.
- **Must-fail before claiming (ASM-5):** until `ztaf-conformance` publishes fixtures for a grade (Wave 5), deployments self-assess one grade below their claim.
- **Shadow marking (ENF-8):** shadow-mode classes are marked; they cannot satisfy a grade above TG-1.

## 5. What the grades are not

Grades are architectural assurance over delegated decisions — not model safety scores, not vendor certifications, not legal conformity (ASM-7). The evidence regime they demand is an input to regulatory assessment; the grades themselves certify nothing beyond the framework. A crosswalk to OVERT's AAL levels is a Wave-5 candidate, pursued as a mapping, not a merger (ADR-ZTAF-0005).
