# Failed Delivery and Redelivery Management

**A Business Analysis case study by Amina Shahana** · Version 1.2 · January 2027

> How can an online retailer reduce failed first delivery attempts and recover the ones that still fail?

![To-be process: prevent, notify, recover](assets/to-be-swimlane.png)

*Proposed to-be process. The as-is flow, root causes and the full story are in the short case study below.*

## Honest labelling

Independent portfolio case study for a **fictional online retailer**. The current process, stakeholder
needs, RACI, root causes, baselines and failure mix are **assumptions** (logged as ASM-01 to ASM-12 in the
workbook), and every target is a **proposal**, not a result. Nothing here claims real company data,
stakeholder research or achieved outcomes.

**Rule review:** Amina reviewed all 22 business rules on 1 January 2027 — **11 keep, 11 change,
0 remove** — and the changed rules (including the 48-hour choice window and 24-hour refusal-dispute
hold) are applied consistently across the PDFs, workbook, stories, UAT and diagrams. All limits remain
proposals to validate with real data.

## The short version

**Problem.** Parcels fail at the last metre — nobody home, incomplete address, no building access, payment
not ready, refusal — and the assumed as-is process discovers this at the doorstep, records it as late free
text, tells the customer late with no choices, then re-attempts blindly. Illustrative baseline (assumed):
88% first-attempt success, 70% recovery after failure, 3.6% return-to-origin.

**Solution.** Prevent → Notify → Recover: validate addresses and capture instructions before dispatch,
confirm the delivery window, record structured failure reason codes, notify within 15 minutes of the
system receiving the failed status (one SMS-first retry if that notification fails), and let the customer
self-serve recovery (reschedule, pickup-point diversion, address correction) under explicit business
rules — including a 48-hour choice window after a second failure and a 24-hour refusal-dispute hold.
Humans handle only exceptions, and only named support leads may override rules. Proposed targets: 93% first-attempt success, 85% recovery,
1.1% return-to-origin (internally consistent: 12% × 30% = 3.6%; 7% × 15% ≈ 1.1%).

## Start here

**The complete read is the 7-page short case study plus the workbook (rows 1–2).** The full detailed
PDF (row 3) is an **optional detailed appendix** — you do not need it to follow or judge the project.

| Order | File | What it is |
|---|---|---|
| 1 | [`failed-delivery-redelivery-ba-case-study-short.pdf`](failed-delivery-redelivery-ba-case-study-short.pdf) | **Read this first** — 7-page case study: problem, scope, stakeholders/RACI, as-is, root causes, to-be, chosen + rejected option, wireframes, KPIs |
| 2 | [`failed-delivery-redelivery-ba-workbook.xlsx`](failed-delivery-redelivery-ba-workbook.xlsx) | Working detail with traceable IDs: 22 business rules, 30 requirements, 18 user stories, RTM, 29 UAT cases, assumptions, KPI dictionary, risks |
| 3 | [`failed-delivery-redelivery-ba-case-study.pdf`](failed-delivery-redelivery-ba-case-study.pdf) | **Optional** detailed appendix — full detailed version with options appraisal, dashboard mock, roadmap and glossary. Not required reading |
| — | [`rule-review-checklist.md`](rule-review-checklist.md) | Final rules with Amina's 1 Jan 2027 review decisions applied (11 keep / 11 change / 0 remove) |
| — | [`failed-delivery-rule-review.pdf`](failed-delivery-rule-review.pdf) | Printable rule-review form, updated to the final rules and decisions |

Diagrams and wireframes are in [`assets/`](assets/). IDs (BR, FR, US, UAT, KPI) match across the short
PDF, workbook and full PDF. Where verification is not yet defined (FR-22 and several non-functional
requirements), the RTM says so plainly instead of forcing a link to a UAT case that does not test it.

## Skills demonstrated

Problem framing · stakeholder analysis and RACI · as-is/to-be swimlane process mapping · root-cause
analysis · options appraisal · business-rules catalogue · requirements and user stories with acceptance
criteria · traceability · UAT design including exceptions · KPI definition · assumption and risk management.

## Limitations

No real retailer, data or interviews sit behind this study yet; informal input from people about missed deliveries is planned but not yet done, and would be labelled as informal input, not research. The first real step would be measuring
8–12 weeks of courier data and validating assumptions with operations, support, couriers and customers
before committing targets. Market-specific law must be checked locally before any real implementation.
