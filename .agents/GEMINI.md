# GEMINI.md — SeattleBuilds (`seattlebuilds.ai`)

Read [AGENTS.md](AGENTS.md) in this directory as the canonical project contract.

## Quick Reminders for Antigravity / `agy`
- Keep `.agents/` excluded in `_config.yml` so agent docs are never published to `_site/`.
- Always use LF line endings (`\n`) for compatibility across WSL and Windows.
- Always `git pull --rebase origin main` before editing; this repo is actively shared via git commits between WSL `agy` CLI (build/deploy) and the Windows UI (documentation writing).
- Verify Jekyll builds cleanly (`bundle exec jekyll build`) when modifying `_config.yml`, `_layouts/`, `assets/css/`, or Markdown front matter.
