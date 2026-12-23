# WeSchool — Architecture

Draft. Matches the WEFIK stack already proven in `wekids` where it sensibly can.

## Shape

```
  Parent (WhatsApp)                 Teacher / office (browser)
         │                                     │
         │ WhatsApp Cloud API                  │ HTTPS
         ▼                                     ▼
  ┌──────────────┐                    ┌──────────────────┐
  │   webhook    │                    │   WeSchool app   │
  │   worker     │                    │  (installable    │
  └──────┬───────┘                    │   web app, PWA)  │
         │                            └────────┬─────────┘
         │                                     │
         └──────────────┬──────────────────────┘
                        ▼
              ┌───────────────────┐
              │  API + scheduler  │
              └─────────┬─────────┘
                        │
         ┌──────────────┼──────────────┐
         ▼              ▼              ▼
    ┌─────────┐   ┌──────────┐   ┌──────────┐
    │ Postgres│   │  queue   │   │  object  │
    │         │   │ (delayed │   │  store   │
    │         │   │   jobs)  │   │ (sheets) │
    └─────────┘   └──────────┘   └──────────┘
```

## Stack

| Layer | Choice | Why |
|---|---|---|
| Front end | Vite + TypeScript, installable PWA | Same as `wekids`. One app, three roles. Works on a cheap Android phone on a weak signal. |
| API | Node 20+, TypeScript | Shared language with the front end and with `wekids` tooling. |
| Database | Postgres (Supabase) | Row-level security maps directly onto "a teacher sees their own classes". |
| Delayed jobs | Durable queue with scheduled delivery | The T+12m and T+60m steps are the product. They cannot be a `setTimeout`. |
| Messaging | WhatsApp Cloud API | The only sanctioned path. See constraints below. |
| Intent classification | Claude | Free-text multilingual replies. Few-shot, with `UNCLEAR` as an explicit allowed output. |
| Hosting | Cloudflare Workers + Pages | Same as `wekids` (`wrangler.jsonc` already in that repo). |
| Tests | Playwright e2e + unit | Same as `wekids`. |

## The parts that actually need care

### 1. The scheduler is the product
If the T+12m job does not fire, WeSchool silently stops working and looks fine. This is the
single highest-risk component.

- Jobs are persisted before they are scheduled, never held in process memory.
- Every scheduled job is idempotent and carries a dedupe key, so a retry cannot send a parent
  the same alarming message twice.
- A heartbeat asserts that the scheduler ran in the last N minutes, and pages someone if not.
- A daily reconciliation compares absences recorded against confirmations attempted. A
  mismatch is an alert, not a log line.

### 2. WhatsApp constraints shape the design
These are platform facts, not preferences:

- Outside a 24-hour window opened by the *user's* message, a business may only send an
  approved **template**. Absence alerts are therefore templates, approved in advance, in
  every language the school uses. Template approval takes days and can be rejected.
- A parent's free-text reply opens a 24-hour window in which free-form replies are allowed.
  The confirmation message back to the parent lives in that window.
- Template messages are billed per conversation. Cost scales with absences, which scales with
  school size. Model this before pricing.
- Numbers get rate-limited, and quality ratings drop if parents mark messages as spam. The
  message policy in the spec exists to protect the number as much as the parent.

### 3. Multi-tenancy from the first commit
Every row carries a school id. Row-level security enforces it. Retrofitting tenancy is a
rewrite, so it is not deferred — the first migration has it.

### 4. The classifier must be allowed to fail
The model output is constrained to four values and one of them is `UNCLEAR`. Low confidence
resolves to `UNCLEAR`, which routes to a human. There is no path where the model's
uncertainty becomes a confident record.

## Repository layout (planned)

```
app/            Vite PWA — teacher, office, principal roles
api/            Node API, webhook handlers, scheduler
packages/
  intent/       Reply classification, prompts, fixtures
  messaging/    WhatsApp templates and send logic
  db/           Schema, migrations, RLS policies
tests/          Playwright e2e
docs/
brand/
```

## Open questions

1. WhatsApp Business API via Meta direct, or through a BSP? Direct is cheaper per message
   and slower to onboard. **Blocking decision — affects the first sprint.**
2. Supabase-hosted Postgres or self-managed? Leaning Supabase for RLS plus auth.
3. Does the student role justify its own surface in v1, or does it wait for v2?
4. Roster import: schools will arrive with Excel in inconsistent shapes. How much importer
   tolerance is worth building before a human is simply faster?
