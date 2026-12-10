# Feature Specification

**Feature Name:** Damage Report Human Review  
**Feature ID:** FEAT-004  
**Date:** 2026-12-10  
**Author(s):** Factory Product Owner Agent  
**Status:** Draft  
**Priority:** Must Have  
**Type:** Feature

---

## 1. Overview

A user with the `Claim Reviewer` role reviews the damage report produced by the Damage Evidence Agent. The reviewer claims the review task, checks the findings, may edit findings and add comments, and approves the report. Edits, comments, the decision, the reviewer and the time are stored in the business process history, together with the original agent output, so the record shows what the agent drafted and what a person decided.

This feature defines the review task rules and what is recorded. The screen the reviewer uses is FEAT-005. Wave 1 ends when the review is approved. Nothing is triggered downstream (settlement is outside the wave).

---

## 2. Business Context

### 2.1 Problem Statement
Agent output is a draft. Without an explicit human decision, a professional-looking draft can be treated as settled. Controls require that a person reviews and signs off, and that the corrections are kept (PRD 3.2, 4.2.6).

### 2.2 Business Value
- Nothing is relied on until a person with the right role has reviewed it.
- Corrections and comments are kept with the original draft, which supports audit and the evaluation of agent quality.
- A decision recorded with identity, role and time gives a traceable approval.

### 2.3 Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Approved reviews with decision, reviewer, time, edits and comments stored | 100% of completed Wave 1 reviews | History check |
| Reviews completed by a user who does not hold the `Claim Reviewer` role | 0 | Access test |
| Review time per damage report | [TBD — requires stakeholder input] | [TBD] |

---

## 3. User Personas & Scenarios

### 3.1 Target Personas

| Persona | Role | Key Need |
|---------|------|----------|
| Riley Hart | Claims Intake Handler, holds `Claim Reviewer` in Wave 1 | Correct and approve the report with a clear record |
| Avery Cole | Head of Claims Operations | An audit trail of who approved what, and what changed |
| Jordan Finch | Compliance and Controls Lead | Explicit sign-off and traceability |

### 3.2 User Scenarios

#### Scenario 1: Reviewer approves with an edit and a comment
- **As a** claim reviewer
- **I want to** correct a finding, add a comment and approve the report
- **So that** the approved version is recorded together with what I changed
- **Context:** A review task for the EX-01 damage report is in the queue.

#### Scenario 2: Only the right role can review
- **As a** head of claims operations
- **I want** only users with the `Claim Reviewer` role to claim and complete the review
- **So that** an unauthorized person cannot approve the report
- **Context:** Other staff can open the Workflow Console.

---

## 4. Functional Requirements

### 4.1 Core Capabilities

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | The review task is visible in the task queue of users holding the `Claim Reviewer` role, and only to them. | Must | |
| FR-02 | A reviewer claims the task before working on it. When two reviewers try to claim it, only the first succeeds. | Must | The core task lifecycle provides this. |
| FR-03 | Only a user holding the `Claim Reviewer` role can complete the task. The check is enforced on the server, not only in the screen. | Must | Whether the reviewer must also be assigned to the case is [TBD]. See Q-02. |
| FR-04 | The reviewer can edit any damage finding (area, description, image link, visible or reported, uncertainty) and add or remove findings. | Must | [TBD — confirm whether adding and removing findings are allowed.] |
| FR-05 | The reviewer can add comments on a finding and an overall comment. | Must | |
| FR-06 | The reviewer can approve the damage report. | Must | Other outcomes (reject, request more evidence) are out of Wave 1 [TBD — confirm]. |
| FR-07 | On approval, one transactional completion stores: the decision, reviewer identity and role, time, every edit (original and corrected value) and every comment in the business process history, and marks the task complete. | Must | If any part fails, nothing is stored and the task stays open. |
| FR-08 | The original agent output is never overwritten. The approved version is stored separately from it. | Must | |
| FR-09 | A completed task cannot be completed again or edited. | Must | |
| FR-10 | Approving the damage report does not start any further stage in Wave 1. The completed task is recorded so a later wave can use it. | Must | |
| FR-11 | Approval of the damage report is not settlement authority and is not recorded as Review 1 (evidence gate) in Wave 1. | Must | Relationship to Review 1 and assessor sign-off [TBD]. See Q-01. |

### 4.2 Data Requirements
- **Inputs:** the damage report, reviewer edits, comments, decision.
- **Outputs:** approved damage report version, edit log, comments, decision record, completed task.
- **Version stamps** (source, evidence and rule versions) on the record are [TBD — skill versioning is out of Wave 1].

---

## 5. Non-Functional Requirements

| Category | Requirement | Target |
|----------|-------------|--------|
| Security | Role-based completion enforced on the server | 100% of completions |
| Security | Task visibility does not grant approval, and approval does not grant wider record access | Per access model |
| Auditability | History records cannot be silently altered; Dataverse auditing is on for review records | 100% of reviews |
| Concurrency | Ten centralized staff, up to five concurrent; no duplicate completion | First claimant wins |
| Data protection | Review data stays inside the approved EU environment | No cross-geography processing |

---

## 6. UI/UX Considerations

- **Interaction Pattern:** Task queue → claim → review screen → approve.
- **Key Screens/Views:** Task queue and case timeline (existing in the Workflow Console); review screen is FEAT-005.
- **Design References:** PRD 3.3 sub-process 2.4; Solution Spec AD-6, AD-7.

---

## 7. Dependencies & Integrations

### 7.1 Dependencies

| Dependency | Type | Status | Impact |
|------------|------|--------|--------|
| FEAT-003 Damage Evidence Agent and Damage Report (creates the task) | Feature | Planned | Blocking |
| FEAT-005 Damage Report Review Widget | Feature | Planned | Blocking for a usable review |
| `Claim Reviewer` security role and its assignment to users | Security | [TBD — to be defined for the process] | Blocking |
| BusinessProcessCore task lifecycle (claim, complete, transactional write) | Service | Available (installed and verified in the dev environment) | Blocking |

### 7.2 Integrations
None outside the platform.

---

## 8. Acceptance Criteria

- [ ] **AC-01:** A user with the `Claim Reviewer` role sees the review task; a user without it does not.
- [ ] **AC-02:** A user without the role cannot complete the task, including through a direct call that bypasses the screen.
- [ ] **AC-03:** Two reviewers claiming the same task: only one succeeds.
- [ ] **AC-04:** On approval, the history contains the decision, reviewer identity and role, time, every edit with original and corrected value, and every comment.
- [ ] **AC-05:** The original agent output remains unchanged and retrievable.
- [ ] **AC-06:** If storing the completion fails, the task remains open and no partial record exists.
- [ ] **AC-07:** A completed task cannot be completed or edited again.
- [ ] **AC-08:** Approval starts no further process stage.

---

## 9. Open Questions, Risks and Blockers

| # | Item | Type | Owner | Status |
|---|------|------|-------|--------|
| Q-01 | Confirmed: `Claim Reviewer` is the Claims Intake Handler (Riley). How this approval relates to the PRD's assessor sign-off and Review 1 in later waves is open. | Question | Avery Cole, Jamie Park | Open (later waves) |
| Q-02 | Must the reviewer also be assigned to the case (Solution Spec open item 4, assignment check mechanism)? | Question | Quinn Brooks, Avery Cole | Open |
| Q-03 | Allowed outcomes beyond approve (reject, request more evidence) | Question | Avery Cole | Open |
| Q-04 | OP-23: reviewers may rubber-stamp AI drafts. Is any control (for example a required comment or per-finding confirmation) wanted in Wave 1? | Risk | Avery Cole | Open |

## 10. User Stories

[TBD — user stories not yet created. Run Workflow 3 to break this feature down.]
