# Discovery: kickoff with Dana Kowalski (Director of Operations)
Date: 2026-12-10 · FDE: Jody · Client: Prairie Freight Co

## Problem
- Customer service is overwhelmed by email; reps burned out, heavy overtime.
- Lost two large accounts this year; both cited slow responses in exit calls.
- Leadership wants to see AI applied; board demo in ~6 weeks.

## Current process
- Shared Microsoft 365 / Outlook mailbox: cs@prairiefreight.ca. No ticketing system.
- Reps track ownership with coloured flags; items fall through the cracks.
- Rep looks up load in TMS, sometimes checks Samsara GPS portal, may phone a dispatcher, then replies.
- First reply typically next business day.

## Volume and mix
- ~1,200 emails/week.
- One hand-tallied week by Marisol (to be confirmed): ~60% status/ETA, ~15% delivery appointment rescheduling, ~10% document requests (POD, BOL), ~10% billing/invoice disputes, ~5% damage claims and other.

## People
- 8 CS reps, Winnipeg, two shifts 7am–7pm Central. 12 dispatchers often pulled in.
- ~350 business customers (manufacturers, retailers), Prairies and US Midwest; contacts are logistics coordinators.

## Systems
- TMS: FreightLogic, on-prem SQL Server (loads, statuses, appointments, customers).
- IT reporting replica of TMS, refreshed every ~15 min (used by dashboards). To confirm with Raj.
- Samsara: live GPS. Sage: billing (out of scope).

## Constraints
- No refunds. Billing disputes and damage claims stay with people (legal exposure).
- Counsel: anything sent under Prairie Freight's name is reviewed by a person, at least initially.
- Some customer contracts require data to stay in Canada.
- No new direct connections to the production TMS database (a reporting tool degraded dispatch last year).
- TMS can lag reality (e.g., breakdowns); don't state ETAs more confidently than data supports.

## Stakeholders
- Dana Kowalski: sponsor, Operations, owns budget line.
- Greg: CFO, approves spend; cares about overtime cost and lost revenue.
- Raj: IT manager; security, TMS, data residency; can block.
- Marisol: CS lead; her reps will use the solution; some reps have asked Marisol whether the AI will replace them.
- Outside counsel: customer-facing communications.
- Board: demo audience in ~6 weeks.

## Agreed direction (proof of value)
- AI assistant drafts replies to status emails; a rep reviews, edits if needed, and sends.
- Success: first response on status emails under 1 hour (from next business day).
- Out of scope: billing, claims, refunds, auto-send, ticketing platform, Sage.

## Open questions
- How do customers identify shipments in emails (PRO, BOL, PO)? What if none is given?
- Replica details and access method (confirm with Raj).
- Model hosting and data residency (confirm with Raj).
