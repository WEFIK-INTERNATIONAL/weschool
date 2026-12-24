# WeSchool — product requirements

Version 0.1. Owner: WEFIK. Status: planning, no code.

## 1. Problem

| What the school knows | When the parent finds out today | Target |
|---|---|---|
| Child absent from class | After class ends | ~12 minutes |
| Homework set | When the child remembers | Same evening |
| Exam in a week | A notice that may not travel | On a schedule, with syllabus |
| Marks uploaded | At the parent-teacher meeting | Subject-wise, on upload |
| Fees overdue | A letter, eventually | A scheduled reminder |

The school is not withholding any of this. It has no channel that reaches a parent reliably,
and every channel it has tried needed the parent to install or log into something.

## 2. Who it is for

Private schools and coaching institutes of roughly 100–2,000 students, where the office runs on
a register, a diary, and a staff member who answers the phone. Not for institutions already
running a full ERP — WeSchool is narrower than that by design and sits alongside one.

| User | Surface | Scope |
|---|---|---|
| Principal / director | Web dashboard | Everything |
| Teacher | Web app on a phone | Own classes only |
| Office / front desk | Web dashboard | Admission queue, call tasks, fee status |
| Parent | WhatsApp | Own children only |
| Student | Web app (v2) | Own record |

## 3. User stories with acceptance criteria

### S1 — Attendance confirmation *(the core loop)*
> As a parent, I want to know the same day if my child did not reach class.

```
T+0    Teacher marks the class. Absent rows queued.
T+12m  WhatsApp template to each guardian of each still-absent child.
T+?    Guardian replies in free text, any language.
       Intent: ON_LEAVE | ARRIVING_LATE | DISPUTED | UNCLEAR
T+?    Record updated. Guardian told what was filed.
T+60m  No reply or UNCLEAR: task for the front desk, with the number to call.
T+EOD  Digest to the principal.
```

- [ ] A teacher marks 40 children in under 60 seconds on a phone.
- [ ] The T+12m job fires from durable storage, never a timer in process memory.
- [ ] Messages are idempotent — a retry cannot send a parent the same alarming message twice.
- [ ] Replies classified in Hindi, Hinglish and English at minimum.
- [ ] `UNCLEAR` escalates to a human immediately.
- [ ] No reply escalates. Silence never resolves to anything.
- [ ] A teacher correcting a mark before T+12m cancels the message; after, sends an erratum.
- [ ] Each message names the child and the class.

**Exit:** one real class in one real school for two weeks, no missed notification, no misfiled
absence.

**Why twelve minutes:** long enough that a merely-late child has arrived and the mark is
corrected, so parents are not alarmed for nothing. Short enough to matter. Configurable 5–30,
default 12.

### S2 — Admission inquiries
> As a parent, I want my questions answered when I message the school.

- [ ] Answers fees, classes, facilities and process from the school's own published material.
- [ ] Anything not answerable from that material goes to a human. It is never guessed.
- [ ] Interested parents: details collected, form sent, admissions desk notified.

### S3 — Daily communication
- [ ] Homework uploaded by a teacher reaches that class's parents.
- [ ] Exam reminders on a schedule with date, subject, syllabus.
- [ ] Worksheets and exam sheets distributed to the right class.
- [ ] Notices, holidays, PTM schedules, events.
- [ ] Results: per child, subject-wise, to that child's guardians only.

### S4 — Fees
- [ ] Scheduled reminders before and after a due date, with amount and payment link.
- [ ] A parent who has paid stops receiving them.
- [ ] WeSchool does not collect money. The link points at what the school already uses.

### S5 — School administration
- [ ] Principal approves staff; teachers are assigned classes.
- [ ] Roster import from spreadsheet with a review step before anything is created.
- [ ] Dashboard: daily attendance, confirmation rates, unreachable guardians.
- [ ] Quiet hours, languages, delay window configurable per school.

## 4. Message policy

- Quiet hours: nothing automated before 07:00 or after 21:00 local, except absence
  confirmations inside school hours.
- Every broadcast is rate-limited and logged with who sent it. A principal messaging 2,000
  parents is a consequential act.
- Opt-out is honoured for marketing-shaped messages (events, admissions) and refused for
  safety-shaped ones (absence, fee due). Recorded per template.
- No class-wide message may contain an individual child's data.

## 5. Out of scope

Timetabling, payroll, library, transport routing, hostel, report-card computation, fee
collection, a parent mobile app.

## 6. Success measures

| Measure | Target |
|---|---|
| Attendance submission → parent notified | Median under 15 minutes |
| Replies auto-classified without human touch | Above 80% |
| Unexplained absence misfiled as explained | Zero tolerance. Every instance is an incident with a written post-mortem |
| Teacher marks a class of 40 | Under 60 seconds |

## 7. Pricing

Setup fee ₹15,000–25,000 covering roster import, number verification and training, then
per-student-per-month with a floor.

The source material suggests ₹25,000–50,000 per school. A more honest reading of this category
puts a single institution at ₹2,000–4,000 a month, with the business being fifty of them
rather than one. **Validate against three real schools before committing to a number. Do not
price from the reel.**

## 8. Open questions

1. WhatsApp Business API direct from Meta, or through a BSP? Direct is cheaper per message and
   slower to onboard. **Blocking the first sprint.**
2. Does the student role justify a surface in v1, or wait for v2?
3. Roster import: schools arrive with inconsistent Excel. How much importer tolerance before a
   human is simply faster?
