# WeSchool — task backlog

---

## T0 — Approvals and a pilot school
**Start on day one.** Nothing ships without these and none can be rushed by coding faster.

- [ ] Meta Business verification for WEFIK.
- [ ] WhatsApp Business API access — decide direct vs BSP (open question 1).
- [ ] A verified sender number. Not a number anyone uses personally.
- [ ] First message templates submitted in English and Hindi. Budget for a rejection and a
      resubmission; approval is not guaranteed.
- [ ] **One pilot school that has agreed in writing to be first, including consent to contact
      its parents.**

The last item is the one most likely to be skipped and most likely to sink the product. A
school automation tool with no school is a demo.

**Acceptance:** each item evidenced in writing in this repository.

---

## T1 — The attendance loop, one class, one school
**Depends on:** T0 for sending; the rest can be built in parallel.
**Size:** large. **Decisions:** ADR-0003, 0004, 0006.
**Skills:** `superpowers:writing-plans`, `superpowers:test-driven-development`.

- [ ] Schema, migrations, row-level security. School / class / child / guardian.
      **School id on every row from this migration.**
- [ ] Teacher marks a class from a phone: 40 children in under 60 seconds.
- [ ] Durable delayed job firing at T+12m. Persisted before scheduled.
- [ ] Idempotent send with a dedupe key.
- [ ] Template message to guardians of absent children, naming child and class.
- [ ] Inbound webhook receiving replies.
- [ ] Intent classification: `ON_LEAVE | ARRIVING_LATE | DISPUTED | UNCLEAR`.
- [ ] `UNCLEAR` and no-reply both escalate to a front-desk task.
- [ ] Record update, and a confirmation to the parent of what was filed.
- [ ] Teacher correction cancels a pending message, or sends an erratum if already sent.
- [ ] Scheduler heartbeat and daily reconciliation alert.

**Acceptance:** one real class in one real school for two weeks. No missed notification. No
misfiled absence.

**Test the failure paths, not just the happy path:** scheduler down, webhook duplicate
delivery, classifier low confidence, guardian number invalid, teacher corrects at T+11m59s.

---

## T2 — A whole school
**Depends on:** T1. **Size:** large. **Implements:** S5.

- [ ] Staff approval by the principal; roles; per-teacher class assignment.
- [ ] Roster import from spreadsheet, with a review step before anything is created.
- [ ] Principal dashboard: attendance, confirmation rates, unreachable guardians.
- [ ] School-wide and class-wide notices, rate-limited and audited.
- [ ] Quiet hours, languages, configurable delay window.
- [ ] End-of-day digest.

**Acceptance:** the pilot school runs every class on it and the paper register is redundant.

---

## T3 — The rest of the communication surface
**Depends on:** T2. **Size:** medium. **Implements:** S3, S4.

- [ ] Homework upload and delivery.
- [ ] Exam schedule reminders with syllabus.
- [ ] Worksheet and exam-sheet distribution.
- [ ] Results: per child, subject-wise, to that child's guardians only.
- [ ] Fee reminders with payment link; paid children stop receiving them.

**Verify explicitly:** no message carries another child's data. Test with a guardian who has
three children in three classes.

---

## T4 — Admissions
**Depends on:** T2. **Size:** medium. **Implements:** S2.

- [ ] Inquiry handling from the school's own published material.
- [ ] Anything not answerable from that material handed to a human, never guessed.
- [ ] Lead capture, form delivery, desk notification.

---

## T5 — The second school
**Depends on:** T3. **Size:** large.

The first school teaches you the product; the second teaches you the business.

- [ ] Onboarding without a WEFIK engineer in the room.
- [ ] Per-school template language management.
- [ ] Billing and per-message cost reporting.
- [ ] Student role, if T2 showed it was wanted.

---

## Never

Timetabling, payroll, transport, library, hostel, report-card computation, fee collection, a
parent app. Each is a product. None is this product.
