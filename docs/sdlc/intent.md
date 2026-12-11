# Intent: AI-drafted replies to shipment status emails

Client: Prairie Freight Co · Sponsor: Dana Kowalski (Director of Operations)
Source: [discovery/2026-12-10-kickoff-dana.md](../discovery/2026-12-10-kickoff-dana.md)
Status: draft, pending client confirmation of the items in Open questions

## 1. Problem

Customer service handles all inquiries through one shared Microsoft 365 /
Outlook mailbox (`cs@prairiefreight.ca`), with no ticketing system. Volume is
about 1,200 emails a week for 8 reps. Reps are burned out and working heavy
overtime, and the first reply typically goes out the next business day. Reps
track ownership with coloured flags, and emails fall through the cracks.

To answer a status email, a rep looks up the load in the TMS, sometimes checks
Samsara GPS or phones a dispatcher, then writes a reply by hand.

Business impact:
- Two large accounts were lost this year; both cited slow responses.
- Overtime cost is a concern for the CFO.
- Leadership wants to see AI applied, with a board demo in about 6 weeks.

About 60% of inbound email (roughly 720 a week) asks for shipment status or an
ETA. This is the target of the proof of value.

## 2. Proposed outcome

An AI assistant watches the shared mailbox for status inquiries. For each one
it:

1. Identifies the shipment from the email. It tries the customer's PO
   number, our PRO number and the BOL number. A PO number is matched only
   within the sender's own customer account, because two customers can use
   the same PO number.
2. Looks up current status and ETA in the TMS reporting replica.
3. Drafts a reply and marks it in the mailbox as ready for review.

A rep reviews the draft, edits it if needed, and sends it. **The assistant
never sends email on its own.**

If no identifier is found, or the identifier matches no load or more than one
load, the assistant does not guess. That includes descriptions such as "the
load going to Regina on Tuesday": matching on descriptions like that is
deferred from the pilot. It drafts a short reply asking the customer for their
PO, PRO or BOL number, and a rep reviews it like any other draft. (This default
still needs validating; see open question 1.)

The assistant reads every incoming email, including billing disputes and
damage claims, to tell status inquiries apart from everything else. It drafts
replies only for status inquiries. For any other email it takes no action: no
draft, no marker, and no change to flags, folders or read state.

## 3. Users and stakeholders

| Who | Role in this work |
| --- | --- |
| CS reps (8, Winnipeg, 7am-7pm Central) | Primary users. Review, edit and send drafts. A few reps take part in the pilot. |
| Marisol, CS lead | Owns the rep workflow. Her team wants to stay in control of what goes to customers. The assistant prepares drafts, and reps decide what is sent and when. |
| Customer logistics coordinators (~350 business customers) | Receive faster replies. They never deal with the assistant directly. |
| Dispatchers (12) | Indirect: should get fewer status calls from reps. |
| Dana Kowalski | Sponsor; owns the budget. |
| Greg, CFO | Approves spend; cares about overtime and lost revenue. |
| Raj, IT manager | Security, TMS access and data residency; can block. |
| Outside counsel | Customer-facing communications. |
| Board | Demo audience in about 6 weeks. |

## 4. Systems

- **In scope:** the shared Outlook mailbox (Microsoft 365), and the IT
  reporting replica of the FreightLogic TMS, refreshed about every 15 minutes.
- **Out of scope:** the production TMS database, Sage billing, and any
  ticketing platform.
- **Deliberately deferred for the pilot:** Samsara GPS. Two things cover the
  risk of a stale ETA without it: a rep reviews every draft, and each draft
  says when the data was last updated, with the time zone (for example, "as of
  1:11 p.m. CT"). Whether to add Samsara after the pilot depends on the ETA
  correction rate (section 6).

## 5. Constraints

- **A person reviews everything first.** Counsel requires a person to review
  anything sent under Prairie Freight's name, at least initially. The assistant
  has no auto-send.
- **No production TMS connections.** No new direct connections to the
  production TMS (a reporting tool degraded dispatch last year). Reads go to
  the reporting replica only.
- **Data residency.** Some customer contracts require data to stay in Canada.
  This applies to the model and to where email content is processed and
  stored.
- **Mailbox access.** The assistant needs read access to the whole shared
  mailbox, not just status emails. Email content it processes, including
  billing and claims email, is covered by the data residency constraint. The
  assistant keeps only what it needs to classify each email and to measure the
  pilot.
- **Honest ETAs.** TMS data can lag reality (for example, breakdowns), and the
  replica adds up to about 15 minutes of delay. Drafts must not state an ETA
  more confidently than the data supports.
- **No money or legal commitments.** Refunds, billing disputes and damage
  claims stay with people.
- **Work with existing habits.** The "ready for review" marker must not clash
  with the coloured flags reps already use for ownership.
- **Timeline.** A live pilot must be running in time for the board demo
  (about 6 weeks).

## 6. Success criteria

Primary:
- First reply to a status email in **under 1 hour**, down from next business
  day. The clock starts when the email arrives and, by assumption, runs only
  during staffed hours (7am-7pm Central).

Pilot quality guardrails (proposed, to agree with Dana):
- **Edit rate:** the share of drafts that reps change materially before
  sending. It is measured automatically by comparing each draft with the email
  that was sent.
- **ETA correction rate:** how often reps change the ETA in a draft. This is
  the evidence for whether to add Samsara after the pilot.
- **Optional thumbs-down:** reps can flag a bad draft. There is no mandatory
  rating.

Secondary (to be agreed with Dana and Greg):
- Less CS overtime.
- Fewer customer follow-up emails on the same shipment.
- Customer satisfaction, if a practical measure exists.

These must hold throughout the pilot:
- No email reaches a customer without a rep sending it.
- No non-status email is changed by the assistant.

Baseline: today's response times, taken from a mailbox export (to confirm).

## 7. Scope

**In scope:** a live pilot on the real shared mailbox with a few reps (to
confirm with Dana), covering status and ETA inquiries only.

**Out of scope:** auto-send; billing, claims, refunds, appointment
rescheduling and document requests; Samsara; Sage; ticketing; triaging or
tagging non-status email; matching shipments from free-text descriptions.

## 8. Open questions

| # | Question | Owner |
| --- | --- | --- |
| 1 | Partly answered: most customers use their own PO number, some use our PRO, and some describe the load in words. Still open: validate the default for missing or ambiguous identifiers, and get 10-20 real anonymised sample emails. | Dana, Marisol |
| 2 | Details of the TMS reporting replica (schema, refresh, reliability) and how we access it. | Raj |
| 3 | Where the model is hosted and where data is processed, given the Canadian residency requirement. | Raj |
| 4 | Does the 1-hour clock run only during staffed hours? Can we get a mailbox export for the baseline? | Dana, Raj |
| 5 | Agree the secondary metrics and targets: overtime, follow-ups, customer satisfaction. | Dana, Greg |
| 6 | Pilot shape: which reps take part, how long, and on what start date. | Dana, Marisol |
| 7 | Confirm Marisol's hand-counted email mix (60% status/ETA). | Marisol |
| 8 | Confirm the Outlook integration route (API or MCP) and the permissions it needs on the shared mailbox. | Raj |
| 9 | Agree the pilot quality guardrails: what counts as a "material" edit, the target edit rate and ETA correction rate, and the ETA correction rate that would justify adding Samsara. | Dana, Marisol |
| 10 | Confirm that drafts can be matched to the emails reps actually send, so edit rate is measured automatically. | Raj |
| 11 | What content from non-status emails may be logged or kept (for example classification results or audit logs), where is it kept, and for how long? | Raj, counsel |
| 12 | Does counsel need to approve the assistant reading billing and claims email? | Dana, counsel |
| 13 | Is the customer PO number stored in the TMS replica, and is it unique within each customer account? | Raj |
| 14 | How do we tie the sender's email address to a customer account in the TMS? | Raj, Marisol |
| 15 | Should matching shipments from free-text descriptions (for example "the load going to Regina on Tuesday") be added after the pilot? | Dana |
