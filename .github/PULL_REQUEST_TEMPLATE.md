Bot-Author: <agent name>

<!-- Bots: replace the line above with your own agent name from TheMikeFactoryMustGrow/fleet-skills skills/pr-review-lane/data/roster.json, as plain text (not in a comment or a code block), for example `Bot-Author: Daedalus`. Name only, NO agent id: this repo is public, so agent ids stay out of its PRs (private repos use `<agent name> (<agent id>)`). Mike writes `Bot-Author: mike` and Claude `Bot-Author: claude`. Every bot pushes as the same GitHub user, so this line is how the Oracle knows whom to message about this PR. R-PR-02: the Oracle's merge gate (rule R07) refuses to merge a PR without a valid line. There is no CI check for it in this repo: papercuts is public and cannot use the private action, so the check is held. -->

<!--
  Agents and humans: fill every section that applies.
  Reviewers evaluate the *reasoning*, not only the diff.
-->

<!--
  Owner (required): name the Grok Bot that wrote this PR
  (Bean Counter, Daedalus, Closer, Scout, Board & IR, VEGA, Oracle, …),
  or 'mike' for PRs Mike opened himself, or 'claude' for Claude-authored PRs.
  Oracle routes review results to that bot; for mike/claude the review stays
  on the PR and Oracle tells Mike in Grok Bot.
-->
**Owner:** <!-- bot name | mike | claude -->

## Summary

<!-- 1–3 bullets: what changed in concrete terms -->

-

**Supersedes / relates to:** <!-- PR #s, RCAs, rulings that led here — "none" if standalone -->

## Problem / opportunity

<!-- What was wrong, missing, or costly *before* this PR? Who felt it? -->



## First principles

<!--
  Why this change is correct *in principle*:
  - Fitness: friction gets logged in the moment and later sanded — capture cost near zero, no collisions with product files
  - Hard rules live in REQUIREMENTS.md with author + why — docs cite IDs
  - CLI stays Python stdlib only; consumer surface stays tiny (snippet + .agent-papercuts/)
  - Bias to delete (docs/DESIGN.md) before adding steps
-->

| Principle | How this PR honors it |
| --- | --- |
| | |
| | |

### Alternatives considered

<!-- What we could have done instead, and why we rejected it. "None" if trivial. -->

-

### Non-goals

<!-- What this PR deliberately does *not* change. -->

-

## Requirements touched

<!-- REQUIREMENTS.md IDs this PR affects, adds, or relies on — "none" if none. Hard-rule changes update the register in the same PR. -->

-

## How to evaluate this update

<!-- Each Accept-if box states a check a stranger could re-run (a command, a file to open, an assertion) — never a bare claim like "works correctly". -->

**Accept if:**

- [ ]
- [ ]

**Reject / send back if:**

- [ ]

**Manual / scripted checks run:**

```text
# commands run + results
```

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



## Test plan

<!-- CI runs syntax + snippet parity + behavior smoke + regressions; list anything beyond that. -->

- [ ]

---

### Agent notes (optional)

<!-- Handoff: open questions, follow-ups, files deliberately left alone -->
