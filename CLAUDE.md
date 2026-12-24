# WeSchool — working notes for Claude

**Read this first.** Then `docs/PRD.md`, `docs/DECISIONS.md`, `docs/TASKS.md`. Take the first
unblocked task.

## What this is

School and coaching operations run over WhatsApp. A teacher marks attendance at 4:00; by 4:12
the parent of every absent child has been asked to confirm, in their own language. No app for
parents to install.

## State

**No code.** T0 is approvals and a pilot school, and it takes real calendar time. Start it on
day one and build T1 while it is pending — but do not pretend T1 is shippable without T0.

## What this product is actually about

A child leaves home for class and never arrives. The parent assumes they are in class, the
teacher assumes they were kept home, and nobody confirms until the day ends.

Everything else in WeSchool — homework, notices, fees, marks — is the same principle: the
school already has the information and the parent gets it late or not at all.

## The rule that matters most

**Bias to escalation. Never guess.**

When a parent replies "theek hai" and the system cannot tell whether that means on leave or
acknowledged, the answer is `UNCLEAR` and a human gets a task. The worst thing this product
can do is file a missing child as "on leave" because a classifier was confident and wrong.

- `UNCLEAR` is a first-class outcome, not a failure to hide.
- Low confidence resolves to `UNCLEAR`.
- **Silence never means consent.** No reply escalates; it does not close.

If you find yourself making the classifier more decisive to improve a metric, stop.

## Children's data

Treat accordingly, and more carefully than the spec's letter requires.

- Minimum fields only: child name, class, section, roll, guardian name and number. No address,
  no photo, no medical data in v1.
- Marks, fees and attendance go to that child's guardians only. Never a class-wide message
  containing one child's data.
- Every outbound message names the child and the class — a parent with three children at the
  school must never guess which one a message is about.
- Staff access is logged: who viewed which child's record, and when.
- Free-text parent replies go to a model for classification. The school must disclose this.

## Multi-tenancy from the first commit

Every row carries a school id and row-level security enforces it. Retrofitting tenancy is a
rewrite. The first migration has it. No exceptions, not even for a single-school pilot.

## Things to refuse

- Sending a child's marks or fees to anyone but that child's registered guardians.
- Any automated message outside quiet hours, except an absence confirmation in school hours.
- Treating an opt-out as applying to safety messages, or ignoring it for marketing ones.
- Making silence resolve to anything.

## How WEFIK builds

This section is the same in every WEFIK product repository. It is the house standard, set by
`wekids`, which is the most mature product in the organisation.

### Stack
- **Front end**: Vite + TypeScript, shipped as an installable PWA.
- **Services**: Node 20+, TypeScript, ES modules.
- **Database**: Postgres (Supabase) where one is needed; row-level security for tenancy.
- **Hosting**: Cloudflare Workers, Pages and R2.
- **Tests**: Vitest for units, Playwright for end-to-end.
- **TypeScript**: `strict`, plus `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.
  Do not weaken these to make code compile. Fix the code.

### Conventions
- Named exports. No default exports.
- `type` over `interface` for unions and aliases; `interface` for object shapes that get
  implemented.
- No `any`, and no `as` cast that discards a real type error. If a cast is unavoidable,
  comment why on the line above.
- Comments explain *why*, never *what*. Code that needs a comment to say what it does should
  be renamed instead.
- A function that cannot do its job returns a typed failure or throws. It does not return a
  plausible-looking default. **Silent fallbacks are the house's least favourite bug.**

### Definition of done
A task is done when all of these hold. Not before.
1. `npm run typecheck` passes with no errors.
2. `npm test` passes, and the new behaviour has tests that would fail without the change.
3. Edge cases and failure paths are tested, not just the happy path.
4. No `TODO` left in code you wrote. Either do it or put it in `docs/TASKS.md`.
5. The README or docs are updated where the change makes them wrong.
6. You have actually run it, not only tested it.

### Honesty rules — these are not negotiable
- **Never report work as complete when it is not.** If tests fail, say so and show the output.
- **Never fabricate a result.** If something could not be verified, say it was not verified.
- **Never mock a result to make a test pass.** A test that asserts a stub is a test that
  asserts nothing.
- If a check cannot run, report it as inconclusive. "Could not tell" and "it is fine" are
  different answers and conflating them makes the product lie.
- If you disagree with a decision in `docs/DECISIONS.md`, say so and argue it. Do not
  silently build it the other way.

### Which skills to use
Invoke these rather than improvising. If one applies, it is not optional.

| When | Skill |
|---|---|
| Before planning any feature | `superpowers:brainstorming`, then `superpowers:writing-plans` |
| Working through an approved plan | `superpowers:executing-plans` |
| Writing any new logic | `superpowers:test-driven-development` |
| A bug whose cause is not obvious | `superpowers:systematic-debugging` |
| Before claiming anything is finished | `superpowers:verification-before-completion` |
| Anything a user will see | `ui-consistency:finding-patterns` → `planning` → `implementing` → `verifying` |
| Reviewing your own diff | `code-review` |
| Touching auth, payments or personal data | `security-review` |

Do not spawn subagents unless a task below says to. Work inline.

### Git
- Branch per task: `claude/<short-topic>`.
- Commit messages say what changed and why, in prose. No bullet-point dumps of file names.
- Do not push to `main` directly once the repository has real code.
- Do not commit `.env`, keys, certificates or credentials. Check before every commit.
