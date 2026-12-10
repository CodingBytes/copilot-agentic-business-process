# Feature Specification

**Feature Name:** Claim Completeness Agent  
**Feature ID:** FEAT-002  
**Date:** 2026-12-10  
**Author(s):** Factory Product Owner Agent  
**Status:** Draft  
**Priority:** Must Have  
**Type:** Feature

---

## 1. Overview

After intake is recorded, the process runs the Claim Completeness Agent on the email and all attachments of the case. The agent extracts the key claim fields with source links, compares values across documents, and flags missing, unreadable or conflicting information. The process stores the agent's results in the business process history and then triggers the damage-evidence flow (FEAT-003).

In Wave 1 there is **no human completeness review** and the process does not pause or hold on the agent's findings. The agent's flags are recorded for the record and for later waves.

---

## 2. Business Context

### 2.1 Problem Statement
Handlers read every attachment, re-type details already in the email or scans, and discover conflicts or gaps one at a time (PRD 2.2, 3.2). The claim needs its documents read and compared before damage review.

### 2.2 Business Value
- Extracted fields with source links replace manual re-typing.
- Conflicts are shown with all values and their sources, without the agent choosing one.
- A recorded, source-linked result gives every later step and reviewer the same factual starting point.

### 2.3 Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Agent results stored in history for each Wave 1 test packet | 100% | Wave 1 test run |
| Extracted fields matching Contoso's expected outputs for the EX-01 packet (OUTPUTS-2026-11-05) | [TBD — agreed with Riley Hart; the four packets support a capability review only, not an error rate] | Comparison with claim-output-examples.md |
| Uncertain or reported statements presented as fact | 0 | Review of results against ACCEPT-2026-11-05 |

---

## 3. User Personas & Scenarios

### 3.1 Target Personas

| Persona | Role | Key Need |
|---------|------|----------|
| Riley Hart | Claims Intake Handler (`Claim Reviewer` in Wave 1) | Source-linked extraction and flags that need no re-typing |
| Avery Cole | Head of Claims Operations, accountable owner of the agent's output | Confidence that flags and conflicts are recorded, not hidden |

### 3.2 User Scenarios

#### Scenario 1: Complete submission is read and recorded
- **As a** claims intake handler
- **I want** the agent to read the email and every attachment of a registered case
- **So that** claimant, policy, vehicle, incident and document details are captured with their sources
- **Context:** EX-01 (Morgan Vale, policy POL-LAB-2026-0142, vehicle LAB-A104, 6 attachments).

#### Scenario 2: Results trigger the next stage
- **As a** head of claims operations
- **I want** the process to record the completeness results and start the damage-evidence flow without waiting for a person
- **So that** Wave 1 shows the full path from email to damage report
- **Context:** Wave 1 omits the human completeness review.

---

## 4. Functional Requirements

### 4.1 Core Capabilities

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | The completeness stage starts automatically when intake is recorded for a case (FEAT-001). | Must | No person starts it. |
| FR-02 | The process passes the case email, all attachments and the relevant policy record to the Claim Completeness Agent. | Must | Policy record source in Wave 1 is [TBD]. See Q-02. |
| FR-03 | The agent extracts, each with source file and location: customer name, policy reference, insured driver's document identifier and dates, other driver's details where supplied, vehicle registrations and descriptions, incident date, time and location, injury statement, submission date, documents received. | Must | Rule C01. |
| FR-04 | The agent records each received file with its role and readability. | Must | Rule C02. |
| FR-05 | The agent compares insured-driver identity, licence identifier and validity dates, registration, policy identifier and incident-local date across the email, statement and policy record. It reports every conflict with all values and sources, and does not choose between them. | Must | Rule C03. |
| FR-06 | The agent flags missing and unreadable items, and keeps customer assertions (for example fault) separate from facts found in documents. | Must | Flags are recorded only. They do not stop Wave 1. |
| FR-07 | The agent returns a draft consolidated follow-up request, which is stored and not sent. | Should | Request handling is out of Wave 1. |
| FR-08 | The process checks the agent's structured output against the agreed output schema and stores it in the business process history, including the step outcome and time. | Must | The agent has no write, send or approve tools. The process is the only writer. |
| FR-09 | After the results are stored, the process triggers the damage-evidence flow (FEAT-003) for the same case, regardless of the flags. | Must | Behavior when flags show missing or conflicting evidence is [TBD — confirm]. See Q-01. |
| FR-10 | If the agent call or schema check fails, the failure is recorded in the business process history and the damage-evidence flow is not triggered. | Should | |
| FR-11 | The agent's instructions and skill content (Submission Completeness Standard, rules C01 to C03) are authored in English and kept as maintainable content, not in code. | Must | Skill versioning is out of Wave 1. A fixed rule identifier (EVIDENCE-2026-11-05) is recorded with the output [TBD — confirm]. |

### 4.2 Data Requirements
- **Inputs:** case email, attachments (PNG, JPEG, PDF, DOCX; up to ten, 4 MB per file), policy record for the claimed policy, rule text C01 to C03.
- **Outputs (agent):** fields with values and sources, conflicts, missing items, unreadable items, assertions, proposed hold, request draft, rule identifier.
- **Output (process):** a history entry holding the stored results and the step outcome.
- **Out of Wave 1 scope:** acting on holds, sending requests, handling replies and new evidence, repeat detection.

---

## 5. Non-Functional Requirements

| Category | Requirement | Target |
|----------|-------------|--------|
| Accuracy | No missed mandatory control and no uncertain finding stated as fact (ACCEPT-2026-11-05) | Zero tolerance in the reference examples |
| Security | Claim data, agent processing and logs stay inside the approved EU environment, using only approved EU-boundary models | No cross-geography processing |
| Security | The agent receives only the data needed for the case; no claim data is used in build tools | Per EU-boundary and GitHub Copilot usage rules |
| Auditability | Each run records its inputs, output and outcome | 100% of runs |
| Performance | Time to complete the agent run | [TBD — requires stakeholder input] |
| Cost | Copilot Credits consumed per case | [TBD — measure in Wave 1] |

---

## 6. UI/UX Considerations

- **Interaction Pattern:** None. The stage is automatic and event-driven. There is no chat interface.
- **Key Screens/Views:** Results appear in the case timeline of the Workflow Console. A completeness review screen is out of Wave 1.
- **Design References:** PRD 4.1; Solution Spec 5.1 (agent output schema).

---

## 7. Dependencies & Integrations

### 7.1 Dependencies

| Dependency | Type | Status | Impact |
|------------|------|--------|--------|
| FEAT-001 Claim Intake and Acknowledgement | Feature | Planned | Blocking |
| Policy record for the claimed policy (policies.json copy) | Data | Supplied as a file; load mechanism for Wave 1 [TBD] | Blocking |
| Agent file handling for PNG, JPEG, PDF and DOCX, up to ten attachments | Platform capability | To be validated (Solution Spec open items 3 and 18) | Blocking |
| Copilot Credits and licensing for the agent | Service | Approved for the evaluation; capacity for Wave 1 volume to be confirmed | Non-blocking |
| FEAT-003 Damage Evidence Agent and Damage Report | Feature | Planned | The trigger target |

### 7.2 Integrations
None outside the platform in Wave 1.

---

## 8. Acceptance Criteria

- [ ] **AC-01:** When intake is recorded, the completeness stage starts without manual action.
- [ ] **AC-02:** For EX-01, the stored results contain the claimant, policy, insured vehicle, incident details and the six received files, each with a source link.
- [ ] **AC-03:** For a packet with conflicting values, all conflicting values and their sources are stored and the agent does not choose one.
- [ ] **AC-04:** The results, step outcome and time are stored in the business process history of the case.
- [ ] **AC-05:** After the results are stored, the damage-evidence flow starts for the same case without manual action.
- [ ] **AC-06:** The agent cannot send messages, write records or approve anything.
- [ ] **AC-07:** No draft request is sent to the customer.
- [ ] **AC-08:** A failed agent run is recorded and does not start the damage-evidence flow.

---

## 9. Open Questions, Risks and Blockers

| # | Item | Type | Owner | Status |
|---|------|------|-------|--------|
| Q-01 | If the agent flags missing, unreadable or conflicting evidence, should Wave 1 still start the damage-evidence flow? (Spec: holds and a handler review come first.) | Question | Avery Cole | Open |
| Q-02 | How does the policy record reach the agent in Wave 1, given the reference-data admin app is not in the wave? | Question | Lab team, Casey Rowan | Open |
| Q-03 | Which fixed rule identifier is stamped on outputs when skill versioning is out of the wave? | Question | Avery Cole | Open |
| Q-04 | OP-13: out-of-scope claims (injury, liability dispute, fraud, recovery) are not detected in Wave 1. | Risk | Avery Cole | Accepted for Wave 1 |
| R-01 | Agent accuracy on images, cut-off fields and DOCX files may miss the acceptance bar. | Risk | Lab team | Open (spike result pending) |

## 10. User Stories

[TBD — user stories not yet created. Run Workflow 3 to break this feature down.]
