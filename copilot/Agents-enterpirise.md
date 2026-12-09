**Yes — fully supported.** `AGENTS.md` works across all major Copilot Enterprise surfaces:

| Surface | `AGENTS.md` support |
|---|---|
| **Copilot cloud agent** (GitHub.com, VS Code, JetBrains, Eclipse, Xcode) | ✅ Root + nested, nearest-file precedence |
| **Copilot code review** (GitHub.com) | ✅ Root `AGENTS.md` read automatically |
| **Copilot CLI** | ✅ Root, nested, and via `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` |
| **VS Code Copilot Chat** | ✅ |
| **Organization-level instructions** | ✅ Enterprise admins can set org-wide defaults alongside repo-level `AGENTS.md` |

A few Enterprise-specific notes:

- **Admin enablement:** The cloud agent may require an org/enterprise admin to enable it before developers can use it.
- **Org-level instructions** (added Nov 2025): Enterprise admins can define organization-wide custom instructions that apply across all repos, *in addition to* any repo-level `AGENTS.md`.
- **Enterprise custom agents** (`.github-private` repo): Enterprise owners can define reusable agent roles in `agents/*.md` files in a special `.github-private` repository, managed via the REST API.
- **Policy controls:** An enterprise admin can disable the cloud agent or restrict which repos it operates in, but `AGENTS.md` support itself is not gated behind a separate toggle.

**Bottom line for your presentation:** you can confidently use `AGENTS.md` as your primary instruction file on Copilot Enterprise with no compatibility concerns. The only surfaces that still require `.github/copilot-instructions.md` are GitHub.com Copilot Chat and Visual Studio/JetBrains Copilot Chat — same as standard Copilot.

