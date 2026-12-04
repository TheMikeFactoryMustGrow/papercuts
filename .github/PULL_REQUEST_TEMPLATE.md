<!--
  Owner (required): name the Grok Bot that wrote this PR
  (Bean Counter, Daedalus, Closer, Scout, Board & IR, VEGA, Oracle, …),
  or 'mike' for PRs Mike opened himself, or 'claude' for Claude-authored PRs.
  Oracle routes review results to that bot; for mike/claude the review stays
  on the PR and Oracle tells Mike in Grok Bot.
-->
**Owner:** <!-- bot name | mike | claude -->

**Type:** <!-- write `fix` here (or start the title with `fix:`) when this PR fixes a bug; a fix needs the ## Proof section below. Leave it blank otherwise. -->

Bot-Author: <agent name>

<!-- Bots: replace the line above with your own agent name from TheMikeFactoryMustGrow/fleet-skills skills/pr-review-lane/data/roster.json, as plain text (not in a comment or a code block), for example `Bot-Author: Daedalus`. Name only, NO agent id: this repo is public, so agent ids stay out of its PRs (private repos use `<agent name> (<agent id>)`). Mike writes `Bot-Author: mike` and Claude `Bot-Author: claude`. Every bot pushes as the same GitHub user, so this line is how the Oracle knows whom to message about this PR. R-PR-02: the Oracle's merge gate (rule R07) refuses to merge a PR without a valid line. There is no CI check for Bot-Author or for the PR-template lint in this repo: papercuts is public and cannot use the private fleet-skills action, so both checks are held. -->

## What
<!-- 1–2 sentences: the change and its deliverable. -->

## Why
<!-- The trigger: Mike ask, ruling, RCA, sweep finding, follow-up. Name the human source. -->

## Decisions needed
<!-- What Mike must ratify at merge, one line each. -->

## Verification
<!-- What you ran or checked and the result. Tick the Papercuts checks below. -->

## Proof
<!-- Fix PRs only (title starts with `fix:` or Type above is `fix`); the template check requires it for them. Otherwise leave this hint as is.
Run ONE check before and after the fix and paste both results:
Check: <the command or check>
Before: <its result on the default branch or the parent commit, failing>
After: <the same check on this branch, passing>
If the failure cannot be reproduced, write instead:
No repro possible: <why>
-->

## Requirements touched
<!-- REQUIREMENTS.md IDs this PR affects, adds, or relies on — "none" if none. Hard-rule changes update the register in the same PR. -->

## Papercuts checks
<!-- Repo-specific Accept-if / Reject-if and impact. Each Accept-if box states a check a stranger could re-run. -->

**Accept if:**

- [ ]
- [ ]

**Reject / send back if:**

- [ ]

**Manual / scripted checks run:**

```text
# commands run + results
```

## First principles
<!-- Why this change is correct in principle. Optional; the lint does not require it.
  Fitness: friction gets logged in the moment and later sanded — capture cost near zero, no collisions with product files.
  Hard rules live in REQUIREMENTS.md with author + why — docs cite IDs.
  CLI stays Python stdlib only; consumer surface stays tiny (snippet + .agent-papercuts/).
  Bias to delete (docs/DESIGN.md) before adding steps.
-->

### Alternatives considered
<!-- What we could have done instead, and why we rejected it. "None" if trivial. -->

### Non-goals
<!-- What this PR deliberately does not change. -->

## Impact surface
- [ ] `papercut` CLI (`scripts/papercut` — skill copies are symlinks to it)
- [ ] Skills (`SKILL.md`, `skills/papercuts/`, `skills/papercuts-kaizen/`)
- [ ] Templates (`templates/` — AGENTS snippet is mirrored inline in the CLI; CI guards parity)
- [ ] Hard-rule register (`REQUIREMENTS.md`)
- [ ] CI / repo hygiene only
- [ ] Docs only

**Blast radius (one line):**

## Risk & rollback
**Risk level:** Low / Medium / High

**If this is wrong, rollback is:**
