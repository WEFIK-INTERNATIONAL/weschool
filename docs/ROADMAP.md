# WeSchool — Roadmap

## Before any code: unblock the dependencies

These take calendar time and nothing ships without them. Start on day one.

- [ ] Meta Business verification for WEFIK.
- [ ] WhatsApp Business API access, direct or via a BSP (decision open — see architecture).
- [ ] A verified sender number. Not a number anyone uses personally.
- [ ] Submit the first message templates for approval, in English and Hindi. Approval is
      not guaranteed; budget for a rejection and a resubmission.
- [ ] One pilot school that has agreed in writing to be the first, including consent to
      contact its parents.

The last item is the one most likely to be skipped and the one most likely to sink the
product. A school automation tool with no school is a demo.

## Milestone 1 — The attendance loop, one class, one school

The narrowest thing that delivers the actual promise.

- [ ] Schema, migrations, row-level security, school/class/child/guardian model.
- [ ] Teacher marks a class from a phone. 40 children in under a minute.
- [ ] Persisted delayed job fires at T+12m.
- [ ] Template message to guardians of absent children.
- [ ] Inbound webhook receives replies.
- [ ] Intent classification with `UNCLEAR` escalation.
- [ ] Record updates, parent gets a confirmation of what was filed.
- [ ] Teacher correction cancels a pending message, or sends an erratum if already sent.
- [ ] Front-desk task list for no-reply and unclear cases.
- [ ] Scheduler heartbeat and daily reconciliation alert.

**Exit:** one real class in one real school runs on it for two weeks with no missed
notification and no misfiled absence.

## Milestone 2 — A whole school

- [ ] Staff approval by the principal, roles, per-teacher class assignment.
- [ ] Roster import from spreadsheet, with a review step before anything is created.
- [ ] Principal dashboard: daily attendance, confirmation rates, unreachable guardians.
- [ ] School-wide and class-wide notices, with rate limiting and an audit trail.
- [ ] Quiet hours, language selection, configurable delay window.
- [ ] End-of-day digest to the principal.

**Exit:** the pilot school runs every class on it and the paper register is redundant.

## Milestone 3 — The rest of the communication surface

- [ ] Homework upload and delivery.
- [ ] Exam schedule reminders with syllabus.
- [ ] Worksheet and exam-sheet distribution.
- [ ] Results: per-child, subject-wise, to that child's guardians only.
- [ ] Fee reminders with payment link; paid children stop receiving them.

## Milestone 4 — Admissions

- [ ] Inquiry handling from the school's own published material.
- [ ] Lead capture, admission form delivery, desk notification.
- [ ] Handoff to a human for anything not answerable from the school's material.

## Milestone 5 — Second school, and what breaks

The first school teaches you the product. The second teaches you the business.

- [ ] Onboarding without a WEFIK engineer in the room.
- [ ] Per-school template language management.
- [ ] Billing and per-message cost reporting.
- [ ] Student role, if Milestone 2 showed it was wanted.

## Not scheduled

Timetabling, payroll, transport, library, hostel, report-card computation, fee collection,
parent app. Each is a product. None is this product.
