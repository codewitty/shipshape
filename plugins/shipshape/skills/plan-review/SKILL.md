---
name: plan-review
description: Attack an implementation plan before the user reviews it, with two parallel fresh-context reviewers who try to break it (error injection, contradictions, loops, budgets, money lifecycle, mid-flow changes, stale ORM reads, external writes against rollback, field values per status, downstream screens), then triage, fix the plan and re-check the fixes. Use before handing a plan for sign-off, after each round of the user's review findings, or when someone says "plan review", "attack the plan" or "pre-review this plan". Not for code on a branch; that's review-lanes.
---

# Plan review

A reviewer asked to "review this plan" reads each rule, finds it coherent, and confirms
it. The bugs that reach the user's review are the ones a rule produces when something
fails at the wrong moment: a 429 between two calls, a second tab, an object loaded before
the lock. This skill gives fresh reviewers the methods that find those, and makes them
show their work.

Where it was developed, a checklist reviewer on a payments plan found none of the six
problems the user's next review round raised. The same plan text under this brief found
four outright and half of the other two, and the two misses were both cases where the
reviewer found the cause and stopped before tracing it to the money. That trace is now a
rule in the brief.

The prompts live in `${CLAUDE_PLUGIN_ROOT}/skills/plan-review/`: `attacker.md` and
`recheck.md`. You fill both from the repo's `.claude/workflow-profile.md` **Plan review**
section, read from the working tree, since a profile may never have been committed.

## When

- Before a plan goes to the user for sign-off, when it touches money, auth, tenant data,
  external writes, or anything with concurrent writers. A plan with none of those can
  skip it; say so.
- After each round of the user's own review findings, once the plan answers them, before
  handing it back.

## 1. Set up

- **`{{PLAN}}`**: the plan body only. Copy the plan to a scratch file outside the repo,
  cut at the first review log or response section, and pass that path. Reviewers who
  read earlier reviews anchor on them.
- **`{{REPO}}`**: a checkout of the repo the plan will change. Any checkout works,
  because the agents read only `{{REF}}`.
- **`{{REF}}`**: the code the plan will build on, usually `origin/<default>`. Fetch first.
- **`{{ACTORS}}`**: everything that can touch the same rows or provider objects while the
  plan's flow runs: background workers, webhooks, reconcilers, other routes and pages,
  admins, a second tab, with file paths, plus the request and database limits. Paste the
  content of the repo's Plan review section, leaving out the template's guidance text and
  any commented example, and add what's specific to this plan. With no profile
  section, search the repo for workers, webhooks and scheduled jobs and list them.
- **`{{ATTACKER}}`** (re-check only): the path to `attacker.md`.

## 2. Run two attackers

Spawn both in one message so they run in parallel, each a `general-purpose` agent with
`attacker.md` filled in:

| Attacker | `{{METHODS}}` |
|---|---|
| A | 1, 2, 3, 4, 5 |
| B | 6, 7, 8, 9, 10 |

One agent spread over all ten methods goes shallow. Fill `{{PLAN}}`, `{{REPO}}`,
`{{REF}}`, `{{ACTORS}}` and `{{METHODS}}`, write each filled prompt to a scratch file,
check `grep -c '{{'` is 0, and give the agent one line: read that file in full and follow
it.

Don't add the author's reasoning, the risks you already handled, or what you're unsure
about. Those steer the attacker toward confirming them.

## 3. Triage

When both are back, write every finding into the plan's own review section with a
disposition before changing the plan:

- **Verify against the code** before accepting. Read the cited lines at the ref. A finding
  that names a mechanism ("the lock returns the stale object", "the worker never
  re-reads the flag") gets confirmed by reading the code path, not taken on trust.
- **Both attackers, one finding.** Say so. It's the strongest signal.
- **Reject** with the reason when the evidence doesn't hold or the fix would reverse a
  decision the user made. Don't soften a rejected finding into a smaller change.
- **Pre-existing.** A real bug in code the plan doesn't change goes to the user as a
  decision: fix it separately, fold it in, or accept it. Don't widen the plan silently.
- **Decisions.** A finding whose fix needs a new table, a new money path or code the plan
  promised not to touch goes to the user.

## 4. Fix the plan

- **One source per rule.** When a fix touches a state machine or a set of conditions,
  put it in one decision table that the other sections cite by row id. Rules restated in
  several sections drift apart, and contradictions between them are the most common
  finding.
- **Search after every edit.** For each rule you changed, search the whole plan (other
  sections, risk table, locked decisions, tests, rollout, copy) for every place that
  states, depends on or tests it, and update them in the same round.
- **Tests per row.** When a decision table exists, the plan's testing section names one
  case per row.

## 5. Re-check

First regenerate the `{{PLAN}}` scratch copy from the edited plan, so the re-check reads
the fixed text. Then spawn one fresh agent with `recheck.md`, filling `{{PLAN}}`,
`{{REPO}}`, `{{REF}}`,
`{{ACTORS}}`, `{{ATTACKER}}` and `{{CHANGES}}`: each accepted finding in one line with the
change you made. It attacks the new text, which has had no review at all. Fix what it
finds and re-check again, up to three times. Without a `RE-CHECK CLEAN` line after three,
stop and tell the user what's still open.

Skip the re-check only when no finding was accepted.

## 6. Hand off

Tell the user what the attackers found, what you applied and rejected, any decision
waiting on them, and the re-check result. Their review is still the real one; this skill
exists so it spends its time on design, not on fallout.

## Calibrating the brief

When the user's review keeps finding what the attackers missed, backtest: run the
attackers on the plan version the user reviewed, and score them against that round's
findings. A miss that fits no method is a new method. A miss where the attacker found the
cause and rated it low means the final-outcome trace was skipped.
