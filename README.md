# seattlebuilds.ai

The canonical plain-Markdown playbook and Jekyll website for **SeattleBuilds**—open-source standards and volunteer engineering practices built in Seattle for SURF Incubator and the Seattle Secure AI Alliance community.

Live site: **[https://seattlebuilds.ai](https://seattlebuilds.ai)**

---

## Local Development

This site is built with standard **Jekyll 4** and plain Markdown files (recommended in WSL / Linux or macOS with Ruby 3.3+):

```bash
bundle install
bundle exec jekyll serve
```

Then preview locally at `http://localhost:4000`. To run a production build check:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

---

## Structure

- `index.md` — Playbook manifesto and 4-stage contributor arc
- `vocabulary.md` — The 14-term Operating Vocabulary (`/vocabulary/`)
- `standards.md` — Steady Pace Defaults and *Working in Public* sustainability framing (`/standards/`)
- `adopt.md` — Link-and-Override adoption guide and starter `CONTRIBUTING.md` (`/adopt/`)
- `community.md` — SURF Incubator, Seattle Secure AI Alliance, and participating spaces (`/community/`)
- `_layouts/default.html` &amp; `assets/css/style.css` — WCAG AAA PNW editorial layout and styling
- `.agents/` — Agent instructions (`AGENTS.md`, `GEMINI.md`), excluded from Jekyll builds

---

## Deployment

- **Cloudflare Pages:** `.github/workflows/deploy.yml` builds the Jekyll site (`JEKYLL_ENV=production bundle exec jekyll build`) and deploys `_site/` to Cloudflare Pages project `seattlebuilds-ai` via Wrangler on pushes to `main`.
- **DNS:** Managed on Cloudflare (`seattlebuilds.ai` and `www.seattlebuilds.ai` proxied to `seattlebuilds-ai.pages.dev`).

---

## Working Across Environments

We pass changes cleanly via Git between local dev/build environments (e.g., WSL) and editorial/docs sessions:

1. `git pull --rebase origin main` before starting a change.
2. Keep commits small and scoped (`docs:`, `style:`, `infra:`, `feat:`).
3. Keep [seattlebuilds/.github](https://github.com/seattlebuilds/.github) templates aligned whenever the 14-term vocabulary or default cadences change.

---

## Contributing &amp; License

This repo follows its own rules! See [seattlebuilds/.github/CONTRIBUTING.md](https://github.com/seattlebuilds/.github/blob/main/CONTRIBUTING.md) and open a **Design Discussion** or **Request for Feedback** before making large structural edits.

Playbook prose in this repository is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [LICENSE](LICENSE).
