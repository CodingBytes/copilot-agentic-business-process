# Source information and evaluation access

**Reference:** ACCESS-2026-11-05  
**Technical access owner:** Quinn Brooks, IT support and integrations  
**Business sponsor:** Avery Cole, Head of Claims Operations  
**Confirmation:** Quinn's answers included in Avery's discovery follow-up email of 5 November 2026

| Information | Current business location | Provided evaluation source | Allowed use | Business owner |
|---|---|---|---|---|
| Claim email and attachments | Shared Outlook claims mailbox | Claim email headers/bodies in `claim-input-examples.txt` and the individually supplied claim files | Read the supplied copies | Avery Cole |
| Incident and damage evidence | Restricted SharePoint case folder for the claim | Driver cards, incident statement and collision images | Read copies and retain source references | Riley Hart / Jamie Park |
| Case progress and correspondence history | Claims tracker and restricted case folders | Work-product examples and the prepared input variations | Create evaluation case records, review tasks, history and draft correspondence | Avery Cole |
| Policy records and wording | Policy team's controlled reference store | `policies.json` and `policy-wording.md` | Read the supplied reference versions | Casey Rowan |
| Reimbursement rules | Policy team's controlled instructions | `settlement-rules.json` and `settlement-rules.md` | Read; confirm application with Casey in the policy meeting | Casey Rowan |
| Approved repair costs | Assessor's controlled catalogue | `repair-cost-catalogue.csv` and `repair-cost-catalogue-notes.md` | Read CAT-2026-11-05 | Jamie Park |
| Completeness, consistency and photo-evidence rules | Claims/assessor working instructions | `claims-evidence-rules.md` | Read EVIDENCE-2026-11-05 | Riley Hart / Jamie Park |
| Current performance baseline | Claims tracker and QA log | `claims-tracker-baseline.csv` and `claims-baseline-notes.md` | Read the aggregate extract | Riley Hart / Avery Cole |

## Staff channel and review records

Avery Cole and Quinn Brooks confirm a **separate, authenticated internal case-review web workspace**, accessed by claims staff in a browser. Staff use all three agents and view their drafts, source evidence, case progress and outstanding actions there. Outlook remains the channel for receiving claim mail and preparing correspondence; evaluation messages remain drafts.

| Activity | Responsible person | Where it happens and is recorded |
|---|---|---|
| Use the three agents and review their drafts | Approved internal claims staff, limited by role and case assignment | The browser-based case-review workspace |
| **Review 1: document/evidence approval** | Riley Hart records the decision after Jamie Park signs off damage findings and catalogue mapping | The case's Review 1 form and review record in that same workspace, before policy and cost evaluation |
| Policy and calculation check | Casey Rowan | The policy/proposal view in the same workspace, before Review 2 |
| **Review 2: final proposal decision** | Avery Cole, acting as the authorized claims specialist | The case's Review 2 form and review record in that same workspace |

Each review record retains the case identifier, reviewer identity and role, time, decision, comments, corrections and source/evidence/rule versions. Reviewers can open the supporting evidence and request changes. Viewing a case or receiving a notification does not record approval; only the assigned, authorized reviewer can submit that decision.

## Delivery and future maintenance

Claims has no dedicated application-development team, and none is planned. Quinn coordinates the company's existing shared IT services rather than a small development team assigned to claims. Other Contoso teams already use Copilot Studio; some use Microsoft Foundry. The claims platform has not been selected.

Avery wants claims subject-matter experts to learn to configure, test and update the app themselves, including agent instructions, workflow and review steps, and business rules. Initial setup and ongoing changes should use supported tools that trained business staff can manage without a permanent development team. Business owners remain accountable for the resulting behavior and approved rule content.

Shared IT remains responsible for security, identity and access, environments and connections, deployment approval and execution, and platform operations and support. Business staff prepare and validate changes in a non-production environment; IT deploys approved versions. Business ownership of app updates does not grant permission to bypass these controls.

## Access boundary

Quinn confirms that these copies may be supplied to approved internal participants for discovery and a restricted evaluation in the approved EU environment. The first-release evaluation involves ten internal staff from the centralized team, with up to five handling cases at the same time. Access to assigned evaluation cases is limited to the people entitled to handle them. Jordan has cleared sharing the prepared copies for discovery; evaluation retention and acceptance controls will be confirmed in the policy-controls meeting.

The initial design may use these delivered copies as its source data. Access to the live shared mailbox, original SharePoint libraries, live tracker and policy systems is not granted by this matrix. No production connector consent or endpoint credentials are supplied.

Evaluation work may create case records, tasks, draft reports and review history in the approved evaluation workspace. Source copies and policy/catalogue references remain read-only. Real customer messages, production updates and payment execution are outside this access grant.

The solution design must identify its evaluation storage and service permissions within this boundary. Quinn will review the technical configuration before deployment; that configuration review does not change the business source/access decisions recorded here.
