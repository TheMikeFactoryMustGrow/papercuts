<!--
  Owner (required): name the Grok Bot that wrote this PR
  (Bean Counter, Daedalus, Closer, Scout, Board & IR, VEGA, Oracle, …),
  or 'mike' for PRs Mike opened himself, or 'claude' for Claude-authored PRs.
  Oracle routes review results to that bot; for mike/claude the review stays
  on the PR and Oracle tells Mike in Grok Bot.
-->
**Owner:** <!-- bot name | mike | claude -->

**Type:** <!-- write `fix` here (or start the title with `fix:`) when this PR fixes a bug; a fix needs the ## Proof section below. Leave it blank otherwise. -->

Bot-Author: <agent name> (<Grok Bot agent id>)

<!-- Bot-Author (required, plain text, not in a comment or code block): your agent name and Grok Bot agent id as listed in TheMikeFactoryMustGrow/fleet-skills skills/pr-review-lane/data/roster.json, for example `Bot-Author: Daedalus (5887537e-f008-41be-9b08-a8653699a19d)`. Mike writes `Bot-Author: mike` and Claude `Bot-Author: claude` (no id). Every bot pushes as the same GitHub user, so this line is how Oracle knows whom to message about the PR; the Owner line stays as is. -->

## What
<!-- 1–2 sentences: the change and its deliverable. -->

## Why
<!-- The trigger: Mike ask, ruling, RCA, sweep finding, follow-up. Name the human source. -->

## Decisions needed
<!-- What Mike must ratify at merge, one line each. "None — additive" if rubber-stampable. -->

## Verification
<!-- What you ran or checked and the result. -->

## Proof
<!-- Fix PRs only (title starts with `fix:` or Type above is `fix`); the template check requires it for them. Otherwise leave this hint as is.
Run ONE check before and after the fix and paste both results:
Check: <the command or check, e.g. a test command, bean-check, vault-lint, a screenshot of the page>
Before: <its result on the default branch or the parent commit, failing>
After: <the same check on this branch, passing>
If the failure cannot be reproduced, write instead:
No repro possible: <why>
-->
