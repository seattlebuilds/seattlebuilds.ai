---
layout: default
title: Adopt
permalink: /adopt/
description: Adopt the SeattleBuilds standards in your repository using our Link-and-Override starter templates.
---

# Adopt SeattleBuilds in Your Repo

<p class="lead">
  We use a <strong>Link-and-Override</strong> model. You link to <code>seattlebuilds.ai</code> for the shared vocabulary and standards, then override only what's unique to your repo.
</p>

No copy-pasting 10 pages of governance boilerplate that goes stale in six months. Your repo stays lean, and your contributors get clear, consistent expectations across every SeattleBuilds-aligned project they touch.

---

## 5-Minute Adoption Checklist

1. **Drop in a thin `CONTRIBUTING.md`** using the starter template below (or copy it from [seattlebuilds/.github/templates/CONTRIBUTING.starter.md ↗](https://github.com/seattlebuilds/.github/blob/main/templates/CONTRIBUTING.starter.md)).
2. **Fill in your local overrides:** Maintainer handles, your project's onboarding link (office hours, Discussions, or intro guide), and any changes to the default cadence.
3. **Copy our GitHub issue forms &amp; PR template** from [seattlebuilds/.github ↗](https://github.com/seattlebuilds/.github) into your repo's `.github/` directory:
   - `ISSUE_TEMPLATE/design-discussion.yml`
   - `ISSUE_TEMPLATE/request-for-feedback.yml`
   - `PULL_REQUEST_TEMPLATE.md`
4. **Add a line to your README** noting that your project follows the SeattleBuilds Playbook.

All drop-in templates in `seattlebuilds/.github` are dedicated under **CC0 1.0 Public Domain**—copy, remix, and ship them with zero attribution friction.

---

## Starter `CONTRIBUTING.md` (Link-and-Override)

````markdown
# Contributing to <Project Name>

This project follows the **[SeattleBuilds Playbook](https://seattlebuilds.ai)** for open-source and volunteer collaboration.

If you're new here, read the **[14-term Operating Vocabulary](https://seattlebuilds.ai/vocabulary/)** and **[Standards & Defaults](https://seattlebuilds.ai/standards/)** first—then use the local overrides below for this specific repo.

---

## Local Overrides

| Setting | This Project |
| :--- | :--- |
| **Maintainers / Stewards** | `@<handle>` |
| **Onboarding Link** | `<Link to office hours, Discussions, or intro guide>` |
| **Triage Cadence** | Weekly (default) — *or override here* |
| **Review Windows** | 3–5 business days (default) — *or override here* |
| **Quiet Periods** | No Dev December (default) — *or override here* |
| **Sunset Norms** | 30 days stale / 60 days close (default) — *or override here* |

---

## Quick Start (Local Setup)

```bash
# Replace with this repo's setup and test commands
git clone https://github.com/<org>/<repo>.git
cd <repo>
```

---

## How Work Moves Here

1. **Entry & Alignment:** Start with our onboarding link above for a **Contributor Onboarding Chat** or **Pairing Call**, or pick up an issue labeled `good first issue`.
2. **Shaping & Scoping:** For anything non-trivial, open a **Design Discussion** or **Request for Feedback** and agree on a **Definition of Done** before writing code.
3. **Review & Merge:** Keep PRs small and bounded. Passing checks + agreed scope + **Maintainer Sign-Off** gets your work merged.
4. **Stepping Back:** If your bandwidth changes mid-issue, drop a quick comment so someone else can pick up cleanly. No guilt.
````
