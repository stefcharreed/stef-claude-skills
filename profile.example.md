# claude-skills profile (example)

Copy to `~/.config/claude-skills/profile.md` and edit. It lives outside the
repo and is never committed. Every key is optional; skills fall back to
asking you or to defaults.

name: Jane Example
notes_dir: ~/notes/claude-skills
scan_output_dir: ~/notes/claude-repo-scans
fit: backend developer on a small team; already runs plugin-x
# Optional (repo-scan): comma-separated topics searched on skills.sh; matching repos need only 20 stars.
# They are sent to skills.sh as search queries.
fit_terms: postgres, terraform, observability
# Optional: files that skills append a markdown link / one log line to after saving a note.
# Leave them commented out (unset) and nothing is appended.
# notes_index: ~/notes/index.md
# notes_log: ~/notes/log.md
