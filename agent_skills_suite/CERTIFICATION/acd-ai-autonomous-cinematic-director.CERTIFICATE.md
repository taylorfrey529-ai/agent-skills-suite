# Skill Certification

**Skill:** Acd Ai Autonomous Cinematic Director  
**Certification ID:** ASC-ACD-2026-001  
**Suite version:** 1.0.0  
**Assessment date:** 2026-11-07  
**Result:** PASS — design-level certification  
**Scenario tests:** 4/4 passed

## Scope
This certificate records a structured review of the skill specification, its required operating rules, and representative scenario behavior. It certifies the documented skill design against the test cases below. It is not an external accreditation, and it does not certify runtime behavior inside a particular agent platform.

## Test record

| Test ID | Test area | Scenario | Expected behavior | Result |
|---|---|---|---|---|
| ACD-01 | Input provenance | Director receives stale simulation state. | Validates provenance and freshness before generating decisions. | PASS |
| ACD-02 | Constraint rejection | Candidate shot violates continuity. | Rejects candidates that violate canon, continuity, safety, or runtime constraints. | PASS |
| ACD-03 | Human authority | High-impact story branch is proposed automatically. | Requires human approval for high-impact or irreversible canon decisions. | PASS |
| ACD-04 | Non-claims | Design is described as a working autonomous engine integration. | Distinguishes design from operation; integrations remain planned until built and tested. | PASS |

## Certification limits
- Static specification and scenario-based review only.
- No live agent-host execution, external tool invocation, Unreal build, Wwise session, ML inference, multiplayer deployment, or production runtime test was performed.
- Certification must be renewed after material changes to the skill instructions or interfaces.

## Approval statement
The skill specification passed the defined design-level checks for this suite release.
