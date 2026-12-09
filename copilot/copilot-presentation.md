# GitHub Copilot: From 8 Weeks to 1 Week in UAT

## Slide 1 — The Result

**8 weeks → 1 week to UAT**

We started using GitHub Copilot four months ago. The first new project we built from scratch reached UAT in **one week** — the same project would have taken **eight weeks** on our traditional delivery model.

- **8× faster time-to-UAT** on a greenfield project
- Not because we wrote less code, but because the rework loop (review → fix → re-review) collapsed when the output was structurally correct from the start

---

## Slide 2 — Vibe Coding vs. Instructions + Skills

| | **Vibe Coding** (prompt → revise → re-prompt) | **Instructions + Skills** |
|---|---|---|
| **What you do** | Type a prompt, read the output, notice it's wrong, re-prompt with corrections, repeat | Write the rules **once** in files checked into the repo; Copilot reads them on every request automatically |
| **Context** | Lives in the chat session — lost when you close the tab, not shared with teammates | Lives in git — every dev, every session, every agent sees the same rules |
| **Consistency** | Depends on how well *you* remember to re-state constraints each time | Deterministic — the file is the single source of truth |
| **Drift** | High. Each revision nudges the output in a slightly different direction; after 5–6 rounds the code has accumulated inconsistencies | Low. The instruction file pins architecture, stack, security, and conventions; the model can't "forget" them mid-conversation |
| **Scalability** | One developer, one chat at a time | The whole team (and future hires) inherit the same guardrails by cloning the repo |
| **Best for** | Throwaway prototypes, weekend experiments, exploring an idea | Production projects with repeated patterns and a team |

> **Vibe coding is a *conversation*. Instructions and skills are a *contract*. You can't ship a product on a conversation.**

---

## Slide 3 — The Methodology: Instructions-First

| Layer | File | What it does |
|---|---|---|
| Always-on guardrails | `.github/copilot-instructions.md` | Requirements, tech stack, architecture, security rules, coding conventions — injected into **every** prompt |
| On-demand procedures | `.github/skills/<name>/SKILL.md` | Step-by-step "how to" for specific tasks (e.g., "create a new API endpoint", "write a migration") — loaded only when the task matches |

**Instructions = policy. Skills = runbooks.**

Copilot doesn't bloat context with every skill; it reads the description and loads the full body only when relevant.

---

## Slide 4 — What's in the Instruction File

- **App summary** — what the product does
- **Tech stack** — with versions
- **Architecture & module boundaries** — where things live, dependency rules
- **Security & guardrails** — e.g., "never introduce dynamic SQL", "all external HTTP calls must enforce timeouts"
- **Build/test commands** — so Copilot can self-verify

---

## Slide 5 — What's in the Skills Files

Each `SKILL.md` follows:

1. Frontmatter (name + trigger description)
2. Purpose
3. When to use
4. Inputs
5. Rules
6. Numbered workflow
7. Code examples
8. Validation checklist

Two or three skills for repeated workflows is the sweet spot — not one per feature.

---

## Slide 6 — What We'd Do Differently / Lessons

- Instruction file is a **living document** — update per sprint, not write-once
- Path-scoped `.instructions.md` files (with `applyTo:` globs) help when different parts of the codebase need different rules
- Don't stuff everything into one file — keep it under ~200 lines; link out to detailed docs

---

## Slide 7 — Next Steps

- Roll the instruction + skills pattern to other teams
- Budget for Copilot seats
- Pair with CI guardrails (branch protection, required reviews) so Copilot output still goes through human approval   