## What Is AGENTS.md?

A **plain Markdown file** at the root of a repository (or nested in subdirectories for monorepos) that gives AI coding agents the operational context a human contributor would get from onboarding: setup commands, test commands, code style, project structure, and boundaries.

- **No schema, no frontmatter, no required fields.** Standard Markdown, parsed as plain text.
- **Origin:** Published by OpenAI in August 2025 for Codex; donated to the **Agentic AI Foundation** under the **Linux Foundation** in December 2025 (alongside MCP and goose).
- **Adoption (2026):** 60,000+ open-source repos; read natively by Codex, GitHub Copilot, Cursor, Windsurf, Devin, Aider, Zed, VS Code agent mode, JetBrains Junie, Google Jules, and 20+ others. Claude Code reads it as a fallback when no `CLAUDE.md` exists.
- **Precedence rule:** The closest `AGENTS.md` to the edited file wins; explicit user chat prompts override everything.

---

## Best Practices (Backed by 2026 Research)

### 1. Keep It Short

| Guideline | Rationale |
|---|---|
| **Under 150 lines** for a single-package project | Every line enters every session's context window |
| **Under 60 lines** for a monorepo root file | Root holds only global invariants; per-package files hold specifics |
| Codex hard cap: **32 KiB** (`project_doc_max_bytes`) | Silent truncation beyond this |

> A controlled study (McMillan, 2026) found compliance at ~60–68% regardless of whether the file was 25 or 500 lines — but rules buried late in long files get less weight in practice.

### 2. Recommended Sections (in order of impact)

| Section | Lines | What to include |
|---|---|---|
| **Commands** | 5–10 | Exact build, test, lint, and single-test commands with flags |
| **Stack** | 2–3 | Language, framework, major deps with versions |
| **Code style** | 5–15 | Only rules the linter *doesn't* enforce; show one example |
| **Architecture / structure** | 5–10 | Top 2–3 directory levels, import direction, module boundaries |
| **Boundaries** | 5–10 | Three tiers: **Always** / **Ask first** / **Never** |
| **Git conventions** | 3–5 | Branch naming, commit format, PR requirements |
| **Security** | 2–5 | Where secrets live, what must never be committed or logged |

### 3. The "Boundaries" Pattern (Highest Leverage)

```markdown
## Boundaries

### Always
- Run `pnpm test` before considering a task complete
- Add a test for every new function in `src/lib/`

### Ask first
- Adding or removing dependencies
- Changing the database schema
- Modifying CI/CD pipeline files

### Never
- Commit `.env*` files
- Edit `prisma/migrations/` directly (use `pnpm db:migrate`)
- Use `console.log` in production code (use `logger`)
```

A 2026 paper showed that turning rules into **enforceable checks** (CI gates, linters) reduced violations from 100% to **2%** — far more effective than prose alone.

### 4. Progressive Disclosure

Don't put everything in one file. Keep task-specific docs in separate files and reference them:

```markdown
## Reference
- `docs/running_tests.md` — test runner details and mocking strategy
- `docs/database_schema.md` — ERD and migration history
```

The agent reads them only when relevant. A Vercel 2026 eval showed an 8 KB docs index in `AGENTS.md` passed 100% of API evals vs. 79% for skill files.

### 5. Monorepo: Layered Files

```
AGENTS.md                          ← global invariants (stack, security, git)
packages/web/AGENTS.md             ← Next.js-specific rules, route conventions
packages/api/AGENTS.md             ← FastAPI-specific rules, endpoint patterns
```

- Root: defaults that apply everywhere
- Leaf: overrides and specifics for that package
- **Don't restate inheritance** — if the root says "pnpm 9," the leaf shouldn't repeat it

### 6. Keep It Fresh

A 2026 arXiv paper (Xu & Wu) found that **90.1% of agents follow a stale instruction file even when it contradicts the code.** The lines that go stale first are structural ("billing code lives in folder X").

**Mitigations:**
- Add a rule: *"Update AGENTS.md in the same PR that changes structure."*
- Require code-owner review for any `AGENTS.md` change
- Fail CI when an untracked `AGENTS.md` appears (prevents orphaned files)
- Prefer **conventions and reasons** over structural descriptions (conventions age slower)

### 7. What NOT to Put in AGENTS.md

| ❌ Avoid | Why |
|---|---|
| Secrets, API keys, tokens | Committed to git, indexed by GitHub, read by any tool with repo access |
| Architecture essays | Agents don't benefit; a one-line boundary does |
| Rules the linter already enforces | Wastes context tokens |
| More than 300 lines (single package) | Diminishing returns; use subdirectory files |
| Auto-generated content | A 2026 study found auto-generated files **reduce** task success by ~3% while increasing cost 20%+ |

---

## One-Slide Summary for Your Presentation

> **AGENTS.md = the contract between your team and every AI agent.**
>
> 1. Short, imperative, commands-first
> 2. Boundaries (Always / Ask / Never) over prose
> 3. Layered for monorepos; progressive disclosure for depth
> 4. Treated as a living document — reviewed like code, updated in the same PR
> 5. One file, every tool — no more per-vendor configuration drift

