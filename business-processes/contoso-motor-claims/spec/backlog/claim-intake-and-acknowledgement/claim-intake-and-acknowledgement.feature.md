# Feature Specification

**Feature Name:** Claim Intake and Acknowledgement  
**Feature ID:** FEAT-001  
**Date:** 2026-12-10  
**Author(s):** Factory Product Owner Agent  
**Status:** Draft  
**Priority:** Must Have  
**Type:** Feature

---

## 1. Overview

A claim reviewer (Claims Intake Handler) uploads a supplied copy of a claim submission (the email and its attachments). The process registers it as a new claim case, keeps the email and every attachment with the case, and acknowledges the intake by recording it in the business process history. Recording the acknowledgement starts the completeness check (FEAT-002).

This feature is the entry point of **Wave 1** (intake → completeness → damage evidence → human review of the damage report). In this wave the intake path is the happy path only: every submission is assumed to be a new, in-scope claim with all attachments present and readable. Intake is by staff upload of supplied copies only. Mailbox-triggered intake is out of scope, in line with the approved evaluation boundary (ACCESS-2026-11-05).

---

## 2. Business Context

### 2.1 Problem Statement
Handlers currently receive claim submissions by email and re-type details into case records. Case status, hold reasons and next owner are not reliably visible (PRD 2.2). A claim needs a registered case, with its evidence kept together, before any agent or reviewer can work on it.

### 2.2 Business Value
- Every submission becomes a case with a traceable starting point in the business process history.
- Evidence is kept with the case from the first moment, so later agents and reviewers work from the same files.
- Registration and acknowledgement are automatic, so no handler has to create the case by hand.

### 2.3 Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Submissions registered as a case with email and all attachments stored | 100% of Wave 1 test packets (EX-01) | Wave 1 test run |
| Intake acknowledgement present in business process history | 100% of registered cases | Business process history check |
| Time from email arrival to registered case | [TBD — requires stakeholder input] | [TBD] |

---

## 3. User Personas & Scenarios

### 3.1 Target Personas

| Persona | Role | Key Need |
|---------|------|----------|
| Riley Hart | Claims Intake Handler (`Claim Reviewer` in Wave 1) | A registered case with the email and attachments already in place, so nothing is re-typed |
| Avery Cole | Head of Claims Operations | Evidence that each submission was received and registered, and when |
| Customer (external) | Claim submitter | Does not use the solution; no direct interaction in Wave 1 |

### 3.2 User Scenarios

#### Scenario 1: Handler uploads a supplied claim packet
- **As a** claims intake handler
- **I want to** upload a supplied claim email and its attachments and have them registered as a case
- **So that** the claim can move to completeness checking without manual re-typing
- **Context:** A supplied packet such as EX-01 (Morgan Vale; email file plus 6 attachments: two driver cards, incident statement, three photos).

#### Scenario 2: Operations checks that a submission was received
- **As a** head of claims operations
- **I want** the business process history of a case to show when intake happened and what was received
- **So that** I can answer "was this received and registered?" without searching the supplied files
- **Context:** A manager or customer asks about progress.

---

## 4. Functional Requirements

### 4.1 Core Capabilities

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | A user with the `Claim Reviewer` role can upload a supplied claim packet (the email file and its attachments), and the upload starts one intake run. | Must | Mailbox-triggered intake is out of scope. The upload mechanism (Workflow Console intake screen or simple form) is [TBD — Solution Spec open item 19]. See Q-01. |
| FR-02 | Intake registers a new claim case with a unique claim reference and starts a business process instance for it. | Must | Reference format [TBD — requires stakeholder input]. Samples use `CLM-LAB-001`. |
| FR-03 | Intake stores the email (sender, recipient, date, subject, body, internet Message-ID, received time) and links it to the case. | Must | Message-ID is stored for later use. It is not used for repeat detection in Wave 1. |
| FR-04 | Intake stores every attachment as evidence on the case, keeping its file name, type and size, and links it to the case. | Must | Wave 1 assumes all required attachments are present, readable and within file limits (up to ten attachments, 4 MB per file, 10 MB per email package; rule C02). |
| FR-05 | Intake acknowledges the submission by writing an intake-acknowledged entry in the business process history, including the claim reference, received time, sender and the list of stored attachments. | Must | "Acknowledge" means a history record. No acknowledgement message is sent to the customer in Wave 1 [TBD — confirm]. |
| FR-06 | Recording the acknowledgement makes the case ready for the Claim Completeness Agent step (FEAT-002) without any person acting. | Must | No workflow calls another directly. The next stage starts from the recorded step. |
| FR-07 | If intake fails (for example storing a file fails), the failure and its reason are recorded in the business process history and the next stage is not started. | Should | Full failure handling and retries are not designed in Wave 1. |

### 4.2 Data Requirements
- **Inputs:** claim email (headers, body) and attachments (PNG, JPEG, PDF, DOCX), supplied as copies and uploaded by staff. No live mailbox access.
- **Outputs:** claim case record, stored email, stored attachments, intake-acknowledged history entry.
- **Retention:** [TBD — evaluation records are kept 30 days after the evaluation ends, then deleted (PRD 6); the retention job itself is outside Wave 1].
- **Out of Wave 1 scope:** repeat-submission detection, new-evidence-for-existing-case handling, missing, unreadable or over-limit files, out-of-scope claim indicators (OP-13), non-English emails.

---

## 5. Non-Functional Requirements

| Category | Requirement | Target |
|----------|-------------|--------|
| Security | Claim data, attachments and logs stay inside the approved EU environment (EU Data Boundary). | No cross-geography processing |
| Security | Access to the case and its evidence follows role-based and case-based permissions; seeing a record never grants approval. | [TBD — Wave 1 scope of case-level access; OP-15] |
| Auditability | Every intake produces a history record that cannot be silently altered. | 100% of cases |
| Performance | Time from arrival to registered case | [TBD — requires stakeholder input] |
| Scalability | Evaluation volume | Ten centralized staff, up to five concurrent; claim volume per day [TBD] |
| Language | English-language submissions only | Per rule C02 |

---

## 6. UI/UX Considerations

- **Interaction Pattern:** None. Intake is automatic and event-driven.
- **Key Screens/Views:** The new case and its intake entry appear in the case timeline of the Workflow Console. No dedicated screen is built in this feature.
- **Design References:** PRD 3.3 Process 1; Solution Spec 4.1 data flow.

---

## 7. Dependencies & Integrations

### 7.1 Dependencies

| Dependency | Type | Status | Impact |
|------------|------|--------|--------|
| BusinessProcessCore (instance, step and history records, Business Process API) | Service | Available (installed and verified in the dev environment) | Blocking |
| Upload mechanism for supplied packets (intake screen or simple form) | Feature / UI | [TBD — Solution Spec open item 19] | Blocking |
| `Claim Reviewer` security role (Claims Intake Handler) | Security | [TBD — to be defined for the process] | Blocking |
| Supplied packet copies (EX-01 to EX-04) | Data | Available | Non-blocking |
| FEAT-002 Claim Completeness Agent | Feature | Planned | Non-blocking for this feature, which only records readiness |

### 7.2 Integrations
- None. The shared Outlook claims mailbox is not connected: mailbox-triggered intake is out of scope and the evaluation uses supplied copies only.

---

## 8. Acceptance Criteria

- [ ] **AC-01:** Given a user with the `Claim Reviewer` role uploads a supplied packet (email and attachments), when intake runs, then exactly one claim case is registered with a unique claim reference.
- [ ] **AC-01a:** A user without the `Claim Reviewer` role cannot upload a packet.
- [ ] **AC-02:** The stored email and every attachment (all 6 for EX-01) are linked to the case and can be opened by an authorized user.
- [ ] **AC-03:** The business process history of the case contains an intake-acknowledged entry with the claim reference, received time, sender and attachment list.
- [ ] **AC-04:** After the intake-acknowledged entry is recorded, the case is ready for the completeness step with no manual action.
- [ ] **AC-05:** No message is sent to the customer by this feature.
- [ ] **AC-06:** No claim data leaves the approved EU environment.

---

## 9. Open Questions, Risks and Blockers

| # | Item | Type | Owner | Status |
|---|------|------|-------|--------|
| Q-01 | Upload mechanism for supplied packets: Workflow Console intake screen or simple form (Solution Spec open item 19). A screen is not covered by FEAT-005. Decision: it stays an open question under this feature and is not a separate feature in Wave 1. | Question | Lab team, Avery Cole | Open |
| Q-02 | Does "acknowledge" include sending an acknowledgement to the customer (PRD 3.3 has the handler send one)? | Question | Avery Cole | Open |
| Q-03 | Claim reference format and who or what generates it | Question | Avery Cole | Open |
| Q-04 | Mapping of fields between core tracking tables and Contoso claim tables (Solution Spec open item 20) | Question | Lab team | Open |
| R-01 | The "no edge cases" assumption means repeats and incomplete packets are not handled and may create duplicate cases in Wave 1 testing. | Risk | Avery Cole | Accepted for Wave 1 |

## 10. User Stories

[TBD — user stories not yet created. Run Workflow 3 to break this feature down.]
