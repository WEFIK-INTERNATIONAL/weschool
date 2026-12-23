# WeSchool

**School and coaching operations, run from WhatsApp — the app every parent already has.**

WeSchool closes the gap between what a school knows and what a parent knows. A teacher marks
attendance at 4:00. By 4:12 the parent of every absent child has been asked to confirm, in
their own language, on WhatsApp. No app to install, no portal to log into, no password to
forget.

WeSchool is a WEFIK product.

## The problem it was built for

A child leaves home for class and never arrives. The parent assumes they are in class. The
teacher assumes they were kept home. Nobody confirms, and the gap only closes when the day
ends — often two hours later.

That gap is the product. Everything else in WeSchool is built around the same principle:
**the school already has the information; the parent gets it late or not at all.**

| What the school knows | When the parent finds out today | With WeSchool |
|---|---|---|
| Child absent from class | After class ends | ~12 minutes |
| Homework set | When the child remembers | Same evening |
| Exam in a week | From a notice that may not travel | On a schedule, with syllabus |
| Marks uploaded | At the parent-teacher meeting | Subject-wise, on upload |
| Fees overdue | A reminder letter, eventually | A scheduled nudge |

## What's in it

### Attendance confirmation

The teacher marks present, absent or late from a phone — class selected once, then one tap
per child. Twelve minutes later, every absent child's parent gets a WhatsApp message naming
the child and the class. The parent replies in their own words — "bimar hai", "15 minute late
aayega", "he is with me" — and WeSchool reads the intent, not a keyword, and files it as a
leave, a late arrival or an unexplained absence. If no reply comes within the window, the
front desk gets a task to call.

**The honest framing:** not every absence is a child in danger. Most are a cold, a family
trip, a late bus. The value is not catching truants — it is that the parent is told in
minutes rather than hours, and that the register reconciles itself without anyone retyping it.

### Admission inquiries

A parent messages the school's number asking about fees, transport, timings or facilities.
WeSchool answers from the school's own published information, collects the child's details
and class if the parent is interested, sends the admission form, and notifies the admissions
desk with everything already filled in. Questions it cannot answer from the school's own
material are handed to a human rather than guessed at.

### Daily communication

Homework, notices, holidays, PTM schedules, event updates, worksheets and exam sheets —
uploaded once by a teacher, delivered to the right class's parents. Exam reminders go out on
a schedule with the date, subject and syllabus. When results are uploaded, each parent
receives their own child's subject-wise marks, and nobody else's.

### Fees

Scheduled reminders before and after a due date, with the amount and the payment link. A
parent who has paid stops receiving them.

## Who it is for

Private schools and coaching institutes of roughly 100–2,000 students, where the office runs
on a register, a diary and a staff member who answers the phone. Not for institutions that
already run a full ERP — WeSchool is deliberately narrower than that, and sits alongside one
where it must.

## Status

**Planning.** No code yet. See [`docs/ROADMAP.md`](docs/ROADMAP.md) for build order and
[`docs/PRODUCT-SPEC.md`](docs/PRODUCT-SPEC.md) for the full specification.

The two external dependencies that gate everything are WhatsApp Business API approval and a
verified sender number. Both take real calendar time and neither can be rushed by writing
code faster. See the roadmap.

## Related WEFIK products

WeSchool is school *administration*. [WeKids](https://github.com/WEFIK-INTERNATIONAL/wekids)
is a children's *learning* app for ages 3–9. They share a brand and nothing else — no code,
no data, no account model.
