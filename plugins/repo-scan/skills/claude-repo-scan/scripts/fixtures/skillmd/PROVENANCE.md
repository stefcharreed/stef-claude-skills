# Fixture provenance (npx/dynamic-context gate)

Captured 2026-12-02, verbatim, via raw.githubusercontent.com (not hand-written). Upstream commit = `git ls-remote <repo> HEAD`
right after capture; each file was re-fetched at that commit SHA and compared byte-for-byte with `cmp` (all matched).

| fixture | upstream repo / path | commit | git blob | role |
|---|---|---|---|---|
| shadcn-vue-SKILL.md | unovue/shadcn-vue `skills/shadcn-vue/SKILL.md` | eba11c3b87259a46826c6372bb794ef7fcc98127 | 8212a4c0ce4f25e979a216e1c59a1968de531f25 | positive: line 17 `` !`npx shadcn-vue@latest info --json` `` |
| claude-plugins-official-commit.md | anthropics/claude-plugins-official `plugins/commit-commands/commands/commit.md` | e599fbcef8b361848e833ec5e3f5de10f450dac7 | 31ef0790b704d5197843d54bdf3efcd112c54137 | benign: `` !`git status` `` etc. |
| claude-code-commit-push-pr.md | anthropics/claude-code `.claude/commands/commit-push-pr.md` | aa3e3c9a1edd23b610a7604fe041a6d437743560 | 0a624d60abf93743961338886e4e7ed33834e305 | benign: `` !`git status` `` etc. |

Commands:

    curl -sS -o shadcn-vue-SKILL.md https://raw.githubusercontent.com/unovue/shadcn-vue/HEAD/skills/shadcn-vue/SKILL.md
    curl -sS -o claude-plugins-official-commit.md https://raw.githubusercontent.com/anthropics/claude-plugins-official/HEAD/plugins/commit-commands/commands/commit.md
    curl -sS -o claude-code-commit-push-pr.md https://raw.githubusercontent.com/anthropics/claude-code/HEAD/.claude/commands/commit-push-pr.md
    git ls-remote https://github.com/<owner>/<repo> HEAD
    curl -sS https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<path> | cmp - <fixture>

Pinned re-fetch URL pattern: https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<path>
