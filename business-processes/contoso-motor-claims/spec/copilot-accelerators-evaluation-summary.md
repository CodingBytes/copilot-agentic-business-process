# Copilot Accelerators Evaluation Summary

**Solution:** motor-collision-claims (Routine Motor Collision Claim Handling)
**Customer:** Contoso Motor Insurance
**Evaluation Date:** 5 December 2026
**Evaluator:** Implementation Recommender Agent
**Decision:** Copilot Customization on the Agentic Business Process Automation accelerator (BusinessProcessCore), approved by Bryan Dykstra on 5 December 2026. Review experience: adopt the accelerator's Workflow Console (Power Apps code app), approved by Bryan Dykstra on 5 December 2026.

---

## 1. Evaluation Inputs

| Input | Status | Notes |
|---|---|---|
| Core solution metadata | Complete | Solution spec v1.4 and PRD v1.2. Staff-facing agentic business process for routine own-vehicle collision claims (no injuries), restricted evaluation in the approved EU environment, prepared copies only. |
| Shared Copilot profile | Complete | `copilot-solution-metadata.yaml` (same folder). Copilot Studio first; 8 Studio runtimes (WF-01 to WF-05, 3 workflow-invoked agents) on the Microsoft Copilot harness (scoring-card value `github_copilot`); 4 domain skills; no channels; Dataverse + files; workflows only; Dataverse instance/events; review in a staff workspace; no hybrid. |
| Candidate discovery | Reviewed | Live ai-agent-runbooks scenario index screened (51 rows); 3 units retained and evidenced; upstream repository of the top candidate inspected (AGENTS.md, README, Order Processing reference). No user-supplied candidates. |

### Catalogue Discovery and Screening

- **Catalogue Source / Ref:** https://github.com/microsoft/ai-agent-runbooks/tree/main/01-scenarios (README at `main`, last commit a5ca5ca). Upstream accelerator: https://github.com/microsoft/copilot-agentic-business-process (`main`, commit 70acc78).
- **Retrieved On:** 5 December 2026.
- **Coverage / Evidence Gaps:** Raw-file retrieval was unavailable; documents were read through the GitHub web views. Skill file contents (SKILL.md) of the upstream Order Processing agents were assessed from the process README, not opened individually. The upstream "Car Insurance Claim Processing" reference is announced as work in progress and is not yet in the repository, so it was not scored.

| Scenario / variant | Repository path / variant document | Type / platform | Use-case fit | Catalogue filter / reason | Overview / introduction evidence | Architecture evidence |
|---|---|---|---|---|---|---|
| Agentic Business Process Automation Agent | ai-agent-runbooks `01-scenarios/Agentic-Business-Process-Automation-Agent/`; upstream `microsoft/copilot-agentic-business-process` (`core/`, `business-processes/order-processing/`) | Long-running document-based processes / Copilot Studio, GitHub Copilot harness, Workflows, Dataverse, Power Apps code apps | High: event-driven multi-stage case runtime, two human gates, claims listed as a target domain | Retained | 1.Overview.md; upstream README.md, AGENTS.md | 2.Architecture.md; upstream Order Processing README |
| Autonomous Invoice Orchestration Agent with GHCP Harness | `01-scenarios/Autonomous-Invoice-Orchestration-Agent-GHCP/` | Accounts payable / Copilot Studio, GitHub Copilot harness, Workflows, Dataverse | Medium-low: document extraction + approval, single stage | Retained | 1.Overview.md | 2.Architecture.md |
| Contract Review with GitHub Copilot Harness | `01-scenarios/Contract-Review-GitHub-Copilot-Harness-Agent/` | Legal review / Copilot Studio, GitHub Copilot harness, skills, controlled workflows | Low-medium: evidence-linked review against versioned rules with human review | Retained | 1.Overview.md | 2.Architecture.md |
| Document Processing and Extraction Agent | `01-scenarios/Document-Processing-and-Extraction-Agent/` | Back-office automation / Foundry Document Intelligence, Content Understanding, Copilot Studio, Power Automate | High use case, wrong platform | Excluded: Foundry-led, Power Automate; no Foundry in first release. Kept as reference for the spec's Foundry extraction fallback | N/A (not retrieved) | N/A |
| Autonomous Invoice Orchestration Agent (standard) | `01-scenarios/Autonomous-Invoice-Orchestration-Agent/` | Payment approval / Copilot Studio, Power Automate | Medium | Excluded: standard harness and Power Automate (would fail Area 0) | N/A | N/A |
| Email and Mailbox Triage Agent | `01-scenarios/Email-and-Mailbox-Triage-Agent/` | Shared mailbox / Copilot Studio, Power Automate, Foundry | Low for evaluation (live mailbox out of scope) | Excluded: standard harness, Foundry for attachments | N/A | N/A |
| Contract and Legal Intelligence Agent | `01-scenarios/Contract-and-Legal-Intelligence-Agent/` | Legal / Copilot Studio, Foundry Document Intelligence | Low | Excluded: Foundry-led, unrelated domain | N/A | N/A |
| HR Onboarding Agent with GHCP Harness; IT Service Desk Insights Agent with GHCP Harness; Employee Self-Service Agent with Microsoft Copilot Harness | respective folders | HR / IT self-service, harness-based | None | Excluded: unrelated use case | N/A | N/A |
| Workplace, Calendar Request Approval, Compliance Self-Inspection, Copilot License Lifecycle, F&O / D365 agents, Country-Aware HR Knowledge, HR Onboarding (standard) | respective folders | Copilot Studio standard harness / Power Automate / D365 | None to low | Excluded: standard harness and/or unrelated domain | N/A | N/A |
| All Cowork scenarios (Chief of Staff, Insights Analyst, CRM Account Planning, 12 persona agents and D365 variants); M365-Agent templates; Client Meeting Preparation; Meeting Intelligence | respective folders | Microsoft 365 Copilot / Cowork / declarative | None | Excluded: platform mismatch (personal productivity, not a governed Studio process) | N/A | N/A |

---

## 2. Evaluation Framework

### Area 0 — copilot_harness_fit (Unweighted Eligibility Gate)

All eight Contoso Studio runtimes (WF-01 to WF-05 and the Claim Completeness, Damage Evidence and Settlement Proposal agents) require the Microsoft Copilot harness, recorded with the scoring-card value `github_copilot` (spec open item 15). Standard-only candidates fail.

| Accelerator / contribution | Component / approach | Required harness | Verified support / evidence | Gate | Eligibility / reason |
|---|---|---|---|---|---|
| Agentic Business Process Automation (BusinessProcessCore + Order Processing) | Stage workflows, workflow-invoked agents with skills, monitoring agent | github_copilot | Upstream README: every agent and agent workflow is built with the GitHub Copilot harness; Copilot Credits billing; AGENTS.md: bot template `cliagent-1.0.0` = GitHub Copilot harness | PASS | Eligible |
| Autonomous Invoice Orchestration (GHCP) | Two Workflows + one agent called via the agent node | github_copilot | Overview / Architecture: agent runtime is the Copilot Studio GitHub Copilot harness, called from the Workflows agent node | PASS | Eligible |
| Contract Review with GitHub Copilot Harness | Agent with review skill + controlled workflow | github_copilot | Overview: Copilot Studio agent using GitHub Copilot Harness; reference design only (no exported agent) | PASS | Eligible (low discovery confidence) |

### Area Weights (user-approved tailoring, 5 Dec 2026)

| Area | Default | Approved |
|------|---------|----------|
| copilot_scenario_fit | 32% | **35%** |
| knowledge_source_fit | 18% | **15%** |
| actions_tools_fit | 16% | **20%** |
| channel_fit | 12% | **10%** |
| governance_alm_fit | 10% | **12%** |
| hybrid_extensibility_fit | 7% | **3%** |
| customization_effort_limitations | 5% | **5%** |
| **Total** | **100%** | **100%** |

Rationale: no RAG, no published channel and no planned hybrid; weight moved to deterministic workflow control, gates and governance (EU Data Boundary, audit), where ACCEPT-2026-11-05 is set.

Approved metric changes: knowledge_source_fit metric 2 replaced by "Source-linked grounding and versioned rules", metric 4 by "Case-scoped, minimal-data access"; channel_fit metric 1 re-scoped to "Work experience coverage", metric 3 (voice) replaced by "Human review and manual fallback"; governance_alm_fit metric 4 added: "SME handover maintainability".

---

## 3. Copilot Solution Context

- **Primary Platform / Approach:** copilot_studio_first. No declarative agent, Cowork or custom engine.
- **Studio Components / Harnesses:** WF-01 Intake, WF-02 Completeness, WF-03 Damage evidence, WF-04 Settlement, WF-05 Correspondence; Claim Completeness, Damage Evidence and Settlement Proposal agents (published, workflow-invoked). All github_copilot (Microsoft Copilot harness). WF-06 retention is a Dataverse bulk delete (no Studio runtime).
- **Required Domain Skills:** Submission Completeness Standard (C01-C03), Photo Evidence Standard (E01-E03), Policy Cover and Reimbursement Rules (P01-P05, R01-R06), Cost Catalogue Application (CAT-2026-11-05). Strict JSON outputs with source references, proposed holds, drafts and rule versions.
- **Copilot Scenario Patterns:** autonomous event-driven, document task, multi-agent, workflow assistant.
- **Required Channels:** none. Agents are workflow-invoked; staff work in a review workspace; chat is a later "Could".
- **Knowledge Sources:** Dataverse reference tables and file columns passed by workflows; rule text as skill content. No RAG, no web grounding.
- **Actions / Tools:** Copilot Studio workflows with the Dataverse connector and agent node. Agents have no write, send or approve tools.
- **Workflow / Review Requirements:** Dataverse case instance and immutable events; filtered row triggers; stage review, Review 1 (evidence gate) and Review 2 (authorized approval) enforced server-side; deterministic hold rules and integer-cent calculation in workflow; original and corrected outputs stored with versions.
- **ALM / Governance / Billing:** Dev, Test and Evaluation (EU managed environment); managed solutions via Power Platform Pipelines; Dataverse-only DLP in evaluation; EU Data Boundary configuration (AD-13); usage-based Copilot Credits approved by IT; 30-day post-evaluation deletion.
- **Delivery Model:** Lab team builds the first version with GitHub Copilot in an approved repository, then hands over to SMEs (Avery: app behaviour; Riley, Jamie, Casey: instructions, workflows, rules). IT (Quinn) deploys and supports.
- **Hybrid Extension Needed:** false. Fallback only: a bounded Foundry extraction step if image or document accuracy misses ACCEPT-2026-11-05.

---

## 4. Per-Area Scoring Cards

Scale: 0% none, 25% minimal, 50% partial, 75% good, 100% direct match. A = Agentic Business Process Automation; B = Autonomous Invoice Orchestration (GHCP); C = Contract Review with GitHub Copilot Harness.

### 4.1 copilot_scenario_fit (Weight: 35%)

| Accelerator | Scenario pattern alignment | Feature coverage breadth | Extensibility to secondary scenarios | Domain skill alignment | Area Score |
|---|---|---|---|---|---|
| A | 100% — step-row-triggered stage workflows, two human gates, cases waiting beyond a run's lifetime; claims listed as a target domain | 75% — extraction to fixed JSON, ordered validation skills with knowledge files, two gates, artifacts, audit; no image findings, hold states, deterministic calculation or Message-ID dedup | 100% — new processes added as their own solution on the core; mailbox intake pattern for OP-19; monitoring agent | 50% — order skills (catalogue, inventory, promotions, SAP schema) give a reusable structure but no claims content; car-claims reference is WIP | **81.25%** |
| B | 50% — email-triggered extraction then approval; single stage | 25% — 11 invoice fields from PDF, decision rule, approval | 25% — invoice-specific, no reusable case lifecycle | 25% — one generic extraction/review skill | **31.25%** |
| C | 25% — request/response review agent, not an event-driven process | 50% — evidence-linked findings, versioned standards, partial/blocked states, exact-version approval (design only) | 25% — legal-specific | 25% — playbook comparison approach is conceptually similar to policy checks; no reusable claims content | **31.25%** |

### 4.2 knowledge_source_fit (Weight: 15%)

| Accelerator | Source type coverage | Source-linked grounding & versioned rules | File-type & limit handling | Case-scoped, minimal-data access | Area Score |
|---|---|---|---|---|---|
| A | 75% — attachments in Dataverse; rules as skill knowledge files (Contoso wants Dataverse reference tables too) | 50% — fixed JSON with confidence and per-path field results; no per-value file/page/region references | 50% — scans, PDFs and any layout, but extraction reads the latest attachment only; Contoso needs up to 10 per packet incl. PNG/JPEG/DOCX | 75% — API runs as effective caller with Dataverse row/column security; routing role is not row access, so access teams must be added | **62.5%** |
| B | 50% — SharePoint + Dataverse via agent tools | 25% — link to source PDF only | 25% — PDF only; images and Word out of scope | 50% — scoped service account, but the agent writes | **37.5%** |
| C | 50% — read-only retrieval tools, abstract | 100% — every finding carries location and standard version; source manifest | 50% — attachment limits and coverage manifest; no image handling | 75% — requester-level authorization, per-tool credential record | **68.75%** |

### 4.3 actions_tools_fit (Weight: 20%)

| Accelerator | Action/tool pattern coverage | Business system integration | Deterministic action reliability | Auth patterns | Area Score |
|---|---|---|---|---|---|
| A | 100% — Copilot Studio workflows, agent node, Dataverse, Custom APIs | 75% — Dataverse now; Outlook intake ready for OP-19; Teams notifications conflict with Dataverse-only DLP | 75% — row-version claims, transactional completion, server-side task API; intake dedup, replay protection and calculation still to build | 100% — least-privilege service principal and application user; connection references | **87.5%** |
| B | 75% — Workflows + agent node + row trigger, but agent writes through MCP tools | 50% — Outlook, SharePoint, Approvals (blocked in evaluation) | 25% — no dedup or idempotency (documented) | 75% — dedicated service account | **56.25%** |
| C | 50% — read-only tools + controlled workflow (RFI), design only | 25% — nothing configured | 75% — exact-version approval, revalidation, idempotent record update (design) | 75% — detailed identity guidance | **56.25%** |

### 4.4 channel_fit (Weight: 10%)

| Accelerator | Work experience coverage | Review screens | Human review & manual fallback | Area Score |
|---|---|---|---|---|
| A | 50% — Workflow Console is a code app, not the model-driven app in spec AD-6 (now resolved: console adopted); Teams for notifications and monitoring | 75% — task queue, side-by-side document/data review, editable fields, evaluation sign-off, timeline; no damage-finding or Review 2 widgets | 75% — claim/start/complete, rejection and needs_info handling; manual route on technical error to design | **66.67%** |
| B | 25% — Approvals, email, Copilot Studio chat | 25% — approval card only | 25% — Finance email; failed agent leaves no trace | **25%** |
| C | 25% — chat request and Outlook RFI | 50% — review package registers | 50% — partial/blocked states | **41.67%** |

### 4.5 governance_alm_fit (Weight: 12%)

| Accelerator | Environment & solution ALM | DLP & tenant policy fit | Ownership, evaluation & monitoring | SME handover maintainability | Area Score |
|---|---|---|---|---|---|
| A | 75% — unpacked exports, pac CLI, deployment skills with readiness reports; ships unmanaged zips (managed + Pipelines to add) | 50% — reference needs Teams/Outlook; EU boundary not addressed; parental cascade aids deletion | 75% — audit trail by construction, monitoring agent; no evaluation feedback or regression set | 50% — rules as skills/knowledge files editable by domain experts; core includes C# plug-in and React console | **62.5%** |
| B | 50% — unmanaged solution package | 25% — needs Outlook, SharePoint, Approvals | 25% — run histories only | 75% — one skill, simple low-code | **43.75%** |
| C | 25% — no exported agent or workflow package | 50% — data residency commitments referenced | 50% — operational records and outcome ledger guidance | 50% — legal-owned skill | **43.75%** |

### 4.6 hybrid_extensibility_fit (Weight: 3%)

| Accelerator | Azure/Foundry extension points | Data-plane vs. agent seam clarity | Security & identity across the seam | Area Score |
|---|---|---|---|---|
| A | 50% — a Foundry extraction step could be added as a stage | 75% — step-row contract is explicit | 50% — effective-caller API; Foundry identity to design | **58.33%** |
| B | 25% | 50% — row contract | 50% | **41.67%** |
| C | 25% | 50% | 50% | **41.67%** |

### 4.7 customization_effort_limitations (Weight: 5%)

| Accelerator | Configuration vs. customization effort | Known limitations & boundaries | Discovery confidence | Area Score |
|---|---|---|---|---|
| A | 50% — install core, then build a claims process solution (workflows, 3 agents, 4 skills, widgets, roles) | 100% — single business unit, run limits, no exactly-once, demo data all documented | 100% — root and nested AGENTS.md, complete | **83.33%** |
| B | 50% — simple but little to reuse | 100% — limitations listed | 50% — runbook docs and working solution, no AGENTS.md | **66.67%** |
| C | 25% — everything to build | 100% — boundaries explicit | 25% — reference design, no AGENTS.md or deliverable | **50%** |

---

## 5. Overall Weighted Scoring Card

| Accelerator | Harness gate / eligibility | copilot_scenario_fit (35%) | knowledge_source_fit (15%) | actions_tools_fit (20%) | channel_fit (10%) | governance_alm_fit (12%) | hybrid_extensibility_fit (3%) | customization_effort_limitations (5%) | Overall Match | Rationale |
|---|---|---|---|---|---|---|---|---|---|---|
| **A — Agentic Business Process Automation** | PASS / Eligible | 81.25% | 62.5% | 87.5% | 66.67% | 62.5% | 58.33% | 83.33% | **75.4%** | Same harness, same event-driven stage pattern, server-side task lifecycle and audit model; domain content and claims-specific controls to build |
| C — Contract Review with GitHub Copilot Harness | PASS / Eligible | 31.25% | 68.75% | 56.25% | 41.67% | 43.75% | 41.67% | 50% | **45.67%** | Strong evidence-linking and approval controls, but a design-only chat agent in another domain |
| B — Autonomous Invoice Orchestration (GHCP) | PASS / Eligible | 31.25% | 37.5% | 56.25% | 25% | 43.75% | 41.67% | 66.67% | **40.15%** | Simple single-stage extraction and approval; no case lifecycle, dedup or review workspace |

Excluded at screening (no numeric total): standard-harness, Foundry-led, Cowork / Microsoft 365 and unrelated scenarios listed in Section 1.

---

## 6. Recommendation Decision

- **Recommended Approach:** Copilot Customization.
- **Selected Copilot Accelerator:** Agentic Business Process Automation Agent: runbook https://github.com/microsoft/ai-agent-runbooks/tree/main/01-scenarios/Agentic-Business-Process-Automation-Agent; accelerator https://github.com/microsoft/copilot-agentic-business-process (BusinessProcessCore in `core/`; `business-processes/order-processing/` as the template to copy).
- **Overall Match / Eligibility:** 75.4%, Area 0 PASS.
- **Platform Preference Decision:** Copilot customization keeps the approved Copilot Studio + Power Platform platform, the Microsoft Copilot harness and Dataverse as system of record, and removes the need to build the case state model, task lifecycle, review console, notification pattern and monitoring from scratch. Foundry-first or general agentic development would need a pro-code team Contoso does not have. Approved by Bryan Dykstra on 5 December 2026.

---

## 7. Rationale

### Copilot Scenario Alignment
BusinessProcessCore is a process-agnostic runtime: six Dataverse tracking tables (instance, step, task, attachment, artifact, typed data value), a Business Process API plug-in, the Workflow Console code app and a monitoring agent. A business process adds its own stage workflows, agents with skills, review widgets, roles and configuration. Each workflow writes a step row and ends; the next workflow is triggered by that row, which is the same pattern as spec AD-1. The Order Processing reference demonstrates extraction, human correction, skill-based validation, a second gate and artifact generation, which maps to Contoso's completeness, evidence review (Review 1), settlement and approval (Review 2). Claims are named as a customization candidate. Domain skills must be written: the order skills show the structure (ordered skills, each with its own knowledge file, verdict with per-path findings) but none of the claims content.

### Knowledge and Grounding Fit
No retrieval index is needed in either design. Attachments land in Dataverse; rules are carried by skills and knowledge files. Contoso additionally needs Dataverse reference tables (policy, catalogue, rule versions) passed into agent calls and used by deterministic logic, per-value source references (file, page or region) in every output, and multi-file packets with PNG, JPEG, PDF and DOCX.

### Actions and Business Integration Fit
Workflows, the agent node and Dataverse match exactly. The task API gives server-side, row-versioned claim and transactional completion, which resolves spec open item 4 (server-side reviewer check). Gate authority (assigned reviewer with authority role) is layered on top via required roles plus access-team checks. The least-privilege service principal and application user match AD-9. Intake dedup, stage replay protection, hold states and the R02/R03 integer-cent calculation remain Contoso-specific build items.

### Governance, ALM, and Monitoring Fit
The tracking model gives an audit trail by construction and a read-only monitoring agent. Contoso-specific additions: managed solutions and Power Platform Pipelines, a Contoso custom publisher for the process solution (the core keeps `faf001`), Dataverse-only DLP in the evaluation (Teams notifications to be disabled or Teams allowed), EU Data Boundary configuration, Evaluation Feedback records, the EX-01 to EX-04 regression set and the 30-day deletion job (parental cascades help). With the Workflow Console adopted, review-widget code is maintained by the lab team and then IT, while SMEs keep ownership of instructions, skills, workflows and rules.

### Hybrid Extension Fit
N/A for the first release. If the Foundry extraction fallback is triggered, it can be added as an additional stage behind the same step-row contract.

---

## 8. Gap Analysis

### Major Gaps

| # | Area | Description | Impact |
|---|------|-------------|--------|
| G1 | Scenario / skills | No claims-domain agents or skills: build Claim Completeness, Damage Evidence and Settlement Proposal agents and the four skills (C, E, P/R, CAT) with strict JSON schemas, source references and rule versions | Core of the evaluation; drives ACCEPT-2026-11-05 |
| G2 | Review experience | Workflow Console adopted (replaces the model-driven app in spec AD-6). New React widgets needed: completeness review (fields, conflicts, request draft), damage findings with image references, settlement/policy review, Review 1 and Review 2 with authority checks, evaluation feedback | Spec AD-6 and ownership model (PF-06, AD-14) must be updated; widget code owned by lab team then IT |
| G3 | Data model | Map spec tables (Claim Case, Submission, Evidence File versions, Extracted Field, Damage Finding, Proposal / Line, Review Record, Case Event, Correspondence Draft, Rule/Catalogue release, Evaluation Feedback) onto core tables plus process-specific tables; derived status, hold reason, next responsibility and waiting time | Spec Section 4.3 to be revised |
| G4 | Deterministic controls | R04 hold states with null amounts, structured eligibility checks and R02/R03 integer-cent calculation in workflow; Message-ID repeat detection (R05); stage replay protection and event claiming | "Arithmetic correct every time" and "no missed mandatory control" |
| G5 | File handling | Multi-attachment packets (up to 10, 4 MB / 10 MB), PNG/JPEG/PDF/DOCX, unreadable-file flagging; reference extracts the latest attachment only | Phase 0 spike (spec open item 3) |
| G6 | Gate authority | Review 1 and Review 2 restricted to the assigned reviewer holding the authority role; reference routing role does not grant row access and the task API is self-claim only | AD-7 compliance; access teams per case needed |

### Minor Gaps

| # | Area | Description | Impact |
|---|------|-------------|--------|
| g1 | Governance | DLP: reference uses Teams notifications and Outlook intake; evaluation allows only Dataverse | Disable notifications or approve Teams connector for evaluation |
| g2 | ALM | Unmanaged zips in repo; Contoso needs managed solutions through Pipelines and a Contoso publisher for the process solution | Packaging set-up |
| g3 | Governance | EU Data Boundary (AD-13) settings, model selection per agent, no web grounding | Configuration, already verified by IT for the environment |
| g4 | Retention | 30-day post-evaluation bulk delete over core and process tables | Configure WF-06 |
| g5 | Licensing | Workflow Console users need Power Apps Premium; confirm per-user/per-app for 10 staff | IT confirmation |
| g6 | Evaluation | Evaluation Feedback capture and EX-01 to EX-04 regression set | Build as part of widgets and test plan |
| g7 | Monitoring | Monitoring agent is Teams-based; evaluation has no published channel | Optional; use within Copilot Studio test or defer |

---

## 9. Customization and Configuration Plan

### Configuration Changes

| # | Change | Gap Reference | Owner | Effort Estimate |
|---|--------|---------------|-------|-----------------|
| 1 | Install BusinessProcessCore in Dev and Test using the deploy-business-process-core skill (readiness report first) | — | Lab team / Quinn Brooks | S |
| 2 | Create Contoso security roles (Intake Handler, Assessor, Policy Specialist, Authorized Claims Specialist, Operations Manager, Controls Reviewer) and task routing | G6 | Lab team / Avery Cole | S |
| 3 | Environment variables, model selection per agent within the EU Data Boundary, credits budget and alerts | g3 | Quinn Brooks | S |
| 4 | Turn off Teams notifications for the evaluation or allow the Teams connector | g1 | Quinn Brooks | S |
| 5 | Import reference data releases (policies, condition notes, settlement rules, catalogue) | G1, G3 | Casey Rowan, Jamie Park | S |

### Customizations / Extensions

| # | Customization | Gap Reference | Owner | Effort Estimate |
|---|---------------|---------------|-------|-----------------|
| 1 | Create the motor-claims process solution (copy of the order-processing template) with intake, completeness, damage, settlement and correspondence workflows | G1, G4 | Lab team | L |
| 2 | Build the three agents and four skills with strict JSON schemas, source references and rule versions | G1 | Lab team with Riley, Jamie, Casey | L |
| 3 | Add process-specific Dataverse tables and derived status columns | G3 | Lab team | M |
| 4 | Implement hold rules, Message-ID dedup, event claiming and integer-cent calculation in workflows | G4 | Lab team | M |
| 5 | Build Workflow Console widgets for completeness, damage, settlement, Review 1, Review 2 and evaluation feedback | G2, g6 | Lab team | L |
| 6 | Multi-attachment intake by staff upload and file validation (C02 limits) | G5 | Lab team | M |
| 7 | Gate authority checks (role + case assignment) on Review 1 and Review 2 completion | G6 | Lab team / Quinn Brooks | M |

### Governance and ALM Actions

| # | Action | Requirement Reference | Owner | Effort Estimate |
|---|--------|-----------------------|-------|-----------------|
| 1 | Managed solutions and Power Platform Pipelines (Dev to Test to Evaluation) with IT approval | AD-11, g2 | Quinn Brooks | M |
| 2 | Dataverse-only DLP and EU Data Boundary verification after import | AD-13, g1, g3 | Quinn Brooks | S |
| 3 | 30-day retention job across core and process tables | g4 | Quinn Brooks / Jordan Finch | S |
| 4 | Power Apps Premium licensing for the 10 evaluation users | g5 | Quinn Brooks | S |
| 5 | Regression run on EX-01 to EX-04 before each promotion | AD-12, g6 | Avery Cole | M |
| 6 | Update solution spec (AD-6, PF-06, AD-14, Section 4.3) for the accelerator and Workflow Console decision | G2, G3 | Architect | S |

---

## 10. Follow-Up Decisions

| # | Decision | Options | Owner | Needed By |
|---|----------|---------|-------|-----------|
| 1 | Create a feature backlog for spec-driven customization of BusinessProcessCore for motor collision claims | Start Product Owner handoff / Defer | Bryan Dykstra | Before implementation |
| 2 | Update the solution spec for the accelerator adoption and the Workflow Console decision | Architect update now / with backlog | Bryan Dykstra | Before Phase 1 |
| 3 | Track the upstream Car Insurance Claim Processing reference (WIP) and reassess reuse when published | Monitor / Ignore | Lab team | Before Phase 3 |
| 4 | Confirm with Contoso that review-widget code is owned by the lab team and then IT (not SMEs) | Confirm / Revisit | Avery Cole, Quinn Brooks | Before handover planning |
