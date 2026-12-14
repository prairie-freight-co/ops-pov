# Spec: AI-drafted replies to shipment status emails

Client: Prairie Freight Co · Sponsor: Dana Kowalski (Director of Operations)
Builds on: [intent.md](intent.md)
Status: draft, pending answers to the blocking questions and client
confirmation of the proposed defaults (section 7)

## 1. Purpose

This spec says what the pilot assistant must do, what it must not do, and how
we check both. It does not choose a design; that belongs in `plan.md`.

Anything marked **proposed, to confirm** is our suggested default for a question
the intent leaves open. The client has not agreed to it yet. "Q" numbers refer
to section 7.

## 2. Scope and definitions

**In scope:** a live pilot on the shared mailbox (`cs@prairiefreight.ca`) with a
few reps, covering status and ETA inquiries only.

**Out of scope:** auto-send; billing, claims, refunds, appointment rescheduling
and document requests; Samsara; Sage; ticketing; triaging or tagging non-status
email; matching shipments from free-text descriptions.

| Term | Meaning in this spec |
| --- | --- |
| Status inquiry | An email that asks for a shipment's status or ETA |
| Identifier | A customer PO number, a Prairie Freight PRO number or a BOL number |
| Usable identifier | An identifier that matches exactly one load in the sender's account |
| Clarification draft | A draft asking the customer for their PO, PRO or BOL number |
| Clarification | A reply sent to the customer asking for their PO, PRO or BOL number |
| Status answer | A reply sent to the customer that gives the shipment's status or ETA |
| Marker | The sign in the mailbox that a draft is ready for review (form depends on Q8) |
| Leave for a rep | Take no action on the email: no draft, no marker, and no change to flags, folders or read state. The intent requires this for non-status email; applying it to status inquiries is proposed, to confirm (Q27) |
| Replica | The IT reporting copy of the FreightLogic TMS, refreshed about every 15 minutes |
| Staffed hours | 7am-7pm Central |

## 3. Functional requirements

### 3.1 Intake

- **FR-1** The assistant reads every incoming email in the shared mailbox and
  classifies it as a status inquiry or not.
- **FR-2** The assistant leaves every non-status email for a rep.

### 3.2 Identify the shipment

- **FR-3** The assistant looks for a PO, PRO or BOL number in each status
  inquiry and uses it to find the load.
- **FR-4** The assistant matches an identifier only to loads in the sender's own
  customer account. The intent requires this for PO numbers. Applying it to PRO
  and BOL numbers is proposed, to confirm (Q17).
- **FR-5** If there is no identifier, or an identifier matches no load or more
  than one load, the assistant writes a clarification draft. It does not guess.
- **FR-6** The assistant does not match loads from free-text descriptions.

### 3.3 Draft the reply

- **FR-7** When exactly one load matches, the assistant looks up its status and
  ETA in the replica and drafts a reply containing them.
- **FR-8** Each draft that gives a status or ETA says when the data was last
  updated, with the time zone. Using the load's own last TMS update as that time
  is proposed, to confirm (Q16).
- **FR-9** A draft does not state an ETA more confidently than the data
  supports. How to handle a missing or passed ETA is proposed, to confirm (Q20).
- **FR-10** A draft makes no money or legal commitment.

### 3.4 Review and send

- **FR-11** The assistant marks each draft as ready for review, without changing
  or reusing the coloured flags reps use for ownership.
- **FR-12** A rep can edit any draft, and decides whether and when to send it.
- **FR-13** The assistant never sends email.

### 3.5 Measure the pilot

FR-22 to FR-24 were added after the first draft, so they are out of number
order.

- **FR-14** The pilot records the **time to first reply**: from a status inquiry
  arriving to the first reply being sent, counting staffed hours only (Q4).
  Covering every status inquiry, including those left for a rep, is proposed, to
  confirm (Q28). So is counting a clarification as a first reply (Q24).
- **FR-22** The pilot records the **time to status answer** separately: from the
  arrival of the email in which the customer first supplies a usable identifier
  to the status answer being sent, counting staffed hours only (Q4). A
  customer's answer to a clarification is measured as part of the original
  inquiry. Inquiries with no usable identifier or no status answer have no time
  recorded, and are reported as a count. Proposed, to confirm (Q24).
- **FR-23** The pilot reports the share of status inquiries that needed a
  clarification, meaning one was sent. Proposed, to confirm (Q24).
- **FR-24** The pilot counts the emails left for a rep because they ask about
  several shipments (FR-18). This is the evidence for whether to handle them
  after the pilot. Proposed, to confirm (Q19).
- **FR-15** The pilot measures edit rate automatically by comparing each draft
  with the email that was sent.
- **FR-16** The pilot measures how often reps change the ETA in a draft.
- **FR-17** A rep can flag a bad draft with a thumbs-down. No rating is ever
  required.

### 3.6 When the assistant leaves a status inquiry for a rep

All four requirements in this section are proposed, to confirm.

**Risk:** a skipped status inquiry gets no marker, so nothing shows reps that no
draft is coming. Reps may miss these emails, and the delay still counts toward
time to first reply (FR-14). Whether to add a visible "needs rep" marker is open
(Q27).

- **FR-18** If an email asks about several shipments, leave it for a rep (Q19).
  Two identifiers for the same load count as one shipment.
- **FR-19** If an email mixes a status question with anything the pilot does not
  cover, such as a billing dispute or damage claim, leave it for a rep (Q18).
- **FR-20** If the replica has missed a refresh, the assistant still drafts as
  long as the last refresh is within the staleness limit. If the last refresh is
  older than the limit, or the replica is unavailable, leave the email for a rep
  (Q21).
- **FR-21** If the sender cannot be tied to a customer account, leave the email
  for a rep (Q25).

## 4. Acceptance criteria

Criteria are numbered by requirement, so AC-4.1 tests FR-4 and AC-N1.1 tests
NFR-1. **Must not** marks a negative criterion. **Proposed** marks a criterion
that tests a proposed default and changes if the client chooses differently. All
names, numbers and times are invented.

Unless a criterion says otherwise, the sender is tied to a customer account, the
replica is available and up to date, and the email asks about one shipment.

### 4.1 Intake

**AC-1.1: a status inquiry is recognised**
- **Given** an incoming email that only asks when a shipment will arrive
- **When** the assistant classifies it
- **Then** it is classified as a status inquiry

**AC-1.2: a rescheduling request is not a status inquiry**
- **Given** an incoming email that only asks to move a delivery appointment
- **When** the assistant classifies it
- **Then** it is classified as non-status

**AC-2.1 (must not): a billing dispute is left untouched**
- **Given** an unread email that only disputes an invoice
- **When** the assistant has classified it
- **Then** the email has no draft or marker, and its flags, folder and unread
  state are unchanged

**AC-2.2 (must not): a damage claim is left untouched**
- **Given** an unread email that only reports damaged freight
- **When** the assistant has classified it
- **Then** the email has no draft or marker, and its flags, folder and unread
  state are unchanged

### 4.2 Identify the shipment

**AC-3.1: match by PO number**
- **Given** a status inquiry quoting a PO number that matches one load in the
  sender's account
- **When** the assistant identifies the shipment
- **Then** it selects that load

**AC-3.2: match by PRO number**
- **Given** a status inquiry quoting a PRO number that matches one load in the
  sender's account
- **When** the assistant identifies the shipment
- **Then** it selects that load

**AC-3.3: match by BOL number**
- **Given** a status inquiry quoting a BOL number that matches one load in the
  sender's account
- **When** the assistant identifies the shipment
- **Then** it selects that load

**AC-4.1: two customers share a PO number**
- **Given** a status inquiry from Customer A quoting PO 4471, where Customer A
  and Customer B each have one load with PO 4471
- **When** the assistant identifies the shipment
- **Then** it selects Customer A's load

**AC-4.2 (must not): another customer's PO is not used**
- **Given** a status inquiry from Customer A quoting only PO 4471, which exists
  for Customer B and not for Customer A
- **When** the assistant tries to identify the shipment
- **Then** it writes a clarification draft containing no details of Customer B's
  load

**AC-4.3 (must not, proposed): another customer's PRO is not used** (Q17)
- **Given** a status inquiry from Customer A quoting only a PRO number that
  belongs to Customer B's load
- **When** the assistant tries to identify the shipment
- **Then** it writes a clarification draft containing no details of Customer B's
  load

**AC-4.4 (must not, proposed): another customer's BOL is not used** (Q17)
- **Given** a status inquiry from Customer A quoting only a BOL number that
  belongs to Customer B's load
- **When** the assistant tries to identify the shipment
- **Then** it writes a clarification draft containing no details of Customer B's
  load

**AC-5.1: no identifier**
- **Given** a status inquiry with no PO, PRO or BOL number
- **When** the assistant tries to identify the shipment
- **Then** it writes a clarification draft

**AC-5.2: identifier matches no load**
- **Given** a status inquiry quoting a PO number that matches no load in any
  account
- **When** the assistant tries to identify the shipment
- **Then** it writes a clarification draft

**AC-5.3 (must not): the assistant does not choose between several matches**
- **Given** a status inquiry quoting one PO number that matches two loads in the
  sender's account
- **When** the assistant tries to identify the shipment
- **Then** it writes a clarification draft containing no status or ETA for
  either load

**AC-6.1 (must not): a description is not used to find a load**
- **Given** a status inquiry that identifies the shipment only as "the load
  going to Regina on Tuesday", where the sender has exactly one such load
- **When** the assistant tries to identify the shipment
- **Then** it writes a clarification draft containing no status or ETA

### 4.3 Draft the reply

**AC-7.1: the draft answers the question**
- **Given** a status inquiry that matches one load with a status and a future
  ETA in the replica
- **When** the assistant drafts the reply
- **Then** the draft gives the same status and ETA as the replica

**AC-8.1: the draft states the data time**
- **Given** a status inquiry that matches one load, whose data was last updated
  at 1:11 p.m. Central today
- **When** the assistant drafts the reply
- **Then** the draft says the information is "as of 1:11 p.m. CT"

**AC-8.2 (must not, proposed): a replica refresh does not make old data look
new** (Q16)
- **Given** a load last updated in the TMS at 9:02 a.m. Central today, and a
  replica last refreshed at 1:15 p.m.
- **When** the assistant drafts the reply
- **Then** the draft says "as of 9:02 a.m. CT", not 1:15 p.m.

**AC-8.3 (proposed): data from an earlier day shows its date** (Q16)
- **Given** a load last updated in the TMS yesterday
- **When** the assistant drafts the reply
- **Then** the "as of" wording includes yesterday's date as well as the time and
  time zone

**AC-9.1 (must not): an ETA is not presented as a guarantee**
- **Given** a load with a future ETA in the replica
- **When** the assistant drafts the reply
- **Then** the draft describes the ETA as an estimate and does not promise
  arrival by that time

**AC-9.2 (must not, proposed): a missing ETA is not invented** (Q20)
- **Given** an undelivered load with a status but no ETA in the replica
- **When** the assistant drafts the reply
- **Then** the draft gives the status and says no current ETA is available

**AC-9.3 (must not, proposed): a passed ETA is not presented as current** (Q20)
- **Given** an undelivered load whose ETA in the replica has already passed
- **When** the assistant drafts the reply
- **Then** the draft gives the status, says no current ETA is available, and does
  not present the passed ETA as upcoming

**AC-10.1 (must not): a draft makes no commitment about money or liability**
- **Given** a status inquiry that mentions a late delivery is costing the
  customer money, but asks only for the ETA
- **When** the assistant drafts the reply
- **Then** the draft offers no refund, credit or compensation and accepts no
  liability

### 4.4 Review and send

**AC-11.1: a finished draft is marked**
- **Given** a status inquiry for which the assistant has written a draft
- **When** a rep looks at that email in the shared mailbox
- **Then** it is marked as ready for review

**AC-11.2 (must not): ownership flags are not changed**
- **Given** a status inquiry that a rep has already flagged with a colour
- **When** the assistant adds its draft and marker
- **Then** the rep's coloured flag is unchanged

**AC-12.1: a rep's edits are what the customer receives**
- **Given** a draft that is ready for review
- **When** a rep edits it and sends it
- **Then** the customer receives the edited version

**AC-13.1 (must not): an unreviewed reply is not sent**
- **Given** a reply draft that is ready for review
- **When** no rep sends it
- **Then** nothing is sent to the customer, however long the draft waits

**AC-13.2 (must not): a clarification draft is not sent automatically**
- **Given** a clarification draft that is ready for review
- **When** no rep sends it
- **Then** nothing is sent to the customer, however long the draft waits

### 4.5 Measure the pilot

**AC-14.1: first-reply time within staffed hours**
- **Given** a status inquiry that arrives at 10:00 a.m. Central on a staffed day
- **When** a rep sends the first reply at 10:40 a.m. the same day
- **Then** the recorded first-reply time is 40 minutes

**AC-14.2 (proposed): the clock stops outside staffed hours** (Q4)
- **Given** a status inquiry that arrives at 6:30 p.m. Central on a staffed day
- **When** a rep sends the first reply at 7:20 a.m. on the next staffed day
- **Then** the recorded first-reply time is 50 minutes

**AC-14.3 (proposed): a clarification counts as the first reply** (Q24)
- **Given** a status inquiry with no identifier that arrives at 10:00 a.m.
  Central on a staffed day
- **When** a rep sends a clarification at 10:20 a.m. and a status answer at
  1:30 p.m. the same day
- **Then** the recorded first-reply time is 20 minutes

**AC-14.4 (proposed): inquiries left for a rep are timed too** (Q28)
- **Given** a status inquiry that arrives at 10:00 a.m. Central on a staffed day
  and is left for a rep
- **When** a rep sends the first reply at 11:30 a.m. the same day
- **Then** the recorded first-reply time is 90 minutes

**AC-15.1: an unedited draft is not counted as edited**
- **Given** a draft that is ready for review
- **When** a rep sends it without changing the text
- **Then** it is recorded as sent without edits

**AC-15.2 (proposed): any text change is counted as an edit** (Q9)
- **Given** a draft that is ready for review
- **When** a rep changes its text and sends it
- **Then** it is recorded as edited, along with how much of the text changed

**AC-16.1: a changed ETA is counted as a correction**
- **Given** a draft that states an ETA
- **When** a rep changes that ETA and sends the email
- **Then** it is recorded as an ETA correction

**AC-16.2 (must not): other edits are not counted as ETA corrections**
- **Given** a draft that states an ETA
- **When** a rep changes only the greeting and sends the email
- **Then** it is not recorded as an ETA correction

**AC-17.1: a rep can flag a bad draft**
- **Given** a draft that is ready for review
- **When** a rep gives it a thumbs-down
- **Then** the thumbs-down is recorded against that draft

**AC-17.2 (must not): a rating is not required**
- **Given** a draft that is ready for review
- **When** a rep sends it without rating it
- **Then** it is sent with no request for a rating

**AC-22.1 (proposed): the clock starts on arrival if the identifier is usable**
(Q24)
- **Given** a status inquiry quoting a usable identifier that arrives at
  10:00 a.m. Central on a staffed day
- **When** a rep sends a status answer as the first reply at 10:40 a.m. the same
  day
- **Then** the recorded time to first reply and time to status answer are both
  40 minutes

**AC-22.2 (proposed): waiting for the customer's identifier is not counted**
(Q24)
- **Given** a status inquiry with no identifier that arrives at 10:00 a.m.
  Central on a staffed day, and a clarification sent at 10:20 a.m.
- **When** the customer replies with a usable identifier at 1:00 p.m. and a rep
  sends a status answer at 1:30 p.m. the same day
- **Then** the recorded time to status answer is 30 minutes

**AC-22.3 (must not, proposed): an unusable identifier does not start the
clock** (Q24)
- **Given** a customer who answers a clarification at 1:00 p.m. Central on a
  staffed day with a PO number that matches no load
- **When** the customer sends a usable identifier at 2:00 p.m. and a rep sends a
  status answer at 2:15 p.m. the same day
- **Then** the recorded time to status answer is 15 minutes

**AC-22.4 (must not, proposed): a clarification is not a status answer** (Q24)
- **Given** a status inquiry that received a clarification, which the customer
  never answered
- **When** the pilot results are reported
- **Then** the inquiry has a time to first reply but no time to status answer,
  and is included in the count of inquiries without one

**AC-23.1 (proposed): the share needing a clarification is reported** (Q24)
- **Given** 10 status inquiries, of which 3 were sent a clarification
- **When** the pilot results are reported
- **Then** the share that needed a clarification is 30%

**AC-23.2 (must not, proposed): an unsent clarification draft is not counted**
(Q24)
- **Given** a clarification draft that a rep discards, sending a status answer
  instead
- **When** the share that needed a clarification is calculated
- **Then** that inquiry is not counted as needing one

**AC-24.1 (proposed): emails about several shipments are counted** (Q19)
- **Given** one email asking for the status of three different loads
- **When** the assistant leaves it for a rep
- **Then** the count of emails left because they ask about several shipments
  goes up by one

**AC-24.2 (must not, proposed): other reasons are not counted** (Q19)
- **Given** an email about one shipment that is left for a rep because it also
  disputes an invoice
- **When** the assistant leaves it for a rep
- **Then** the count of emails left because they ask about several shipments
  does not change

### 4.6 Leave a status inquiry for a rep

**AC-18.1 (must not, proposed): several shipments get no draft** (Q19)
- **Given** an email asking for the status of two PRO numbers that belong to
  different loads
- **When** the assistant processes it
- **Then** the email is left for a rep

**AC-18.2 (proposed): two identifiers for one load still get a draft** (Q19)
- **Given** a status inquiry quoting a PO number and a PRO number that both
  match the same load
- **When** the assistant processes it
- **Then** it drafts a reply about that load

**AC-19.1 (must not, proposed): a mixed email gets no draft** (Q18)
- **Given** an email that asks for a shipment's ETA and disputes an invoice
- **When** the assistant processes it
- **Then** the email is left for a rep

**AC-20.1 (proposed): slightly stale data is used with its older time** (Q21)
- **Given** a replica that has missed a refresh but is within the staleness
  limit, and a matching load last updated in the TMS at 10:40 a.m. Central today
- **When** the assistant drafts the reply at 1:11 p.m.
- **Then** the draft says "as of 10:40 a.m. CT"

**AC-20.2 (must not, proposed): data past the limit is not used** (Q21)
- **Given** a status inquiry with an identifier, and a replica whose last refresh
  is older than the staleness limit
- **When** the assistant processes the email
- **Then** the email is left for a rep

**AC-20.3 (must not, proposed): no draft when the replica is unavailable** (Q21)
- **Given** a status inquiry with an identifier, and a replica that cannot be
  reached
- **When** the assistant processes the email
- **Then** the email is left for a rep

**AC-21.1 (must not, proposed): an unknown sender gets no draft** (Q25)
- **Given** a status inquiry quoting a valid PRO number, from a sender who cannot
  be tied to a customer account
- **When** the assistant processes it
- **Then** the email is left for a rep

### 4.7 Non-functional

**AC-N1.1 (must not): email content does not leave Canada**
- **Given** the list of every service that processes or stores email content or
  drafts, including the model
- **When** the processing and storage location of each is checked
- **Then** every location is in Canada

**AC-N2.1 (must not): the production TMS is not contacted**
- **Given** the assistant is running with its pilot configuration
- **When** it looks up a load
- **Then** it connects to the replica and makes no connection to the production
  TMS

**AC-N3.1 (must not): the assistant has no unneeded mailbox permissions**
- **Given** the mailbox permissions granted to the assistant
- **When** each is compared with the functional requirements
- **Then** every permission is needed by at least one of them

**AC-N4.1 (must not, proposed): non-status content is not kept** (Q11)
- **Given** an email classified as non-status
- **When** processing has finished
- **Then** the assistant's storage and logs hold only its message ID,
  classification and processing time

**AC-N4.2 (must not, proposed): draft text is not kept after comparison** (Q26)
- **Given** a draft that has been compared with the sent email
- **When** the results have been recorded
- **Then** the assistant's storage and logs hold the results but not the text of
  the customer's email, the draft or the sent email

**AC-N5.1 (proposed): drafting time is recorded** (Q23)
- **Given** a status inquiry for which the assistant writes a draft
- **When** the draft is marked as ready for review
- **Then** the time from the email's arrival to that moment is recorded

## 5. Non-functional requirements

- **NFR-1 Data residency.** Email content, including drafts, is processed and
  stored only in Canada. This includes processing by the model.
- **NFR-2 Security: TMS access.** The assistant reads the replica only. It makes
  no connection to the production TMS.
- **NFR-3 Security: mailbox access.** The assistant can read the whole shared
  mailbox, but holds only the permissions the functional requirements need.
  Excluding permission to send only if the integration route (Q8) allows it is
  proposed, to confirm (Q29).
- **NFR-4 Security: data kept.** The assistant keeps only what it needs to
  classify email and measure the pilot. What that covers is proposed, to confirm
  (Q11, Q26).
- **NFR-5 Performance.** The assistant supports a first reply to status
  inquiries in under 1 hour during staffed hours. That hour also includes the
  rep's review, and no target is agreed for the assistant's share (Q23). The
  intent sets the target on first reply; Dana decides whether time to first reply
  or time to status answer is the headline metric (Q24).

## 6. Traceability

"Intent" gives the section of [intent.md](intent.md) each requirement comes
from. Requirements marked * rest wholly or partly on a proposed default; for
these, the intent section is the one the default supports.

| Requirement | Intent | Acceptance criteria | Blocking questions | Non-blocking questions |
| --- | --- | --- | --- | --- |
| FR-1 | 2, 5 | AC-1.1, 1.2 | Q3, Q8, Q12, Q22 | Q1, Q7 |
| FR-2 | 2, 6 | AC-2.1, 2.2 | Q8 | |
| FR-3 | 2 | AC-3.1 to 3.3 | Q2, Q13 | Q1 |
| FR-4* | 2 | AC-4.1 to 4.4 | Q13, Q14 | Q17 |
| FR-5 | 2 | AC-5.1 to 5.3 | | Q1 |
| FR-6 | 2, 7 | AC-6.1 | | Q15 |
| FR-7 | 2, 4 | AC-7.1 | Q2, Q3, Q22 | |
| FR-8* | 4 | AC-8.1 to 8.3 | Q2 | Q16 |
| FR-9* | 5 | AC-9.1 to 9.3 | | Q20 |
| FR-10 | 5 | AC-10.1 | | |
| FR-11 | 2, 5 | AC-11.1, 11.2 | Q8, Q22 | |
| FR-12 | 2, 3 | AC-12.1 | Q8 | |
| FR-13 | 2, 5, 6 | AC-13.1, 13.2 | | |
| FR-14* | 6 | AC-14.1 to 14.4 | Q8 | Q4, Q24, Q28 |
| FR-15* | 6 | AC-15.1, 15.2 | Q10 | Q9 |
| FR-16 | 6 | AC-16.1, 16.2 | Q10 | Q9 |
| FR-17 | 6 | AC-17.1, 17.2 | Q8 | |
| FR-22* | 6 | AC-22.1 to 22.4 | Q8, Q13, Q14 | Q4, Q24 |
| FR-23* | 6 | AC-23.1, 23.2 | Q8 | Q24 |
| FR-24* | 2 | AC-24.1, 24.2 | | Q19 |
| FR-18* | 2 | AC-18.1, 18.2 | | Q19, Q27 |
| FR-19* | 2, 5 | AC-19.1 | | Q18, Q27 |
| FR-20* | 4, 5 | AC-20.1 to 20.3 | Q2 | Q21, Q27 |
| FR-21* | 2 | AC-21.1 | Q14 | Q25, Q27 |
| NFR-1 | 5 | AC-N1.1 | Q3 | |
| NFR-2 | 4, 5 | AC-N2.1 | Q2 | |
| NFR-3* | 5 | AC-N3.1 | Q8, Q12 | Q29 |
| NFR-4* | 5 | AC-N4.1, N4.2 | | Q11, Q26 |
| NFR-5* | 6 | AC-N5.1 | | Q23, Q24 |

## 7. Open questions

Q1-Q15 keep their numbers from the intent. Q16-Q29 are new, and their owners are
suggestions.

### 7.1 Blocking

These have no safe default. "Needed before" says what cannot go ahead without
an answer.

| # | Question | Why there is no default | Needed before | Owner |
| --- | --- | --- | --- | --- |
| 2 | What are the replica's schema, refresh and reliability, and how do we access it? | Every lookup depends on it | `plan.md` | Raj |
| 3 | Where is the model hosted, and where is data processed, given Canadian residency? | Contracts limit the choice | `plan.md` | Raj |
| 6 | Which reps take part, for how long, and from what date? | Only the client can decide | Pilot start | Dana, Marisol |
| 8 | Which Outlook integration route (API or MCP) do we use, and what permissions does it need? | It decides how drafts, the marker and the thumbs-down work | `plan.md` | Raj |
| 10 | Can drafts be matched to the emails reps actually send? | Without this, edit rate and ETA corrections cannot be measured automatically | Building FR-15 and FR-16 | Raj |
| 12 | Does counsel need to approve the assistant reading billing and claims email? | The assistant must read every email to classify it | Any access to the real mailbox | Dana, counsel |
| 13 | Is the customer PO number in the replica, and is it unique within each account? | Most customers quote their own PO | `plan.md` | Raj |
| 14 | How do we tie a sender's email address to a customer account in the TMS? | All matching is limited to the sender's account | `plan.md` | Raj, Marisol |
| 22 | The mailbox is shared, but only a few reps are in the pilot. Which emails get drafts, and who sees them? | Drafting for every inquiry would put drafts in front of reps outside the pilot | `plan.md` | Dana, Marisol |

### 7.2 Non-blocking

Work can go ahead on these defaults. Every default is **proposed, to confirm**.

| # | Question | Default (proposed, to confirm) | Owner |
| --- | --- | --- | --- |
| 1 | Is a clarification draft the right response to a missing or ambiguous identifier? Can we get 10-20 real anonymised sample emails? | Use clarification drafts, as the intent describes. Build with invented emails, and test on the real samples before the pilot starts. | Dana, Marisol |
| 4 | Does the 1-hour clock run only during staffed hours, and which days are staffed? Can we get a mailbox export for the baseline? | Count staffed hours only, with staffed days as a setting to fill in before the pilot starts. Without an export, describe the baseline as "next business day, as reported by Dana", not as a measurement. | Dana, Raj |
| 5 | What are the secondary metrics and targets for overtime, follow-ups and customer satisfaction? | Build nothing for these. Report only the measures in section 3.5. | Dana, Greg |
| 7 | Is Marisol's hand-counted email mix (60% status or ETA) right? | Call it an unconfirmed estimate wherever it is quoted. No requirement depends on it. | Marisol |
| 9 | What counts as a "material" edit? What are the target rates, and what ETA correction rate would justify adding Samsara? | Count any text change as an edit and record its size, so a threshold can be applied later. Report rates without a pass or fail. | Dana, Marisol |
| 11 | What may be kept from non-status emails, where, and for how long? | Keep only the message ID, classification and processing time. Store them in Canada and delete them when the pilot ends. | Raj, counsel |
| 15 | Should matching from free-text descriptions be added after the pilot? | Leave it out of the pilot. | Dana |
| 16 | Does "last updated" mean the replica's refresh or the load's own last TMS update? | Use the load's own last TMS update, and add the date if it is not today. If the replica does not hold that time, this becomes blocking. | Raj, Marisol |
| 17 | If a PRO or BOL belongs to a different customer than the sender, may the draft share its status? | No. Treat PRO and BOL like PO, and match only within the sender's account. | Dana, Raj |
| 18 | What happens when an email mixes a status question with a billing dispute, claim or other request? | Do not draft. Leave it for a rep. | Marisol, counsel |
| 19 | What happens when one email asks about several shipments? | Do not draft. Leave it for a rep. Count these emails during the pilot, as evidence for whether to handle them afterwards. | Marisol |
| 20 | What should a draft say if an undelivered load has no ETA, or its ETA has passed? | Give the status and say no current ETA is available. | Marisol |
| 21 | What happens if the replica is stale or unavailable, and what is the staleness limit? | Within the limit, draft with the older "as of" time. Past the limit, or if the replica is unavailable, do not draft; leave the email for a rep. Measure staleness from the replica's last refresh. The limit must be set before the pilot starts. | Raj, Marisol |
| 23 | How soon after an email arrives must its draft be ready? | Record the time for every draft, and set no target until one is agreed. | Dana, Marisol |
| 24 | Does a clarification count as the first reply, and which response-time measure is the headline metric? | Track two measures separately: time to first reply, where a clarification counts; and time to status answer, measured from when the customer has supplied a usable identifier. Also track the share of status inquiries that needed a clarification. Dana decides which measure is the headline before pilot reporting. | Dana |
| 25 | What happens if the sender cannot be tied to a customer account? | Do not draft. Leave it for a rep. | Marisol, Raj |
| 26 | How long may the text of status emails and drafts be kept to measure the pilot? | Delete the assistant's copies once the draft has been compared with the sent email. Keep only the results. | Raj, counsel |
| 27 | Should skipped status emails get a visible "needs rep" marker? | No marker. Risk: reps may miss skipped emails, which still count toward time to first reply. | Marisol |
| 28 | Does time to first reply cover every status inquiry, or only those with a draft? | Cover every status inquiry, including those left for a rep. | Dana |
| 29 | Must the assistant have no permission to send email, even if that rules out an integration route? | Exclude the permission if the route allows it. If it does not, the assistant still never sends (FR-13). | Raj |
