# WeSchool — decision record

---

## ADR-0001 — One role-based web app, not three Android apps
**Status:** accepted.

The source concept proposes separate principal, teacher and student Android apps. Three store
listings, three review cycles, three update paths, and it asks parents to install software.

One installable web app with three roles gives the same capability at a fraction of the
maintenance cost, and parents stay on WhatsApp where they already are.

---

## ADR-0002 — Parents are on WhatsApp and install nothing
**Status:** accepted.

Every parent portal a school has tried has failed on adoption. The channel is the product.

**Consequence:** WhatsApp platform constraints shape the design rather than being worked
around. See ADR-0005.

---

## ADR-0003 — Bias to escalation; the classifier may fail
**Status:** accepted. **The most important decision in this product.**

Reply intent is constrained to four values and one is `UNCLEAR`. Low confidence resolves to
`UNCLEAR`, which routes to a human. There is no path where model uncertainty becomes a
confident record.

Silence escalates. It never resolves.

Filing a missing child as "on leave" because a classifier guessed is the worst outcome this
product can produce, and it is worse than any amount of manual follow-up.

**Consequence:** do not tune the classifier towards decisiveness to improve an
auto-classification metric. The metric is subordinate to this rule.

---

## ADR-0004 — The scheduler is the product
**Status:** accepted.

If the T+12m job does not fire, WeSchool silently stops working and looks fine. This is the
highest-risk component in the system.

- Jobs persisted before scheduling, never held in process memory.
- Every job idempotent with a dedupe key.
- A heartbeat asserts the scheduler ran recently and pages someone if not.
- Daily reconciliation compares absences recorded against confirmations attempted; a mismatch
  is an alert, not a log line.

---

## ADR-0005 — WhatsApp constraints are facts, not preferences
**Status:** accepted.

- Outside a 24-hour window opened by the user's own message, only an approved **template** may
  be sent. Absence alerts are templates, pre-approved, in every language the school uses.
  Approval takes days and can be rejected.
- A parent's reply opens a 24-hour window where free-form replies are allowed. The confirmation
  back to the parent lives in that window.
- Templates are billed per conversation. Cost scales with absences, which scales with school
  size. Model this before pricing.
- Numbers are rate-limited and quality-rated. Parents marking messages as spam degrades the
  number for every school on it.

**Consequence:** the message policy in the PRD protects the number as much as the parent.

---

## ADR-0006 — Multi-tenancy from the first migration
**Status:** accepted.

Every row carries a school id; row-level security enforces it. Retrofitting tenancy is a
rewrite, so it is not deferred — not even for a single-school pilot.

---

## ADR-0007 — WeSchool does not collect fees
**Status:** accepted.

It sends a reminder with a payment link pointing at whatever the school already uses. Handling
school fees means holding money in trust for minors' education, which is a different business
with different licensing.

---

## ADR-0008 — WeSchool and WeKids share nothing but a brand
**Status:** accepted, recorded because the names invite the assumption.

WeKids is a children's learning app for ages 3–9. WeSchool is school administration. No shared
code, no shared data, no shared account model.
