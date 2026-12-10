# Features Catalogue

**Project:** motor-collision-claims (Routine Motor Collision Claim Handling), Wave 1  
**Customer:** Contoso Motor Insurance  
**Last Updated:** 2026-12-10  
**Maintained by:** Factory Product Owner Agent

---

## Wave 1 Scope

Staff upload of a supplied claim email with attachments (no mailbox trigger) → intake acknowledged in the business process history → Claim Completeness Agent → results stored → damage-evidence flow → Damage Evidence Agent produces a damage report → human review task for the `Claim Reviewer` role → reviewer approves; edits and comments stored in the history.

Assumed for Wave 1: all attachments are present and readable, and no edge cases are handled.

**Decisions:** intake is by staff upload of supplied copies only (mailbox-triggered intake is out of scope); `Claim Reviewer` is the Claims Intake Handler (Riley Hart).

**Not in Wave 1:** mailbox-triggered intake, settlement proposal, skill versioning, repeat-submission detection, hold states and request drafts, completeness human review, Review 1 and Review 2, correspondence drafts, evaluation feedback, retention job, reference-data admin app, status dashboards.

---

## Summary

| Total Features | Must Have | Should Have | Could Have | Won't Have |
|---------------|-----------|-------------|------------|------------|
| 5 | 5 | 0 | 0 | 0 |

---

## Features

| Feature ID | Feature Name | Type | Priority | Status | Stories | Spec |
|-----------|-------------|----------|--------|---------|------|------|
| FEAT-001 | Claim Intake and Acknowledgement | Feature | Must | Draft | 0 stories | [claim-intake-and-acknowledgement/claim-intake-and-acknowledgement.feature.md](claim-intake-and-acknowledgement/claim-intake-and-acknowledgement.feature.md) |
| FEAT-002 | Claim Completeness Agent | Feature | Must | Draft | 0 stories | [claim-completeness-agent/claim-completeness-agent.feature.md](claim-completeness-agent/claim-completeness-agent.feature.md) |
| FEAT-003 | Damage Evidence Agent and Damage Report | Feature | Must | Draft | 0 stories | [damage-evidence-agent-and-damage-report/damage-evidence-agent-and-damage-report.feature.md](damage-evidence-agent-and-damage-report/damage-evidence-agent-and-damage-report.feature.md) |
| FEAT-004 | Damage Report Human Review | Feature | Must | Draft | 0 stories | [damage-report-human-review/damage-report-human-review.feature.md](damage-report-human-review/damage-report-human-review.feature.md) |
| FEAT-005 | Damage Report Review Widget | Feature | Must | Draft | 0 stories | [damage-report-review-widget/damage-report-review-widget.feature.md](damage-report-review-widget/damage-report-review-widget.feature.md) |

**Dependency order:** FEAT-001 → FEAT-002 → FEAT-003 → FEAT-004, with FEAT-005 delivering the screen for FEAT-004. The data and rules each agent needs (policy record, condition notes) are dependencies of FEAT-002 and FEAT-003, not separate features.

---

## Open Points Summary

| Feature | Key Blocker / Open Point |
|---------|--------------------------|
| FEAT-001 | Q-01: upload mechanism for supplied packets (open item 19); a screen is not covered by FEAT-005. Q-02: does "acknowledge" include a message to the customer? |
| FEAT-002 | Q-01: continue to damage evidence when the agent flags missing or conflicting evidence? Q-02: how the policy record reaches the agent without the admin app. |
| FEAT-003 | Q-01: definition of the "damage report". Q-02 (OP-12): agent scope for supported and excluded items. |
| FEAT-004 | Q-01: relation of this approval to the PRD's assessor sign-off and Review 1 in later waves. Q-02: case-assignment check. |
| FEAT-005 | Q-01: no wireframes or design approval. Licensing for reviewers (Solution Spec open item 21). |
| All | The `Claim Reviewer` role (Claims Intake Handler) is not named in the Solution Spec and must be defined as a security role. Agent file handling (open items 3 and 18) is unvalidated. |

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-12-10 | Factory Product Owner Agent | Initial catalogue creation for Wave 1 (5 features) |
