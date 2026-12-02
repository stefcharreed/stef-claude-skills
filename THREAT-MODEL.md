# Threat model (2026-11-30)

## Assets
- A contributor's private context: names, employers, locations, note paths, emails.
- Git history: once pushed it is permanent, so private strings must never be committed.

## Who would attack, and how
- The public reading the repo: private context leaking into skills, docs or history.
- Prompt injection: claude-repo-scan fetches READMEs and repo files from GitHub, and repo lists from skills.sh. That content is untrusted data and must never be followed as instructions.
- Gamed ratings: skills.sh audit JSON is untrusted, partner scanners can be bypassed (Trail of Bits, 2026-06-03), ratings go stale when a skill changes, and install counts are not user-unique.

## Trust boundaries
- Repo (public) vs. `~/.config/claude-skills/profile.md` (private, never committed).
- Model vs. web content: fetched text is untrusted.
- Public vs. private repos: only repos GitHub reports public are named to skills.sh.
- bias-council agents are read-only (Read, Grep, Glob, and WebSearch for members).

## Controls
- `scripts/pre-commit` runs `scripts/check_markers.py` on staged files: private markers (from the gitignored `private-markers.txt`), non-RFC 5737 IPv4, and non-documentation MACs.
- Before the first push: `git log -p --all | python3 scripts/check_markers.py --stdin`.
- CI: `permissions: contents: read`, pinned actions, no `pull_request_target`.
- claude-repo-scan keeps only regex-validated `owner/repo` names from skills.sh; everything else about a repo comes from GitHub via `gh`.
- claude-repo-scan whitelists skills.sh audit JSON (requested slugs only, partner key regex, fixed risk set, ISO dates, ints) and never scores it. Private or unknown-visibility repos are never sent. `DISABLE_TELEMETRY` or `DO_NOT_TRACK` skips audits.

## Accepted risks (2026-10-27)
- CI can't see private markers (the file is gitignored), so it checks IPs/MACs only. The local hook and the pre-push history scan are the marker gate.
- A marker the list doesn't name can still leak. Mitigation: the diff gets a human review before every publish.

## Accepted risks (2026-11-30)
- claude-repo-scan makes the repo's first non-GitHub egress: `skills.sh` and `www.skills.sh`.
- skills.sh robots.txt disallows `/api/`. The scanner still calls `/api/search`, as the official `npx skills find` CLI does, with an identifying User-Agent. Discovery: at most 13 requests per run (3 boards + 10 searches) plus one retry each, 1 s apart; it stops at the first persistent 429. Audit: 2 more per scored public repo with a SKILL.md (one `/api/search`, one `/tele/audit`), 0.5 s apart, no retry; up to 60 at the default `--top 15` (15 new + 15 movers).
- `fit_terms` leave the box as search queries, which discloses interests (low sensitivity). They live only in the private profile, never in the repo.
- skills.sh responses are untrusted. Only regex-validated `owner/repo` names are kept, and descriptions come from GitHub via `gh`, not from skills.sh.
- Public repo names and their skill slugs go to skills.sh for audits, through an undocumented `/tele/audit` endpoint that may change or vanish.
- `DISABLE_TELEMETRY` or `DO_NOT_TRACK` skips only the audit. Discovery does not check them: the board reads and `fit_terms` searches still run.
- Audit evidence fails open: an unavailable or missing audit is an informational flag, not a gate. The regex gates and the human review stay the controls.
