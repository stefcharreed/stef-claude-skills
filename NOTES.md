# Deviations log

Reality vs. plan, logged as it happens.

- 2026-10-27: The IP allowlist also permits loopback, multicast, 0.0.0.0/8 and 255.0.0.0/8 (masks), because they identify nobody and appear in config examples. RFC 1918 stays blocked.
- 2026-10-27: Local install goes through this repo's marketplace instead of symlinks. bias-council's agents need a plugin install, and one install method is simpler than two.
- 2026-11-30: skills.sh audits are keyed by the slug of a skill's frontmatter name, not its directory (obra/superpowers-skills: dir `test-driven-development`, slug `test-driven-development-tdd`), so repo-scan unions dir slugs with search skillIds. The official CLI judges Socket by `alerts`, but Socket can rate a skill `critical` with 0 alerts; repo-scan judges by `risk`.
