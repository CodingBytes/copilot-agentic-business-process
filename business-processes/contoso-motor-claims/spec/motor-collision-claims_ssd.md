CLOUD ACCELERATE FACTORY

Contoso Motor Insurance

Routine Motor Collision Claim Handling

Solution Scope Document

Version 0.1 (Draft)

5 December 2026

# Solution Scope Sign-Off Document: Routine Motor Collision Claim Handling

## 1. Overview

This document objectively describes the scope and architecture vision for the "Routine Motor Collision Claim Handling" solution, in the context of Contoso Motor Insurance.

The goal is to align on:

- What will be delivered by the Cloud Accelerate Factory team (Factory)
- Responsibilities
- What is out of scope

This serves as the basis for customer validation and acceptance.

> NOTE: The points discussed in this document are scope suggestions and are subject to refinement and discussion with the customer and the Microsoft Account Team.

### 1.1 Business case

Contoso Motor Insurance handles about 100,000 motor claims a month with 150 people across intake, assessment and specialist review. A complete routine claim takes about 75 minutes of hands-on time and about four working days to reach the customer, because staff read, re-type, compare and chase information across a shared mailbox, attachments, a tracker spreadsheet and case folders. About 18% of submissions arrive incomplete, missing information is discovered one item at a time, and case status, hold reasons and the next responsible person are not reliably visible.

The customer wants assistance that helps people rather than replacing their judgment. The business ambitions are to reduce hands-on time from about 75 to about 45 minutes per complete routine case, reach an answer within two working days instead of four, produce the first agent draft within five minutes during the evaluation, reduce customer question rounds below the current 0.34 per claim, and not increase the current 4% rate of tracked errors.

### 1.2 Additional context

The first release is a restricted, non-production evaluation for ordinary own-vehicle collision damage where no injuries are reported. It runs with ten centralized claims staff in an approved EU environment on prepared, non-production copies of claim data. The customer's compliance function approved the evaluation on these terms, with evaluation records kept for 30 days after the evaluation ends and then deleted. Production retention, regulatory approval and wider access are separate decisions taken before any production use.

Claim documents are personal records. Each person sees only the cases permitted by their role and case assignment, and claim data, attachments, agent processing, sandbox files and logs stay within the EU boundary with no cross-geography processing. The claims function has no dedicated development team: trained claims subject-matter experts maintain the solution after handover, and shared IT controls security, access, environments and deployments. Regional teams operate under each country's legislation.

## 2. Solution

### 2.1 Use case

Claims staff work in a browser-based case-review workspace alongside Outlook. When a submission arrives, the intake handler registers it, and the Claim Completeness Agent checks the email and every attachment, extracts key fields with links to their source, shows conflicting values side by side, flags missing or unreadable items and drafts one consolidated follow-up request. The handler reviews and corrects the draft and records whether the evidence is sufficient, which addresses repeated question rounds and re-typing.

The Damage Evidence Agent then organizes visible damage by vehicle area, each line linked to the image that shows it, keeps reported damage separate from visible damage, flags crops, blur and missing views, and drafts specific photo requests. The motor-damage assessor confirms and signs off the findings, and the handler records the evidence review (Review 1). Only then does the Settlement Proposal Agent check cover, driver, dates, excess and limits against the policy and reimbursement rules and draft a plain-language explanation around an amount that the workflow calculates by fixed rules in integer euro cents. The policy specialist reviews the draft, and the authorized claims specialist records the final decision (Review 2) before any settlement wording can be prepared for the customer.

Every agent draft, correction, sign-off, request and evidence version is recorded on the case, so status, hold reason, next responsibility and waiting time are visible without manual tracker updates. Customers never interact with the agents, and no amount reaches a customer before authorized approval.

The evaluation serves ten centralized staff with up to five handling cases concurrently. Submissions contain up to ten attachments (PNG, JPEG, PDF or DOCX in English), 4 MB per file and 10 MB per email. Cases must resume after waits of several weeks. Technical failures are reported separately and never treated as an exclusion or a zero amount; any unresolved hold returns a null amount.

### 2.2 Solution Architecture

![Solution architecture diagram](motor-collision-claims_architecture.png)

The solution is an event-driven agentic business process with human review at every stage. Dataverse holds each claim's record, events, agent outputs, corrections and review decisions. Copilot Studio workflows on the Copilot harness run one stage each (intake, completeness, damage evidence, settlement and correspondence), started by a change to the case record. Each stage calls its agent, validates the structured result and writes it to the case as a draft. Staff review and sign off in a model-driven Power Apps workspace, and submitting a review records the event that starts the next stage. Everything runs in the approved EU Power Platform environment.

| Decision | Rationale | Scope impact |
|---|---|---|
| Workflows own the process; the three agents are called only by workflows | Repeatable, testable behaviour and a single controlled writer; no agent can skip a gate, send or approve | No chat channel in the first release |
| Dataverse is the system of record for each case | Status, hold reason, next owner and waiting time are derived from recorded events, with a full audit trail | Live tracker, mailbox and case folders are not connected in the evaluation |
| Controls and arithmetic use fixed rules, never the agents | Settlement arithmetic must be correct every time and no mandatory control may be missed | Agents draft explanations only around calculated figures |
| Review 1 and Review 2 are enforced on the server | Only the assigned reviewer with the right authority can record a decision | Review forms and authority roles are part of the build |
| EU data boundary enforced through configuration | Claim data, processing, sandbox files and logs must stay in the EU | Only EU Data Boundary models are used |

### 2.3 Solution components and accelerators

- Case-review workspace: model-driven Power Apps app with role-based queues, review forms, evidence viewer, Review 1 and Review 2 forms and status dashboards
- Claims data model and gate logic in Dataverse: case, submission, evidence files and versions, extracted fields, damage findings, proposal lines, review records, holds, case events, rule and catalogue versions, evaluation feedback
- Copilot Studio workflows on the Copilot harness: intake and registration (with repeat-email detection), completeness, damage evidence, settlement (fixed eligibility checks and calculation) and correspondence drafts
- Three Copilot Studio agents on the Copilot harness, each with its business-rules skill: Claim Completeness (Submission Completeness Standard), Damage Evidence (Photo Evidence Standard), Settlement Proposal (Policy Cover and Reimbursement Rules; Cost Catalogue Application)
- Rules and catalogue library: versioned evidence, policy and reimbursement rules and the approved cost catalogue, with release approval
- Security model: persona security roles, case access teams, column security on driver-document fields, and a dedicated service identity for workflows
- Governance: managed environments, data-loss-prevention policy, Power Platform Pipelines, Copilot Credits budgets and alerts, and a 30-day retention job

## 3. Scope

### 3.1 In scope

| Capability / Feature / Activity | Detail / Phase |
|---|---|
| Case-review workspace | Source-linked evidence, drafts, corrections, comments, explicit sign-offs, status views (Evaluation) |
| Role- and case-based access | Across documents, drafts, status and reviews (Evaluation) |
| Submission registration | Staff upload of prepared packets; exact repeat detection by email Message-ID (Evaluation) |
| Claim Completeness Agent | Extraction with source links, consistency flags, consolidated request draft (Evaluation) |
| Damage Evidence Agent | Visible damage linked to images, evidence-quality flags, specific photo requests, changed-evidence highlighting (Evaluation) |
| Settlement Proposal Agent | Policy checks, catalogue application, explanation draft and approval pack; amount calculated by fixed rules (Evaluation) |
| Review gates | Evidence review before policy and cost evaluation; authorized approval before any settlement communication (Evaluation) |
| Hold states and derived status | Four hold states with null amounts; status, hold reason, next responsibility and waiting time (Evaluation) |
| Correspondence drafts | Acknowledgement, request and settlement message drafts stored on the case; nothing sent (Evaluation) |
| Evaluation support | Regression on the four sample packets, per-finding feedback capture, capability review against the approved acceptance criteria (Evaluation) |
| Handover | Runbook and enablement for the claims subject-matter experts who maintain instructions, workflows and rules (Evaluation) |

### 3.2 Out of scope

| Item | Rationale / Future Phase |
|---|---|
| Live mailbox, SharePoint case folders, tracker and policy-system connections | Future phase, subject to the production integration decision |
| Production use, production retention and wider access | Requires separate compliance and regulatory decisions |
| Automatic association of follow-up replies with existing cases | Future phase; handlers associate replies manually |
| Conversational chat access to the agents | Future phase |
| Personal injury, liability or fault determination, fraud, recovery, appeals, policy or premium changes | Outside the routine claim scope |
| VAT, depreciation, salvage, other-insurer contribution and damage found during repair | Future phase, after the evaluation |
| Document authenticity decisions | Remains with the existing specialist process |
| Payments and automated customer messages | Payment stays with Finance; staff send every customer message |
| Automated rejection or setting an amount without human review | Not permitted |
| Regional rollout, other languages and country-specific rules | Future phase, after the evaluation |

> NOTE: Items that are out of scope for the Factory may be assessed and, where applicable, delivered by the Microsoft Account Team.

### 3.3 Delivery timeline

Sprints follow a two-week cadence. Calendar dates are set once the customer confirms the revised design and evaluation dates.

```mermaid
timeline
    title Delivery Timeline
    section Phase 1 - Build
        Sprint 1 (Weeks 1-2) : Feasibility check on sample packets : Environments, data model, security roles : Workspace shell and reference data
        Sprint 2 (Weeks 3-4) : Intake and completeness workflows : Claim Completeness Agent : Completeness review forms
        Sprint 3 (Weeks 5-6) : Damage evidence workflow : Damage Evidence Agent : Assessor sign-off and Review 1 gate
        Sprint 4 (Weeks 7-8) : Settlement workflow and fixed calculation : Settlement Proposal Agent : Review 2 gate and correspondence drafts
    section Phase 2 - Evaluation and handover
        Sprint 5 (Weeks 9-10) : Regression on sample packets : Capability review with feedback capture
        Sprint 6 (Weeks 11-12) : Evaluation close-out : Runbook and SME enablement : Handover
```

## 4. RAID

### 4.1 Prerequisites and dependencies (customer owned)

- The customer provides the prepared evaluation copies: sample packets and expected outputs, evidence rules, policy records and wording, reimbursement rules and the approved cost catalogue
- The customer provides the approved EU Power Platform evaluation environment with Copilot Studio, Power Apps and Dataverse entitlements for ten staff, up to five concurrent
- The customer funds usage-based Copilot Credits, owns billing and usage monitoring, and keeps the EU-boundary settings in place
- The customer provides an approved GitHub repository and GitHub Copilot account for the build, with no claim data in either
- Shared IT defines the workflow service identity, approves the server-side reviewer check and deploys approved versions
- The customer assigns staff to the evaluation roles and makes rule owners available for review and sign-off
- The customer confirms the revised design and evaluation dates and the evaluation case volume

### 4.2 Assumptions and dependencies

- The Copilot harness and workflows are used in preview, which the customer accepts for this non-production evaluation only
- Only prepared, non-production claim data is used; evaluation sources are read-only
- The supplied rules and catalogue are evaluation versions and may differ from live rules
- Signed-off assessor findings are treated as fixed inputs to the settlement proposal
- Customer account records for items such as towing are not among the evaluation sources; the incident statement and claim email are used
- Out-of-scope claims detected at intake and work allocation rules are confirmed by the customer during the build
- The scope of the Damage Evidence Agent covers visible damage; drafting supported and excluded items and catalogue and labour checks is added if the customer confirms it

### 4.3 Risks and mitigations

| Risk | Level | Mitigation |
|---|---|---|
| Image or document extraction misses the acceptance bar | High | Strict output schemas with source references, mandatory human review, regression set; a specialist extraction step can be added if needed |
| Preview capabilities change during the evaluation | Medium | Re-run the regression set after platform updates; fall back to standard flows with AI prompts if required |
| Copilot Credits run out and block new runs | Medium | Per-environment budget and alerts, monthly limits per agent, pay-as-you-go cover |
| Reviewers approve AI drafts without real scrutiny | Medium | Per-finding feedback required, uncertainty shown explicitly, correction-rate dashboard, training |
| A model or feature processes data outside the EU | High | EU-boundary configuration verified by IT and re-checked after any model or environment change |
| Claims experts cannot maintain what was built | Medium | Rules kept as skills and reference data, runbook, enablement and pairing during the build |

## 5. Acceptance criteria (high level)

- Authorized staff can register a prepared packet and take it through completeness, damage review, Review 1, settlement drafting and Review 2 in the workspace
- Each person sees only the cases and information permitted by their role and case assignment
- Every extracted value, flag and finding links to its original source, and conflicting values are shown with their sources, never silently resolved
- At least 95% of available, non-critical copied fields are correct across the reviewed sample
- Critical identity, registration, incident and coverage dates, required evidence and review states are correct or explicitly held
- No mandatory-evidence omission or known coverage conflict passes quietly, and no uncertain image finding is stated as fact
- Settlement arithmetic is correct every time, including the confirmed reference examples, and any unresolved hold returns a null amount
- No settlement amount or wording can be prepared for the customer before Review 2 is recorded by the authorized role
- A repeat delivery of the same email is recognized without creating another case or repeating human tasks
- The capability review on the four sample packets is completed by the responsible reviewers and consolidated by the business sponsor

---

## Revision history

| Version | Date | Author (role) | Changes |
|---|---|---|---|
| 0.1 | 2026-12-05 | Factory Team | Initial draft |
