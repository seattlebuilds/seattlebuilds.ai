---
layout: default
title: Standards & Defaults
permalink: /standards/
description: Calm Async baseline defaults for triage cadence, review windows, seasonal quiet periods, and sunset norms.
---

# Standards &amp; Defaults

<p class="lead">
  Healthy volunteer projects don't run on heroics. They run on predictable defaults that protect maintainer attention and respect contributor time.
</p>

Unless a participating project explicitly overrides these values in its local `CONTRIBUTING.md`, these **Calm Async Defaults** apply.

---

## Calm Async Baseline

| Practice | Default Standard | Why It Matters |
| :--- | :--- | :--- |
| **Triage Cadence** | **Weekly** | Contributors know new issues won't vanish into a void, and maintainers don't live in their notification tray. |
| **Review Windows** | **3–5 business days** | Fast enough to keep momentum, realistic enough for people with day jobs and families. |
| **Quiet Periods** | **Explicit seasonal pauses** (e.g., *No Dev December*) | Rest is scheduled on purpose instead of happening by burnout. |
| **Sunset Norms** | **30 days stale → 60 days close/archive** | Keeps issue trackers honest so newcomers don't waste weekends on abandoned threads. |

---

## Working in Public, Without Burning Out

In *Working in Public*, Nadia Eghbal points out a truth that changes how you run community software: **code is cheap to copy, while maintainer attention is finite**.

Every open issue, unreviewed PR, and vague "thoughts?" thread taxes the same small pool of human attention. Most community projects around SURF Incubator and the Seattle Secure AI Alliance are **Clubs** or small **Federations**—tight groups of builders and mentees working on shared problems, not corporate stadiums with paid triage teams.

Our standards reflect that reality:

1. **Shape before you build.** A 10-minute *Design Discussion* saves four hours of reworking an unaligned PR.
2. **Small diffs win.** If a change can't be reviewed in 15 minutes, split it before opening the PR.
3. **Plain text over silos.** Keep decisions in GitHub issues and Markdown docs where anyone can read, grep, and link to them—not buried in ephemeral chat scrollback.
4. **Silence isn't malice, and stepping back isn't failure.** A two-sentence *Stepping Back* note keeps a task moving without guilt.

---

## Quiet Periods (Keeping "No Dev December" Intact)

Maintainers are allowed to turn the engine off.

During a declared quiet period—like *No Dev December*—non-critical PR reviews, weekly triage, and new feature discussions pause. Security fixes or urgent breakages still get handled if a project is in active production, but volunteer feature work waits until the calendar turns.

Put your quiet periods in writing at the top of your `CONTRIBUTING.md` so nobody has to guess.

---

## Sunset Norms in Practice

Leaving 40 half-finished issues open "just in case" hurts newcomers more than closing them does.

- **At 30 days of inactivity:** A maintainer leaves a friendly check-in asking whether the contributor still has bandwidth or wants to step back.
- **At 60 days of inactivity:** The thread closes cleanly with a short summary of what was learned, and the task returns to the backlog if it's still worth doing.
- **Retiring experiments:** If a prototype or guide is no longer maintained, mark it archived at the top of its README and explain what replaced it (or simply say it was an experiment that ran its course).
