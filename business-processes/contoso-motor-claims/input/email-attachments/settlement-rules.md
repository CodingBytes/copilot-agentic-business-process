# Reimbursement rules - CONTOSO-MOTOR-LAB-1

Use alongside [structured rules](settlement-rules.json), [policy wording](policy-wording.md), [policy records](../sample-data/policies.json), and the [repair-cost catalogue](repair-cost-catalogue.csv).

## R01 - Evidence and eligibility before calculation

Required evidence: email submission, readable insured-driver card, incident statement and useful collision photos. The other driver's card is useful but is not independently mandatory for coverage.

Compare incident-local date, insured registration, authorized driver identity, and licence dates against the policy and document evidence. Conflicts and unknown values must be shown with source references. A human must approve the document/evidence review before policy and cost evaluation.

Do not compute a proposal for an unresolved hold. Represent a blocked amount as **null**, not zero or a fabricated successful result. Technical lookup/read failures must be reported separately.

## R02 - Supported costs and exclusions

For each reviewed cost item:

1. Require a positive integer quantity and nonnegative integer cents.
2. Use the approved catalogue's cost code and unit price; hold unknown codes or unavailable prices.
3. Check the item against the reported incident and reviewed evidence.
4. Exclude established pre-existing damage, retaining the excluded amount and reason in the explanation.
5. Check for duplicate cost lines and overlapping labour.

The `FENDER-A` amount includes that panel's repair labour. `LABOUR-A` covers bumper/headlamp removal and refitting only. Do not count it again against the fender.

Apply the policy's towing sub-limit to the **aggregate eligible towing for the case**, not separately to each towing line. Retain any non-reimbursable amount and the limit reference.

## R03 - Integer-cent calculation and ordering

All prices are final EUR values. There is no additional VAT or currency conversion. Reject fractional-cent inputs for review; do not silently round them.

```text
gross_catalogue_costs_cents = sum(quantity * catalogue_unit_cost_cents for every reviewed cost item)
eligible_costs_cents = supported incident-related costs after exclusions and item sub-limits
after_excess_cents = max(eligible_costs_cents - excess_cents, 0)
proposal_cents = min(after_excess_cents, remaining_case_limit_cents)
```

The excess is subtracted **before** the remaining case limit is applied. Zero can be a valid calculated result when eligible costs do not exceed the excess; zero is never a substitute for unknown or blocked.

Every explanation must show the catalogue-based costs, excluded/limited items, eligible costs, excess, remaining limit, and draft proposal, with the reviewed evidence, catalogue, policy, and rule references.

## R04 - Review holds

| Condition | Required state | Action |
|---|---|---|
| Missing insured-driver card or other mandatory evidence | `NEEDS_INFORMATION` | Request the named evidence; do not infer attachment receipt from another document. |
| Conflicting driver/registration/date | `NEEDS_INFORMATION` | Present both values and sources for resolution. |
| Expired or unknown policy | `POLICY_REVIEW_REQUIRED` | Refer to the policy specialist; no automated final rejection. |
| Blurred, inadequate, or contradictory damage evidence | `EVIDENCE_REVIEW_REQUIRED` | Request better evidence/inspection; do not price from assertions alone. |
| Unknown price/code or ambiguous labour | `COST_REVIEW_REQUIRED` | Resolve the catalogue/cost issue before calculating. |

## R05 - Duplicate delivery

Repeated delivery of the **same internet Message-ID** must not create another case or repeat human tasks. Record the repeated delivery against the case. A different message is not automatically a duplicate; follow-up association is outside the first hands-on scope.

## R06 - Human approval and settlement proposal

The first gate approves/corrects evidence. After evaluation, the second gate is an authorized claims specialist's explicit settlement decision. Record reviewer role/identity, time, correction/comments, and ruleset version.

Only after both gates can a final settlement proposal be prepared. A notification is not approval, and a draft calculated amount is not a payment authorization. Payment execution, autonomous rejection, fault, fraud, and personal-injury decisions remain outside this scope.
