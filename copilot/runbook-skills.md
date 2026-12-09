An **on-demand runbook** simply means a **step-by-step guide that Copilot uses when it needs to perform a specific task.**

Think of it as a reusable recipe or procedure for developers.

For example:

| Skill file             | What it teaches Copilot                   |
| ---------------------- | ----------------------------------------- |
| `create-api.SKILL.md`  | How to create a new API endpoint          |
| `debug.SKILL.md`       | How to investigate and fix bugs           |
| `code-review.SKILL.md` | How to review code against team standards |
| `modernize.SKILL.md`   | How to safely modernize legacy code       |

### **Simple example**

Suppose a developer asks Copilot:

"Create a new REST API endpoint."

Copilot:

1. Reads the project's general instructions (`AGENTS.md`).
2. Recognizes that the API development skill is relevant.
3. Loads the API development procedure (`SKILL.md`).
4. Follows the team's established steps and conventions.
5. Runs the required validation.

The developer doesn't need to explain the same procedure every time.

### **A simple way to explain it in your presentation**

**Instructions = The rules Copilot must always follow.**

**Skills (Runbooks) = The step-by-step instructions Copilot uses to perform specific tasks.**

My recommendation: Replace **"On-Demand Runbooks"** on slide 2 with **"Reusable Task Guides"**. It's easier for executives and non-technical stakeholders to understand.

You can say:

"Instead of asking AI how to do everything from scratch, we give it reusable guides that teach it how our team performs common engineering tasks."