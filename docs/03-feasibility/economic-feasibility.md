# Economic feasibility and spending controls

The relevant quantities are outside-service usage, persistent and temporary storage, compute time, transfer, backup and maintenance effort. No actual expenditure, current tariff or free allowance is assumed.

## Cost worksheet
For each provider record currency, billing unit, rate source and date, minimum charge, applicable taxes, retention conditions and allowed usage. Leave unverified values unknown. Calculate a job estimate as the sum of input and output units times their respective rates, speech units, image requests, render time and transfer. Add storage over the billing interval and fixed hosting separately. Exclude reused assets only after checking cache eligibility.

Compare three workloads using the same source set — reading and chat only, one short lesson, and repeated lesson revisions with a failed render. Vary document length, repetition and media duration independently. Record consumed units even for failed requests when chargeability is unknown.

## Decision rule
Reserve estimated usage before dispatch. Defer paid operations with unknown pricing or no agreed limit. Reconcile provider totals with reservations and include retries in the next forecast. Feasibility remains conditional until a budget owner selects an acceptable scenario.
