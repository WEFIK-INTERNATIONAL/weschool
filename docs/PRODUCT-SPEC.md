# WeSchool — Product specification

Status: draft for review. Nothing here is built.

## 1. Scope

### In scope
- Attendance marking (teacher) and absence confirmation (parent), with free-text reply parsing.
- Admission inquiry handling and lead capture on WhatsApp.
- Broadcast of homework, notices, exam schedules, worksheets, results and fee reminders.
- A school-side dashboard for roster, classes, staff approval and message history.

### Explicitly out of scope (v1)
- Timetable generation, payroll, library, transport routing, hostel.
- Fee *collection* and reconciliation. WeSchool sends a reminder with a payment link; the
  money moves through whatever the school already uses.
- Report-card generation and grade computation. WeSchool delivers marks that a teacher
  uploaded; it does not calculate them.
- A parent mobile app. The whole premise is that there isn't one.

### Deliberately rejected
The source material (Reel 3) proposes three separate Android apps — principal, teacher,
student. We reject that. Three apps means three store listings, three review cycles, three
update paths, and asks a parent to install software. One installable web app with three
*roles* gives the same capability at a fraction of the maintenance cost, and parents stay on
WhatsApp where they already are.

## 2. Roles

| Role | Access | Primary surface |
|---|---|---|
| Principal / director | Everything. Approves staff, sends school-wide notices, sees all reports. | Web dashboard |
| Teacher | Own classes only. Marks attendance, uploads homework, worksheets, marks. | Web app on phone |
| Office / front desk | Admission queue, call tasks, fee reminder status. | Web dashboard |
| Parent | Own children only. | WhatsApp |
| Student | Own record. Attendance, homework, notices. | Web app (optional, v2) |

A teacher sees their own classes and nothing else. A parent sees their own children and
nothing else. This is enforced at the data layer, not by hiding UI.

## 3. The attendance flow in detail

This is the core loop and it must be exactly right.

```
T+0      Teacher opens class, marks each child present / absent / late. Submits.
T+0      Attendance rows written. Absent rows queued for confirmation.
T+12m    For each still-absent child: WhatsApp template message to each registered guardian.
         "Aarav was not marked present in Class 6B today. Can you confirm?"
T+?      Guardian replies in free text, any language.
         Intent classified: ON_LEAVE | ARRIVING_LATE | DISPUTED | UNCLEAR
T+?      Record updated. Guardian gets a one-line confirmation of what was filed.
T+60m    No reply, or UNCLEAR: task created for the front desk with the number to call.
T+EOD    Daily digest to the principal: confirmed leave, late, unexplained, unreachable.
```

### Why twelve minutes
Long enough that a child who is simply late has arrived and the teacher has corrected the
mark — so the parent is not alarmed for nothing. Short enough to matter. Configurable per
school, 5–30 minutes, default 12.

### Reply parsing rules
- Classify intent, never keywords. "nahi aa raha", "won't be coming", "ghar pe hai" all mean
  the same thing and no keyword list survives contact with real parents.
- Hindi, Hinglish, English at minimum. The school sets its languages.
- `UNCLEAR` is a first-class outcome, not a failure to hide. An unparseable reply escalates
  to a human immediately. **A guess that files a missing child as "on leave" is the worst
  thing this product can do** — the system is biased to escalate.
- Never infer from silence. Silence escalates.

### Correction path
A teacher who mis-marks must be able to fix it, and fixing it before T+12m must cancel the
message. After the message has gone, the correction sends a follow-up — a parent who was
told their child is absent must be told it was an error.

## 4. Message policy

- Every outbound message names the child and the class. A parent with three children at the
  school must never have to guess which one a message is about.
- Marks, fees and attendance go to that child's guardians only. No class-wide anything that
  contains one child's data.
- Quiet hours. No automated message before 07:00 or after 21:00 local, except an absence
  confirmation inside school hours.
- Every broadcast is rate-limited and logged with who sent it. A principal sending to 2,000
  parents is a consequential act and is treated as one.
- An opt-out is honoured for marketing-shaped messages (events, admissions) and refused for
  safety-shaped ones (absence, fee due). The distinction is recorded per template.

## 5. Data and privacy

Children's data. Treat accordingly.

- Minimum viable fields: child name, class, section, roll, guardian name and number. No
  address, no photo, no medical data in v1.
- Guardian phone numbers are the identifier and are never shown to other parents.
- Message bodies are retained 90 days for dispute resolution, then reduced to metadata.
- A school can export and delete its whole dataset. Deletion is real deletion.
- Free-text parent replies go to a model for classification. The school must disclose this.
  Replies are not used to train anything.
- Staff access is logged. Who looked at which child's record, and when.

## 6. Pricing

Source material (Reel 5) suggests ₹25,000–50,000 per school as a build fee. Reel 12 is more
honest about the ceiling for this category: a single institution pays ₹2,000–4,000 a month
for a tool like this, and the business is 50 of them, not one.

Proposed: a setup fee in the ₹15,000–25,000 range covering roster import, number
verification and staff training, then per-student-per-month with a floor. Validate against
three real schools before committing to a number. **Do not price from the reel.**

## 7. Success criteria for v1

- Median time from attendance submission to parent notification: under 15 minutes.
- Share of parent replies auto-classified without human touch: above 80%.
- Misclassification of an unexplained absence as explained: zero tolerance; every instance
  is an incident with a written post-mortem.
- A teacher marks a class of 40 in under 60 seconds.
