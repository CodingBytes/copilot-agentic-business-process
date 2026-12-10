# Policy wording - POL-LAB-2026-0142

Its structured counterpart is [policies.json](../sample-data/policies.json); amounts and rules must agree.

## P01 - Insured party, vehicle, and dates

Contoso Motor Insurance provides this own-damage collision cover to **Morgan Vale** for **VEH-LAB-A**, registration **LAB-A104**, an unbranded blue compact five-door hatchback, model year 2023.

The authorized driver's licence identifier is **LAB-DL-A-1042**, category B. Physical insured-driver evidence must be readable and consistent with the statement and record; a matching policy name alone is not evidence that an attachment was received.

Cover starts **2026-01-01** and ends **2026-12-31**, inclusive, based on the **incident's local date**, not the submission date.

## P02 - Covered costs

For the accidental-collision event, eligible costs are supported repairs using approved catalogue codes and event-related towing:

- `BUMPER-A`: front-left bumper cover.
- `LAMP-A`: left headlamp unit.
- `FENDER-A`: left front fender repair and paint, including that item's repair labour.
- `LABOUR-A`: bumper/headlamp removal and refitting only; do not double-count fender labour.
- `TOW-A`: event-related towing, capped at **EUR 150.00 per case**.

The approved catalogue supplies prices for items supported by the reviewed evidence. Photographs do not supply prices. Unknown codes, inconsistent quantities, ambiguous labour, or unavailable catalogue prices are held for review rather than silently accepted.

## P03 - Excess and coverage limit

- Case excess: **EUR 350.00**.
- Total case limit: **EUR 5,000.00**.
- Prior payments for this case: **EUR 0.00**.
- Remaining case limit: **EUR 5,000.00**.

Apply item sub-limits first; add eligible costs; subtract the excess and floor at zero; then cap at the remaining case limit. See the [explicit settlement rules](settlement-rules.md).

All amounts are final EUR amounts including any assumed tax allowance. No separate VAT, currency conversion, depreciation, salvage, or third-party contribution calculation applies.

## P04 - Exclusions and uncertainty

Pre-existing damage is excluded. Condition note **COND-2026-001**, recorded at inception on **2026-01-01**, documents an old **rear-right door** paint scuff. Its catalogue code is `DOOR-OLD`; it is not damage caused by this collision.

Insufficient or conflicting evidence, unreadable documents, an incident outside the coverage period, or an unsupported cost item must result in a human review/clarification hold. A failed lookup is a technical error, not an exclusion.

Do not infer fraud, fault, hidden structural damage, or a policy endorsement from an image or an email. An expired-policy result is referred to a policy specialist; it is not an automated final rejection.

## P05 - Human authority and scope

An authorized reviewer must approve or correct the document/evidence review before policy and cost evaluation. An authorized claims specialist must separately approve the disposition and draft reimbursement before a final settlement proposal is prepared.

Payment execution, premium refunds, liability adjudication, personal-injury assessment, insurer recovery, and legal advice are outside this claims-handling scope.
