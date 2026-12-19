# Progress: Callstand GitHub footprint

This file holds the scheduled task's state. Each run reads it first and does one phase.

## Current phase

**Phase 2 (big list): done. Next run: Phase 3 (career suite, first skill folder only, then an approval issue).**

## Done

- 2026-12-18: Phase 0. The org `callstand` exists (created 2026-12-19 05:02 UTC).
- 2026-12-18: Phase 1. Created this repo with INVENTORY.md (36 Callstand skills + 64 open-source, all pages live, all source links checked) and SETUP-FACTS.md (connector URL, Claude / Claude Code / ChatGPT steps, pricing, credits, tool schemas). Opened the approval issue.
- 2026-12-18: Phase 1 approved by andriu343 on issue #1 (comment 2026-12-19 05:13 UTC). Decisions: lead magnets = hook-examples and linkedin-headline-examples; ChatGPT steps confirmed; public copy says "free credits on sign-up" with no number.
- 2026-12-18: Phase 2. README written: 100 skills in 8 groups, install steps for Claude, Claude Code and ChatGPT, FAQ, MIT LICENSE, repo description and topics. All 101 README links returned HTTP 200. Checked the Claude Code plugin marketplace docs and skills.sh docs (facts in SETUP-FACTS.md).

## Open approval issues

- None waiting. Issue #1 is approved (left open; nothing deleted).

## Notes for later phases

- Groups: the task's 7 groups plus "Coding agents" (12 open-source engineering skills fit none of the 7). Education, speeches and life-admin letters sit under "Personal and life".
- hook-examples and linkedin-headline-examples are still labeled "runs on Callstand (paid per use)" in the README. Switch them to "free" and link the free SKILL.md once it's published in its suite (YouTube suite and career suite).
- Callstand entries link only to their callstand.com page for now. Add the suite folder link as each suite is built (phases 3 to 5).
- No marketplace.json or skills.sh listing in this repo (it has no skill folders). Each suite repo gets `.claude-plugin/marketplace.json` with skills at `skills/<name>/SKILL.md`; run `claude plugin validate` before publishing. The `/plugin` in-session commands are not verified: publish only the `claude plugin ...` shell commands and `npx skills add callstand/<repo>`.
- Avoid reserved names: a marketplace can't be named `agent-skills` or `claude-code-plugins`; plugin names can't start with `claude-`. So the plugin inside `claude-career-skills` needs a name like `callstand-career`.
- Callstand spend so far: $0.
