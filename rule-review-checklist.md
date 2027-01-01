# Rule Review - decisions applied (final rules)

Version **1.2 - January 2027** (same version as the PDFs, workbook and README).

Amina reviewed all 22 business rules on **1 January 2027**: **11 keep, 11 change, 0 remove**.
Changed: BR-03, BR-06, BR-08, BR-10, BR-12, BR-15, BR-16, BR-17, BR-18, BR-19, BR-21.
The rules below are the **final versions** now used in the workbook, PDFs, user stories and UAT cases.
All limits are proposals to validate with real data; this remains an independent case study for a
fictional retailer with assumed baselines/targets.

Rules marked ⭐ are the signature rules - the ones an interviewer is most likely to probe.

---

## BR-01

**Decision (1 Jan 2027): Keep**

**Final rule:** An order may receive a maximum of 3 delivery attempts before return-to-origin, unless an exception rule applies.

**Why it exists:** Bounds redelivery cost while giving the customer fair chances; Amina's review: two attempts gives an away customer too little chance and four adds cost with likely little gain, so three is a starting limit to test against real data · **Applies when:** All orders · **Linked requirement:** FR-14

**Amina's reason:** Two attempts gives an away customer too little chance; four adds cost with likely little gain. Three is a starting limit to test against real data.

**Interview probe to be ready for:** Would you defend a maximum of 3 attempts? Why not 2 or 4 - what would each do to cost and customer fairness?

---

## BR-02

**Decision (1 Jan 2027): Keep**

**Final rule:** A failed attempt must be recorded with one structured reason code from a short one-tap approved taxonomy; free text is supplementary only.

**Why it exists:** Makes failure causes measurable (OBJ-05); Amina's review: without codes we cannot see why deliveries fail, a short one-tap list keeps it quick, and the list must be tested with couriers · **Applies when:** Every failed attempt · **Linked requirement:** FR-09

**Amina's reason:** Without codes we cannot see why deliveries fail. A short one-tap list keeps it quick; free text stays optional. Test with couriers.

**Interview probe to be ready for:** Is one mandatory reason code realistic for a courier at a doorstep, or would it slow them down and produce junk data?

---

## BR-03

**Decision (1 Jan 2027): Change**

**Final rule:** The customer is notified of a failed attempt within 15 minutes of the system receiving the failed status from the courier, with recovery options. The clock does not start at the doorstep.

**Why it exists:** Speed of recovery choice drives recovery rate; Amina's review: if a courier only syncs hourly, a 15-minute-from-doorstep promise cannot be kept, so the promise starts on system receipt · **Applies when:** Every failed attempt · **Linked requirement:** FR-10

**Amina's reason:** Notify within 15 minutes of the system receiving the failed status. If a courier only syncs hourly, we cannot promise 15 minutes from the doorstep.

**Interview probe to be ready for:** Is 15 minutes the right notification promise? What happens operationally if the courier system only syncs hourly?

---

## BR-04

**Decision (1 Jan 2027): Keep**

**Final rule:** Address corrections are accepted free of charge until the dispatch cut-off; after dispatch, correction applies to the next attempt only if the courier confirms feasibility.

**Why it exists:** Prevents label/route chaos while helping the customer; Amina's review: it helps the customer without breaking labels and routes mid-journey · **Applies when:** Address change requests · **Linked requirement:** FR-03, FR-12

**Amina's reason:** It helps the customer without breaking labels and routes mid-journey.

**Interview probe to be ready for:** Should address correction after dispatch ever be allowed, given route and label chaos - or is next-attempt-only the right line?

---

## BR-05

**Decision (1 Jan 2027): Keep**

**Final rule:** A reschedule request must be made before the courier's route cut-off for the chosen day; later requests move to the next available day.

**Why it exists:** Protects route planning; Amina's review: the customer must be shown the cut-off and the next available slot clearly · **Applies when:** Reschedule requests · **Linked requirement:** FR-11

**Amina's reason:** Routes need to be fixed in advance. The customer should be shown the cut-off and the next available slot clearly.

**Interview probe to be ready for:** Is a route cut-off fair to customers who only learn of the failure after it? What would you say to that customer?

---

## BR-06

**Decision (1 Jan 2027): Change**

**Final rule:** Only one active recovery instruction may exist per order. The latest instruction wins until the route is locked; after lock it applies to the next attempt, and the customer is told which instruction is active and when it takes effect.

**Why it exists:** Prevents duplicate/contradictory instructions while being honest about route-lock limits (duplicate reschedule case) · **Applies when:** Recovery choices · **Linked requirement:** FR-11

**Amina's reason:** The latest instruction wins until the route is locked. After that it applies to the next attempt, and the customer is told.

**Interview probe to be ready for:** If a customer changes their mind twice, is 'latest instruction wins' always right - even if the parcel already moved?

---

## BR-07

**Decision (1 Jan 2027): Keep**

**Final rule:** High-value orders (above a configurable threshold, set from loss data; proposed starting point: the top 5% of orders by value) require recipient ID check and cannot be left in a safe place or diverted without ID verification at pickup. The customer is told about the ID requirement before dispatch.

**Why it exists:** Fraud and loss prevention; Amina's review: the loss from fraud justifies some failed deliveries if the threshold is evidence-based and the customer is warned early · **Applies when:** High-value orders · **Linked requirement:** FR-16

**Amina's reason:** The loss from fraud justifies some failed deliveries. Set the threshold from loss data; as a start, the top 5% of orders by value. Tell the customer before dispatch.

**Interview probe to be ready for:** Where would you set the high-value threshold, and is ID-check worth the failed deliveries it may cause?

---

## BR-08

**Decision (1 Jan 2027): Change**

**Final rule:** Perishable or time-sensitive orders get at most 2 attempts, and only while the product is still usable; if the usable window allows only one attempt, only one is made. After that they are returned or disposed per policy, never redelivered stale.

**Why it exists:** Product safety and quality; the usable window, not a fixed count, is the real limit · **Applies when:** Perishable orders · **Linked requirement:** FR-17

**Amina's reason:** At most 2 attempts, and only while the product is still usable. If the window allows only one, make only one.

**Interview probe to be ready for:** Is 2 attempts right for perishables, or should it depend on the product's actual usable window?

---

## BR-09

**Decision (1 Jan 2027): Keep**

**Final rule:** Cash-on-delivery orders: if payment cannot be completed at attempt 1, the customer is offered prepay-online first, or one further attempt; a second payment failure triggers return-to-origin.

**Why it exists:** Limits COD handling cost and refusal losses; Amina's review: one more chance is fair, a second failure shows the cost is unlikely to be recovered, and prepayment is offered first · **Applies when:** COD orders · **Linked requirement:** FR-15

**Amina's reason:** One more chance is fair; a second failure shows the cost is unlikely to be recovered. Offer prepayment first.

**Interview probe to be ready for:** Is one extra attempt after a COD payment failure generous, wasteful, or about right? Would you push prepay harder?

---

## BR-10

**Decision (1 Jan 2027): Change**

**Final rule:** A refused delivery is not automatically re-attempted. The parcel is held for 24 hours so the customer can dispute a refusal made by someone else; support may then override with a recorded reason. If not disputed within 24 hours, the order moves to return-to-origin (BR-19) and the refusal reason is captured for analysis.

**Why it exists:** Re-attempting refusals wastes cost and annoys customers, but a refusal recorded at the door may not be the customer's own decision · **Applies when:** Refused deliveries · **Linked requirement:** FR-14, FR-18

**Amina's reason:** No automatic re-attempt. Hold for 24 hours so the customer can dispute a refusal made by someone else; support may then override with a reason.

**Interview probe to be ready for:** Should a refusal ever be re-attempted - for example if someone else in the household refused it?

---

## BR-11

**Decision (1 Jan 2027): Keep**

**Final rule:** Pickup-point diversion is offered only where a point with capacity exists within a configurable distance, with the distance shown before the customer chooses, and parcels are held for 5 calendar days before return-to-origin. Cost ownership for uncollected parcels must be agreed with Finance.

**Why it exists:** Balances convenience with storage cost; Amina's review: five days covers a working week without filling the point · **Applies when:** Diversion offers · **Linked requirement:** FR-13

**Amina's reason:** Five days covers a working week without filling the point. Show distance before the customer chooses. Cost ownership needs agreement with Finance.

**Interview probe to be ready for:** Is a 5-day pickup hold right? Who bears the cost of uncollected parcels, and does distance matter more than days?

---

## BR-12

**Decision (1 Jan 2027): Change**

**Final rule:** Safe-place delivery is allowed only with explicit customer instruction recorded before the attempt, and never for high-value or ID-required orders. The courier must capture a timestamped photo of where the parcel was left, avoiding people and door numbers.

**Why it exists:** Consent, loss prevention and proof of placement, balanced against privacy · **Applies when:** Safe-place requests · **Linked requirement:** FR-04, FR-16

**Amina's reason:** Keep the consent condition and also require a timestamped photo of where the parcel was left, avoiding people and door numbers.

**Interview probe to be ready for:** Are you comfortable with safe-place delivery at all? What proof would you want that the parcel was left there?

---

## BR-13 ⭐ SIGNATURE RULE - own it or change it

**Decision (1 Jan 2027): Keep**

**Final rule:** If the delivery address is flagged incomplete at checkout, the customer is prompted to complete it; the order may still be placed, but the flag follows the order to dispatch and the customer is reminded before dispatch. If flagged orders fail often in measured data, the missing field should be made mandatory.

**Why it exists:** Protects conversion while surfacing risk early; Amina's review: blocking checkout may lose good orders when validation is wrong, so the trade-off is monitored with real failure data · **Applies when:** Checkout · **Linked requirement:** FR-01, FR-02

**Amina's reason:** Blocking checkout may lose good orders when validation is wrong. The flag follows the order and the customer is reminded before dispatch. If flagged orders fail often, make the missing field mandatory.

**Interview probe to be ready for:** SIGNATURE RULE: prompt-but-allow-proceed protects checkout conversion but lets bad addresses through. Would you defend that trade-off to an operations manager?

---

## BR-14

**Decision (1 Jan 2027): Keep**

**Final rule:** A pre-dispatch confirmation is sent for every order; customers who do not respond keep their original slot (no penalty for silence).

**Why it exists:** Confirmation helps without punishing non-response; Amina's review: many customers will not reply even when the slot suits them, so silence keeps the slot · **Applies when:** All orders · **Linked requirement:** FR-05

**Amina's reason:** Many customers will not reply even when the slot suits them, so silence should not change their delivery.

**Interview probe to be ready for:** Is 'no penalty for silence' right, or should non-response move the delivery to a safer slot or pickup point?

---

## BR-15

**Decision (1 Jan 2027): Change**

**Final rule:** Access instructions (gate code, reception hours, floor/unit) are captured once, stored with consent, and shown to the courier only for the relevant delivery. Gate codes are deleted when the order closes unless the customer agrees to save them.

**Why it exists:** Reduces access failures; limits data exposure; gate codes are sensitive and are not kept by default · **Applies when:** Orders with access needs · **Linked requirement:** FR-04

**Amina's reason:** Keep this, and delete gate codes when the order closes unless the customer agrees to save them.

**Interview probe to be ready for:** Gate codes are sensitive. Are you comfortable storing them at all, and for how long?

---

## BR-16 ⭐ SIGNATURE RULE - own it or change it

**Decision (1 Jan 2027): Change**

**Final rule:** After the second failed attempt, the customer has 48 hours to actively choose a recovery option, with a reminder during that window; no third blind attempt is made without confirmation. If the customer makes no choice within 48 hours, the order returns to origin (BR-19).

**Why it exists:** Third blind attempts rarely succeed and cost the most; Amina's review: the 48-hour window avoids a wasted visit and stops parcels waiting forever · **Applies when:** Attempt 3 · **Linked requirement:** FR-11, FR-14

**Amina's reason:** The customer has 48 hours to choose after the second failure, with a reminder. No choice means return to origin. This avoids a wasted visit and stops parcels waiting forever.

**Interview probe to be ready for:** SIGNATURE RULE: no third blind attempt without customer confirmation. Would you defend delaying or returning a parcel because the customer did not reply?

---

## BR-17

**Decision (1 Jan 2027): Change**

**Final rule:** If notification delivery fails on the primary channel, the system makes one retry on a second channel (SMS first), then flags the order for support visibility. No repeated messages are sent.

**Why it exists:** Unreachable customers cannot self-serve recovery, but repeated messages become spam · **Applies when:** Notification failure · **Linked requirement:** FR-10

**Amina's reason:** One retry on a second channel (SMS first), then flag support. No repeated messages.

**Interview probe to be ready for:** How many notification retries are helpful before they become spam? Which second channel would you pick first?

---

## BR-18

**Decision (1 Jan 2027): Change**

**Final rule:** Only named support leads may override attempt limits or cut-offs, and only with a recorded reason. Overrides are reported weekly and the Operations Manager reviews the weekly report.

**Why it exists:** Flexibility with auditability and named accountability · **Applies when:** Manual overrides · **Linked requirement:** FR-19

**Amina's reason:** Only named support leads may override, with a recorded reason. The Operations Manager reviews the weekly report.

**Interview probe to be ready for:** Who should be allowed to override rules, and would weekly override reporting actually stop abuse?

---

## BR-19

**Decision (1 Jan 2027): Change**

**Final rule:** Return-to-origin is triggered automatically when: attempts are exhausted; a refusal is not disputed within 24 hours (BR-10); the pickup hold expires; the customer cancels after failure; or the customer makes no recovery choice within 48 hours of the second failure (BR-16). A pending support case pauses return-to-origin until the case is resolved.

**Why it exists:** Removes manual delay and inconsistency, without returning a parcel while support is actively resolving it · **Applies when:** RTO triggers · **Linked requirement:** FR-14

**Amina's reason:** Triggers: attempts exhausted, refusal not disputed within 24 hours, pickup hold expired, cancellation, or no choice within 48 hours of the second failure. A pending support case pauses it.

**Interview probe to be ready for:** Should return-to-origin ever be automatic, or should a human always check before a parcel goes back?

---

## BR-20

**Decision (1 Jan 2027): Keep**

**Final rule:** The customer sees one consistent status timeline across web, app, messages and support, driven by the same event log. If courier data is wrong, a visible correction is added to the timeline rather than silently rewriting history.

**Why it exists:** Reduces status contacts and contradictions; Amina's review: everyone should see the same facts, including corrections · **Applies when:** All channels · **Linked requirement:** FR-07, FR-08

**Amina's reason:** Everyone should see the same facts. If courier data is wrong, add a visible correction rather than silently rewriting history.

**Interview probe to be ready for:** One status timeline everywhere sounds obvious - what would you do when courier data contradicts what the customer was told?

---

## BR-21

**Decision (1 Jan 2027): Change**

**Final rule:** Proposed: delivery instructions and address copies are deleted or anonymised 90 days after the order closes, unless a dispute or legal duty applies. This retention period needs legal review before any real implementation.

**Why it exists:** Privacy by design with a specific, defensible proposal instead of 'as long as needed' · **Applies when:** All orders · **Linked requirement:** NFR-03

**Amina's reason:** Proposed: delete or anonymise delivery instructions and address copies 90 days after the order closes, unless a dispute or legal duty applies. Needs legal review.

**Interview probe to be ready for:** How long is 'as long as needed' for address and instruction data? Could you defend a specific retention period?

---

## BR-22 ⭐ SIGNATURE RULE - own it or change it

**Decision (1 Jan 2027): Keep**

**Final rule:** A courier attempt recorded without reaching the address (capacity/time) does not count toward the customer's 3 attempts. Location and time records are used as evidence, and the courier contract decides who pays for the extra visit.

**Why it exists:** Fairness: customers are not penalised for courier-side failures; Amina's review: evidence and contract terms make the rule enforceable · **Applies when:** Courier-side failures · **Linked requirement:** FR-09, FR-14

**Amina's reason:** The customer should not lose an attempt for our or the courier's failure. Use location and time records as evidence. The courier contract should decide who pays for the extra visit.

**Interview probe to be ready for:** SIGNATURE RULE: courier-side failures do not count against the customer. How would you prove an attempt never reached the address, and who pays for the extra attempt?

---

## Review outcome

- [x] Every rule has a decision (keep / change / remove) - 22 of 22 (11 keep, 11 change, 0 remove).
- [ ] I can explain BR-13, BR-16 and BR-22 out loud in one sentence each, including the trade-off.
- [x] Changed rules are updated in the workbook `Business_Rules` sheet and `source/project_data.py`, so IDs and wording stay consistent.
- [x] Affected user stories, UAT cases and RTM entries have been updated for the changed rules.
