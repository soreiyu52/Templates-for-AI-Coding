---
name: setup
description: "Check and install prerequisites for this project. Use when setting up the development environment, when a user first opens the workspace, when troubleshooting missing tools, or when the user mentions setup, install, prerequisites, or environment."
argument-hint: "Run environment setup check"
---

# Setup — Development Environment

> **Default language: Japanese (日本語)**
> At the very beginning of the setup, ask the user to confirm their preferred language.
> Example: greet in Japanese and offer English as an alternative.
> Use the confirmed language for all subsequent communication.

This skill checks whether all required tools are installed, guides the user through external API setup (if the project needs it), and initializes the project.

**Project-specific values** (product name, external APIs, credential directory, stack) are defined in [PROJECT.md](../../../PROJECT.md). Read it before starting. If PROJECT.md is still in its unconfigured template state, suggest running `/customize` first.

## Prerequisites

Default stack requirements (adjust if PROJECT.md defines a different stack):

| Tool | Minimum Version | Purpose | Required |
|------|----------------|---------|----------|
| Node.js | v20+ | TypeScript runtime | Yes |
| npm | v10+ | Package manager (bundled with Node.js) | Yes |
| Git | v2+ | Version control | Yes |
| GitHub CLI (`gh`) | v2+ | PR creation and repo management | Yes |

## Procedure

### Phase 0 — Editor Configuration

Before anything else, help the user configure their AI coding environment for a smooth experience.

#### Step 0a — Confirm AI model

Check with the user that they have selected a high-capability model (e.g. **Claude Opus 4.6** or later) in the chat model selector. If they're unsure, guide them to the model dropdown at the bottom of the chat input.

#### Step 0b — Configure Permission Level

By default, the agent asks for confirmation before every action (running commands, editing files, etc.). For a smoother experience, guide the user to change the permission level.

Explain the three levels:

| Level | Description |
| --- | --- |
| **Default Approvals** | Only safe operations are auto-approved (default) |
| **Bypass Approvals** | All tool operations are auto-approved. No confirmation dialogs |
| **Autopilot** (Preview) | All auto-approved + auto-responds to questions. Fully autonomous |

Recommend **"Bypass Approvals"** for a trusted workspace, but explain the safety trade-off before the user changes it:

- With Bypass Approvals, the agent can run terminal commands and edit files without asking for confirmation each time.
- Use it only in a trusted workspace, and only while the user is comfortable accepting responsibility for those actions.
- The user should keep an eye on the chat and terminal output, and should never paste secrets or credentials into the chat.
- When the session is finished, the user can switch back to **Default Approvals**.

Do **not** recommend Autopilot when the user wants to participate in decisions interactively.

Tell the user to look for the permission picker near the chat input area, close to the "Agent" dropdown.

Wait for the user to confirm before proceeding.

### Phase 1 — Tool Check

#### Step 1 — Detect the OS

Determine whether the user is on Windows or macOS/Linux. Use the terminal environment to detect this:
- Windows: PowerShell is available, `$env:OS` is `Windows_NT`
- macOS/Linux: Bash/Zsh is available

#### Step 2 — Run the prerequisite check

Run the appropriate script for the user's OS:

- **Windows**: [check-prerequisites.ps1](./scripts/check-prerequisites.ps1)
- **macOS/Linux**: [check-prerequisites.sh](./scripts/check-prerequisites.sh)

The script will output a table showing each tool, its status (installed/missing), and its version.

#### Step 3 — Report results

Present the results clearly to the user in their language. Example:

```text
✅ Node.js v22.1.0
✅ npm v10.8.0
✅ Git v2.44.0
❌ GitHub CLI (gh) — not found
```

#### Step 4 — Offer to install missing tools

If any tools are missing, explain what each one does and ask the user for permission before installing.

Provide the install commands grouped by OS:

**Windows (winget)**:

```powershell
winget install OpenJS.NodeJS.LTS
winget install Git.Git
winget install GitHub.cli
```

**macOS (Homebrew)**:

```bash
brew install node git gh
```

**Linux (apt)**:

```bash
sudo apt update && sudo apt install -y nodejs npm git
# gh: https://github.com/cli/cli/blob/trunk/docs/install_linux.md
```

Only install after the user confirms.

### Phase 2 — External API Setup (only if the project uses one)

Check the「外部 API 連携」section of [PROJECT.md](../../../PROJECT.md):

- **No external API**: Skip to Phase 3.
- **Google OAuth (Gmail / Calendar など)**: Follow the step-by-step guide in [google-oauth-example.md](./references/google-oauth-example.md).
- **Other APIs**: Guide the user interactively through that provider's console, following the same pattern as the Google example (create project → enable API → create credentials → place `credentials.json` in the credential directory defined in PROJECT.md). The user does the clicks in their browser; the agent tells them exactly what to do, one step at a time, waiting for confirmation between steps.

**Security rules** for this phase are defined in [security.instructions.md](../../instructions/security.instructions.md) — never read or display credential file contents; store them outside the workspace.

### Phase 3 — Project Initialization

#### Step 5 — Initialize the TypeScript project tooling

After all tools are present (and credentials configured, if needed), make sure `package.json` exists. If it does not exist yet, create it:

```bash
npm init -y
```

Then install the recommended dependencies (add API client libraries listed in PROJECT.md, e.g. `googleapis` for Google APIs):

```bash
npm install --save-dev typescript vitest eslint @eslint/js typescript-eslint eslint-plugin-security prettier @types/node
```

Then initialize the minimal project tooling:

```bash
node .github/skills/setup/scripts/initialize-project.mjs
```

This creates or updates:

- `package.json` with `build`, `test`, `lint`, `lint:fix`, and `format` scripts
- `tsconfig.json` for strict TypeScript on Node.js ES Modules
- `eslint.config.js` with TypeScript ESLint and `eslint-plugin-security`
- `vitest.config.ts`
- `.prettierrc.json` and `.prettierignore`
- `src/index.ts`, `src/domain/`, and `src/services/` starter locations

Do not skip this step. The later development workflow expects `npm run build`, `npm test`, `npm run lint`, `npm run lint:fix`, and `npm run format` to work.

#### Step 6 — Final verification

Run the prerequisite check script one more time to confirm all tools are present, verify credentials exist (if the project uses an external API), and verify the generated project tooling:

```bash
npm run build
npm test
npm run lint
```

Present a final summary:

```text
✅ Node.js v22.1.0
✅ npm v10.8.0
✅ Git v2.44.0
✅ GitHub CLI v2.50.0
✅ API credentials configured (if applicable)
✅ TypeScript project tooling initialized
✅ Build, test, and lint commands verified

You're all set! Try /plan-checklist to start planning, or /dev-tdd to start building.
```
