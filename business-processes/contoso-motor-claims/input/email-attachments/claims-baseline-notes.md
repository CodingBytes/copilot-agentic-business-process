# Claims handling baseline

**Extract:** [claims-tracker-baseline.csv](claims-tracker-baseline.csv)  
**Reference:** BASELINE-2026-11-05  
**Period:** 1-31 October 2026  
**Prepared by:** Riley Hart  
**Business confirmation:** Avery Cole, discovery follow-up email of 5 November 2026

## Operating scale and first-release evaluation

| Measure | Confirmed context |
|---|---|
| Monthly claims in live operation | About 100,000 a month worldwide |
| Daily intake | About 5,000 new claims on a normal working day worldwide, with peaks of about 6,000 |
| Claims team today | 150 people across intake, assessment and specialist review: ten centralized and the remaining 140 in regional teams per country and legislation |
| First-release evaluation | Ten internal staff from the centralized team, with up to five handling cases at the same time |
| Performance target | First agent draft within five minutes |

The worldwide figures describe the wider live operation, not the evaluation workload. The restricted evaluation remains limited to the supplied cases, policies and rules.

## Population and definitions

The extract summarizes 100 QA-reviewed, closed routine collision claims from October. It is a review sample, not the total monthly claims volume.

- **Initially complete:** all required information and usable evidence were present at first submission. There are 82 such cases.
- **Initially incomplete:** at least one required item or usable evidence was missing. There are 18 such cases.
- **Question round:** one consolidated outbound request for information followed by the customer's reply. A reminder for the same unanswered request is not a new round. The sample contains 34 completed rounds across all 100 cases.
- **Hands-on time:** intake, assessment and specialist-review effort added together, excluding waiting.
- **Elapsed time:** working-day time from receipt to the approved answer for an initially complete routine case.
- **Tracked error:** a missed/wrong coverage date, confused driver identity, or an amount communicated before specialist approval, recorded in the QA log even if corrected later.

The four error-affected cases are different cases in this extract. More generally, the combined error measure counts unique affected cases rather than adding overlapping categories.

## Baselines for the PRD

| Measure | Source calculation | Baseline |
|---|---|---|
| Initially incomplete submissions | 18 / 100 | 18% |
| Customer question rounds per claim | 34 / 100 | 0.34 |
| Hands-on time per initially complete case | 6,150 / 82 | 75 minutes |
| Elapsed time per initially complete case | 328 / 82 | 4 working days |
| Claims with a missed/wrong coverage date | 2 / 100 | 2% |
| Claims with confused driver identity | 1 / 100 | 1% |
| Claims with premature amount communication | 1 / 100 | 1% |
| Claims with any tracked error | 4 / 100 | 4% |

The business ambitions remain 45 minutes of hands-on time and two working days for complete routine cases, fewer than 0.34 question rounds per claim on a comparable population, and no increase in the tracked error rate.

## Comparison and acceptance

Keep complete routine cases separate from cases awaiting evidence or specialist investigation. Use the same error categories, question-round definition and denominators when comparing later results.

The five supplied input variations support review of capabilities and exceptions. They do not establish a representative post-change error rate or demonstrate the time-saving ambitions.

Avery and Jordan will confirm the agent-specific acceptance criteria and control thresholds in the policy-controls meeting. These baseline figures describe the current manual process; no assisted-process result is recorded here.
