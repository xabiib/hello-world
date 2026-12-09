## Instruction Files Across AI Coding Tools

The industry is converging on the same pattern: **a markdown file in your repo that the tool reads automatically every session.** The file names and layering differ, but the philosophy is identical to your Copilot instruction + skills approach.

| Tool | Instruction File | Location | Path-Scoped Rules | "Skills" Equivalent |
|---|---|---|---|---|
| Claude Code | `CLAUDE.md` | `./CLAUDE.md` or `./.claude/CLAUDE.md` | `.claude/rules/*.md` with `paths:` frontmatter | **Slash commands** (`.claude/commands/*.md`) — reusable multi-step workflows |
| OpenAI Codex | `AGENTS.md` | `~/.codex/AGENTS.md` (global) + per-directory in repo | Per-directory `AGENTS.override.md` (nested dirs override parent) | No native skill file; uses **custom prompts** in `~/.codex/prompts/` |
| Kiro (AWS) | **Steering docs** | `.kiro/steering/` (workspace) + `~/.kiro/steering/` (global) | `inclusion: fileMatch` + `fileMatchPattern:` in YAML frontmatter | **Specs** (`.kiro/specs/<feature>/` with `requirements.md`, `design.md`, `tasks.md`) |
| Cursor | `.cursorrules` or `.cursor/rules/*.mdc` | Project root or `.cursor/rules/` | Glob patterns in `.mdc` frontmatter | **Skills** (`.cursor/skills/`) + subagents |
| Windsurf / Devin | `.windsurfrules` | Project root | Limited | **Workflows** (reusable multi-step actions) |
| Cline | `.clinerules` | Project root | — | **Custom modes** |

---

## The Emerging `AGENTS.md` Standard

As of mid-2026, `AGENTS.md` has become a **cross-tool open standard** — adopted by 60,000+ open-source projects. Tools that read it natively:

> GitHub Copilot, Cursor, Windsurf, Codex CLI, Gemini CLI, Devin, Aider, Goose, Kilo Code, Augment Code, Amp, JetBrains Junie

Claude Code reads it as a fallback when no `CLAUDE.md` exists. This means **one `AGENTS.md` in your repo root can serve most tools simultaneously** — reducing the "configuration drift" problem where you maintain five separate files.

---

## How Each Maps to Your Copilot Pattern

| Your Copilot Concept | Claude Code | Codex | Kiro |
|---|---|---|---|
| `.github/copilot-instructions.md` (always-on policy) | `CLAUDE.md` | `AGENTS.md` | `.kiro/steering/product.md` + `tech.md` + `structure.md` |
| Path-scoped `.instructions.md` with `applyTo:` | `.claude/rules/*.md` with `paths:` | Nested `AGENTS.override.md` per directory | Steering file with `inclusion: fileMatch` |
| `.github/skills/<name>/SKILL.md` (on-demand runbook) | `.claude/commands/*.md` (slash commands) | `~/.codex/prompts/*.md` | **Specs** (per-feature `requirements.md` + `design.md` + `tasks.md`) |

---

## Key Takeaway for Your Deck

> "The pattern we built with Copilot instructions + skills is **not proprietary** — it's the industry direction. Every major agent now reads a persistent instruction file from git. The file name changes; the principle doesn't: **write the contract once, commit it, and every agent on the team inherits it.**"

This also gives you a natural "next steps" slide: if you standardize on `AGENTS.md` at the repo root, your team can switch tools (or mix them) without rewriting the guardrails.

