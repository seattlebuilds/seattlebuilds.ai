# SeattleBuilds (`seattlebuilds.ai`) — Agent Instructions

This repository is the canonical plain-Markdown playbook and Jekyll website for **SeattleBuilds** (`https://seattlebuilds.ai`).

---

## 1. Locked Architectural Decisions

- **Role:** Standards & Playbook Hub only. Actual application code lives in separate orgs (`tuesday.sh`, `SureThingNet`, SURF Incubator cohort repos, personal repos). Personal social media series (e.g., short-form reviews) link into `seattlebuilds.ai` rather than being hosted here.
- **Philosophical Core:** Anchored in **Clarity, Craft, and Courage** and functional honesty (*Meditations* 3.2 / *epigennēmata*)—stripping away vanity and AI hype to see systems as they truly are and build durable things that work. See `/philosophy/`.
- **Adoption Model:** **Link-and-Override**. Participating repos link to `seattlebuilds.ai` for the shared 14-term operating vocabulary and override only local values (maintainers, onboarding link, cadence) in their own `CONTRIBUTING.md`.
- **Intake Channel:** Project-level only. Do **not** add centralized booking links or chat-server invites to `seattlebuilds.ai`; each participating project declares its own onboarding link locally.
- **Steady Pace Defaults:**
  - **Triage Cadence:** Weekly
  - **Review Windows:** 3–5 business days
  - **Quiet Periods:** Explicit seasonal pauses (e.g., *No Dev December*)
  - **Sunset Norms:** 30 days stale → 60 days close/archive
- **Licensing:**
  - Playbook prose in `seattlebuilds.ai`: **CC BY 4.0**
  - Drop-in templates in `seattlebuilds/.github`: **CC0 1.0 Public Domain**

---

## 2. Tech Stack, Accessibility & Style Guardrails

- **Stack:** Jekyll 4 (`_config.yml`, `Gemfile`, plain Markdown pages, custom `_layouts/default.html` and `assets/css/style.css`). Keep `.agents/` in `_config.yml` `exclude:`.
- **WCAG AAA Contrast:** Body text `>= 7.0:1`, headings `>= 4.5:1`. Never use mid-greys lighter than `#475569` on light backgrounds. Keep explicit Rouge `.highlight` token overrides intact.
- **Navigation & Layout:** Keep `id="top"` on `<body id="top">` (never on sticky `<header>`). Keep `.primary-nav` strictly for site-local pages and outbound links (`GitHub ↗`) in `.header-actions`.
- **Voice & Copy (`SeattleBuilds` Persona):** *Build steady. Build to last.*—the antithesis to "move fast and break things." Direct, grounded human prose with quiet grit (1–3 sentence paragraphs, active voice with contractions, gender-inclusive defaults, zero corporate jargon). Keep **steady** and **Steady Pace Defaults** in headlines and named standards (never use *"calm"* in headlines or standard titles, though *"calm"* is fine naturally in inline body copy).
- **Line Endings:** Always write LF (`\n`), never CRLF (`\r\n`).

---

## 3. Deployment & DNS Context

- **Domain:** `seattlebuilds.ai` (Cloudflare zone `970333943521204256e0b46c4a687c29`, account `abronow`, nameservers `elma.ns.cloudflare.com` / `sean.ns.cloudflare.com`).
- **Hosting:** Cloudflare Pages project `seattlebuilds-ai`, deployed automatically on pushes to `main` via `.github/workflows/deploy.yml` (`bundle exec jekyll build` → `wrangler pages deploy _site`).
- **Local Verification (WSL):** Run `bundle install && bundle exec jekyll build` (or `bundle exec jekyll serve`) before pushing layout/CSS/config changes.

---

## 4. Multi-Session Git Workflow (WSL CLI ↔ Windows Docs UI)

Two agent environments collaborate on this repo via Git:
- **WSL (`agy` CLI):** Owns Ruby/Jekyll build verification, CSS/layout engineering, GitHub Actions, and Cloudflare/Pages deployment.
- **Windows UI:** Owns editorial prose, playbook standards, and documentation drafting.

**Rules of engagement:**
1. Always `git pull --rebase origin main` before starting new work.
2. Prefer small, focused commits (or short-lived feature branches like `docs/...` or `infra/...`) with clear messages so handoffs between sessions stay conflict-free.
3. Keep `seattlebuilds/.github` templates in sync whenever the 14-term vocabulary or Steady Pace Defaults change.
