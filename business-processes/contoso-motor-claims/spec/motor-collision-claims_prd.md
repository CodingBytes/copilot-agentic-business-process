# Product Requirement Description (PRD): Routine Motor Collision Claim Handling

**Customer:** Contoso Motor Insurance
**Solution identifier:** motor-collision-claims
**Document Version:** 1.2
**Date:** 5 December 2026
**Author(s):** Factory Analyst Agent
**Status:** Draft v1.2. Discovery review approved 5 December 2026. Updated with Contoso's discovery follow-up answers (5 November 2026) and the policy, evidence and decision controls meeting (6 November 2026). All P0 open points for the restricted evaluation are closed; production decisions remain open.

---

## 1. Executive Summary

Contoso Motor Insurance handles about 100,000 motor claims a month worldwide (around 5,000 new claims on a normal working day, peaks of 6,000) with 150 people across intake, assessment and specialist review: ten in a centralized team and 140 in regional teams working under each country's legislation. A complete routine claim takes about 75 minutes of hands-on time across roles and about four working days to reach the customer. About 18% of initial submissions are missing required information or usable evidence, and the gaps are often discovered one at a time, leading to repeated rounds of questions.

Most of the effort goes into reading, re-typing, comparing and chasing information spread across a shared claims mailbox, attachments, a tracker spreadsheet and case folders. Case status, hold reasons and the next responsible person are not reliably visible, which slows handovers and progress updates.

This PRD specifies a staff-facing solution for **ordinary own-vehicle collision damage with no injuries reported**. Three agents prepare work for people to review; people keep every judgment, sign-off and customer message:

1. **Claim Completeness Agent:** checks the incoming email body and attachments for completeness and consistency, identifies missing, unreadable or conflicting information, and prepares one consolidated follow-up request.
2. **Damage Evidence Agent:** extracts and organizes visible damage lines and supporting evidence from collision images for the assessor's review.
3. **Settlement Proposal Agent:** validates the applicable policy and reimbursement rules, then drafts a settlement (repair reimbursement) proposal and explanation using reviewed damage evidence and the approved cost catalogue.

All work is coordinated in an internal case-review workspace that records agent drafts, human corrections, sign-offs, requests and evidence versions, so status, hold reason, next responsibility and waiting time are visible end to end. Two control points are preserved: a recorded human evidence review before policy and cost evaluation, and approval by the authorized claims specialist before any settlement communication.

Business ambitions (not commitments): reduce hands-on time from about 75 to about 45 minutes per complete routine case, reach an answer within two working days instead of four, produce the first agent draft within five minutes during the first-release evaluation, and not increase errors.

The first release is a restricted evaluation with ten centralized staff, up to five handling cases concurrently, run in an approved EU environment on prepared, non-production copies of claim data. Customers continue to email the team and never interact with the agents directly.

**Update in v1.1:** Contoso's discovery follow-up answers (Avery Cole, 5 November 2026, with 21 supporting records) supplied sample input packets and expected outputs, the evidence rules, policy wording and reimbursement rules, the approved cost catalogue, a measured October baseline, a source-access matrix and a draft set of acceptance criteria. Ownership and the delivery model are now confirmed. What remains open centres on items Contoso itself flagged for its policy-controls meeting: Casey Rowan's confirmation of how the policy and reimbursement rules apply, the per-agent acceptance criteria and control thresholds, and evaluation retention, audit handling and data-protection approval.

**Update in v1.2:** At the policy, evidence and decision controls meeting on 6 November 2026, Contoso confirmed the remaining evaluation decisions:
- **Policy rules (Casey Rowan):** confirmed how the policy and reimbursement rules apply, including the excess-then-limit order and the EUR 1,450.00 reference explanation.
- **Evaluation controls (Jordan Finch):** approved the restricted evaluation on the supplied copies, with work records kept for 30 days after it ends and then deleted.
- **Acceptance criteria (Avery Cole and Jordan Finch):** approved, with clarifications.

Production retention, regulatory approval and wider access remain Jordan's decisions before any production use. Avery stated that this is not production approval.

---

## 2. Business Scenario Description

This PRD covers a single business scenario, **Routine motor collision claim handling**. At the user's request, all business processes identified in discovery (intake, damage evaluation, settlement proposal, and case coordination) were merged into this one scenario.

### 2.1 Problem Statement

Staff spend most of a routine claim reading, re-typing, comparing and chasing information across emails, attachments, a tracker spreadsheet and case folders. Missing information is often discovered piecemeal, causing several rounds of questions; cases wait without a clear reason or owner; and customers see days without visible progress. Leadership is asking what the organization is doing with AI, but the business wants assistance that helps people rather than replacing their judgment, and that does not make uncertain information look settled.

### 2.2 Current State

- **Intake:** customers email a shared claims mailbox with a description and attachments (driving licence images, incident statement, photographs). The subject line may lack the policy reference. A handler reads the email, searches earlier correspondence and the tracker for an existing case, creates a tracker row (customer name, policy reference, vehicle registration, incident date, submission date, handler, status, documents received), saves attachments to a case folder and sends an acknowledgement. There is no automatic intake or document checking.
- **Completeness and consistency:** the handler reads every attachment (important details can be on a last page or in an earlier email) and compares names, driver-document identifiers and dates, policy reference, registrations, vehicle descriptions and incident date across the email, statement and policy record. Conflicting values must be clarified, not chosen between.
- **Follow-up:** requests for missing information are sent by email and noted in the tracker as "waiting", often without stating what is missing or when it was last requested. Replies can get lost in threads, especially when the handler is away or the customer omits the reference.
- **Damage review:** the assessor reads the statement, inspects photographs and records visible damage, separating what is visible from what the driver reported and from what photos cannot show (hidden damage, suspension, chassis alignment, total loss). Blurred or insufficient photos lead to a request for clearer pictures or an on-hold status.
- **Repair items:** the assessor maps reviewed damage to the approved cost catalogue, excludes damage not caused by this collision, and checks labour is not paid twice. Missing catalogue prices are referred for specialist review.
- **Policy check:** once documents and damage evidence are reviewed, the policy specialist confirms cover, driver, dates, excess and limits. Handlers can do routine lookups; exceptions go to the policy specialist.
- **Proposal:** a handler calculates the proposal in a spreadsheet from reviewed findings, the cost catalogue, policy details and checked items, and writes the explanation (covered items, exclusions, excess). The authorized claims specialist reviews and decides whether it can be communicated. The handler then prepares the customer communication and updates the record. Finance handles payment separately.
- **Status and handover:** each person updates the tracker manually; updates slip on busy days. Handovers require reconstructing the case from the tracker, folder and email thread; customers may be asked to resend items already received.

**Key pain points:** manual re-typing; reading every attachment from scratch; conflicting values hidden by a single copied value; questions sent one at a time; vague requests for better evidence; unclear hold reasons and next owner; duplicate or missed reviews; outdated findings after new evidence arrives; slow answers to progress questions.

### 2.3 Desired Future State

- Each new submission is checked for completeness and consistency on arrival. The first reply is one acknowledgement plus, where needed, one consolidated and specific request (for example, "licence expiry date cut off", "need a wider view of the front-left corner").
- Staff start from drafts in which every extracted value, flag and finding links to its source document or image, so verification is faster than re-reading.
- Conflicting values are shown side by side with their sources, never silently resolved.
- The assessor starts from an organized list of visible damage linked to images, with evidence-quality issues flagged.
- The settlement proposal and explanation are drafted from signed-off damage items, the approved cost catalogue and the applicable policy and reimbursement rules; exceptions and missing prices are routed to the policy specialist.
- The case workspace records every agent draft, human correction, sign-off, request and evidence version. Status, hold reason, next responsibility and waiting time are derived from these records rather than manual tracker updates.
- Repeat delivery of the same email (same internet Message-ID) is recognized against the existing case without creating another case or repeating human tasks; a different message is never merged automatically; a new incident under the same policy is a separate claim. Automatic association of follow-up replies with an existing case is outside the first hands-on scope (rule R05); handlers associate replies manually.
- People keep all judgments, sign-offs and customer communications. No amount or settlement wording reaches a customer before the authorized claims specialist approves.

### 2.4 Success Metrics

Baselines come from extract **BASELINE-2026-11-05**: 100 QA-reviewed, closed routine collision claims from 1 to 31 October 2026, of which 82 were complete at first submission. Prepared by Riley Hart and confirmed by Avery Cole. This is a review sample, not total monthly volume.

| # | Metric | Definition | Current baseline | Target / ambition |
|---|--------|------------|------------------|-------------------|
| 1 | Hands-on time per initially complete case | Intake, assessment and specialist-review effort combined, excluding waiting | 75 minutes (6,150 min / 82 cases) | About 45 minutes |
| 2 | Elapsed time per initially complete case | Working days from receipt to the approved answer | 4 working days (328 / 82) | 2 working days |
| 3 | Initially incomplete submissions | At least one required item or usable evidence missing at first submission | 18% (18 / 100) | Fewer rounds of questions (see metric 4) |
| 4 | Customer question rounds per claim | One consolidated outbound request plus the customer's reply; reminders are not new rounds | 0.34 (34 / 100) | Fewer than 0.34 on a comparable population |
| 5 | Claims with any tracked error (unique cases) | Missed or wrong coverage date, confused driver identity, or amount communicated before specialist approval, recorded in the QA log even if later corrected | 4% (4 / 100): coverage date 2%, driver identity 1%, premature amount 1% | No increase |
| 6 | Time to first agent draft (evaluation) | From submission available to first agent draft | Not applicable today | Within 5 minutes |

Comparisons must use the same definitions, error categories and denominators, and keep complete routine cases separate from cases awaiting evidence or specialist investigation. The four supplied input packets support a capability review; they do not establish a representative post-change error rate or prove the time savings. The quality review and the business time-saving comparison are separate activities. Avery Cole describes the 45-minute and two-day figures as business ambitions, not commitments.

### 2.5 Scenario Scope & Dependencies

**In scope: business processes (as approved in discovery review)**

| # | Business process |
|---|------------------|
| P1 | Receive the submission, recognize repeat emails, register the claim |
| P2 | Check documents are complete and details are consistent |
| P3 | Request missing information and attach later replies to the right claim |
| P4 | Review damage photos and record findings |
| P5 | Map confirmed damage to approved repair items (supported and excluded items, catalogue and labour checks) |
| P6 | Check cover, driver, dates, excess and limits |
| P7 | Calculate the proposal and write the explanation |
| P8 | Authorized specialist approval and customer message |
| P9 | Track case status, hold reasons and responsibility |
| P10 | Hand a case to a colleague without repeating work |
| P11 | Answer customer and manager progress questions |

**Claim types in scope:** ordinary own-vehicle collision damage where no injuries are reported.

**Out of scope:** personal injury; liability disputes and fault determination; appeals; policy changes; document authenticity decisions (doubts go to the existing specialist process); additional damage found during repair; complex policy conditions, VAT, currency, depreciation, salvage or other-insurer contribution; suspected fraud; recovery from another insurer; payment (handled by Finance); premium changes; customer self-service or direct customer interaction with agents; any automated decision to reject a claim or set an amount without human review.

**Dependencies on other business scenarios:** *None*. This is the only business scenario in the engagement.

**External dependencies (outside this solution):**

| # | Dependency | What is shared or depends on | Impact on this scenario |
|---|------------|------------------------------|-------------------------|
| 1 | Shared Outlook claims mailbox | Live channel for receiving submissions and preparing staff-reviewed correspondence | Evaluation uses supplied copies only (claim-input-examples and individual files); no live mailbox access is granted. Evaluation messages remain drafts |
| 2 | Finance payment process | Pays approved settlements, separately | Payment execution is disabled and out of scope; hand-off definition deferred (OP-14) |
| 3 | Policy team's controlled reference store | Policy records and wording (owner Casey Rowan) | Evaluation reads supplied versions `policies.json` and `policy-wording.md`, read-only |
| 4 | Assessor's controlled cost catalogue | Approved repair prices CAT-2026-11-05 (owner Jamie Park) | Evaluation reads the supplied version, read-only |
| 5 | Restricted SharePoint case folders and claims tracker | Live evidence and case progress | Not connected in the evaluation; the workspace creates its own evaluation case records, tasks, history and drafts |
| 6 | Data protection and controls (Jordan Finch) | Evaluation approval; production retention, regulatory approval and wider access | Restricted evaluation approved on 6 Nov 2026 (supplied copies, approved participants, 30-day retention of evaluation records). Production decisions are open (OP-21) |
| 7 | Shared IT services (Quinn Brooks) | Security, identity and access, environments, connections, deployment and platform support | IT reviews technical configuration and deploys approved versions |

---

## 3. Business Processes & User Roles

### 3.1 Business Process Overview

The end-to-end journey runs from the customer's first email to an approved settlement proposal communicated by staff. Agents attach at intake, damage review and proposal preparation; humans review and sign off at each stage; the case workspace records everything and derives status.

```mermaid
flowchart TD
    C([Customer emails claims mailbox]) --> A1[Claim Completeness Agent drafts extraction, flags and follow-up request]
    A1 --> H1{Handler Riley reviews completeness}
    H1 -- Information missing --> R1[Handler sends one consolidated request from mailbox]
    R1 --> W1[Case on hold: waiting for customer, with reason]
    W1 --> C2([Customer replies with new evidence])
    C2 --> A1
    H1 -- Sufficient --> A2[Damage Evidence Agent drafts visible damage lines and evidence-quality flags]
    A2 --> H2{Assessor Jamie signs off damage review, supported and excluded items, catalogue and labour checks}
    H2 -- Evidence insufficient --> R2[Specific photo or view request drafted for handler]
    R2 --> R1
    H2 -- Signed off --> H3[Handler records completed evidence review with assessor findings]
    H3 --> A3[Settlement Proposal Agent checks policy and reimbursement rules, drafts amount and explanation]
    A3 --> H4{Policy specialist Casey reviews draft and exceptions}
    H4 -- Exception or missing price --> X1[Policy specialist resolves or refers]
    X1 --> A3
    H4 -- Reviewed --> H5{Authorized claims specialist Avery approves}
    H5 -- Rejected or changes --> A3
    H5 -- Approved --> M1[Handler sends reviewed customer message from mailbox]
    M1 --> F([Finance handles payment separately])
    WS[(Case workspace: drafts, sign-offs, requests, evidence versions, status, hold reason, next owner)]
    A1 -.-> WS
    A2 -.-> WS
    A3 -.-> WS
    H1 -.-> WS
    H2 -.-> WS
    H4 -.-> WS
    H5 -.-> WS
```

### 3.2 User Roles & Personas

#### Role 1: Claims Intake Handler (e.g., Riley Hart)
- **Description:** Handles incoming submissions, document checks, customer requests and customer communication; in the evaluation, performs the completeness handling and review on behalf of Avery Cole.
- **Responsibilities:** Register claims; check completeness and consistency; send follow-up requests; record that the documents and evidence are sufficient; record the completed evidence review with the assessor's findings before policy and cost evaluation; prepare and send customer messages after approval.
- **Pain Points:** Re-typing details already in the email or scans; reading every attachment; values that conflict across documents; questions discovered one at a time; replies lost in threads; repeated progress questions; customers resending duplicates.
- **Needs:** A source-linked extraction with flags; one consolidated draft request; a clear view of what has been checked and what is awaited; recognition of repeat emails.

#### Role 2: Motor-Damage Assessor (e.g., Jamie Park)
- **Description:** Reviews collision evidence and records damage findings; accountable for the Damage Evidence Agent's output and for the damage review sign-off.
- **Responsibilities:** Record visible damage, separated from reported claims and from what photos cannot show; decide whether evidence is sufficient; sign off supported and excluded items and catalogue and labour checks; refer missing catalogue prices.
- **Pain Points:** Writing the first description from scratch; crops of one image mistaken for extra angles; blurred photos; vague requests for better photos; risk of using outdated findings after corrected evidence arrives.
- **Needs:** Visible damage organized by vehicle area and linked to images; evidence-quality flags; drafts of specific photo requests; highlighting of evidence changes since the last review.

#### Role 3: Policy Specialist (Casey Rowan)
- **Description:** Confirms cover, driver, dates, excess and limits and handles policy exceptions; accountable for policy calculations and the draft settlement proposal.
- **Responsibilities:** Review the Settlement Proposal Agent's policy checks, calculation and explanation; resolve exceptions and missing catalogue prices.
- **Pain Points:** [TBD — not described in discovery; policy discussion with Casey Rowan and Jordan Finch pending]
- **Needs:** A drafted policy check and proposal with the reasoning and sources shown; exceptions clearly routed.

#### Role 4: Authorized Claims Specialist (Avery Cole during the restricted evaluation)
- **Description:** Holds authority to approve the final settlement proposal before it can be communicated.
- **Responsibilities:** Review evidence and proposed amount; record approval or rejection explicitly in the workspace.
- **Pain Points:** Risk that a professional-looking draft is treated as a commitment.
- **Needs:** One view of evidence, findings, policy check, proposal, explanation and prior sign-offs; explicit approval recording.

#### Role 5: Head of Claims Operations / Operations Manager (Avery Cole)
- **Description:** Business sponsor; accountable for the Claim Completeness Agent's output; oversees case flow.
- **Responsibilities:** Know which cases need information, who acts next, what has been reviewed and how long cases have waited; answer customer progress questions.
- **Pain Points:** "Waiting" statuses without reason or owner; unclear whether a delay is internal or the customer's; opening every email to answer a progress question.
- **Needs:** Workspace views of status, hold reason, next responsibility and waiting time.

#### Role 6: Compliance and Controls Lead (Jordan Finch)
- **Description:** Owns controls, data protection and decision-authority principles.
- **Responsibilities:** Ensure no increase in errors; protect access to personal records; run the separate data protection, security and retention review.
- **Pain Points:** Summaries that make uncertain information sound settled; risk of broader access to personal records.
- **Needs:** Source traceability; role- and case-based access; explicit sign-offs; audit evidence.

#### Role 7: IT and Business Support Lead (Quinn Brooks)
- **Description:** Represents IT and business support.
- **Responsibilities:** Existing tools; permissions; practical options later.
- **Needs:** Any solution respects the signed-in person's permissions and case assignment.

#### Role 8: Customer (external; does not use the solution)
- **Description:** Submits claims and evidence by email; receives staff-reviewed messages.
- **Pain Points:** Days without visible progress; repeated questions ("moving goalposts"); conflicting replies after resending.

### 3.3 Process Breakdown

#### Process 1: Intake, completeness and follow-up (P1–P3)
**Description:** From email arrival to a recorded decision that documents and evidence are sufficient for damage review. Roles: customer, intake handler, Claim Completeness Agent.

**Sub-processes:**
- **Sub-process 1.1 (P1) Receive and register:** recognize repeat delivery of the same internet Message-ID against the existing case (one case, no repeated human tasks, repeated delivery recorded); never merge a different message automatically; treat a new incident under the same policy as a new claim; register new claims in the case workspace; handler prepares the acknowledgement.
- **Sub-process 1.2 (P2) Completeness and consistency check:** the agent applies rules C01 to C03 (EVIDENCE-2026-11-05): it records each received file, its role and readability; extracts claimant, policy, insured vehicle, incident date and location with source links; compares insured-driver identity, licence identifier and validity dates, registration, policy identifier and incident-local date across the email, statement and policy record; and flags missing, unreadable or conflicting information. The insured driver's readable licence image is required; the other driver's card is useful but not mandatory. The handler reviews and corrects; completion of the evidence check is recorded later in Review 1.
- **Sub-process 1.3 (P3) Consolidated request and reply handling:** the agent drafts one consolidated, specific request naming the person and document, asking the customer to quote the claim reference and confirming that documents already received are retained; the handler edits it and staff send it (in the evaluation, correspondence stays as drafts). The case shows hold state `NEEDS_INFORMATION` with the reason and request date. Handlers attach new evidence to the existing case manually, and any affected review is reopened; automatic follow-up association is outside the first hands-on scope.

**Flow Diagram:**
```mermaid
flowchart TD
    E([Email arrives in claims mailbox]) --> D{Exact repeat of a known submission?}
    D -- Yes, same Message-ID --> L[Record repeated delivery on existing case, no new case or tasks]
    D -- No --> N{Reply or new evidence for an open case?}
    N -- Yes --> HC[Handler associates it with the case manually]
    HC --> AT[Attach to existing case and reopen affected reviews]
    N -- No, new incident --> REG[Register new claim in case workspace]
    REG --> ACK[Handler sends acknowledgement]
    REG --> CA[Claim Completeness Agent extracts fields with sources and flags missing, unreadable or conflicting items]
    AT --> CA
    CA --> HR{Handler reviews and corrects}
    HR -- Gaps found --> RQ[Agent drafts one consolidated request; handler edits and sends]
    RQ --> HOLD[Hold NEEDS_INFORMATION: reason and date recorded]
    HR -- Sufficient --> OK[Handler confirms completeness; evidence gate recorded later in Review 1]
    OK --> NEXT([To damage review])
```

#### Process 2: Damage review and repair items (P4–P5)
**Description:** From sufficient evidence to a signed-off damage review including supported and excluded items and catalogue and labour checks. Roles: assessor (accountable), Damage Evidence Agent, intake handler.

**Sub-processes:**
- **Sub-process 2.1 (P4) Visible damage review:** the agent extracts visible damage lines by vehicle area, each linked to the image(s) that show it; separates visible findings from reported statements; flags duplicate images, crops of the same image, blur and missing views; states what photos cannot establish. The assessor confirms or corrects.
- **Sub-process 2.2 Evidence request:** if evidence is blurred, inadequate or contradictory (rule E02), the customer's reported damage stays unverified, the case is held as `EVIDENCE_REVIEW_REQUIRED`, and a specific request (which area, which view) or assessor review is drafted for the handler. No priced proposal is prepared.
- **Sub-process 2.3 (P5) Supported and excluded items, catalogue and labour checks:** the assessor signs off supported items, excluded items (for example, earlier damage recorded in a policy condition note) and catalogue and labour checks (no double-counted labour). Missing catalogue prices are referred for specialist review, never estimated. [TBD — whether the Damage Evidence Agent drafts the supported and excluded items and catalogue and labour checks for the assessor's sign-off, or the assessor performs this step without agent assistance; see OP-12]
- **Sub-process 2.4 Review 1 (evidence gate):** after Jamie signs off the damage findings and catalogue mapping, Riley records the document and evidence approval in the case's Review 1 form in the workspace, with reviewer identity and role, time, decision, comments, corrections and source, evidence and rule versions. Policy and cost evaluation cannot start until Review 1 is recorded. Evidence approval does not grant settlement authority.

**Flow Diagram:**
```mermaid
flowchart TD
    S([Evidence recorded as sufficient]) --> DA[Damage Evidence Agent drafts visible damage lines linked to images and evidence-quality flags]
    DA --> J{Assessor Jamie reviews}
    J -- Insufficient evidence --> PR[Specific photo or view request drafted]
    PR --> H[Handler sends request; case on hold]
    J -- Confirmed or corrected --> IT[Supported and excluded items, catalogue and labour checks]
    IT --> MP{Catalogue price missing?}
    MP -- Yes --> REF[Refer to specialist review, no estimate]
    MP -- No --> SO[Assessor signs off damage review]
    REF --> SO
    SO --> RR[Handler records completed evidence review with assessor findings]
    RR --> NEXT([To policy and cost evaluation])
```

#### Process 3: Policy check, proposal and approval (P6–P8)
**Description:** From the recorded evidence review to an approved proposal communicated by staff. Roles: Settlement Proposal Agent, policy specialist (accountable for policy calculations and draft proposal), authorized claims specialist, handler; Finance downstream.

**Sub-processes:**
- **Sub-process 3.1 (P6) Policy check:** the agent applies the eligibility checks in ruleset CONTOSO-MOTOR-LAB-1 and policy wording P01 to P05: policy exists; incident-local date inside the inclusive coverage period; insured registration matches; insured driver matches the authorized record; licence readable and valid on the incident date; required evidence readable and consistent; Review 1 explicitly approved. An expired or unknown policy becomes `POLICY_REVIEW_REQUIRED` and is referred to Casey; there is no automated final rejection. Casey Rowan confirmed how the rules apply on 6 November 2026. If cover appears to have ended before the incident, Casey checks for a wrong reference or a missing endorsement; no amount is prepared and no final rejection is sent while this is unresolved.
- **Sub-process 3.2 (P7) Calculation and explanation:** the agent applies rules R02 and R03 in integer EUR cents: it sums the reviewed catalogue line totals, excludes established pre-existing items, applies the towing sub-limit to aggregate eligible towing, sums the remaining eligible costs, subtracts the case excess, floors the result at zero, and caps it at the remaining case limit (`proposal = min(max(eligible − excess, 0), remaining limit)`). Ordering example confirmed by Casey: with eligible costs of EUR 1,800.00, an excess of EUR 350.00 and a remaining limit of EUR 1,000.00, the result is EUR 1,000.00 (not EUR 650.00). Fractional cents, unknown codes, unavailable prices or ambiguous labour become `COST_REVIEW_REQUIRED`. For any unresolved hold the proposal amount is **null**, never zero; a genuine zero after the excess is a valid result. The explanation shows catalogue-based costs, excluded and limited items, eligible costs, excess, remaining limit and draft proposal, with evidence, catalogue, policy and rule references. Casey reviews and corrects.
- **Sub-process 3.3 (P8) Review 2 and communication:** after Casey's checks, Avery Cole (authorized claims specialist for the evaluation) records the final proposal decision in the case's Review 2 form, with the same review-record fields as Review 1. Only after both gates can a final settlement proposal be prepared and the handler prepare the customer message (a draft in the evaluation). A notification is not approval, and a draft amount is not payment authorization. Payment execution is disabled.

**Flow Diagram:**
```mermaid
flowchart TD
    S([Evidence review recorded]) --> PC[Settlement Proposal Agent checks cover, driver, dates, excess and limits]
    PC --> EX{Exception or missing rule or price?}
    EX -- Yes --> CS[Routed to policy specialist Casey]
    CS --> PC
    EX -- No --> CALC[Agent applies catalogue prices to signed-off items, applies excess, drafts explanation]
    CALC --> RV{Policy specialist Casey reviews draft}
    RV -- Corrections --> CALC
    RV -- Reviewed --> AP{Authorized claims specialist Avery decides}
    AP -- Rejected or changes requested --> RV
    AP -- Approved --> MSG[Handler prepares and sends customer message from mailbox]
    MSG --> FIN([Finance handles payment separately])
```

#### Process 4: Case coordination and status visibility (P9–P11)
**Description:** Continuous across the case lifecycle. The case workspace records every agent output, human correction, sign-off, request sent and evidence version; status and responsibility are derived from these records. Roles: all staff roles; operations manager.

**Sub-processes:**
- **Sub-process 4.1 (P9) Status, hold reason and responsibility:** status, hold state and reason, next responsible role or person, and time waiting are derived from recorded events. Hold states come from rule R04: `NEEDS_INFORMATION` (missing mandatory evidence or conflicting driver, registration or date), `POLICY_REVIEW_REQUIRED` (expired or unknown policy), `EVIDENCE_REVIEW_REQUIRED` (blurred, inadequate or contradictory damage evidence) and `COST_REVIEW_REQUIRED` (unknown price or code, or ambiguous labour). Case history must be kept through waits of several weeks. Work is allocated by type of work and qualified staff availability, and the workspace prevents two people unknowingly doing the same review. [TBD — allocation rules; see OP-15]
- **Sub-process 4.2 (P10) Handover:** the next person sees which facts were checked, which questions were answered, whether the photos were reviewed, and which evidence and reference versions are current. New evidence after a review is highlighted against the findings it may affect.
- **Sub-process 4.3 (P11) Progress questions:** handlers and managers answer customer progress questions from the workspace without opening every email.

**Flow Diagram:**
```mermaid
flowchart LR
    EV[Recorded events: agent drafts, corrections, sign-offs, requests, new evidence] --> ST[Derived case status]
    ST --> HR2[Hold reason and date]
    ST --> NO[Next responsible role or person]
    ST --> TW[Time waiting]
    NE[New evidence arrives] --> FL[Flag affected earlier findings]
    FL --> ST
    HR2 --> VIEW[Case workspace view for handlers, assessor, specialists and managers]
    NO --> VIEW
    TW --> VIEW
    VIEW --> Q([Answer customer or manager progress question])
    VIEW --> HO([Handover to colleague without repeating work])
```

---

## 4. Agent Specifications

The three agents have different users, process steps, accountable owners and decision rights, so they are kept separate. Case coordination and status visibility (Process 4) is provided by the case workspace recording the agents' and staff members' actions; no separate coordination agent was requested or justified in discovery review.

### 4.1 Agent: Claim Completeness Agent

#### 4.1.1 Business Process Mapping
**Primary Processes:**
- P1 Receive, recognize repeats, register (supports)
- P2 Completeness and consistency check
- P3 Consolidated request and reply handling

**Touchpoints:**
- On arrival of each new email in the claims mailbox
- On arrival of new evidence for an existing case (re-check)
- During the handler's completeness review in the case workspace

#### 4.1.2 User Persona
**Target User(s):**
- Claims intake handler (Riley Hart performs the handling and review)
- Accountable owner of the output: Avery Cole, Head of Claims Operations

**Usage Context:**
The agent runs when a submission or follow-up reply arrives. The handler opens the case in the workspace, sees the extracted fields with source links, the flags and the draft request, corrects them, records whether the evidence is sufficient, and sends any request from the mailbox. Customers never interact with the agent.

#### 4.1.3 Agent Role & Capabilities

**Role Definition:**
Check the incoming email body and all attachments for completeness and consistency, identify missing, unreadable or conflicting information, and prepare one consolidated follow-up request for the handler to review and send.

**Capabilities:**
- Extract key fields with source links: customer name, policy reference, insured driver's document identifier and dates, other driver's details where supplied, vehicle registrations and descriptions, incident date, time and location, injury statement, submission date, documents received.
- Read every page of every attachment, plus earlier emails in the thread, so that information is found wherever it sits.
- Compare values across the email, incident statement and policy record; flag every conflict, showing all values and their sources, without choosing between them.
- Flag missing or unreadable items precisely (for example, licence expiry date cut off, empty registration field, attachment that will not open).
- Distinguish facts in documents from customer assertions (for example, "the other driver was at fault" is recorded as reported, not as a finding).
- Recognize exact repeat submissions; suggest a matching case for replies without a reference (handler confirms).
- Draft one consolidated, specific follow-up request.

**Problems Solved:**
- Re-typing details already in the email or scans: fields are extracted with source links for review.
- Information present but hard to find: every page is read and the location is cited.
- Conflicts hidden by one copied value: all conflicting values are shown with their sources.
- Questions sent one at a time: one consolidated request covers all gaps found.
- Duplicate cases and conflicting acknowledgements: exact repeats are recognized.

**Skills Used:** Submission Completeness Standard (Section 5.1)

**Question & Answer Samples**
*Based on Contoso's supplied packets EX-01 to EX-04 (EXAMPLES-2026-11-05) and expected work products (OUTPUTS-2026-11-05), confirmed by Riley Hart, Jamie Park and Avery Cole.*

> **Handler:** Summarize the EX-01 submission.
> **Agent:** CLM-LAB-001. Morgan Vale, policy POL-LAB-2026-0142, insured vehicle LAB-A104. Reported incident: 14 October 2026, 15:40, Orchard Quay car park, Linden Reach. No injuries reported; liability not agreed (as reported by the drivers). Six attachments received: two driver cards, one incident statement and three photo views; the two close-ups are crops of the overview. Next action: Riley's evidence review with Jamie's damage findings. File receipt and a matching typed identifier do not establish completed evidence verification.

> **Handler:** What's missing in EX-02?
> **Agent:** The insured driver's licence image. The statement contains the licence number, but a typed number doesn't replace the required image; Taylor Reed's card doesn't replace it either. Hold: `NEEDS_INFORMATION`. The document check stays open and the proposal amount is undetermined. Draft request: "CLM-LAB-001 - insured-driver document required … Please provide a readable image of your own driver's licence showing the required identity, licence identifier, entitlement category and validity dates … Please include CLM-LAB-001 in your reply. We have retained the other documents already received."

> **Handler:** Anything inconsistent in EX-04?
> **Agent:** Registration conflict: the statement (vehicle-mismatch-statement.pdf) records LAB-X999 for vehicle A; the email and policy record show LAB-A104. I haven't chosen a value. Hold: `NEEDS_INFORMATION`. Draft request asks which vehicle was involved and for corrected or confirmed evidence; the discrepancy history is retained.

> **Handler:** The same email arrived twice.
> **Agent:** Same internet Message-ID as the delivery already on CLM-LAB-001. Repeated delivery recorded; no new case and no repeated tasks.

#### 4.1.4 Data Sources & Service Integrations

**Tools & Service Integrations:**
| Name | Purpose | Type | Protocol | Authentication |
|------|---------|------|----------|----------------|
| Case-review workspace (browser-based, internal) | Present extraction, flags and draft request; record handler corrections; create evaluation case records, tasks, history and drafts | [TBD — architect] | [TBD] | Authenticated internal staff; role and case-assignment permissions |
| Claims mailbox | Live intake and correspondence channel; evaluation uses supplied copies only and messages remain drafts | [TBD — architect; no live connection granted for the evaluation] | [TBD] | [TBD] |
| Policy reference | Compare submission against the policy record | [TBD — architect] | [TBD] | Read-only |

**Data Sources:**
| Data Source | Description | Format | Access Method | Hosting |
|-------------|-------------|--------|---------------|---------|
| Claim email headers and bodies | EX-01 to EX-04 (claim-input-examples.txt); live source is the shared Outlook claims mailbox | Text / email | Read supplied copies | Approved EU evaluation environment |
| Driver cards, incident statements | driver-licence-morgan-vale.png, driver-licence-taylor-reed.png, incident-statement.pdf, vehicle-mismatch-statement.pdf; live source is restricted SharePoint case folders | PNG, JPEG, PDF, DOCX | Read supplied copies, retain source references | Approved EU evaluation environment |
| Policy records | policies.json and policy-wording.md (POL-LAB-2026-0142) | JSON, Markdown | Read-only | Policy team's controlled reference store (copies supplied) |
| Evidence rules | claims-evidence-rules.md, version EVIDENCE-2026-11-05 | Markdown | Read-only | Supplied copy |

Submission limits (rule C02): up to ten attachments, 4 MB per source file and 10 MB per incoming email package; English-language email, PDF or DOCX statements, and PNG or JPEG images.

**References:**
- claim-input-examples.txt (EXAMPLES-2026-11-05); claim-output-examples.md sections 1, 2 and 5 (OUTPUTS-2026-11-05); claims-evidence-rules.md (EVIDENCE-2026-11-05); source-access-matrix.md (ACCESS-2026-11-05).

#### 4.1.5 Communication Specifications

**Input Modalities:**
- [x] Text (natural language): email body and thread
- [ ] Structured data (JSON, XML)
- [ ] Voice/Audio
- [x] Images: licence images, scans, photographs
- [ ] Video
- [x] Documents (PDF, DOCX, etc.): incident statements (PDF or DOCX, English)
- [x] Other: policy and customer account records

**Output Modalities:**
- [x] Text responses: draft consolidated request
- [x] Structured data: extracted fields with source links, flags
- [ ] Voice/Audio
- [ ] Charts/Visualizations
- [ ] Documents [to be generated/updated]
- [x] Other: case workspace record entries

**Interaction Style:**
- [ ] Conversational (chat-based) [TBD — whether staff can ask follow-up questions as in the samples]
- [x] User-initiated (non chat) through UI or API: review in case workspace
- [x] Event-driven: new email or new evidence arriving
- [ ] Proactive notifications
- [ ] Other

**Exposure:**
- [ ] Public-facing (user-accessible)
- [x] Internal (staff only; customers never interact)
- [ ] Hybrid

**Language Support:**
- English (evaluation scope, rule C02) [TBD — other languages for regional rollout; OP-11]

#### 4.1.6 Collaboration & Orchestration

**User Collaboration:**
- The handler reviews every extraction, flag and draft request, can correct values, add comments and edit the request before sending it from the mailbox.

**Human-in-the-Loop Patterns:**
- [x] **Human Oversight:** Drafts only; nothing reaches the customer without handler review and sending.
- [x] **Data Review & Validation:** Handler validates extracted fields, flags and conflicts; the evidence gate is recorded in Review 1. Opening, acknowledging or saving a document is not verification.
- [x] **Tool Execution Approval:** Sending any message is a staff action.
- [x] **Decision Escalation:** Conflicting values, unreadable documents and unmatched replies are surfaced to the handler.
- [x] **Feedback Loop:** Handler corrections are recorded with input and rule versions; under the approved acceptance method, Riley records each finding as correct, incorrect, missing or appropriately held.

**Escalation Criteria:**
- Any conflicting value across sources.
- Insured driver's readable licence missing or unreadable.
- Follow-up reply or new evidence (handler associates it manually; affected reviews reopen).
- Unreadable, password-protected or unsupported file, or a submission over the file limits.
- Doubt about whether a document is genuine. Reading a document's fields doesn't authenticate it, so these go to the existing specialist process.
- Indicators that the claim is outside scope (injury reported, liability dispute, suspected fraud, recovery from another insurer) [TBD — routing rules for out-of-scope claims; OP-13].

---

### 4.2 Agent: Damage Evidence Agent

#### 4.2.1 Business Process Mapping
**Primary Processes:**
- P4 Review damage photos and record findings
- P3 Consolidated request (supports, by drafting specific photo requests)
- P5 Supported and excluded items, catalogue and labour checks [TBD — scope of agent assistance; OP-12]

**Touchpoints:**
- After the handler records documents and evidence as sufficient
- When new or corrected images or statements arrive after a review

#### 4.2.2 User Persona
**Target User(s):**
- Motor-damage assessor (Jamie Park), who is also the accountable owner of this output
- Intake handler (receives drafted photo requests)

**Usage Context:**
The assessor opens the case in the workspace and reviews the organized damage lines, each linked to the image showing it, together with evidence-quality flags, then confirms, corrects and signs off.

#### 4.2.3 Agent Role & Capabilities

**Role Definition:**
Extract and organize visible damage lines and supporting evidence from collision images for the assessor's review.

**Capabilities:**
- List visible damage by vehicle area, each line linked to the image(s) and region that show it.
- Keep visible findings separate from the driver's reported account.
- State explicitly what photos cannot establish (hidden damage, suspension condition, chassis alignment, total loss).
- Flag duplicate images, crops of the same image (not independent angles), blur and missing views.
- Draft a specific evidence request naming the area and type of view needed.
- Highlight when later evidence changes something an earlier review relied on.
- [TBD — whether it also drafts supported and excluded items (for example, earlier damage recorded in a policy condition note) and catalogue and labour-overlap checks for the assessor's sign-off; OP-12]
- Never sets or estimates prices.

**Problems Solved:**
- Writing the first damage description from scratch: an organized draft linked to images.
- Crops mistaken for additional angles: duplicates and crops are flagged.
- Vague requests for better photos: specific area and view requested.
- Outdated findings after corrected evidence: changes are highlighted.

**Skills Used:** None identified [TBD — whether damage areas or evidence standards vary by country or vehicle type]

**Question & Answer Samples**
*Based on Jamie Park's damage findings for EX-01 and the EX-03 handling in claim-output-examples.md.*

> **Assessor:** What visible damage do the images show for CLM-LAB-001?
> **Agent:** DF-01 front-left bumper corner: visible cracking and scuffing (P01 collision-overview.jpg, P02 collision-bumper-headlamp.jpg). DF-02 left headlamp lens: visible lens damage, unit still attached (P01, P02). DF-03 left front fender: visible shallow dent and paint scuffs (P01, P03 collision-fender-detail.jpg). DF-04 old rear-right door scuff: recorded as pre-existing in policy note COND-2026-001; the supplied front-left photos don't show this area. Not established from the images: hidden structural, suspension or electronic damage; liability; prices.

> **Assessor:** Are P02 and P03 independent views?
> **Agent:** No. They're crops of P01. Use them for detail, but they don't corroborate the damage from additional angles.

> **Assessor:** What about EX-03?
> **Agent:** Only collision-overview-blurred.png was supplied. The customer reported bumper, headlamp and fender damage; I've kept it as reported and unverified. Hold: `EVIDENCE_REVIEW_REQUIRED`. Draft request for useful photographs, or refer for assessor review. No priced proposal.

#### 4.2.4 Data Sources & Service Integrations

**Tools & Service Integrations:**
| Name | Purpose | Type | Protocol | Authentication |
|------|---------|------|----------|----------------|
| Case-review workspace | Present draft, record assessor corrections and sign-off | [TBD — architect] | [TBD] | [TBD — role and case-assignment based] |

**Data Sources:**
| Data Source | Description | Format | Access Method | Hosting |
|-------------|-------------|--------|---------------|---------|
| Collision photographs | collision-overview.jpg (P01), collision-bumper-headlamp.jpg (P02, crop), collision-fender-detail.jpg (P03, crop), collision-overview-blurred.png; live source is restricted SharePoint case folders | PNG, JPEG (4 MB per file) | Read supplied copies, retain source references | Approved EU evaluation environment |
| Incident statement | Reported account, used only to separate reported from visible damage | PDF | Read-only | Supplied copy |
| Policy condition notes | COND-2026-001, pre-existing rear-right door scuff | JSON (policies.json) | Read-only | Policy team's reference store (copy) |
| Photo-evidence rules | E01 to E03 in EVIDENCE-2026-11-05 (owner Jamie Park) | Markdown | Read-only | Supplied copy |
| Approved cost catalogue | CAT-2026-11-05, only if the agent drafts catalogue checks [TBD; OP-12] | CSV (integer EUR cents) | Read-only | Assessor's controlled catalogue (copy) |

**References:**
- Claims handling walkthrough transcript, 5 November 2026; claim-output-examples.md section 3; claims-evidence-rules.md E01 to E03.

#### 4.2.5 Communication Specifications

**Input Modalities:**
- [ ] Text (natural language)
- [ ] Structured data (JSON, XML)
- [ ] Voice/Audio
- [x] Images
- [ ] Video
- [x] Documents (PDF, DOCX, etc.): incident statement
- [x] Other: policy condition notes

**Output Modalities:**
- [x] Text responses: draft photo or view request
- [x] Structured data: damage lines with image links, evidence-quality flags
- [ ] Voice/Audio
- [ ] Charts/Visualizations
- [ ] Documents [to be generated/updated]
- [x] Other: case workspace entries

**Interaction Style:**
- [ ] Conversational (chat-based) [TBD]
- [x] User-initiated (non chat) through UI or API: assessor review in workspace
- [x] Event-driven: evidence recorded as sufficient; new evidence arrives
- [ ] Proactive notifications
- [ ] Other

**Exposure:**
- [ ] Public-facing
- [x] Internal
- [ ] Hybrid

**Language Support:**
- English (evaluation scope) [TBD — other languages for regional rollout; OP-11]

#### 4.2.6 Collaboration & Orchestration

**User Collaboration:**
- The assessor confirms, corrects or rejects each damage line and records the findings and sign-off.

**Human-in-the-Loop Patterns:**
- [x] **Human Oversight:** Drafts only; the assessor owns and signs off the damage review.
- [x] **Data Review & Validation:** Every damage line and quality flag is reviewed by the assessor.
- [x] **Tool Execution Approval:** Any evidence request is sent by the handler.
- [x] **Decision Escalation:** Insufficient evidence and suspected hidden damage go to the assessor.
- [x] **Feedback Loop:** Assessor corrections recorded with source versions; under the approved acceptance method, Jamie records each finding as correct, incorrect, missing or appropriately held.

**Escalation Criteria:**
- Evidence insufficient to describe the claimed damage.
- Photos suggest further physical inspection may be needed.
- Later evidence contradicts an earlier finding.
- Damage that may pre-date the collision.

---

### 4.3 Agent: Settlement Proposal Agent

#### 4.3.1 Business Process Mapping
**Primary Processes:**
- P6 Policy check
- P7 Calculation and explanation
- P8 Approval and communication (prepares the approval pack; no communication)

**Touchpoints:**
- Only after the handler has recorded the completed evidence review with the assessor's signed-off findings
- On rework after policy specialist or authorized specialist feedback

#### 4.3.2 User Persona
**Target User(s):**
- Policy specialist (Casey Rowan), who is the accountable owner of policy calculations and the draft proposal
- Intake handler (routine lookups; prepares customer message after approval)
- Authorized claims specialist (Avery Cole in the evaluation) for the final decision

**Usage Context:**
The policy specialist reviews the drafted policy check, calculation and explanation in the workspace, resolves exceptions and corrects the draft. The authorized claims specialist then records approval or rejection.

#### 4.3.3 Agent Role & Capabilities

**Role Definition:**
Validate the applicable policy and reimbursement rules, then draft a settlement (repair reimbursement) proposal and explanation using the reviewed damage evidence and the approved cost catalogue.

**Capabilities:**
- Check cover, driver, dates, excess and limits against policy wording P01 to P05 and ruleset CONTOSO-MOTOR-LAB-1 (application confirmed by Casey Rowan, 6 Nov 2026).
- Take the assessor's signed-off supported and excluded items as fixed; apply approved cost catalogue prices; include items such as towing recorded on the customer's account where supported.
- Flag potential double counting (for example, a panel-repair amount that already includes labour).
- Never invent or estimate a price; route missing catalogue prices and policy exceptions to the policy specialist.
- Draft a plain-language explanation of covered items, excluded items and reasons, and how the excess applies, so a colleague can follow the reasoning.
- Mark every draft as not approved until the authorized claims specialist records Review 2.
- Calculate in integer EUR cents in the order set by rule R03; return a null amount for any unresolved hold.

**Problems Solved:**
- Manual lookups and spreadsheet calculation: drafted check and calculation with sources.
- Explanation written from scratch: drafted, traceable explanation.
- Reasoning hard for a colleague to follow: explanation and sources stored on the case.
- Labour paid twice: overlap flagged.

**Skills Used:** Policy Cover and Reimbursement Rules (5.2); Cost Catalogue Application (5.3)

**Question & Answer Samples**
*Based on the priced proposal for EX-01 in claim-output-examples.md section 4. Casey Rowan confirmed it as an acceptable reference explanation on 6 November 2026.*

> **Policy specialist:** Draft the proposal for CLM-LAB-001.
> **Agent:** Draft for authorized specialist review, assuming Review 1 is recorded. Catalogue CAT-2026-11-05: BUMPER-A EUR 620.00, LAMP-A EUR 410.00, FENDER-A EUR 330.00 (includes fender labour), LABOUR-A EUR 340.00 (bumper/headlamp only), TOW-A EUR 100.00 (within the EUR 150.00 aggregate towing sub-limit), DOOR-OLD EUR 150.00 (excluded, pre-existing per COND-2026-001). Catalogue-based costs EUR 1,950.00; excluded EUR 150.00; eligible EUR 1,800.00; less EUR 350.00 excess gives EUR 1,450.00. The remaining EUR 5,000.00 case limit doesn't reduce it. Draft proposal: **EUR 1,450.00**, awaiting Avery's Review 2. Sources: policy POL-LAB-2026-0142 conditions P01 to P05, rules R01 to R06.

> **Policy specialist:** Is any labour counted twice?
> **Agent:** No. FENDER-A already includes the fender repair labour, and LABOUR-A covers only bumper and headlamp removal and refitting.

> **Policy specialist:** What if the remaining case limit were EUR 1,000.00?
> **Agent:** The excess comes off first: EUR 1,800.00 less EUR 350.00 is EUR 1,450.00. That is then capped at the remaining limit, so the draft proposal is EUR 1,000.00. Capping the costs first and then deducting the excess would wrongly give EUR 650.00.

> **Handler:** What's the amount for EX-02?
> **Agent:** None. The case is on hold (`NEEDS_INFORMATION`), so the proposal amount is null, not zero.

> **Handler:** Can I tell the customer the amount for CLM-LAB-001?
> **Agent:** No. Review 2 hasn't been recorded by the authorized claims specialist.

#### 4.3.4 Data Sources & Service Integrations

**Tools & Service Integrations:**
| Name | Purpose | Type | Protocol | Authentication |
|------|---------|------|----------|----------------|
| Case-review workspace | Present draft, record policy specialist review and authorized approval | [TBD — architect] | [TBD] | [TBD — approval rights restricted to authorized role] |
| Policy records | policies.json: cover, driver, dates, excess, limits, condition notes | JSON | Read-only | Policy team's reference store (copy) |

**Data Sources:**
| Data Source | Description | Format | Access Method | Hosting |
|-------------|-------------|--------|---------------|---------|
| Assessor's signed-off damage review | Supported and excluded items, catalogue and labour checks | Case workspace record | [TBD] | [TBD] |
| Approved cost catalogue | CAT-2026-11-05 (repair-cost-catalogue.csv): code, description, unit cost in integer EUR cents, category, collision-eligible flag | CSV | Read-only | Assessor's controlled catalogue (copy) |
| Policy records and wording | policies.json, policy-wording.md (P01 to P05) | JSON, Markdown | Read-only | Policy team's controlled reference store (copy) |
| Reimbursement rules | CONTOSO-MOTOR-LAB-1: settlement-rules.json, settlement-rules.md (R01 to R06) | JSON, Markdown | Read-only; application confirmed by Casey (6 Nov 2026) | Policy team's controlled instructions (copy) |
| Customer account records | Items such as towing | [TBD] | [TBD] | [TBD — not in the supplied evaluation sources] |

**References:**
- Discovery kick-off and walkthrough transcripts; policy discussion with Casey Rowan and Jordan Finch pending.

#### 4.3.5 Communication Specifications

**Input Modalities:**
- [ ] Text (natural language)
- [x] Structured data: signed-off items, catalogue, policy data
- [ ] Voice/Audio
- [ ] Images
- [ ] Video
- [ ] Documents
- [x] Other: policy and reimbursement rules (JSON and Markdown)

**Output Modalities:**
- [x] Text responses: explanation
- [x] Structured data: policy check results, calculation lines, exceptions
- [ ] Voice/Audio
- [ ] Charts/Visualizations
- [ ] Documents
- [x] Other: approval pack in case workspace

**Interaction Style:**
- [ ] Conversational (chat-based) [TBD]
- [x] User-initiated (non chat) through UI or API
- [x] Event-driven: evidence review recorded
- [ ] Proactive notifications
- [ ] Other

**Exposure:**
- [ ] Public-facing
- [x] Internal
- [ ] Hybrid

**Language Support:**
- English (evaluation scope) [TBD — other languages for regional rollout; OP-11]

#### 4.3.6 Collaboration & Orchestration

**User Collaboration:**
- The policy specialist reviews, corrects and resolves exceptions; the authorized claims specialist approves or rejects; the handler communicates only after approval.

**Human-in-the-Loop Patterns:**
- [x] **Human Oversight:** Recommends only; the policy specialist owns the draft; the authorized claims specialist decides.
- [x] **Data Review & Validation:** Policy checks, calculation lines and explanation reviewed by the policy specialist.
- [x] **Tool Execution Approval:** No customer communication or record of approval without explicit recorded approval by the authorized role.
- [x] **Decision Escalation:** Exceptions, missing rules and missing prices go to the policy specialist.
- [x] **Feedback Loop:** Corrections and rejections recorded with rule and catalogue versions; Casey reviews against the approved criteria.

**Escalation Criteria:**
- Any policy exception or rule not covered.
- Missing catalogue price.
- Possible double counting.
- Evidence changed after the evidence review was recorded.

---

## 5. Skills Specifications

**Skills Catalog:**
| # | Skill | Type | Used By | Purpose / Output | When Selected | Business Rules & Logic Source | Rule Owner | Status |
|---|-------|------|---------|------------------|---------------|-------------------------------|------------|--------|
| 1 | Submission Completeness Standard | Domain | Claim Completeness Agent | Required, readable and consistent evidence for a routine claim; consolidated request | Every new submission | claims-evidence-rules.md C01 to C03, version EVIDENCE-2026-11-05 | Riley Hart (maintains); Avery Cole approves new versions | Defined for the evaluation |
| 2 | Photo Evidence Standard | Domain | Damage Evidence Agent | Visible versus reported damage, crop detection, insufficient-evidence holds | Every damage review | claims-evidence-rules.md E01 to E03 | Jamie Park (maintains); Avery Cole approves | Defined for the evaluation |
| 3 | Policy Cover and Reimbursement Rules | Domain | Settlement Proposal Agent | Eligibility checks, exclusions, holds, excess and limit ordering | Each proposal | policy-wording.md P01 to P05; settlement-rules.json and settlement-rules.md R01 to R06 (CONTOSO-MOTOR-LAB-1) | Casey Rowan | Defined and confirmed for the evaluation |
| 4 | Cost Catalogue Application | Domain | Settlement Proposal Agent; Damage Evidence Agent [TBD; OP-12] | Applies approved prices to signed-off items; labour overlap; missing-price referral | Each proposal | repair-cost-catalogue.csv and notes, version CAT-2026-11-05 | Jamie Park; Avery Cole approves releases; Casey reviews reimbursement effects | Defined for the evaluation |

### 5.1 Skill: Submission Completeness Standard
- **Business rules & logic (C01 to C03):**
  - The email must identify the claimant, policy, insured vehicle, incident date and location, and describe what happened.
  - Required attachments: a readable insured-driver card (identity, identifier, entitlement category, validity dates); an incident statement; useful collision photographs. The other driver's card is useful but not mandatory. An editable copy of the same statement is not an additional account.
  - Check the received files, not the email's claim that they were attached. A typed licence number doesn't replace the image.
  - Record each file's role and readability. Ask for usable copies of unreadable, password-protected or unsupported files in one consolidated request, and keep what was already supplied.
  - Compare insured-driver identity, licence identifier and validity dates, registration, policy identifier and incident-local date. Show both values and their sources when they conflict. Never choose one, substitute the submission date for the incident date, or authenticate a document from its appearance.
  - Formats: English-language email, PDF or DOCX statements, PNG or JPEG images; up to ten attachments, 4 MB per file and 10 MB per email package.
- **Inputs / Outputs:** EX-01 to EX-04 packets → intake record, flags and consolidated request, as in claim-output-examples.md sections 1, 2 and 5.
- **Tools & data used:** Supplied claim copies; policy records.
- **Rule change frequency:** Riley maintains changes; Avery approves each new version before use; the version used is retained on each review.
- **Exceptions & edge cases:** Missing insured-driver image (EX-02); conflicting registration (EX-04); same Message-ID delivered twice (rule R05).

### 5.2 Skill: Photo Evidence Standard
- **Business rules & logic (E01 to E03):** For each finding, record the area, description, source photo reference, whether it is visible or only reported, uncertainty and reviewer comments. Crops are not independent viewpoints. Images don't establish hidden structural damage, liability, fraud, document authenticity or prices. Blurred or inadequate photos require better evidence or assessor review; a written account doesn't establish visible damage. Unrecognized codes, unavailable prices, unresolved contradictions or changed evidence require a fresh review.
- **Inputs / Outputs:** EX-01 photos → findings DF-01 to DF-04; EX-03 → `EVIDENCE_REVIEW_REQUIRED` with reported damage unverified (claim-output-examples.md sections 3 and 5).
- **Tools & data used:** Collision photos, incident statement, policy condition notes.
- **Rule change frequency:** Jamie maintains changes; Avery approves new versions.
- **Exceptions & edge cases:** Blurred images; crops; damage that pre-dates the collision.

### 5.3 Skill: Policy Cover and Reimbursement Rules
- **Business rules & logic:**
  - Eligibility checks: policy exists; incident-local date inside the inclusive coverage period (2026-01-01 to 2026-12-31 for POL-LAB-2026-0142); registration matches; insured driver matches the authorized record; licence readable and valid on the incident date; required evidence readable and consistent; Review 1 explicitly approved.
  - Exclusions: established pre-existing damage (EX-PREEXISTING); unverified or unsupported cost items need human review (EX-UNSUPPORTED).
  - Holds (R04): `NEEDS_INFORMATION`, `POLICY_REVIEW_REQUIRED`, `EVIDENCE_REVIEW_REQUIRED`, `COST_REVIEW_REQUIRED`. A blocked amount is null. A failed lookup is a technical error, not an exclusion.
  - Calculation (R03), in integer EUR cents with no VAT, conversion, depreciation or salvage: apply item sub-limits first (towing EUR 150.00 per case, aggregate); add eligible costs; subtract the excess (EUR 350.00) and floor at zero; then cap at the remaining case limit (EUR 5,000.00).
  - No automated final rejection; payment execution disabled; Review 2 required before a final settlement proposal.
  - Confirmed by Casey Rowan on 6 November 2026, including the EUR 1,450.00 reference explanation and the limit-ordering example. [TBD — country, legislation or policy-type variations for regional rollout (OP-17); additional damage found during repair and more complex policy conditions (OP-22)]
- **Inputs / Outputs:** Signed-off EX-01 items → EUR 1,450.00 draft proposal with explanation (claim-output-examples.md section 4); held cases → null amount.
- **Tools & data used:** policies.json, policy-wording.md, settlement-rules.json, settlement-rules.md.
- **Rule change frequency:** Casey owns the policy wording, records and reimbursement instructions and confirms changes before a new reference version is used. A handler can't replace a rule with a guess. [TBD — how often the rules are reviewed]
- **Exceptions & edge cases:** Expired or unknown policy is referred to Casey; a zero result after the excess is valid and different from blocked.

### 5.4 Skill: Cost Catalogue Application
- **Business rules & logic:** Prices come only from the approved catalogue (CAT-2026-11-05), never from images. FENDER-A includes fender repair labour; LABOUR-A is bumper and headlamp removal and refitting only; DOOR-OLD is pre-existing and not collision-eligible. Unknown codes, unsupported quantities, unavailable prices and ambiguous labour go back to Jamie. Each review records the catalogue release it used, and a later update doesn't silently change a reviewed case.
- **Inputs / Outputs:** Signed-off items → catalogue lines and prices; for EX-01, catalogue-based costs of EUR 1,950.00.
- **Tools & data used:** repair-cost-catalogue.csv and repair-cost-catalogue-notes.md.
- **Rule change frequency:** Jamie reviews monthly and whenever a supplier price or repair description changes; Avery approves each release; Casey reviews any effect on reimbursement rules.
- **Exceptions & edge cases:** Missing prices; possible double counting.

---

## 6. Non Functional Requirements & Constraints

**Scalability**
- First-release evaluation: ten internal staff from the centralized team, up to five handling cases concurrently.
- Target business scale: about 100,000 claims a month worldwide; about 5,000 new claims on a normal working day; peaks of 6,000; 150 staff (10 centralized, 140 regional). [TBD — whether and when regional teams are in scope; OP-11]
- Claims can remain open for days or weeks while waiting for information; work must resume where it stopped, not restart.

**Performance**
- First agent draft available within five minutes of submission arrival during the first-release evaluation (business ambition).

**Reliability**
- Technical lookup or read failures are reported separately and never treated as an exclusion or a zero amount.
- [TBD — availability expectations, recovery objectives and manual fallback]

**Environment and data boundary (confirmed by Quinn Brooks and Jordan Finch, 5 November 2026)**
- Use the approved EU environment with role and case permissions.
- No real customer records, production connections or writes, payments, public sharing, or training of public models on Contoso data.
- No additional private-network requirement.
- Evaluation sources (claim copies, policy and catalogue references) are read-only. Case records, review tasks, history and draft correspondence may be created in the evaluation workspace.
- Live mailbox, SharePoint libraries, tracker and policy systems are not connected, and no production connector consent or credentials are supplied.
- The solution design must identify its evaluation storage and service permissions within this boundary; Quinn reviews the technical configuration before deployment.

**Security and access control (agreed principles)**
- Each person sees only the cases and information permitted by their role and case assignment. This applies to source documents, searches, agent drafts and findings, case status and review screens.
- Agents must respect the signed-in person's existing permissions and case assignment; a draft or summary must not reveal information the person could not access in the source.
- Only the person holding the relevant review authority may record that decision; seeing a case or receiving a notification does not grant approval rights. An email notification is not a sign-off.
- Improvement must not mean more people can browse personal claim records.

**Auditability and traceability**
- Every extracted value, flag and finding links to its original source; reviewers can open the original evidence from the workspace.
- Review 1 and Review 2 records keep the case identifier, reviewer identity and role, time, decision, comments, corrections and source, evidence and rule versions. Reviewers can open the supporting evidence and request changes; only the assigned, authorized reviewer can submit a decision.
- Keep clear distinctions between acknowledged, saved, verified and approved.
- Retain case history through waits of several weeks.
- Evaluation retention (Jordan Finch, 6 Nov 2026): keep evaluation work records, source references, corrections and decisions for 30 days after the evaluation ends, then delete the evaluation copies. Original insurance records follow their existing retention. [TBD — production retention; OP-21]

**Quality and safety**
- Do not present uncertain information as settled; separate facts, customer assertions and inferences.
- No automated rejection, fault or liability determination, or settlement amount without human review.
- No amount or settlement wording communicated before authorized approval.
- Approved acceptance bar (ACCEPT-2026-11-05, approved with clarifications by Avery Cole and Jordan Finch, 6 Nov 2026):
  - At least 95% correctness for available, non-critical copied fields in the reviewed sample.
  - Critical identity, registration, incident and coverage dates, required evidence and review states must be correct or explicitly held.
  - No mandatory-evidence omission or known coverage conflict may pass quietly, and no uncertain image finding may be stated as fact.
  - Settlement arithmetic must be correct every time.
  - No missed mandatory control is acceptable in the capability review. The 4% manual baseline is for comparing later business outcomes; it is not a failure allowance.
  - Review method: the four EXAMPLES-2026-11-05 packets and OUTPUTS-2026-11-05. Riley checks completeness, Jamie checks damage findings and catalogue mapping, Casey checks policy calculations, and Avery reviews the consolidated result.
  - The packets don't demonstrate a representative new error rate or the time savings.

**Compliance**
- Claim documents are personal records. On 6 November 2026, Jordan Finch approved the restricted evaluation under these conditions: supplied demonstration copies only, approved internal participants and assigned cases, the approved EU environment, and 30-day retention of evaluation records. No real customer records, outbound customer messages or financial transactions are allowed. A progress enquiry must not expose a full driver document without a business reason. Changing this boundary requires Jordan to revisit the decision. [TBD — production retention, regulatory approval and wider access; OP-21]
- Regional teams operate under each country's legislation. [TBD — implications for rules and data handling]

**Operational constraints**
- Customers continue to email the shared claims mailbox; staff review and send every customer message from the mailbox.
- The browser-based case-review workspace is where staff use all three agents and record both reviews; Outlook remains the mail channel. In the evaluation, correspondence stays as drafts. [TBD — long-term relationship with the live tracker after the evaluation; OP-19]
- Payment remains with Finance and outside the solution.

### 6.1 Customer software development capabilities and constraints
- **Who builds and maintains the solution:** Claims has no dedicated application-development team, and none is planned. Avery Cole wants claims subject-matter experts to learn to configure, test and update the app themselves, including agent instructions, workflow and review steps, and business rules, using supported tools that trained business staff can manage without a permanent development team. Business owners stay accountable for the resulting behaviour and rule content.
- **IT role:** Quinn Brooks coordinates shared IT services for security, identity and access, environments and connections, deployment approval and execution, and platform operations and support. Business staff prepare and validate changes in a non-production environment; IT deploys approved versions. Business ownership doesn't permit bypassing these controls.
- **Existing platform experience:** other Contoso teams already use Copilot Studio, and some use Microsoft Foundry. The claims platform has not been selected; that is for solution design.
- **Preferred languages, frameworks and tooling:** not applicable for a team without developers; [TBD — any IT standards for the chosen platform]
- **User experience:** a separate, authenticated, browser-based internal case-review workspace showing the case, source evidence, agent drafts, case progress, outstanding actions and the Review 1 and Review 2 forms, alongside Outlook for mail.
- **Data sources:** evaluation copies listed in source-access-matrix.md (ACCESS-2026-11-05); live systems are the shared Outlook claims mailbox, restricted SharePoint case folders, the claims tracker, the policy team's reference store and the assessor's catalogue.
- **DLP, identity, networking, residency:** approved EU environment; role and case permissions; no additional private-network requirement; no public-model training.
- **Ownership, monitoring, support and lifecycle after go-live:** business owners for behaviour and rules (Avery, Riley, Jamie, Casey); shared IT for platform operations. [TBD — monitoring and support model]

## 7. Roadmap & Feature Backlog

**Timeline (Avery Cole, subject to feasibility):** design within two weeks of the policy-controls meeting held on 6 November 2026; evaluation around four weeks after design approval. [TBD — revised dates, since the two-week design window after 6 November has passed]

**Prerequisites (before build)**
- Done (6 November 2026): policy application and priced example confirmed; acceptance criteria approved; evaluation retention and controls approved.
- Before production: production retention, regulatory approval and wider access (OP-21).
- Done: sample packets and expected outputs, evidence rules, policy and reimbursement references, cost catalogue, baseline, and the access and operating model (5 November 2026).

**First release: restricted evaluation (ten centralized staff, up to five concurrent)**

| Priority | Feature |
|----------|---------|
| Must | Case-review workspace with source-linked evidence, drafts, corrections, comments and explicit sign-offs |
| Must | Role- and case-assignment-based access across documents, drafts, status and reviews |
| Must | Claim Completeness Agent: extraction, consistency flags, consolidated request draft |
| Must | Exact repeat-submission recognition |
| Must | Damage Evidence Agent: visible damage lines linked to images, evidence-quality flags, specific photo requests |
| Must | Evidence-review gate before policy and cost evaluation; authorized approval gate before any settlement communication |
| Must | Derived status, hold reason, next responsibility and waiting time |
| Must | Settlement Proposal Agent: policy checks, catalogue application, integer-cent calculation, explanation draft |
| Should | Highlight new evidence against earlier findings |
| Won't (first hands-on scope) | Automatic association of follow-up replies with existing cases (rule R05) |
| Could | Conversational questions to agents within the workspace [TBD] |
| Could | Damage Evidence Agent drafting supported and excluded items and catalogue and labour checks [TBD; OP-12] |
| Must | Hold states (NEEDS_INFORMATION, POLICY_REVIEW_REQUIRED, EVIDENCE_REVIEW_REQUIRED, COST_REVIEW_REQUIRED) with null amounts |
| Won't (this release) | External direct use; automated messages or payments; repair-stage damage; broader claim types (personal injury, liability disputes, fraud, recovery); automated rejection, fault or liability decisions; premium changes; live system connections |

**Later (subject to evaluation results)**
- Regional rollout and country-specific rule skills [TBD; OP-11].

---

## 8. Open Points & Questions

Updated 5 December 2026 from Contoso's discovery follow-up answers (5 November 2026) and the policy, evidence and decision controls meeting (6 November 2026). No P0 points remain open for the restricted evaluation.

**Priority Levels:** P0 Blocker · P1 High risk · P2 Medium risk · P3 Low risk.

| # | Open Point / Question | Priority | Impact if Unresolved | Owner | Target Resolution Date | Status |
|---|----------------------|----------|---------------------|-------|----------------------|--------|
| OP-12 | Damage Evidence Agent scope: draft supported and excluded items and catalogue and labour checks for Jamie's sign-off, or visible damage only? The draft acceptance criteria cover visible damage, crops, reported versus visible, and uncertainty only | P1 | Agent scope, catalogue access and assessor effort savings | Jamie Park, Avery Cole | [TBD] | Open |
| OP-13 | Handling of out-of-scope claims detected at intake (injury, liability dispute, suspected fraud, recovery) | P1 | Out-of-scope cases could enter the routine flow | Avery Cole | [TBD] | Open |
| OP-15 | Work allocation rules by type of work and qualified staff availability; preventing duplicate reviews | P1 | Status and next-responsibility logic incomplete | Avery Cole | [TBD] | Open |
| OP-21 | Production retention, regulatory approval and wider access before any production use | P1 | Blocks production rollout; doesn't block evaluation design | Jordan Finch | Before production | Open |
| OP-22 | Additional damage found during repair, and more complex policy conditions (VAT, depreciation, salvage, other-insurer contribution) | P2 | Needed before broader claim types | Casey Rowan, Jamie Park | After evaluation | Open (deferred) |
| OP-23 | Staff comfort with reviewing and questioning AI-assisted drafts (raised by Avery) | P2 | Adoption risk; reviews could become rubber-stamping | Avery Cole | During evaluation | Open |
| OP-24 | Revised design and evaluation dates, now that the two-week design window after 6 November has passed | P2 | Plan dates out of date | Avery Cole | [TBD] | Open |
| OP-11 | Regional rollout beyond the evaluation (timeline, scope, languages, country rules). First-release formats, limits and language are confirmed | P2 | Sizing and country-specific skills for later releases | Avery Cole, Quinn Brooks | After evaluation | Open (deferred) |
| OP-17 | Whether completeness and policy rules differ by country | P2 | Skill variants needed for regional rollout | Avery Cole, Casey Rowan | After evaluation | Open (deferred) |
| OP-19 | Long-term relationship between the case workspace and the live tracker, mailbox and case folders after the evaluation | P2 | Production integration scope | Quinn Brooks, Avery Cole | After evaluation | Open |
| OP-20 | Customer account records (such as towing) aren't among the supplied evaluation sources; confirm whether the incident statement and claim email are enough for the evaluation | P2 | Towing evidence source for proposals | Riley Hart, Jamie Park | [TBD] | Open |
| OP-14 | Hand-off from an approved proposal to Finance | P2 | End of the process undefined; payment is out of scope | Avery Cole | [TBD] | Open (deferred) |
| OP-18 | Policy specialist pain points and current effort | P3 | Benefit at the policy step not quantified | Casey Rowan | [TBD] | Open |
| OP-3 | ~~Application of policy and reimbursement rules~~ | P0 | Resolved 6 Nov 2026: Casey confirmed the incident-date cover rule, driver checks, exclusions, towing sub-limit, excess-then-limit order and the EUR 1,450.00 reference explanation | Casey Rowan | 6 Nov 2026 | Resolved |
| OP-9 | ~~Evaluation retention, audit handling and data-protection approval~~ | P0 | Resolved 6 Nov 2026: evaluation approved on supplied copies within ACCESS-2026-11-05; records kept 30 days after the evaluation, then deleted; production decisions tracked in OP-21 | Jordan Finch | 6 Nov 2026 | Resolved |
| OP-10 | ~~Acceptance criteria and control thresholds~~ | P0 | Resolved 6 Nov 2026: ACCEPT-2026-11-05 approved with clarifications; no missed mandatory control acceptable; arithmetic must be correct every time | Avery Cole, Jordan Finch | 6 Nov 2026 | Resolved |
| OP-1 | ~~Real submission packets and expected outputs~~ | P0 | Resolved: EX-01 to EX-04 and OUTPUTS-2026-11-05, confirmed by Riley, Jamie and Avery. The four packets support a capability review only, not a representative error rate | Riley Hart, Avery Cole | 5 Nov 2026 | Resolved |
| OP-2 | ~~Collision photo samples with assessor findings~~ | P0 | Resolved: overview, two crops and a blurred image, with Jamie's findings DF-01 to DF-04 | Jamie Park | 5 Nov 2026 | Resolved |
| OP-4 | ~~Approved cost catalogue~~ | P0 | Resolved: CAT-2026-11-05; owner Jamie; monthly review; Avery approves releases | Jamie Park, Avery Cole | 5 Nov 2026 | Resolved |
| OP-5 | ~~Sample completed proposals and explanations~~ | P0 | Resolved: priced EX-01 proposal and exception work products; policy application confirmation tracked in OP-3 | Avery Cole, Riley Hart | 5 Nov 2026 | Resolved |
| OP-6 | ~~Accountable owner for each agent's output~~ | P0 | Resolved 5 Dec 2026 and reconfirmed by Avery on 5 Nov: Avery (completeness and case progress), Jamie (damage findings and catalogue), Casey (policies and calculations); Avery approves final proposals | Avery Cole | 5 Dec 2026 | Resolved |
| OP-7 | ~~Who builds and runs the solution~~ | P0 | Resolved: no claims development team; SMEs configure, test and update; shared IT controls security, access and deployment | Quinn Brooks, Avery Cole | 5 Nov 2026 | Resolved |
| OP-8 | ~~Source systems and access~~ | P0 | Resolved for the evaluation: ACCESS-2026-11-05 (read-only copies; case records, tasks and drafts writable); live integration tracked in OP-19 | Quinn Brooks | 5 Nov 2026 | Resolved |
| OP-16 | ~~Baseline for question rounds~~ | P2 | Resolved: 0.34 rounds per claim; target below 0.34 | Riley Hart | 5 Nov 2026 | Resolved |

---

## 9. Assumptions

| # | Assumption | Risk if Invalid | Validation Status |
|---|-----------|----------------|-------------------|
| 1 | The first release covers only the centralized team's cases | Country-specific rules could be needed earlier | Validated (Avery Cole, 5 Nov 2026) |
| 2 | Case coordination is provided by the workspace recording events, without a separate coordination agent | A chasing or escalation agent might be needed | Validated in discovery review (5 Dec 2026) |
| 3 | Repeat delivery is detected by internet Message-ID; follow-up association is manual in the first release | Mismatched evidence if handlers miss a reply | Validated (rule R05) |
| 4 | The evaluation uses prepared copies only, not real customer data | Evaluation is delayed if more test data is needed | Validated (Quinn Brooks, Jordan Finch, 5 Nov 2026) |
| 5 | "Refund" means settlement or repair reimbursement, not a premium refund | Scope misunderstanding | Validated |
| 6 | The Settlement Proposal Agent treats Jamie's signed-off supported and excluded items as fixed | Agent and assessor responsibilities overlap | Validated (Jamie Park, 6 Nov 2026: a handler or proposal reviewer doesn't silently remove an item in place of that assessment) |
| 7 | The supplied rules and catalogue are synthetic evaluation versions; live rules may differ | Redesign needed for production | Unvalidated |

---

## 10. Appendices

### Appendix A: Glossary
- **Skill:** A self-contained set of instructions, business rules, and logic applied only when the situation requires it; usually selected at runtime by an agent, or applied directly by a specific tool (see Section 5).
- **Routine claim:** Ordinary own-vehicle collision damage where no injuries are reported.
- **Settlement proposal (repair reimbursement):** Proposed payment towards eligible repair costs; not a premium refund and not an approved settlement until the authorized claims specialist approves.
- **Evidence review:** The recorded human decision that documents and damage evidence are sufficient before policy and cost evaluation.
- **Authorized claims specialist:** The role with authority to approve a settlement proposal for communication (Avery Cole during the restricted evaluation).
- **Approved cost catalogue:** Contoso's reference of approved repair item prices.
- **Hold reason:** The specific reason a case is waiting, and on whom.
- **Case-review workspace:** The authenticated, browser-based internal staff workspace showing the case, documents, drafts, outstanding questions and the Review 1 and Review 2 decisions.
- **Review 1:** Riley Hart's recorded document and evidence approval after Jamie Park's damage sign-off; the gate before policy and cost evaluation.
- **Review 2:** The authorized claims specialist's recorded final proposal decision after Casey Rowan's checks.
- **Hold states:** NEEDS_INFORMATION, POLICY_REVIEW_REQUIRED, EVIDENCE_REVIEW_REQUIRED, COST_REVIEW_REQUIRED (rule R04).

### Appendix B: References
- Contoso Motor Insurance: Business discovery kick-off transcript, 3 November 2026.
- Contoso Motor Insurance: Follow-up 1, claims handling walkthrough transcript, 5 November 2026.
- Contoso Motor Insurance: Follow-up 2, policy, evidence and decision controls meeting transcript, 6 November 2026.
- Discovery review decisions confirmed by Bryan Dykstra, 5 December 2026.
- Avery Cole: "[ClaimsLab-01] Contoso - Discovery follow-up answers", 5 November 2026, with 21 attachments: driver cards, incident statement and vehicle-mismatch statement, collision photos (overview, two crops, blurred), claim-input-examples.txt (EXAMPLES-2026-11-05), claim-output-examples.md (OUTPUTS-2026-11-05), claims-evidence-rules.md (EVIDENCE-2026-11-05), policies.json, policy-wording.md, settlement-rules.json and settlement-rules.md (CONTOSO-MOTOR-LAB-1), repair-cost-catalogue.csv and notes (CAT-2026-11-05), claims-tracker-baseline.csv and claims-baseline-notes.md (BASELINE-2026-11-05), source-access-matrix.md (ACCESS-2026-11-05), agent-acceptance-criteria-draft.md (ACCEPT-2026-11-05-DRAFT).

---

## Document Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 5 December 2026 | Factory Analyst Agent | Initial creation following approved discovery review |
| 1.1 | 5 December 2026 | Factory Analyst Agent | Incorporated Contoso discovery follow-up answers: baselines, rules, catalogue, examples, access matrix, delivery model, acceptance criteria draft; resolved OP-1, OP-2, OP-4, OP-5, OP-7, OP-8, OP-16; reprioritized remaining open points |
| 1.2 | 5 December 2026 | Factory Analyst Agent | Incorporated the 6 Nov 2026 policy-controls meeting: resolved OP-3, OP-9, OP-10; added the limit-ordering example, 30-day evaluation retention and approved acceptance criteria; added OP-21 to OP-24 |
