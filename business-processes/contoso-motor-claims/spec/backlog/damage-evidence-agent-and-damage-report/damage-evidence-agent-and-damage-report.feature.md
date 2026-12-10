# Feature Specification

**Feature Name:** Damage Evidence Agent and Damage Report  
**Feature ID:** FEAT-003  
**Date:** 2026-12-10  
**Author(s):** Factory Product Owner Agent  
**Status:** Draft  
**Priority:** Must Have  
**Type:** Feature

---

## 1. Overview

Once the completeness results are stored (FEAT-002), the damage-evidence flow starts. It runs the Damage Evidence Agent on the collision photographs and related evidence of the case, and produces a **damage report**: visible damage lines by vehicle area, each linked to the image that shows it, kept separate from what the customer reported, with evidence-quality flags and a statement of what the photos cannot establish. The flow stores the damage report in the business process history and then creates a human review task for a user with the `Claim Reviewer` role (FEAT-004).

The agent drafts only. It never sets or estimates prices and never approves anything.

---

## 2. Business Context

### 2.1 Problem Statement
Assessors and handlers write the first damage description from scratch, mistake crops of one image for extra angles, and send vague requests for better photos (PRD 3.2). Findings must be separated from reported statements and tied to the image evidence.

### 2.2 Business Value
- A structured first draft of visible damage, linked to images, saves writing it from scratch.
- Crops, duplicates and blur are flagged, so a crop is not mistaken for corroborating evidence.
- Visible, reported and not-established statements stay distinct, so uncertain information is not presented as settled.

### 2.3 Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Damage report produced and a review task created for each Wave 1 test packet that reaches this stage | 100% | Wave 1 test run |
| Damage lines for EX-01 matching the assessor's findings DF-01 to DF-03 (and DF-04 recorded as not visible and pre-existing) | [TBD — agreed with Jamie Park; capability review only] | Comparison with claim-output-examples.md section 3 |
| Uncertain image findings stated as fact | 0 | Review against ACCEPT-2026-11-05 |

---

## 3. User Personas & Scenarios

### 3.1 Target Personas

| Persona | Role | Key Need |
|---------|------|----------|
| Riley Hart | Claims Intake Handler (`Claim Reviewer` in Wave 1) | A damage report to review, not a blank page |
| Jamie Park | Motor-Damage Assessor, accountable owner of damage findings | Findings linked to images with quality flags |

### 3.2 User Scenarios

#### Scenario 1: Photos become a damage report
- **As a** claim reviewer
- **I want** the agent to turn the case photos into a structured damage report
- **So that** I can review findings that are linked to the images
- **Context:** EX-01: overview P01 with two crops (P02 bumper/headlamp, P03 fender).

#### Scenario 2: Review task is raised automatically
- **As a** claim reviewer
- **I want** a review task for the damage report to appear for my role without anyone assigning it
- **So that** the report is reviewed before anything else depends on it
- **Context:** The damage report has just been stored.

---

## 4. Functional Requirements

### 4.1 Core Capabilities

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | The damage-evidence flow starts automatically when the completeness results are recorded for a case. | Must | No person starts it. |
| FR-02 | The flow passes the case photographs, the incident statement and the policy condition notes to the Damage Evidence Agent. | Must | Condition notes (for example COND-2026-001) are needed to separate pre-existing damage. Load mechanism [TBD]. |
| FR-03 | The agent lists visible damage by vehicle area, each line with a description and link to the image or images (and region) that show it. | Must | Rule E01. |
| FR-04 | The agent labels each line as visible or reported and states its uncertainty. Visible findings, the drivers' accounts and policy condition notes stay distinguishable. | Must | Rule E01. |
| FR-05 | The agent states what the photos cannot establish (hidden damage, suspension, chassis alignment, total loss, liability, repair prices). | Must | |
| FR-06 | The agent flags duplicate images, crops of the same image (not independent angles), blur and missing views. | Must | Rule E01. |
| FR-07 | The agent never sets or estimates prices. | Must | |
| FR-08 | The agent returns a draft photo request when evidence is insufficient. The draft is stored and not acted on. | Could | Hold states and requests are out of Wave 1. |
| FR-09 | The flow checks the agent's structured output against the agreed schema and stores the **damage report** in the business process history, with the step outcome and time. | Must | The report's final content and structure [TBD — requires stakeholder input]. See Q-01. |
| FR-10 | After the report is stored, the flow creates one human review task for the damage report, requiring the `Claim Reviewer` role, linked to the case and the report. | Must | The review itself is FEAT-004. |
| FR-11 | The agent's instructions and skill content (Photo Evidence Standard, rules E01 to E03) are authored in English and kept as maintainable content. | Must | Skill versioning is out of Wave 1. |
| FR-12 | If the agent call or schema check fails, the failure is recorded and no review task is created. | Should | |

### 4.2 Data Requirements
- **Inputs:** collision photographs (PNG, JPEG, up to 4 MB each), incident statement, policy condition notes, rule text E01 to E03.
- **Outputs (agent):** findings (area, description, image references, visible or reported, uncertainty), image issues (crop, duplicate, blur, missing view), not-established statements, proposed hold, photo-request draft, rule identifier.
- **Output (process):** damage report entry in the history and one review task.
- **Wave 1 agent scope assumption:** visible damage only. Drafting supported and excluded items and catalogue and labour checks is out of scope (OP-12 open).
- **Out of Wave 1 scope:** repair prices and catalogue mapping, change highlighting against earlier findings, holds (`EVIDENCE_REVIEW_REQUIRED`), handling of blurred-only packets.

---

## 5. Non-Functional Requirements

| Category | Requirement | Target |
|----------|-------------|--------|
| Accuracy | No uncertain image finding stated as fact (ACCEPT-2026-11-05) | Zero tolerance in the reference examples |
| Security | Photos, agent processing and logs stay inside the approved EU environment, using only approved EU-boundary models | No cross-geography processing |
| Auditability | Each run records its inputs, output and outcome | 100% of runs |
| Performance | Time to complete the agent run | [TBD — requires stakeholder input] |
| Cost | Copilot Credits per case | [TBD — measure in Wave 1] |

---

## 6. UI/UX Considerations

- **Interaction Pattern:** None in this feature. The stage is automatic. The report is reviewed in FEAT-005.
- **Key Screens/Views:** The review task appears in the `Claim Reviewer` task queue of the Workflow Console.
- **Design References:** PRD 4.2; Solution Spec 5.1 (agent output schema).

---

## 7. Dependencies & Integrations

### 7.1 Dependencies

| Dependency | Type | Status | Impact |
|------------|------|--------|--------|
| FEAT-002 Claim Completeness Agent | Feature | Planned | Blocking |
| `Claim Reviewer` security role | Security | [TBD — not defined in the Solution Spec; mapped to Claims Intake Handler for Wave 1] | Blocking |
| Policy condition notes | Data | Supplied as a file; load mechanism [TBD] | Blocking |
| Agent image handling (PNG, JPEG) | Platform capability | To be validated (Solution Spec open item 3) | Blocking |
| FEAT-004 Damage Report Human Review | Feature | Planned | Consumes the task |

### 7.2 Integrations
None outside the platform in Wave 1.

---

## 8. Acceptance Criteria

- [ ] **AC-01:** When the completeness results are recorded, the damage-evidence flow starts without manual action.
- [ ] **AC-02:** For EX-01, the damage report lists the bumper, headlamp and fender damage with links to the images, and records that P02 and P03 are crops of P01.
- [ ] **AC-03:** Visible findings, reported statements and policy condition notes are separately labeled in the report.
- [ ] **AC-04:** The report states what the photos cannot establish and contains no prices.
- [ ] **AC-05:** The report, step outcome and time are stored in the business process history.
- [ ] **AC-06:** Exactly one review task requiring the `Claim Reviewer` role is created for the report.
- [ ] **AC-07:** The agent cannot send messages, write records or approve anything.
- [ ] **AC-08:** A failed run is recorded and creates no review task.

---

## 9. Open Questions, Risks and Blockers

| # | Item | Type | Owner | Status |
|---|------|------|-------|--------|
| Q-01 | Definition of the "damage report" (sections, fields, whether it includes completeness results for context) | Question | Jamie Park, Avery Cole | Open |
| Q-02 | OP-12: should the agent also draft supported and excluded items and catalogue and labour checks? Wave 1 assumes no. | Question | Jamie Park, Avery Cole | Open (P1) |
| Q-03 | Confirmed: `Claim Reviewer` is the Claims Intake Handler. The PRD's assessor sign-off (Jamie Park) is not part of Wave 1. | Decision | Bryan Dykstra | Resolved |
| Q-04 | Policy condition notes load mechanism in Wave 1 (reference-data admin app is out of the wave) | Question | Lab team, Casey Rowan | Open |
| R-01 | Image accuracy (blur, crops) may miss the acceptance bar. Blurred-only packets are not handled in Wave 1. | Risk | Lab team | Open |

## 10. User Stories

[TBD — user stories not yet created. Run Workflow 3 to break this feature down.]
