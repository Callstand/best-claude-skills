# Progress: Callstand GitHub footprint

This file holds the scheduled task's state. Each run reads it first and does one phase.

## Current phase

**Phase 4 (growth suite) is next: create callstand/claude-growth-skills with marketing-pro, email-templates, brand-voice-guide, newsletter-template, press-release-template, instagram-captions, following the same rules as the career folders (Phase 3 approval covers the folder format). Check each callstand.com page first; leave out any skill without a live page.**

## Done

- 2026-12-18: Phase 0. The org `callstand` exists (created 2026-12-19 05:02 UTC).
- 2026-12-18: Phase 1. Created this repo with INVENTORY.md (36 Callstand skills + 64 open-source, all pages live, all source links checked) and SETUP-FACTS.md (connector URL, Claude / Claude Code / ChatGPT steps, pricing, credits, tool schemas). Opened the approval issue.
- 2026-12-18: Phase 1 approved by andriu343 on issue #1 (comment 2026-12-19 05:13 UTC). Decisions: lead magnets = hook-examples and linkedin-headline-examples; ChatGPT steps confirmed; public copy says "free credits on sign-up" with no number.
- 2026-12-18: Phase 2. README written: 100 skills in 8 groups, install steps for Claude, Claude Code and ChatGPT, FAQ, MIT LICENSE, repo description and topics. All 101 README links returned HTTP 200. Checked the Claude Code plugin marketplace docs and skills.sh docs (facts in SETUP-FACTS.md).

- 2026-12-18: Phase 3 started. Created callstand/claude-career-skills (public, MIT, topics set) with skills/cover-letter-examples (connector SKILL.md, README, 2 real examples), repo README and .claude-plugin/marketplace.json (marketplace `callstand-career-skills`, plugin `callstand-career`). Validated with `claude plugin validate --strict` and installed from GitHub in a throwaway config. Opened issue #2.

- 2026-12-21: Phase 3 approved by andriu343 in the Claude Code chat (they answered "Yes, approved" when asked; recorded as a comment on issue #2). Built resume-checker, salary-negotiation, resignation-letter and reference-letter in callstand/claude-career-skills (connector SKILL.md, README with before/after, 2 real examples each), updated the repo README table and marketplace.json (v0.2.0, 5 skills). `claude plugin validate --strict` passed. Commit 886419f. Spend: 8 calls, $4.00 (balance 7,600 → 7,200 credits, matches).
- 2026-12-22: Phase 3 finished (run started from the Claude Code chat with "continue"). Built letter-of-intent (connector skill) and linkedin-headline-examples (free lead magnet: full SKILL.md adapted from the paid skill's method, with "For expert review, run the critique on Callstand" as the last step). 2 real examples each. Callstand's own count for one LinkedIn headline was wrong (said 120, real 113); kept the output as returned and added a note, and the free SKILL.md says to count characters exactly. marketplace.json v0.3.0 with all 7 skills; `claude plugin validate --strict` passed and `claude plugin install` from GitHub installed all 7 in a throwaway config. Commit e269edd. best-claude-skills now links claude-career-skills, each career entry links its skill folder, and LinkedIn Headline Examples is labeled free. Spend: 4 calls, $2.00 (balance 6,700 to 6,500).

## Open approval issues

- None waiting. #2 was approved on 2026-12-21 (left open; nothing deleted).
- Issue #1 is approved (left open; nothing deleted).

## Notes for later phases

- Groups: the task's 7 groups plus "Coding agents" (12 open-source engineering skills fit none of the 7). Education, speeches and life-admin letters sit under "Personal and life".
- linkedin-headline-examples is now labeled "free" and links its SKILL.md. hook-examples is still labeled "runs on Callstand (paid per use)": switch it when the YouTube suite publishes its free SKILL.md (Phase 5).
- Callstand entries link only to their callstand.com page for now. Add the suite folder link as each suite is built (phases 3 to 5).
- No marketplace.json or skills.sh listing in this repo (it has no skill folders). Each suite repo gets `.claude-plugin/marketplace.json` with skills at `skills/<name>/SKILL.md`; run `claude plugin validate` before publishing. The `/plugin` in-session commands are not verified: publish only the `claude plugin ...` shell commands and `npx skills add callstand/<repo>`.
- Avoid reserved names: a marketplace can't be named `agent-skills` or `claude-code-plugins`; plugin names can't start with `claude-`. So the plugin inside `claude-career-skills` needs a name like `callstand-career`.
- **Field mapping learned in Phase 3:** for cover-letter-examples, the job description is only used when it's in `artifact`; in `offer` or `past_results` it was ignored. Put the job description, referral and reasons in `artifact` as labeled blocks (`JOB DESCRIPTION: ...`). Check the same thing for each new skill during its test. Confirmed on 2026-12-21: labeled blocks in `artifact` worked for resume-checker (put `MODE:` there to pick check vs tailor), salary-negotiation, resignation-letter and reference-letter.
- The local Claude Code CLI is at `~/Library/Application Support/Claude/claude-code/<version>/<hash>/claude.app/Contents/MacOS/claude` (not on PATH). To test installs without touching real settings, set `CLAUDE_CONFIG_DIR` to a scratch folder.
- `npx skills add` was not run, only documented from the skills.sh docs.
- claude-career-skills is linked from best-claude-skills (done 2026-12-22). Link the growth and YouTube repos there and from each other's READMEs as they're built.
- Balance drops not from this task: 8,100 to 7,600 (2026-12-18 to 2026-12-21) and 7,200 to 6,700 (2026-12-21 to 2026-12-22).
- Callstand spend so far: $2.00 charged in Phase 3 (4 calls on 2026-12-18), but the balance fell $3.00 (8,400 to 8,100 credits). Flagged in issue #2. Before this run's calls the balance was 7,600, so 500 credits went to other use between runs (not this task).
