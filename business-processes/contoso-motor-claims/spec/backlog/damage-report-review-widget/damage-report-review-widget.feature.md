# Feature Specification

**Feature Name:** Damage Report Review Widget  
**Feature ID:** FEAT-005  
**Date:** 2026-12-10  
**Author(s):** Factory Product Owner Agent  
**Status:** Draft  
**Priority:** Must Have  
**Type:** Feature

---

## 1. Overview

A review screen (widget) in the Workflow Console that lets a user with the `Claim Reviewer` role review the damage report: see each damage finding next to the image that shows it, see evidence-quality flags and what the photos cannot establish, edit findings, add comments and approve. It is the user interface for the review rules defined in FEAT-004. It contains no agent logic.

---

## 2. Business Context

### 2.1 Problem Statement
Reviewing a damage report needs the findings and the images side by side, clear labels for what is visible versus reported, and a simple way to correct and approve. Without a purpose-built screen, reviewers would have to read raw data and could not tie findings to images.

### 2.2 Business Value
- Faster, more reliable review through side-by-side evidence and findings.
- Uncertainty and reported-versus-visible labels are visible, which reduces the risk of uncertain findings being accepted as fact.
- Edits and comments are captured in a consistent way for the record.

### 2.3 Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Reviewer can complete the EX-01 review (view, edit, comment, approve) without leaving the screen | Yes | Wave 1 acceptance walkthrough |
| Usability rating from Riley Hart | [TBD — requires stakeholder input] | [TBD] |
| Time to review | [TBD — requires stakeholder input] | [TBD] |

---

## 3. User Personas & Scenarios

### 3.1 Target Personas

| Persona | Role | Key Need |
|---------|------|----------|
| Riley Hart | Claims Intake Handler, holds `Claim Reviewer` in Wave 1 | See findings with their images and approve with confidence |

### 3.2 User Scenarios

#### Scenario 1: Review findings against images
- **As a** claim reviewer
- **I want to** see each damage finding beside its linked image
- **So that** I can confirm what is actually visible
- **Context:** EX-01: P01 overview with crops P02 and P03.

#### Scenario 2: Correct, comment and approve
- **As a** claim reviewer
- **I want to** edit a finding, add a comment and approve in one place
- **So that** my review is recorded without extra steps
- **Context:** The reviewer disagrees with the agent's description of one line.

---

## 4. Functional Requirements

### 4.1 Core Capabilities

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | Opening the review task opens the widget for that case and damage report. | Must | |
| FR-02 | The widget shows the claim reference and the case context (claimant, policy reference, vehicle registration). | Must | Source: stored completeness results. [TBD — confirm which fields.] |
| FR-03 | The widget lists every damage finding with area, description, label (visible or reported), uncertainty and linked image or images. | Must | |
| FR-04 | Selecting a finding shows the linked image enlarged beside it. Reviewers can open every case image. | Must | |
| FR-05 | The widget shows the evidence-quality flags (crop, duplicate, blur, missing view) and the "not established by photos" statements. | Must | Crops are shown as crops of the overview, not as independent angles. |
| FR-06 | Reviewers can edit each finding and add or remove findings, subject to FEAT-004 FR-04. | Must | |
| FR-07 | Reviewers can add a comment on each finding and an overall comment. | Must | |
| FR-08 | The widget shows the agent's original value next to any edited value. | Should | |
| FR-09 | The reviewer approves with an explicit action and sees a confirmation before submission. The widget shows success or a clear error. If the submission fails, the entered edits and comments are kept on screen. | Must | |
| FR-10 | A user without the `Claim Reviewer` role, or a task that is already completed, sees the report read-only with no approve action. | Must | The server enforces the rule (FEAT-004). The widget only reflects it. |
| FR-11 | The widget shows the completeness results (extracted fields, conflicts, missing items) as read-only reference. | Could | |
| FR-12 | The widget never presents an uncertain or reported finding as confirmed fact. | Must | |

### 4.2 Data Requirements
- **Inputs:** damage report, case images, completeness results (reference).
- **Outputs:** edits, comments, approval submitted through the review task completion in FEAT-004.

---

## 5. Non-Functional Requirements

| Category | Requirement | Target |
|----------|-------------|--------|
| Performance | Time to open the review screen with up to ten images | [TBD — requires stakeholder input] |
| Accessibility | Accessibility standard for staff screens | [TBD — requires stakeholder input] |
| Security | The widget shows only data the signed-in user may access; column security on identity documents applies | Per access model |
| Language | English | Per rule C02 |
| Maintainability | The widget is code owned by the lab team then IT; it contains no business rules that SMEs must change | Per AD-14 |
| Browser support | [TBD — requires stakeholder input] | |

---

## 6. UI/UX Considerations

- **Interaction Pattern:** Form and viewer in the Workflow Console review task screen.
- **Key Screens/Views:** Review screen with a case header, findings list, image viewer, flags and statements panel, comments, and an approve action.
- **Design References:** Workflow Console widgets for the reference process (Order Processing); wireframes [TBD — none supplied].

---

## 7. Dependencies & Integrations

### 7.1 Dependencies

| Dependency | Type | Status | Impact |
|------------|------|--------|--------|
| FEAT-004 Damage Report Human Review | Feature | Planned | Blocking |
| FEAT-003 Damage report data | Feature | Planned | Blocking |
| Workflow Console (BusinessProcessCore code app) | Service | Available (installed and verified in the dev environment) | Blocking |
| Power Apps Premium licenses for reviewers | Licensing | Open (Solution Spec open item 21) | Required before the evaluation starts |

### 7.2 Integrations
None outside the platform.

---

## 8. Acceptance Criteria

- [ ] **AC-01:** Opening the EX-01 review task shows the claim reference, case context and all damage findings.
- [ ] **AC-02:** Selecting a finding shows its linked image beside it.
- [ ] **AC-03:** Evidence-quality flags and "not established" statements are visible, and crops P02 and P03 are identified as crops of P01.
- [ ] **AC-04:** Visible and reported findings are distinctly labeled, and uncertainty is shown.
- [ ] **AC-05:** A reviewer can edit a finding, add comments and approve; the stored record contains the edits and comments (FEAT-004 AC-04).
- [ ] **AC-06:** After a failed submission, the reviewer's edits and comments are still on screen.
- [ ] **AC-07:** A user without the `Claim Reviewer` role, or a completed task, shows the report read-only with no approve action.

---

## 9. Open Questions, Risks and Blockers

| # | Item | Type | Owner | Status |
|---|------|------|-------|--------|
| Q-01 | No wireframes or design references exist for the widget. Who provides or approves the design? | Question | Avery Cole, lab team | Open |
| Q-02 | Case context fields to show in the header | Question | Riley Hart | Open |
| Q-03 | Accessibility and browser support standards | Question | Quinn Brooks | Open |
| R-01 | Widgets are built into the shared console and require rebuilding and packaging it (Solution Spec 2.3). | Risk | Lab team | Open |

## 10. User Stories

[TBD — user stories not yet created. Run Workflow 3 to break this feature down.]
