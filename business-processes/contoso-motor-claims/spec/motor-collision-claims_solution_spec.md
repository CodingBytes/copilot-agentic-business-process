# Multi-Agent Application Solution Specification: Routine Motor Collision Claim Handling

**Document Version:** 1.5
**Date:** 5 December 2026
**Author(s):** Factory Architect Agent
**Customer:** Contoso Motor Insurance
**Solution identifier:** motor-collision-claims
**Status:** Draft. Platform and key architecture decisions approved by Bryan Dykstra on 5 December 2026. Updated on 5 December 2026 with Contoso's answers on platform availability, licensing, preview acceptance, delivery model and EU data boundary. Updated on 5 December 2026 (v1.5) for the approved Copilot Customization on the BusinessProcessCore accelerator ([microsoft/copilot-agentic-business-process](https://github.com/microsoft/copilot-agentic-business-process)) and the decision to use its Workflow Console for review (both approved by Bryan Dykstra). The spec itself has not yet been reviewed by Contoso (Avery Cole, Quinn Brooks, Jordan Finch).

---

## 1. Solution Overview

### 1.1 Purpose

Contoso Motor Insurance wants staff-facing AI assistance for routine own-vehicle collision claims with no injuries reported. Today a complete routine claim takes about 75 minutes of hands-on effort and about four working days to reach the customer. About 18% of submissions arrive incomplete, and case status, hold reasons and next owner are not reliably visible.

This solution is an **agentic business process**. Copilot Studio workflows orchestrate three Copilot Studio agents built on the Microsoft Copilot harness:

1. **Claim Completeness Agent:** checks the email and attachments for completeness and consistency, and drafts one consolidated follow-up request.
2. **Damage Evidence Agent:** organizes visible damage from collision images for the assessor.
3. **Settlement Proposal Agent:** checks policy rules and drafts the settlement explanation. The amount itself comes from deterministic calculation.

The solution is built on the BusinessProcessCore accelerator (Copilot Customization, see `copilot-accelerators-evaluation-summary.md`). Staff review, correct and sign off every output in the accelerator's Workflow Console (a Power Apps code app) using Contoso-specific review screens. Dataverse holds the case state, stage steps, review tasks, agent outputs, corrections and Review 1 / Review 2 decisions in the accelerator's tracking tables plus Contoso claim tables. No agent talks to customers, sends messages, approves anything or sets an amount on its own.

The full business context, process breakdown, agent specifications and acceptance criteria are in the PRD (`motor-collision-claims_prd.md`, v1.2).

### 1.2 Scope

**In Scope (first release: restricted evaluation):**
- BusinessProcessCore installed in each environment (tracking tables, Business Process API, Workflow Console, runtime security role).
- Workflow Console review screens (widgets) for completeness, damage findings, settlement and policy review, Review 1, Review 2 and evaluation feedback, with source-linked evidence, agent drafts, corrections, comments, explicit sign-offs, task queue and case timeline.
- A small model-driven admin app for SMEs to maintain versioned rules, policy reference copies and the cost catalogue.
- Registration of supplied submission packets, with exact repeat detection by internet Message-ID (rule R05).
- Claim Completeness Agent: field extraction with source links, consistency flags, missing or unreadable item flags, and a consolidated request draft (C01 to C03).
- Damage Evidence Agent: visible damage lines linked to images; crop, duplicate, blur and missing-view flags; specific photo requests; highlighting of evidence that changed after a review (E01 to E03).
- Settlement Proposal Agent: policy checks (P01 to P05), catalogue application, explanation draft and approval pack. The amount is calculated deterministically in integer EUR cents (R02, R03).
- Hold states (R04) with null amounts, derived status, hold reason, next responsibility and waiting time.
- Evidence gate (Review 1) before policy and cost evaluation, and authorized approval gate (Review 2) before any settlement communication.
- Correspondence drafts stored in Dataverse. No message is sent.
- Role- and case-assignment-based access, plus the evaluation feedback capture and 30-day retention job.

**Out of Scope:**
- Live mailbox, SharePoint case folders, claims tracker and policy system connections (OP-19). Production use (OP-21).
- Automatic association of follow-up replies with existing cases (R05, first hands-on scope). Handlers associate replies manually.
- Conversational (chat) access to the agents. Can be added later over the same Dataverse data.
- Personal injury, liability, fault, fraud, recovery, appeals, policy or premium changes, VAT, depreciation, salvage, repair-stage damage, document authentication, payments, automated rejection, and customer self-service (PRD Section 2.5).
- Regional rollout, other languages and country-specific rules (OP-11, OP-17).

### 1.3 Assumptions & Constraints

**Assumptions:**
- **Confirmed (Quinn Brooks):** the Copilot harness is available in Contoso's approved EU environment. Quinn confirmed that the Copilot harness is the correct name. It is the harness Microsoft Learn documents as the **Microsoft Copilot harness**, used throughout this spec (open item 15 resolved).
- **Confirmed (IT):** Copilot Studio, Power Apps and Dataverse evaluation entitlements and capacity cover ten centralized staff, up to five concurrent. IT approves usage-based Copilot Credits for the harness and owns billing and usage monitoring.
- **Accepted (Contoso):** the harness and workflows preview may be used for this non-production evaluation with the prepared claim data. This does not authorize production use.
- The agent node can read the supplied evidence file types (PNG, JPEG, PDF, DOCX) within the C02 limits: up to ten attachments, 4 MB per file and 10 MB per email package. [TBD — validate in build spike]
- The supplied rules, policy records and catalogue are synthetic evaluation versions (PRD Assumption 7). Live rules may differ.
- Jamie Park's signed-off supported and excluded items and catalogue mapping are inputs to settlement, and the agents treat them as fixed (PRD Assumption 6).

**Constraints:**
- Approved EU environment only. No real customer records, production connections or writes, payments, public sharing, or training of public models on Contoso data. No additional private network is required (Quinn Brooks, Jordan Finch, 5 Nov 2026).
- Evaluation sources are read-only. Case records, tasks, history and draft correspondence may be created in the evaluation workspace (ACCESS-2026-11-05).
- Ten centralized staff, with up to five handling cases concurrently.
- Delivery and maintenance (confirmed by Contoso): the lab implementation team prepares the first version with GitHub Copilot and hands it over to trained claims SMEs. Avery Cole owns app behaviour; Riley Hart, Jamie Park and Casey Rowan validate and maintain their instructions, workflows and rules. No dedicated development team is planned. Quinn Brooks coordinates shared IT for security, access, environments, deployments and platform support. Because the Workflow Console and its review screens are code (React/TypeScript), they and the accelerator core are owned by the lab team and then IT; SMEs do not maintain that code (AD-14).
- **EU data boundary (confirmed by Contoso):** use the approved EU evaluation environment. Claim data, attachments, agent processing, sandbox files and logs must stay within the EU boundary. No cross-geography processing is approved.
- Preview capabilities are accepted for the evaluation only. Any production use needs a separate decision (OP-21).
- Acceptance bar ACCEPT-2026-11-05: settlement arithmetic correct every time, no missed mandatory control, and no uncertain image finding stated as fact.
- Evaluation records are kept for 30 days after the evaluation ends and then deleted (Jordan Finch, 6 Nov 2026).

### 1.4 Related Documents

| Document | Location | Description |
|----------|----------|-------------|
| PRD v1.2 | `motor-collision-claims_prd.md` (same folder) | Business requirements, agent and skill specifications, NFRs, open points |
| Evidence rules | claims-evidence-rules.md (EVIDENCE-2026-11-05) | C01 to C03, E01 to E03 |
| Policy and reimbursement rules | policy-wording.md, settlement-rules.json / .md (CONTOSO-MOTOR-LAB-1) | P01 to P05, R01 to R06 |
| Cost catalogue | repair-cost-catalogue.csv and notes (CAT-2026-11-05) | Approved prices in integer EUR cents |
| Sample packets and outputs | claim-input-examples.txt (EXAMPLES-2026-11-05), claim-output-examples.md (OUTPUTS-2026-11-05) | EX-01 to EX-04 and expected work products |
| Source-access matrix | source-access-matrix.md (ACCESS-2026-11-05) | Evaluation read and write boundaries |
| Acceptance criteria | ACCEPT-2026-11-05 (approved 6 Nov 2026 with clarifications) | Capability review bar |
| Copilot solution metadata | `copilot-solution-metadata.yaml` (same folder) | Implementation Recommender profile of this solution |
| Accelerators evaluation summary | `copilot-accelerators-evaluation-summary.md` (same folder) | Catalogue screening, scoring (BusinessProcessCore 75.4%), gaps and customization plan |
| BusinessProcessCore accelerator | https://github.com/microsoft/copilot-agentic-business-process | Core runtime (tracking tables, Business Process API, Workflow Console) and Order Processing reference used as the process template |

---

## 2. High-Level Solution Design

### 2.1 Solutioning Approach

**Approved platform:** Copilot Studio and Power Platform. Copilot Studio workflows (Microsoft Copilot harness) own the process. Three published Copilot Studio agents (Microsoft Copilot harness) run as workflow-invoked steps. The solution is a Contoso process solution layered on the BusinessProcessCore accelerator: its Workflow Console (Power Apps code app) provides human review, and its Dataverse tracking tables plus Contoso claim tables are the system of record. A small model-driven admin app is used only for reference-data maintenance. There are no Azure or Foundry components in the first release. A Foundry specialist step is held as a fallback only (see Section 12).

| Decision / Fit Signal | Customer Answer and Evidence | Platform Implication / Open Gap |
|-----------------------|------------------------------|--------------------------------|
| Selected platform and alternatives | Copilot Studio + Power Platform, approved by Bryan Dykstra on 5 Dec 2026. Alternatives: Microsoft 365 Copilot / Cowork, Azure + Foundry, Dynamics 365 Customer Service, Copilot Studio + Foundry hybrid. | Microsoft 365 Copilot and Cowork suit productivity, not a governed multi-role process. Foundry needs a pro-code team Contoso doesn't have. Dynamics 365 Customer Service wasn't raised by Contoso and would add licensing and an insurance-specific build. The Foundry hybrid is held as a fallback if extraction or image accuracy misses the acceptance bar. |
| PF-01: Primary experience | A separate, authenticated, browser-based internal case-review workspace alongside Outlook (PRD 6.1). Chat is only a "Could" (PRD 7). | BusinessProcessCore Workflow Console (Power Apps code app) with Contoso review screens; model-driven admin app for reference data. Outlook remains the mail channel (drafts only in the evaluation). No chat channel is published. |
| PF-02: Audience | Internal staff only. Customers never interact with the agents. | Entra ID staff identities, with Dataverse security roles per persona. |
| PF-03: Knowledge home | Live: shared Outlook mailbox, restricted SharePoint case folders, claims tracker, policy reference store, assessor catalogue. Evaluation: supplied copies only. | Supplied copies are loaded into Dataverse (evidence files and reference tables). No RAG index is needed: the agents work on case-specific files and versioned rules, not on a search corpus. |
| PF-04: Process shape | A standardized, cross-role process with two human gates, hold states, weeks-long waits, an audit trail and derived status. | Event-driven Copilot Studio workflows with BusinessProcessCore instance, step and task records in Dataverse. Each stage ends after writing its output, and the next stage is started by the step or completed review task. |
| PF-05: Hosting policy | SaaS is acceptable in the approved EU environment, with no additional private network. All claim data, attachments, agent processing, sandbox files and logs must stay in the EU, and no cross-geography processing is approved. | Microsoft-hosted Power Platform and Copilot Studio in a Europe-region environment. No VNet. Generative AI cross-region data movement must be off, and only models and features that stay within the EU Data Boundary may be used (Section 6.3). |
| PF-06: Ownership | The lab implementation team builds the first version and hands it over to trained claims SMEs. Avery owns app behaviour; Riley, Jamie and Casey validate and maintain their instructions, workflows and rules. Quinn coordinates shared IT. No dedicated development team. | SMEs maintain agent instructions, skills, workflows, rules and reference data (low-code). The accelerator core and Workflow Console review-screen code are owned by the lab team and then IT (Quinn Brooks); Avery Cole owns review-screen behaviour as the business owner. [TBD — Contoso confirmation of this split; open item 22] |
| PF-07: Build and automation style | The lab team prepares the first version with GitHub Copilot assistance. After handover, SMEs prepare and validate changes in non-production and IT deploys approved versions. | GitHub Copilot is used for authoring only, working in an approved fork of the accelerator repository and following its AGENTS.md guidance. Copilot Studio and Power Apps are the runtime, and managed solutions are promoted through Power Platform Pipelines. No claim data may be used in GitHub Copilot prompts or repositories. |
| PF-08: Licensing and availability | Confirmed: the harness is available in the environment (Quinn Brooks). Copilot Studio, Power Apps and Dataverse evaluation entitlements and capacity cover ten staff, five concurrent. Usage-based Copilot Credits approved, with IT owning billing and usage monitoring. Preview accepted for the non-production evaluation. | Resolved for the evaluation, except that Workflow Console users need Power Apps Premium [TBD — IT to confirm for the ten users; open item 21]. Production licensing, capacity and release status are reassessed before any production use (OP-21). |
| Experience, engine and process ownership | Experience: Workflow Console (BusinessProcessCore). Process owner: Copilot Studio workflows. Agent engine: Microsoft Copilot harness agents. State: Dataverse (core tracking tables + Contoso claim tables). | Single process owner (workflows). Agents return structured results only, and workflows are the only automated writers. Reviewers act through the Business Process API (claim, start, complete task). |
| Product feasibility | Agents on the Microsoft Copilot harness are invoked from workflows through the agent node, not from standard agent flows or Power Automate ([Learn](https://learn.microsoft.com/power-automate/call-copilot-studio-agent)). The agent node accepts files and returns custom structured output ([Learn](https://learn.microsoft.com/microsoft-copilot-studio/workflows-experience/agent-node-workflow)). Workflows support Dataverse-event triggers and Power Fx ([Learn](https://learn.microsoft.com/microsoft-copilot-studio/guidance/workflows-overview)). GPT models are inside the EU Data Boundary for EU/EFTA organizations; Claude models are processed outside it, and not every model follows the cross-region setting ([Learn](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability)). | Feasible as designed. Availability, licensing and preview acceptance are confirmed. EU-boundary configuration verified by IT (open item 16 resolved). Remaining check: the file-handling spike (open item 3). |

### 2.2 Agentic Architectural Style

- **Primary Architecture Type:** Agentic Workflow.
- **Application Type:** Agentic Business Process with human-in-the-loop content review. Each case is a long-running workflow instance identified by its claim reference. Stages are separate workflows chained by Dataverse events, and every agent output is reviewed and corrected by a person before the process advances.
- **How the pattern fits the scenario:**
  - The process is fixed and auditable (P1 to P11), with two mandatory gates. Workflows give deterministic sequencing and keep control over gates, holds and arithmetic.
  - The three agents add bounded judgment where it's needed: reading documents and images, comparing values, interpreting policy wording, and drafting text. They have no authority to advance the process.
  - Because reviews happen in the Workflow Console and cases may wait for weeks, no workflow run waits for a person. Each stage persists its result, raises a review task and step in the BusinessProcessCore tables, and then ends. Completing the review task closes the step, which starts the next stage. This avoids run-duration limits and keeps the business history in Dataverse rather than in run history.
  - Case coordination (Process 4) comes from the core instance, step and task records and derived columns, not from a fourth agent (PRD Section 4).

| Required Component | Purpose | Copilot / Power Platform Implementation |
|--------------------|---------|---------------------------------|
| Work experience | Staff review, correction, sign-off, status and handover | BusinessProcessCore Workflow Console (Power Apps code app) with Contoso review widgets; model-driven admin app for rules and catalogue maintenance |
| Workflow runtime | Triggers, stage sequencing, agent invocation, validation, gate checks, deterministic logic and writes | Copilot Studio workflows (Microsoft Copilot harness) |
| Agent runtime | Bounded reasoning, extraction and drafting with skills | Three published Copilot Studio agents (Microsoft Copilot harness), invoked through the workflow agent node |
| Workflow state, artifact and audit store | Case instance state, steps, review tasks, agent outputs, corrections, reviews, files, rule versions | Dataverse: BusinessProcessCore tracking tables (instance, step, task, attachment, artifact, data value) plus Contoso claim tables; auditing |
| Integration components | Dataverse read and write from workflows; Outlook later | Dataverse connector in workflows; Office 365 Outlook connector later (OP-19) |
| Observability, security and audit | Business audit, run monitoring, access control | Core tracking records and Dataverse auditing, workflow run history and Copilot Studio Monitor, Dataverse security roles, access teams, column security, Entra ID |

Not required: vector or search index, ingestion pipeline, MCP server, Azure hosting, speech services.

### 2.3 Proposed Solution Components

| Component | Responsibility | Platform / Service | Notes |
|-----------|----------------|--------------------|-------|
| BusinessProcessCore (accelerator) | Process-agnostic runtime: six tracking tables, Business Process API (Dataverse plug-in Custom APIs for claim, start and transactional complete), Workflow Console, least-privilege runtime security role, monitoring agent | Power Platform solution `BusinessProcessCore` (publisher prefix faf001), imported unchanged | Installed once per environment. Not modified for this process (accelerator rule). Monitoring agent not published in the evaluation (AD-16). |
| Workflow Console and claims review widgets | Personal task queue, task deep links, case timeline, attachments and artifacts; Contoso widgets for completeness review, damage findings, settlement and policy review, Review 1, Review 2 and evaluation feedback | Power Apps code app (React/TypeScript) from BusinessProcessCore, extended with Contoso widgets | Widgets are built into the shared console and require rebuilding and packaging it. Code owned by lab team then IT (AD-14). |
| Claims Reference Admin app | Maintain versioned rule sets, policy reference copies, condition notes and cost catalogue releases; owner approval status | Power Apps model-driven app | Low-code; maintained by Casey Rowan and Jamie Park, releases approved by Avery Cole. |
| Claims data model | Core tracking tables for case instance, steps, review tasks, evidence attachments, generated drafts and typed agent outputs/corrections; Contoso tables for submission (Message-ID), damage findings, proposal and lines, review authority detail, rule and catalogue versions, evaluation feedback | Dataverse | See Section 4.3. Contoso process solution uses a Contoso custom publisher [TBD — IT]. |
| Gate and derived-status logic | Enforces who may complete each review task, blocks out-of-order stages, derives status, hold reason, next responsibility and waiting time | Business Process API (row-versioned claim, transactional completion, required role per task) plus a Contoso-layer authority check (role and case assignment) | Contoso-layer check mechanism [TBD — open item 4; must not modify the core]. Workflows re-check gate state before acting. |
| WF-01 Intake and registration | Registers an uploaded packet; checks the Message-ID unique key; records repeat delivery or creates a case instance, attachments and the `Completeness Extraction` step | Copilot Studio workflow | Triggered by the submission row being added. Registration path [TBD — console widget or form; open item 19]. |
| WF-02 Completeness | Loads submission files and policy record; calls the Claim Completeness Agent; validates the output schema; writes fields, flags, hold proposal and request draft; applies deterministic hold rules; raises the Completeness Review task | Copilot Studio workflow | Triggered by the step row. Re-runs on a New Evidence step. |
| Claim Completeness Agent | Extraction with source links; cross-document comparison; missing, unreadable and conflicting flags; facts versus assertions; consolidated request draft | Copilot Studio agent (Microsoft Copilot harness), skill: Submission Completeness Standard | Owner: Avery Cole (Riley Hart handles). Read-only. No channel published. |
| WF-03 Damage evidence | Triggered when the handler records completeness as sufficient; calls the Damage Evidence Agent with images, statement and condition notes; writes findings, quality flags and photo-request draft; raises the Damage Review task | Copilot Studio workflow | Re-runs on new evidence and flags affected findings. |
| Damage Evidence Agent | Visible damage lines by area linked to images; visible versus reported; crop, duplicate, blur and missing-view detection; what images cannot establish; specific photo requests; change highlighting | Copilot Studio agent (Microsoft Copilot harness), skill: Photo Evidence Standard. Cost Catalogue Application skill only if OP-12 is resolved "yes". | Owner: Jamie Park. Never prices. |
| WF-04 Settlement | Triggered by completion of the Review 1 task with decision approved; runs deterministic eligibility checks and the R02/R03 calculation; calls the Settlement Proposal Agent for policy-exception analysis, overlap flags and explanation; writes proposal, lines and approval pack; raises the Policy Review and Review 2 tasks | Copilot Studio workflow with Power Fx / data operations | Amount null on any hold. Agent text references computed figures only. |
| Settlement Proposal Agent | Interprets policy wording for exceptions; flags potential double counting; drafts a plain-language explanation; marks the draft "not approved" | Copilot Studio agent (Microsoft Copilot harness), skills: Policy Cover and Reimbursement Rules, Cost Catalogue Application | Owner: Casey Rowan. Never computes the final amount. |
| WF-05 Correspondence | Creates acknowledgement and request drafts after handler review; creates the customer settlement message draft only after the Review 2 task is completed with decision approved | Copilot Studio workflow | Drafts stay in Dataverse in the evaluation. Outlook draft creation is later (OP-19). |
| WF-06 Retention | Deletes evaluation records 30 days after the evaluation end date | Dataverse bulk delete job (or a scheduled workflow) | Per Jordan Finch, 6 Nov 2026. Core parental cascades remove a case's full trace; Contoso tables included explicitly. |
| Rules and catalogue library | Versioned evidence, policy and reimbursement rules and the catalogue; release approval by Avery; version stamped on every output and review | Dataverse reference tables (maintained in the Claims Reference Admin app) plus agent skill content | Rule edits go through dev, test and evaluation like any change. |
| Security model | Persona roles, case access teams, column security on driver-document fields, review-task routing roles, workflow service identity using the core runtime role | Dataverse security and Entra ID | See Section 6. Task routing role does not grant row access; both are granted deliberately. |
| ALM and governance | Environments, two-layer managed solutions (core + Contoso process), pipelines, DLP policy, Copilot Credits budgets and alerts | Power Platform admin center (Quinn Brooks) | See Section 10. |

### 2.4 High-Level Solution Diagram

![Solution architecture diagram](motor-collision-claims_architecture.png)

> **v1.5 note:** the image and the draw.io source show the v1.4 design (model-driven app). [TBD — redraw for the BusinessProcessCore and Workflow Console design; open item 23]. The Mermaid view below is current.

*Figure 1 (v1.4 image, pending redraw). Solution architecture: Contoso staff, the Power Platform evaluation environment (Power Apps workspace, Dataverse, Copilot Studio workflows and agents on the Copilot harness), later Microsoft 365 sources (OP-19), and governance controls including the EU Data Boundary.*

Editable source: [motor-collision-claims_architecture.drawio](motor-collision-claims_architecture.drawio). The image above was rendered from that file's layout with simplified product icons; open the source in diagrams.net or draw.io Desktop for the official icons, to edit, or to re-export. The Mermaid view below shows the same components.

```mermaid
flowchart LR
    subgraph Staff["Contoso staff (Entra ID)"]
        R[Riley Hart<br/>intake handler]
        J[Jamie Park<br/>assessor]
        C[Casey Rowan<br/>policy specialist]
        A[Avery Cole<br/>authorized specialist / ops]
    end

    subgraph PP["Approved EU Power Platform environment (evaluation)"]
        APP[Workflow Console<br/>BusinessProcessCore code app<br/>+ Contoso review widgets]
        ADM[Claims Reference Admin<br/>model-driven app]
        BPAPI[Business Process API<br/>claim, start, complete task]
        subgraph DV["Dataverse (system of record)"]
            CASE[(Core: instance, attachment<br/>+ Contoso submission, evidence versions)]
            OUT[(Core data values + Contoso<br/>damage findings, proposal lines)]
            REV[(Core review tasks:<br/>stage reviews, Review 1, Review 2)]
            EVT[(Core steps and holds)]
            REF[(Rules and catalogue versions,<br/>policy reference copies)]
            FB[(Evaluation feedback)]
        end
        subgraph CS["Copilot Studio (Microsoft Copilot harness)"]
            WF1[WF-01 Intake]
            WF2[WF-02 Completeness]
            WF3[WF-03 Damage evidence]
            WF4[WF-04 Settlement<br/>deterministic checks and calculation]
            WF5[WF-05 Correspondence drafts]
            AG1[Claim Completeness Agent<br/>skill: Submission Completeness]
            AG2[Damage Evidence Agent<br/>skill: Photo Evidence]
            AG3[Settlement Proposal Agent<br/>skills: Policy rules, Catalogue]
        end
        WF6[WF-06 Retention<br/>bulk delete]
        MON[Copilot Studio Monitor,<br/>workflow run history,<br/>Dataverse auditing]
    end

    SUP[Supplied evaluation copies<br/>EX-01..EX-04, rules, catalogue, policies]
    OUTL[Outlook shared mailbox<br/>not connected in evaluation]

    SUP -->|staff upload| APP
    Staff --> APP
    Staff --> ADM
    APP --> BPAPI
    BPAPI --> DV
    APP <-.reads.-> DV
    ADM --> REF
    EVT -->|step created / task completed| WF1 & WF2 & WF3 & WF4 & WF5
    WF2 -->|agent node| AG1
    WF3 -->|agent node| AG2
    WF4 -->|agent node| AG3
    WF1 & WF2 & WF3 & WF4 & WF5 -->|validated writes| DV
    REF -.read.-> WF2 & WF3 & WF4
    WF6 --> DV
    CS -.-> MON
    DV -.-> MON
    WF5 -.later, OP-19.-> OUTL
```

### 2.5 Key Architecture Decisions

| # | Decision | Description | Rationale | Alternatives Considered |
|---|----------|-------------|-----------|-------------------------|
| AD-1 | Copilot Studio workflows (Microsoft Copilot harness) own the process | One workflow per stage (intake, completeness, damage, settlement, correspondence). Each is started by a BusinessProcessCore step row being created (automated stage) or a review task step being completed (post-review stage), persists its outputs and the next step or review task, then ends. Business events (submission registered, Review 1 approved, Review 2 approved or rejected, new evidence) are named steps. | Reviews happen in the Workflow Console and cases wait for weeks, so stage hand-off goes through Dataverse rather than a suspended run. Workflows are the supported way to invoke Microsoft Copilot harness agents. Uses the accelerator's tested trigger contract. | Custom Case Event table (v1.4; replaced by core steps). Standard-harness agent flows (cannot call these agents). A single long-running workflow with pause nodes. |
| AD-2 | Three published Microsoft Copilot harness agents, invoked only by workflows | Claim Completeness, Damage Evidence and Settlement Proposal agents are published once, separately owned and tested, and called through the agent node. No chat channel is published. | Preserves the three agents and owners agreed in discovery. Published agents are reusable and versioned independently of the workflows. | Inline agents in the agent node (not reusable; ownership blurred). One combined agent (mixes decision rights). |
| AD-3 | Skills carry business rules; outputs follow strict JSON schemas | Skills: Submission Completeness (C01 to C03), Photo Evidence (E01 to E03), Policy Cover and Reimbursement (P01 to P05, R01 to R06), Cost Catalogue Application (CAT). Each agent node uses custom structured output with fields, source references, flags, a proposed hold and draft text. | One-to-one with PRD Section 5. SMEs maintain rules as skill content and reference data, and the version is stamped on every output. | Rules embedded in agent instructions (harder to version and audit). |
| AD-4 | Agents read and draft; workflows are the only automated writer | Workflows pass files and reference data in, validate the agent's structured output against the schema and business rules, then write drafts to Dataverse. Agents have no write, send or approve tools. | One controlled writer. An agent cannot bypass a gate or mutate the record of authority. | Agents writing to Dataverse through tools. |
| AD-5 | Dataverse is the system of record: core tracking tables plus Contoso claim tables | BusinessProcessCore tables hold the case instance, steps, review tasks, evidence attachments, generated drafts and typed agent outputs and corrections. Contoso tables hold submission (Message-ID alternate key), evidence versions, damage findings, proposal and lines, review authority detail, rule and catalogue releases and evaluation feedback. | One status, history and audit model from the accelerator; structured claim data stays queryable in proper columns. The audit trail survives run-history expiry. | Custom tables only (v1.4; more to build). Storing all claim data as core data values (hard to query and report). SharePoint lists. |
| AD-6 | Human review in the BusinessProcessCore Workflow Console | Role-based task queues, task deep links, case timeline and Contoso review widgets: completeness review, damage findings with image references, settlement and policy review, Review 1, Review 2 and per-finding evaluation feedback. Completing a task writes the decision and corrected values transactionally through the Business Process API. A small model-driven admin app is used only for rules and catalogue maintenance. | Approved by Bryan Dykstra on 5 Dec 2026 with the accelerator decision. Gives side-by-side evidence review, field-level correction, claiming and concurrency without building them. | Model-driven app for review (v1.4; would not reuse the console). Workflow human-input nodes. Teams cards. |
| AD-7 | Gates enforced server-side | Review 1 and Review 2 are review tasks that require the authority role; claiming is row-versioned and completion is transactional through the Business Process API. A Contoso-layer check additionally requires the completer to be assigned to the case (the core cannot require role and assignment together). Workflows re-check the decision before acting, and new evidence reopens affected reviews. | Seeing a case or a notification does not grant approval. UI-only checks can be bypassed. The accelerator rule forbids changing the core for one process. | App-only validation. Modifying the core API. |
| AD-8 | Deterministic controls and arithmetic, never the agents | Repeat detection, R04 hold states, structured eligibility checks and the R02/R03 calculation in integer EUR cents run as workflow Power Fx and data operations (or server-side Dataverse logic). Agents only draft explanation text around computed figures. | "Arithmetic correct every time" and "no missed mandatory control." The workflow code node is preview and is not relied on. | Agent calculation (rejected). Code node (preview). |
| AD-9 | Role- and case-scoped access with a dedicated service identity | Security role per persona, access team per case, column security on driver-document fields. Workflows run under a dedicated service identity scoped to the solution tables. | Prevents wider browsing of personal claim records (Jordan Finch). | Per-user workflow identity (not feasible for event triggers). |
| AD-10 | Evaluation intake by staff upload | Staff register supplied packets (email file and attachments). Registration path [TBD — Workflow Console intake widget or simple form; decided in Phase 0, open item 19]. Drafts stay in Dataverse. Live mailbox trigger (the accelerator's Outlook intake pattern) and Outlook drafts come later. | Respects the copies-only boundary (ACCESS-2026-11-05). The console has no intake screen out of the box. | Live shared-mailbox trigger (not permitted). |
| AD-11 | Two-layer ALM through managed solutions and pipelines; capacity managed in Copilot Credits | BusinessProcessCore (publisher faf001) imported as a managed solution; the Contoso motor-claims process solution under a Contoso custom publisher. Dev, test and evaluation environments; Power Platform Pipelines with IT approval; source in an approved fork of the accelerator repository; per-environment Copilot Credits budget and alerts. Import order: core first, then process. | SMEs prepare and IT deploys (PRD 6.1). The accelerator ships unmanaged packages; Contoso needs managed releases. Credit exhaustion blocks new runs. | Unmanaged import (accelerator default). Building directly in the evaluation environment. |
| AD-12 | Evaluation evidence and retention built in | Reviewers mark every finding correct, incorrect, missing or appropriately held. Agent success criteria (preview) are a secondary signal only. Records are bulk-deleted 30 days after the evaluation ends. | Implements ACCEPT-2026-11-05 and the 6 Nov retention decision. | Manual spreadsheets. |
| AD-13 | Enforce the EU data boundary through configuration | Europe-region environment; generative AI cross-region data movement turned off; agent models limited to EU Data Boundary GPT models (no Claude or other models processed outside the EU, and no models that ignore the cross-region setting); no web or Bing grounding; DLP allows only Dataverse; all evidence files, sandbox files, transcripts and audit logs stay in the environment; no export of telemetry outside the EU. | Contoso requires claim data, attachments, agent processing, sandbox files and logs to stay in the EU, with no cross-geography processing. | Relying on defaults (some models and capacity paths can route outside the region). |
| AD-14 | Lab-built first version, handed over to SMEs and IT | The lab team builds the first version with GitHub Copilot assistance in an approved fork of the accelerator repository, using only non-claim test fixtures. It then hands over to Avery (app behaviour), Riley, Jamie and Casey (instructions, skills, workflows, rules, reference data) and to IT, which owns the accelerator core and the Workflow Console review-widget code. Runbook and enablement included; IT deploys through pipelines. | Matches Contoso's delivery model while recognising that the console widgets are code that SMEs should not maintain. | SMEs maintaining widget code (not feasible). A permanent development team (not planned). |
| AD-15 | Build on the BusinessProcessCore accelerator (Copilot Customization) | Install BusinessProcessCore once per environment and add a Contoso motor-claims process solution modelled on the accelerator's Order Processing reference: stage workflows, three agents with four skills, review widgets, security roles and environment variables. | Approved by Bryan Dykstra on 5 Dec 2026 after the Implementation Recommender evaluation (75.4% match, harness gate passed). Reuses case state, task lifecycle, review console, audit trail and deployment skills. | Build all plumbing from scratch (v1.4). Contract Review (45.7%) and Invoice Orchestration GHCP (40.2%) references. |
| AD-16 | No Teams in the evaluation | The accelerator's Teams task notifications and the Teams-based monitoring agent are not used. Reviewers work from the Workflow Console task queue; operations use console views and dashboards. | The evaluation DLP allows only Dataverse (AD-13). Teams can be reconsidered for production with OP-19. | Allow the Teams connector in the evaluation. |

---

## 3. Integration Architecture

### 3.1 Integration Overview

In the first release, all integration stays inside one Power Platform environment. Supplied evaluation copies are uploaded into Dataverse by staff. Workflows read and write Dataverse through the Dataverse connector and invoke agents through the agent node. The Workflow Console reads and completes review tasks through the Business Process API (Dataverse Custom APIs) as the signed-in user. No external system is connected (ACCESS-2026-11-05). Live integrations with the shared Outlook mailbox, SharePoint case folders, the claims tracker and the policy reference store are deferred to the production integration decision (OP-19).

**Workflow ↔ agent invocation contract (all three agents):**

| Concern | Decision |
|---------|----------|
| Caller identity | Workflow service identity. Agents act on the files and reference data passed in, plus read-only lookups if needed. |
| Input | Case ID, submission or evidence version IDs, file contents (name and bytes) from Dataverse file columns, relevant reference data (policy record, rule version IDs, condition notes, and catalogue extract where applicable), and prior reviewed findings for change detection. |
| Output | Custom structured output (JSON schema per agent; Section 5.1): extracted values with source references (file, page or region), flags, a proposed hold state, uncertainty statements, draft text, and the skill and rule versions used. |
| Validation | The workflow rejects schema-invalid output, unknown hold codes, and missing source references for any value or finding. On failure it records `AGENT_OUTPUT_INVALID` and routes the case to manual handling. |
| Timeouts and retries | One automatic retry on technical failure, then `TECHNICAL_ERROR` on the case with the reason. A technical failure is never treated as an exclusion or a zero amount (PRD Section 6). |
| Idempotency | Each stage run marks its core step as in progress and writes outputs against the step and instance IDs. Re-delivery of the same step is ignored. Stage replay protection and intake dedup are Contoso build items (the accelerator does not provide end-to-end exactly-once processing). |
| Audit | The agent output is stored as received (original) plus the reviewer-corrected version, with model, agent version and skill or rule version. |

### 3.2 MCP Server(s)

None in the first release. A shared MCP or API capability (for example, a policy lookup tool against the live policy store) may be introduced with live integration (OP-19).

| MCP Server | Tools Exposed | Hosting | Authentication | Owner |
|-----------|---------------|---------|----------------|-------|
| None (first release) | n/a | n/a | n/a | n/a |

### 3.3 External API Integrations

| API | Purpose | Consumer Agent(s) | Protocol | Auth Method | Fallback Strategy |
|-----|---------|-------------------|----------|-------------|-------------------|
| Dataverse (connector) | Read case data, files and reference data; write outputs, events and drafts | WF-01 to WF-06 (not the agents directly) | Power Platform connector | Workflow service identity (connection reference) | Retry once, then `TECHNICAL_ERROR` event and manual handling |
| Business Process API (BusinessProcessCore) | Claim, start and complete review tasks; caller-scoped reads of instances, steps, tasks, attachments and outputs | Workflow Console (reviewers); workflows read task outcomes | Dataverse Custom APIs (plug-in) | Effective caller (signed-in user); Dataverse row and column security remain authoritative | Completion is transactional; a failed completion writes nothing |
| Office 365 Outlook (connector), later | Mailbox trigger for new submissions; create drafts from reviewed correspondence | WF-01, WF-05 | Power Platform connector | [TBD — shared mailbox delegation model; OP-19] | Not in evaluation |
| SharePoint (connector), later | Read and write case folder evidence | WF-01 to WF-03 | Power Platform connector | [TBD — OP-19] | Not in evaluation |

### 3.4 Knowledge Stores & RAG

No retrieval index is required. The agents reason over case-specific files passed by the workflow and over versioned rule content held in their skills and Dataverse reference tables. They do not search a corpus.

| Knowledge Store | Purpose | Platform | Index Type | Consumer Agent(s) | Update Frequency |
|-----------------|---------|----------|------------|-------------------|------------------|
| Skill content (C, E, P and R rules) | Business rules applied at run time | Copilot Studio agent skills | n/a | All three agents | On approved rule release (Avery approves; Casey for policy) |
| Reference tables (policies, condition notes, catalogue, rule versions) | Exact lookups passed into agent calls and used by deterministic logic | Dataverse | n/a (structured) | Workflows; agents via input | Catalogue monthly or on change (Jamie); policy on change (Casey) |

### 3.5 Existing Systems & Dependencies

| System | Integration Purpose | Direction | Protocol | Owner |
|--------|-------------------|-----------|----------|-------|
| Shared Outlook claims mailbox | Live intake and correspondence | Not connected (evaluation) | Outlook connector later | Claims operations / Quinn Brooks |
| Restricted SharePoint case folders | Live evidence | Not connected (evaluation) | SharePoint connector later | Claims operations |
| Claims tracker | Live case progress | Not connected. Long-term relationship [TBD; OP-19] | [TBD] | Avery Cole / Quinn Brooks |
| Policy team reference store | Policy records and wording | Supplied copies imported to Dataverse, read-only | Manual import (evaluation) | Casey Rowan |
| Assessor cost catalogue | Approved prices | Supplied CSV imported to Dataverse, read-only | Manual import (evaluation) | Jamie Park |
| Finance payment process | Pays approved settlements | Out of scope. Hand-off [TBD; OP-14] | n/a | Finance |

---

## 4. Data Architecture

### 4.1 Data Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Riley as Riley (handler)
    actor Jamie as Jamie (assessor)
    actor Casey as Casey (policy)
    actor Avery as Avery (authorized)
    participant App as Workflow Console
    participant DV as Dataverse
    participant WF as Copilot Studio workflows
    participant CA as Claim Completeness Agent
    participant DA as Damage Evidence Agent
    participant SA as Settlement Proposal Agent

    Riley->>App: Upload supplied packet (email, attachments)
    App->>DV: Create submission (Message-ID key) and files
    DV-->>WF: WF-01 trigger (submission added)
    WF->>DV: Repeat? record delivery : create instance, attachments + extraction step
    DV-->>WF: WF-02 trigger
    WF->>CA: Files, policy record, rule version
    CA-->>WF: Fields + sources, flags, hold proposal, request draft
    WF->>DV: Validate, apply R04 hold rules, write drafts + raise Completeness Review task
    Riley->>App: Correct, mark sufficient or approve request draft
    App->>DV: Complete task via Business Process API (or NEEDS_INFORMATION hold)
    DV-->>WF: WF-03 trigger
    WF->>DA: Images, statement, condition notes, prior findings
    DA-->>WF: Damage lines + image refs, quality flags, photo request
    WF->>DV: Write findings + raise Damage Review task (or EVIDENCE_REVIEW_REQUIRED)
    Jamie->>App: Confirm or correct, sign off items, catalogue and labour checks
    Riley->>App: Record Review 1 (evidence gate)
    App->>DV: Complete Review 1 task (authority + assignment checked)
    DV-->>WF: WF-04 trigger (Review 1 completed, decision approved)
    WF->>WF: Deterministic eligibility checks and R03 calculation (integer cents)
    WF->>SA: Signed-off items, catalogue lines, policy data, computed figures
    SA-->>WF: Exceptions, overlap flags, explanation draft
    WF->>DV: Proposal + lines + approval pack + raise Policy Review task (amount null on hold)
    Casey->>App: Review and correct, resolve exceptions
    Avery->>App: Record Review 2 (approve or reject)
    App->>DV: Complete Review 2 task (authority + assignment checked)
    DV-->>WF: WF-05 trigger
    WF->>DV: Customer message draft (not sent in evaluation)
```

### 4.2 Data Sources

| Data Source | Type | Format | Agent Consumer(s) | Access Method | Classification |
|-------------|------|--------|--------------------|---------------|----------------|
| Claim emails (EX-01 to EX-04) | Unstructured | Text / email | Claim Completeness | Uploaded to Dataverse; passed by workflow | Restricted (personal data) |
| Driver cards, incident statements | Unstructured | PNG, JPEG, PDF, DOCX | Claim Completeness; Damage Evidence (statement) | Dataverse file columns; passed by workflow | Restricted (personal data, identity documents) |
| Collision photographs | Unstructured | PNG, JPEG | Damage Evidence | Dataverse file columns; passed by workflow | Restricted |
| Policy records and condition notes | Structured | JSON → Dataverse rows | Completeness, Damage (condition notes), Settlement; deterministic checks | Dataverse read | Confidential |
| Policy wording P01 to P05 | Unstructured rules | Markdown → skill content | Settlement Proposal | Skill | Internal |
| Reimbursement rules R01 to R06 | Structured and unstructured rules | JSON / Markdown → reference tables and skill content | Settlement Proposal; deterministic calculation | Dataverse read; skill | Internal |
| Evidence rules C01 to C03, E01 to E03 | Unstructured rules | Markdown → skill content | Completeness, Damage | Skill | Internal |
| Cost catalogue CAT-2026-11-05 | Structured | CSV (integer EUR cents) → Dataverse rows | Settlement (and Damage if OP-12 = yes); deterministic calculation | Dataverse read | Internal |
| Customer account records (for example towing) | Structured | [TBD] | Settlement | [TBD — not in supplied sources; OP-20] | Confidential |

### 4.3 Data Persistence

Dataverse model = BusinessProcessCore tracking tables (prefix faf001, unchanged) plus Contoso claim tables (display names; schema prefix [TBD — IT publisher]). Exact mapping of each spec field to core or Contoso tables is finalised in the backlog and Phase 1 [TBD]:

| Data Store | Purpose | Technology | Retention | Owner |
|-----------|---------|------------|-----------|-------|
| Claim Case (core instance) | BusinessProcessCore instance: claim reference as business key, current stage, status and status message, last progress time; Contoso columns or linked record for derived hold state and reason, next responsible role or person, waiting-since, assigned staff | Dataverse (core table + Contoso extension) | 30 days after evaluation end, then delete | Avery Cole |
| Submission | Each received email: internet Message-ID (alternate key), received time, repeat-delivery count, link to case | Dataverse table | Same | Avery Cole |
| Evidence File (core attachment + Contoso version record) | Each file stored as a core attachment; Contoso record for role, readability, version and supersedes link | Dataverse tables plus file column | Same | Avery Cole |
| Agent outputs and corrections (core data values) | Agent output as received and the reviewer-corrected version, keyed by data key per instance; Contoso extracted-field and flag tables where field-level reporting is needed (value, source reference, corrected value, conflict group) | Dataverse (core table + Contoso tables) | Same | Avery Cole |
| Damage Finding | Area, description, image references, visible or reported, uncertainty, supported or excluded, catalogue code, assessor decision | Dataverse table | Same | Jamie Park |
| Proposal / Proposal Line | Catalogue lines, exclusions, sub-limits, eligible, excess, remaining limit, amount in cents (nullable), explanation draft and corrected text | Dataverse tables | Same | Casey Rowan |
| Review tasks (core task) + Review Record (Contoso) | Core task: required role, assignee, widget, outcome, comments. Contoso record: reviewer identity and authority role, case assignment check, decision, corrections, and source, evidence and rule versions for stage reviews, Review 1 and Review 2 | Dataverse tables (auditing on) | Same | Jordan Finch (controls) |
| Case steps (core step) | Immutable stage and event history: step name, type, status, timestamps, failure details; the trigger boundary between workflows | Dataverse (core table) | Same | Avery Cole |
| Correspondence Draft (core artifact + Contoso record) | Acknowledgement, request and settlement message drafts stored as artifacts with version and supersession; never sent in evaluation | Dataverse | Same | Riley Hart |
| Rule Set / Catalogue Release / Policy Reference | Versioned reference data with approval status and effective version | Dataverse tables | Evaluation versions retained with records; then deleted | Casey Rowan, Jamie Park; Avery approves |
| Evaluation Feedback | Per finding: correct, incorrect, missing or appropriately held; reviewer; comment | Dataverse table | Same | Avery Cole |

### 4.4 Data Ingestion & Preparation

- **Evaluation load:** IT or SMEs import policies.json, condition notes, settlement-rules.json and repair-cost-catalogue.csv into reference tables as versioned releases (CONTOSO-MOTOR-LAB-1, CAT-2026-11-05). Each release is marked "approved" by its owner before use.
- **Submissions:** staff upload each EX packet through the registration path chosen in Phase 0 [TBD — open item 19]. The email file and attachments are stored in file columns, and the Message-ID is captured as the alternate key.
- **Skill content:** C, E, P and R rule texts are authored as agent skills, with the version identifier embedded and returned in every agent output.
- **File handling:** C02 limits are validated at upload (ten attachments, 4 MB per file, 10 MB per package). Unsupported, password-protected or unreadable files are flagged, not processed. DOCX statements need to be confirmed as readable by the agent node. [TBD — build spike; fallback is to request a PDF in the consolidated request]
- **RAG:** not applicable.

---

## 5. API Design

### 5.1 API Endpoints

There is no public API in the first release. The internal contracts are the BusinessProcessCore step and task contract (step names are integration contracts and must be unique), the Business Process API Custom APIs used by the Workflow Console, and the agents' structured-output schemas.

| Method | Endpoint | Description | Auth | Request Body | Response |
|--------|----------|-------------|------|--------------|----------|
| Step | Core step `Completeness Extraction` created (Not Started) | Starts WF-02 | Service identity | Instance ID, submission ID | n/a |
| Task completed | Completeness Review task completed (decision sufficient) | Starts WF-03 | Handler (claimed task) | Instance ID, task outcome and corrected values | n/a |
| Task completed | Review 1 task completed (decision approved) | Starts WF-04 (gate) | Assigned handler with Review 1 authority | Instance ID, Review 1 outcome | n/a |
| Task completed | Review 2 task completed (approved / rejected) | Starts WF-05 or returns to settlement rework | Authorized claims specialist | Instance ID, Review 2 outcome | n/a |
| Step | `New Evidence` step created | Re-runs affected stages and reopens reviews | Handler | Instance ID, attachment IDs | n/a |
| Agent call | Claim Completeness Agent | Agent node invocation | Workflow service identity | Files, policy record, rule version | Schema: fields[] {name, values[] {value, sourceFile, location}}, conflicts[], missing[], unreadable[], assertions[], proposedHold, requestDraft, ruleVersion |
| Agent call | Damage Evidence Agent | Agent node invocation | Workflow service identity | Images, statement, condition notes, prior findings | Schema: findings[] {area, description, imageRefs[], basis: visible or reported, uncertainty}, imageIssues[] {crop, duplicate, blur, missingView}, notEstablished[], changedSincePrior[], proposedHold, photoRequestDraft, ruleVersion |
| Agent call | Settlement Proposal Agent | Agent node invocation | Workflow service identity | Signed-off items, catalogue lines, policy record, computed figures | Schema: policyExceptions[], overlapFlags[], explanationDraft, citedReferences[], status: "not approved", ruleVersion |

### 5.2 Chat / Conversational Interface

Not in the first release. The agents are invoked by workflows only. A conversational agent over Dataverse case data (PRD "Could") can be added later without changing the process design.

- [ ] Free-text Q&A
- [ ] Agent-directed queries
- [ ] Streaming responses
- [ ] Conversation history

---

## 6. Security Architecture

### 6.1 Authentication & Authorization

- **Users:** Entra ID sign-in to the Workflow Console and the admin app. Access to the evaluation environment is restricted to an Entra security group of the ten approved participants.
- **Authorization:** Dataverse security roles per persona:
  - Intake Handler
  - Assessor
  - Policy Specialist
  - Authorized Claims Specialist
  - Operations Manager
  - Controls Reviewer (read-only audit)
  - Evaluation Admin (IT)

  Case records are owned by a team, and individual access comes through a per-case **access team** for assigned staff. **Column security** protects driver-document identifiers and images, so a progress enquiry doesn't expose a full driver document without a business reason (PRD Section 6, Compliance).
- **Review authority:** only users holding the relevant authority role **and** assigned to the case can complete a stage review, Review 1 or Review 2 task. The Business Process API enforces the required role, row-versioned claiming and transactional completion; the case-assignment condition is enforced by a Contoso-layer server-side check [TBD — mechanism; open item 4] and re-checked by the downstream workflow before acting. A task queue entry never grants row access, and a notification never grants approval.
- **Workflow and agent identity:** a dedicated service identity (Entra application and Dataverse application user, as provisioned by the accelerator's deployment skill, or a service account per IT standard [TBD — Quinn Brooks]) owns the connection references, with the core's least-privilege runtime role plus privileges on the Contoso tables. Agents receive only the data passed by the workflow and have no write, send or approve tools.
- **Delegated-access note:** agent outputs are created under the service identity but are visible only through the case's own access rules, so a draft cannot reveal more than the case itself.

### 6.2 Network Security

- **Network isolation:** not required. SaaS in the approved EU environment (Quinn Brooks, Jordan Finch, 5 Nov 2026).
- **Ingress controls:** Entra ID Conditional Access per Contoso standard [TBD — IT]; environment security group.
- **Egress controls:** DLP policy on the environment, allowing only Dataverse and Copilot Studio-required connectors in the evaluation. Outlook, SharePoint, Teams and HTTP connectors are blocked until OP-19 (AD-16).

### 6.3 Data Security

- [x] Encryption at rest (service-managed keys; customer-managed keys [TBD — Jordan Finch / Quinn Brooks]). Note: in a customer-managed-key-enabled environment, Copilot Studio file inputs may not be processed. Verify before enabling ([Learn](https://learn.microsoft.com/microsoft-copilot-studio/image-input-analysis)).
- [x] Encryption in transit (TLS 1.2+, platform default)
- [x] **EU data boundary (AD-13):** Europe-region environment; "Generative AI features: Move data across regions" turned off; only EU Data Boundary GPT models selected for the three agents; Claude, experimental or other models that are processed outside the EU or ignore the cross-region setting are not used; no web or Bing grounding; DLP blocks every connector except Dataverse; workflow sandbox and code-execution files, transcripts and logs stay in the environment. Maker profiles must resolve to an EU country so no build-time data is processed elsewhere. GitHub Copilot is never given claim data. Verified by IT (Quinn Brooks) on 5 Dec 2026, so prepared claim data may be loaded (open item 16 resolved). Re-verify after any model, feature or environment change.
- [x] Data classification enforcement: column security on identity documents; DLP connector policy
- [x] PII handling: evaluation uses supplied demonstration copies only; no real customer data; no public-model training; minimum data passed to each agent call

### 6.4 Audit & Compliance

- [x] Audit logging: core step, task and data-value records (with Contoso review records) capture every agent invocation outcome, original and corrected output, reviewer decision and version stamps. Dataverse auditing is on for review, proposal and case tables.
- [x] Role-based access for configuration changes: only IT deploys to the evaluation environment; makers work in dev.
- [x] Compliance requirements: restricted evaluation approved by Jordan Finch on 6 Nov 2026. Production retention, regulatory approval and wider access are [TBD — OP-21]. Country legislation for regional rollout [TBD — OP-11, OP-17].
- [x] Data retention: evaluation records are kept for 30 days after the evaluation ends, then removed by bulk delete (WF-06). Original insurance records follow their existing retention.

---

## 7. Observability

- **Business monitoring (primary):** core instance, step and task records (plus Contoso tables) drive Workflow Console and dashboard views for stage duration, backlog and ageing by hold state, waiting time by responsible role, correction rates per agent and field, review outcomes, technical errors and time to first agent draft (target within 5 minutes).
- **Evaluation quality:** Evaluation Feedback records (correct, incorrect, missing or appropriately held), per ACCEPT-2026-11-05: Riley for completeness, Jamie for damage and catalogue, Casey for policy calculations, and Avery reviewing the consolidated result. Agent success criteria (preview) are used as a secondary automated signal only.
- **Runtime monitoring:** workflow run history and Copilot Studio Monitor and Activity for agent runs, failures and Copilot Credits consumption. IT owns billing and usage monitoring, with credit alerts in the Power Platform admin center. Logs stay in the EU environment; no telemetry export outside the EU.
- **Correlation:** instance ID and step ID are carried into every workflow run and agent call input, and stored with outputs.
- **Regression:** EX-01 to EX-04 with OUTPUTS-2026-11-05 form a fixed regression set, re-run in test after any change to agent instructions, skills, models, reference data or schemas, before IT promotes the change.
- **Process monitoring agent:** the accelerator's read-only monitoring agent is not published in the evaluation (AD-16); it can be enabled with Teams for production.

---

## 8. Performance & Scalability

### 8.1 Volumetrics

| Category | Metric | Current / Expected | Peak | Notes |
|----------|--------|--------------------|------|-------|
| **Documents & Content** | | | | |
| | Evaluation sample packets | 4 (EX-01 to EX-04) | — | Capability review only; not representative of error rate |
| | Attachments per submission | Up to 10 | 10 | Rule C02 |
| | File size | Up to 4 MB per file; 10 MB per email package | 10 MB | Rule C02 |
| | Supported formats | Email text, PDF, DOCX (statements), PNG, JPEG | — | DOCX handling to be validated |
| | Evaluation case volume | [TBD — number of evaluation cases beyond the four packets] | — | Avery Cole |
| **Data & Knowledge Stores** | | | | |
| | Reference data | One policy record set, one catalogue release, one rule set (evaluation) | — | Synthetic evaluation versions |
| | Vector index | Not applicable | — | No RAG |
| **Users & Concurrency** | | | | |
| | Evaluation users | 10 centralized staff | — | PRD Section 6 |
| | Concurrent handlers | Up to 5 | 5 | PRD Section 6 |
| | Target business scale (future) | ~5,000 new claims per working day; ~100,000 per month; 150 staff | 6,000 per day | Not in evaluation scope; drives later capacity plan |
| **Agent & Workflow Execution** | | | | |
| | Workflow runs per complete case | About 5 (one per stage), plus re-runs per new evidence or rework | [TBD] | Design estimate |
| | Agent invocations per complete case | 3 (one per agent), plus re-runs | [TBD] | Design estimate |
| **LLM & Token Usage** | | | | |
| | Copilot Credits per case | [TBD — measure during the build spike on EX-01 to EX-04] | [TBD] | Usage-based billing |
| | Model selection | [TBD — Microsoft Copilot harness model per agent, selected during the build] | — | Verify EU processing |
| **Storage & Retention** | | | | |
| | Storage per case | [TBD — up to ~10 MB of files plus records] | — | Dataverse file capacity |
| | Retention | 30 days after evaluation end | — | Then deleted |

### 8.2 Performance Targets

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Time from submission registered to first agent draft | Within 5 minutes (evaluation ambition) | Core step timestamps |
| Hands-on time per initially complete case | About 45 minutes (ambition, from 75) | Separate business time study; not measured by the four packets |
| Elapsed time to approved answer | 2 working days (ambition, from 4) | Core step timestamps (comparable population only) |
| Settlement arithmetic correctness | 100% | Regression set and Casey's review |
| Mandatory control misses | 0 | Evaluation feedback |

### 8.3 Scalability Strategy

- **Horizontal scaling:** platform-managed. The evaluation load (five concurrent handlers) is well within normal limits.
- **LLM throughput:** governed by Copilot Credits capacity and platform throttling. Per-environment budget and alerts. When credits are exhausted, new workflow runs are blocked.
- **Bottleneck mitigation:** stage workflows are short and non-blocking. Trigger concurrency is limited per case to prevent duplicate processing. Production-scale sizing (5,000 to 6,000 claims per day) needs a separate capacity and cost assessment before rollout [TBD — OP-11, OP-21].

---

## 9. Reliability & Error Handling

### 9.1 Availability Target

- **SLA:** platform SLA for Power Apps, Dataverse and Copilot Studio. Business availability expectations [TBD — PRD Section 6 Reliability].
- **Recovery Time Objective (RTO):** [TBD]
- **Recovery Point Objective (RPO):** [TBD]
- **Business hours:** [TBD]
- **Redundancy:** platform-managed. Manual fallback means staff can continue handling a case in the Workflow Console without agent drafts. Any `TECHNICAL_ERROR` or `AGENT_OUTPUT_INVALID` step routes the case to manual handling with the reason shown.
- **Error semantics:** technical lookup or read failures are reported separately and never become an exclusion or a zero amount. For any unresolved hold the amount is null.

---

## 10. Infrastructure & Deployment

- **Primary Azure Region:** N/A. No Azure resources in the first release.
- **Secondary / DR Region(s):** N/A
- **Microsoft 365 Tenant / Geo:** Contoso tenant, EU. [TBD — tenant details]
- **Power Platform Environment(s):** Dev (sandbox, makers), Test (sandbox, regression and acceptance), Evaluation (the approved EU environment; Dataverse enabled; managed environment). [TBD — names and whether Test is required separately from the approved environment]
- **Preferred IaC Tool:** N/A
- **Preferred CI/CD Platform:** Power Platform Pipelines, with IT approval gates. The lab team keeps solution source under version control for the first build Approved: an approved GitHub repository, with an approved GitHub Copilot account. No claim data goes into the repository or GitHub Copilot prompts (open item 17 resolved).
- **Packaging and release:** two managed solutions: BusinessProcessCore (accelerator, publisher faf001, imported unchanged) and the Contoso motor-claims process solution (Contoso custom publisher) containing Contoso tables, the admin app, workflows, agents, skills, roles, connection references and environment variables. The Workflow Console with Contoso widgets is rebuilt and packaged from the approved fork. Import order: core first, then process.

### 10.1 Bill of Materials

| Resource / Component | Service / Platform | SKU / Tier / License | Region / Environment | Purpose |
|----------------------|--------------------|----------------------|----------------------|---------|
| Power Platform environments (Dev, Test, Evaluation) | Power Platform | Sandbox / Production with Dataverse; managed environment [TBD] | EU | Isolation and ALM |
| Dataverse | Power Platform | Database, file and log capacity [TBD — size after spike] | Each environment | System of record, files, audit |
| BusinessProcessCore + Workflow Console | Power Platform solution and Power Apps code app | Power Apps Premium for console users [TBD — confirm for 10 users; open item 21] | Each environment | Case runtime and staff review workspace |
| Claims Reference Admin app | Power Apps model-driven app | Covered by Power Apps entitlement [TBD] | Evaluation | Rules and catalogue maintenance |
| Copilot Studio workflows WF-01 to WF-05 | Copilot Studio (Microsoft Copilot harness, preview accepted for evaluation) | Usage-based Copilot Credits, approved by IT; IT owns billing and monitoring | Evaluation (EU) | Process orchestration |
| Claim Completeness, Damage Evidence and Settlement Proposal agents | Copilot Studio agents (Microsoft Copilot harness) | Copilot Credits [TBD] | Evaluation | Bounded reasoning steps |
| Agent skills (4) | Copilot Studio | Included | Evaluation | Business rules |
| Dataverse connector | Power Platform | Included | Evaluation | Workflow data access |
| Bulk delete job (WF-06) | Dataverse | Included | Evaluation | 30-day retention |
| Security roles, access teams, column security, service identity | Dataverse and Entra ID | Included | Tenant and Evaluation | Access control |
| DLP policy, Copilot Credits alerts | Power Platform admin center | Included | Tenant | Governance |
| Office 365 Outlook and SharePoint connectors | Power Platform | Standard (later) | Production [TBD] | Live integration (OP-19) |

---

## 11. Phasing & Milestones

### 11.1 Implementation Phases

| Phase | Scope | Dependencies | Target |
|-------|-------|--------------|--------|
| 0. Feasibility spike | Install BusinessProcessCore in dev; agent node file handling (PNG, JPEG, PDF, DOCX) and multi-attachment packets; structured output on EX-01 to EX-04; intake registration path; per-case credit estimate | Availability, licensing and EU-boundary settings confirmed (done) | [TBD — OP-24] |
| 1. Foundation | Environments, publisher, install BusinessProcessCore (deployment skill readiness report first), Contoso tables, security roles, admin app, reference-data import, two-layer ALM pipeline | Phase 0 | [TBD] |
| 2. Intake and completeness | WF-01, WF-02, Claim Completeness Agent, intake path, completeness review widget, NEEDS_INFORMATION hold, request drafts | Phase 1 | [TBD] |
| 3. Damage evidence and Review 1 | WF-03, Damage Evidence Agent, damage findings widget, assessor sign-off, Review 1 task and authority check, EVIDENCE_REVIEW_REQUIRED hold, change highlighting | Phase 2; OP-12 decision | [TBD] |
| 4. Settlement and Review 2 | WF-04 deterministic checks and calculation, Settlement Proposal Agent, policy review and Review 2 widgets, WF-05 drafts, evaluation feedback widget | Phase 3 | [TBD] |
| 5. Evaluation | Regression on EX-01 to EX-04, feedback capture, capability review against ACCEPT-2026-11-05, retention job scheduled | Phases 2 to 4 | About 4 weeks after design approval (Avery Cole), revised dates [TBD — OP-24] |
| 6. Handover | Runbook, SME enablement for Avery, Riley, Jamie and Casey (instructions, skills, workflows, rules, admin app); IT takes ownership of the core, console and widget code; support model agreed | Phase 5 | [TBD] |
| Later | Live mailbox and SharePoint integration, tracker relationship, production retention, regional rollout | OP-19, OP-21, OP-11, OP-17 | After evaluation |

### 11.2 Open Items & Blockers

| # | Item | Owner | Status | Impact |
|---|------|-------|--------|--------|
| 1 | Verify Copilot harness agents and workflows availability, release status and regional support in Contoso's EU environment | Quinn Brooks | Resolved: Quinn confirmed availability; Contoso accepts the preview for the non-production evaluation (5 Dec 2026) | Was blocking; now resolved |
| 2 | Copilot Credits model and budget; Power Apps and Dataverse licensing for 10 users | Quinn Brooks, Avery Cole | Resolved: IT confirms entitlements and capacity for ten staff, five concurrent; usage-based credits approved; IT owns billing and monitoring (5 Dec 2026) | Was blocking; now resolved |
| 3 | Agent node handling of DOCX statements and image or PDF accuracy on EX-01 to EX-04 | Build team / Quinn Brooks | Open | Non-blocking (spike) |
| 4 | Contoso-layer server-side check that the completer of a Review 1 / Review 2 task holds the authority role and is assigned to the case (core API enforces role, claiming and transactional completion only) | Quinn Brooks / lab team | Partly resolved by the accelerator; mechanism for the assignment condition open | Non-blocking |
| 5 | Workflow service identity type and Conditional Access standards | Quinn Brooks | Open | Non-blocking |
| 6 | OP-12: Damage Evidence Agent scope (catalogue and labour drafting) | Jamie Park, Avery Cole | Open (P1) | Non-blocking (skill toggle) |
| 7 | OP-13: routing of out-of-scope claims detected at intake | Avery Cole | Open (P1) | Non-blocking (hold or flag design) |
| 8 | OP-15: work allocation rules; duplicate-review prevention | Avery Cole | Open (P1); duplicate completion is prevented by the core task API (first claimant wins), allocation rules remain open | Non-blocking (assignment design) |
| 9 | OP-20: towing evidence source (customer account records) | Riley Hart, Jamie Park | Open | Non-blocking |
| 10 | OP-24: revised design and evaluation dates | Avery Cole | Open | Non-blocking |
| 11 | OP-21: production retention, regulatory approval, wider access | Jordan Finch | Open | Blocks production only |
| 12 | OP-19: long-term relationship with the live mailbox, tracker and case folders | Quinn Brooks, Avery Cole | Open | Blocks production only |
| 13 | Customer-managed keys requirement, and its effect on Copilot Studio file processing | Jordan Finch, Quinn Brooks | Open | Non-blocking |
| 14 | Availability expectations, RTO, RPO and support model | Quinn Brooks | Open | Non-blocking (evaluation) |
| 15 | Confirm that the "GitHub Copilot harness" in Contoso's answers is the harness documented as the Microsoft Copilot harness | Quinn Brooks | Resolved: Copilot harness confirmed as the correct name (5 Dec 2026) | Non-blocking |
| 16 | Verify EU-boundary configuration (AD-13): cross-region data movement off, EU Data Boundary models only, sandbox and log location, maker profile geography | Quinn Brooks | Resolved: verified by IT; cleared to proceed (5 Dec 2026) | Was required before data load; now resolved |
| 17 | Approve the version-control location for the lab build and the GitHub Copilot usage rules (no claim data) | Quinn Brooks | Resolved: approved GitHub repository and approved GitHub Copilot account; no claim data (5 Dec 2026) | Non-blocking |
| 18 | Multi-attachment packets: extend the extraction stage beyond the accelerator's latest-attachment pattern (up to ten files, PNG/JPEG/PDF/DOCX) | Lab team | Open | Non-blocking (Phase 0) |
| 19 | Intake registration path for supplied packets (console intake widget or simple form) | Lab team / Avery Cole | Open | Non-blocking (Phase 0) |
| 20 | Map spec data fields to core tracking tables versus Contoso tables | Lab team | Open | Non-blocking (Phase 1) |
| 21 | Power Apps Premium licensing for the ten Workflow Console users | Quinn Brooks | Open | Required before evaluation start |
| 22 | Contoso confirmation that the core, console and widget code are owned by the lab team then IT, not SMEs | Avery Cole, Quinn Brooks | Open | Non-blocking (before handover planning) |
| 23 | Redraw the architecture image and draw.io source for v1.5 | Architect | Open | Non-blocking |
| 24 | Track the accelerator's Car Insurance Claim Processing reference (work in progress) and reassess reuse when published | Lab team | Open | Non-blocking (before Phase 3) |

---

## 12. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation Strategy |
|------|--------|-----------|-------------------|
| Preview capabilities change or regress during the evaluation | Medium | Medium | Preview accepted for the evaluation only. Regression set re-run after platform updates. Fallback: standard-harness agent flows calling AI prompts, with Dataverse, the app and the gates unchanged. |
| A model or feature processes data outside the EU | High | Low | AD-13 configuration verified by IT on 5 Dec 2026 (open item 16). EU Data Boundary GPT models only. Cross-region movement off. Re-check after any model change. |
| Handover gap: SMEs can't maintain what the lab team built | Medium | Medium | Runbook, enablement, SMEs pair on Phases 2 to 5, and rules kept as skills and reference data rather than code. |
| Copilot Credits exhaustion blocks new runs | High | Medium | Budget and alerts per environment. Pay-as-you-go backstop. Measure per-case consumption in Phase 0. |
| Image or document extraction misses the acceptance bar (blur, crops, cut-off fields) | High | Medium | Strict schemas with source references. Mandatory human review. Regression set. Fallback: Copilot Studio-led hybrid with a bounded Foundry or Azure extraction step (pattern E). |
| Arithmetic or control error | High | Low | Deterministic calculation and hold rules in workflows. Agents never compute the amount. 100% regression on reference examples, including the EUR 1,450.00 and EUR 1,000.00 cases. |
| Reviewers rubber-stamp AI drafts (OP-23) | Medium | Medium | Per-finding feedback is required. Uncertainty is shown explicitly. Conflicts are shown side by side. Correction-rate dashboard. Training. |
| Agent output treated as settled fact | High | Low | Visible, reported and inferred labels in the schema. "Not approved" status until Review 2. Distinct acknowledged, saved, verified and approved states. |
| Over-broad access to personal records | High | Low | Access teams per case, column security, environment group, minimal data per agent call. |
| Duplicate processing or trigger loops | Medium | Medium | Row-versioned task claiming (core), Message-ID alternate key, idempotent writes keyed by step ID, unique step names and filtered triggers. |
| DOCX statements unreadable by agent node | Medium | Medium | Phase 0 spike. Fallback: flag the file and ask for a PDF in the consolidated request. |
| Customer-managed keys prevent file processing | Medium | Low | Confirm customer-managed key policy before environment setup. |
| SMEs lack maker skills for agents, skills and workflows | Medium | Medium | Maker enablement. IT co-ownership of workflows. Changes only through the dev-to-test pipeline. |
| Workflow Console widgets are code that SMEs cannot maintain | Medium | Medium | IT owns the core, console and widget code after handover (AD-14); SMEs keep low-code ownership of instructions, skills, workflows, rules and reference data. |
| Upstream accelerator changes or breaking updates | Medium | Medium | Work from an approved fork pinned to a reviewed commit; take upstream changes deliberately through dev and test; never modify the core for this process. |
| Core trigger contract misused (non-unique step names, missing task decisions) | Medium | Low | Unique Contoso step names; downstream workflows handle approved, rejected and needs-information outcomes explicitly. |
| Synthetic rules and catalogue differ from live (PRD Assumption 7) | Medium | Medium | Rules held as versioned reference data and skills. Re-validate before production. |

---

## Document Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 5 December 2026 | Factory Architect Agent | Initial creation from PRD v1.2. Platform (Copilot Studio + Power Platform) and revised key architecture decisions (Microsoft Copilot harness workflows and agents, Power Apps review, Dataverse state) approved by Bryan Dykstra on 5 December 2026. |
| 1.1 | 5 December 2026 | Factory Architect Agent | Added the editable draw.io architecture diagram reference to Section 2.4. |
| 1.2 | 5 December 2026 | Factory Architect Agent | Incorporated Contoso's answers: harness availability and licensing confirmed (open items 1 and 2 resolved); preview accepted for the non-production evaluation; lab-built first version with handover to SMEs (AD-14); EU data boundary enforcement (AD-13); new open items 15 to 17; risks updated. |
| 1.3 | 5 December 2026 | Factory Architect Agent | Closed open items 15 (harness naming confirmed), 16 (EU-boundary settings verified by IT) and 17 (approved GitHub repository and GitHub Copilot account, no claim data). |
| 1.4 | 5 December 2026 | Factory Architect Agent | Embedded the architecture diagram image in Section 2.4. Diagram updated for v1.3 decisions (lab team with approved GitHub repo and GitHub Copilot account; EU Data Boundary and 30-day retention in governance). |
| 1.5 | 5 December 2026 | Factory Architect Agent | Adopted the BusinessProcessCore accelerator (Copilot Customization, 75.4%) and its Workflow Console for review, approved by Bryan Dykstra. Added AD-15 and AD-16; revised AD-1, AD-5, AD-6, AD-7, AD-10, AD-11 and AD-14; added the Claims Reference Admin app; updated components, Mermaid diagrams, data model, API contract, security, observability, packaging, phases, open items 18 to 24 and risks. Architecture image pending redraw. |
