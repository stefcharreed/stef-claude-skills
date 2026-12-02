# Fixture provenance

All fixtures captured live on 2026-11-30 (approx 23:14-23:20 UTC) with curl from macOS.
Audit/unknown/high fixtures are byte-for-byte response bodies. search_owner.json is the
only trimmed one (see note). No values were edited.

| File | HTTP | Command |
|---|---|---|
| audit_superpowers.json | 200 | `curl -sS 'https://www.skills.sh/tele/audit?source=obra%2Fsuperpowers&skills=brainstorming%2Csystematic-debugging%2Cwriting-skills%2Cusing-superpowers%2Cdiagnosing-superpowers%2Cusing-git-worktrees'` |
| audit_unknown.json | 200 | `curl -sS 'https://www.skills.sh/tele/audit?source=obra%2Fsuperpowers&skills=no-such-skill-zz9'` |
| audit_unknown_source.json | 200 | `curl -sS 'https://www.skills.sh/tele/audit?source=nonexistent-owner-zz9%2Fno-such-repo-zz9&skills=foo%2Cbar'` |
| audit_mixed.json | 200 | `curl -sS 'https://www.skills.sh/tele/audit?source=obra%2Fsuperpowers&skills=brainstorming%2Cno-such-skill-zz9'` |
| audit_name_vs_slug.json | 200 | `curl -sS 'https://www.skills.sh/tele/audit?source=obra%2Fsuperpowers-skills&skills=Test-Driven%20Development%20(TDD)%2Ctest-driven-development-tdd%2CCollision-Zone%20Thinking%2Ccollision-zone-thinking'` |
| audit_high.json | 200 | `curl -sS 'https://www.skills.sh/tele/audit?source=101-skills%2Fsuperpowers&skills=ai-avatar-video%2Cai-image-generation%2Cai-video-generation%2Ctwitter-automation'` (snyk=critical on ai-image-generation) |
| audit_socket_critical.json | 200 | `curl -sS 'https://www.skills.sh/tele/audit?source=heygen-com%2Fhyperframes&skills=hyperframes%2Chyperframes-cli%2Cmedia-use'` (socket risk=critical with alerts=0 on media-use) |
| audit_too_many_400.json | 400 | `curl -sS -G 'https://www.skills.sh/tele/audit' --data-urlencode 'source=obra/superpowers' --data-urlencode 'skills=<15 real obra/superpowers skills>,fake-skill-16,...,fake-skill-60'` (60 names) |
| audit_missing_params_400.json | 400 | `curl -sS 'https://www.skills.sh/tele/audit'` |
| search_owner.json | 200 | `curl -sS 'https://skills.sh/api/search?q=superpowers&owner=obra'` |

## Trim note: search_owner.json
Original response had 54 `skills` entries. Kept the first 5 entries in original order;
all other top-level keys (`query`, `searchType`, `searchVersion`, `count`=54,
`duration_ms`, `timings_ms`, `provider_duration_ms`) kept as returned. `count` therefore
reflects the untrimmed response (54), not the 5 kept entries. Re-serialized with
2-space indent by Python json.dump (whitespace only).
