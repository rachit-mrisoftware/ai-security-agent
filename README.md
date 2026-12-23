# AI Security Agent: how to run it

## Run all phases with a single prompt
1. Add both files to your main repo:
   - `.github/agents/ai-security-agent.agent.md`
   - `.github/prompts/security-audit.prompt.md`
2. Add all project repos to the VS Code workspace.
3. In Copilot Chat, type `/security-audit` and press Enter.

Or select `ai-security-agent` in the agent dropdown and send:

```
Run a full audit (all phases 1 to 11) on all repositories in this workspace. Save all output in security-audit/.
```

In Copilot CLI, use `/agent`, choose `ai-security-agent` and send the same prompt.

If the run stops early (likely on large projects), start a new chat with the agent and send: `Resume the full audit from security-audit/PROGRESS.md.` VS Code may also ask you to allow file edits or to continue.

## Run phase by phase (more control, better for large projects)
1. **Add the agent file** to your main project repo: `.github/agents/ai-security-agent.agent.md`.
2. **Open the project.** Open the main repo, then use *File > Add Folder to Workspace* for each other repo.
3. **Open Copilot Chat** (Mac: `Ctrl+Cmd+I`, Windows: `Ctrl+Alt+I`).
4. **Select `ai-security-agent`** in the agent dropdown below the chat box. Selecting it is what triggers it.
5. **Type this and press Enter:**

```
Run phase 1 (Discovery and architecture) for all repositories in this workspace. Save all output in security-audit/ in the main repo.
```

6. **Check the result.** You should see `00-DISCOVERY.md`, `01-ARCHITECTURE.md` and `02-INTEGRATIONS.md` in `security-audit/`. Review them, then continue with phase 2.

## Run from the terminal (Copilot CLI)
From the project folder, run `copilot`, type `/agent`, choose `ai-security-agent` and enter any prompt below.

## Prompts for a full audit
Run in order, one new chat each, with the agent selected.

| Step | Prompt |
|---|---|
| 1 | `Run phase 1 (Discovery and architecture) for all repositories. Save output in security-audit/.` |
| Check | `Re-check the architecture and integration map against the code, find missed connections and list open questions.` |
| 2 | `Run phase 2 (Authentication). Read the discovery files first.` |
| 3 | `Run phase 3 (Authorization). Cover every endpoint and show the endpoint table.` |
| 4 | `Run phase 4 (Sessions).` |
| 5 | `Run phase 5 (Database and SQL injection). List every data access file as reviewed or not.` |
| 6 | `Run phase 6 (API and input validation).` |
| 7 | `Run phase 7 (Sensitive data, files and encryption).` |
| 8 | `Run phase 8 (Infrastructure and dependencies).` |
| 9 | `Run phase 9 (Jobs and integrations). Assess every connection by ID.` |
| 10 | `Run phase 10 (Attack scenarios), including flows that cross repositories.` |
| 11 | `Run phase 11 (Final reports).` |
| Verify | `Re-open every Critical and High finding, check file and line, and try to disprove it.` |
| Coverage | `Compare the file inventory with what you reviewed and audit what was missed.` |

## Prompts for quick checks
- `Check only <folder or file> for SQL injection.`
- `Review authorization on <API or controller> for IDOR and tenant isolation.`
- `Audit the changes in <file list> for new security risks.`
- `Show all external integrations of this project and how each is authenticated.`

## One-time setup per project (recommended)
Copy `templates/security-profile.md` to the main repo root and fill in repos, roles, tenant IDs and critical workflows.

## Use across many projects
Put the agent file in `agents/` in your organization's `.github-private` repository, or in `~/.copilot/agents/` for yourself.

## If it does not work
| Problem | What to try |
|---|---|
| Agent not in the dropdown | Check the path and the `.agent.md` ending, then reload VS Code. Update VS Code and Copilot. |
| Organization agent missing | Enable `github.copilot.chat.organizationCustomAgents.enabled` and check your Copilot policy. |
| Only one repo scanned | Add all repos to the workspace and name them in the prompt. |
| Scan stops or skips files | Run one folder or repo at a time: `Continue phase 5 for <repo>.` |

## Before you rely on the results
- Have a developer confirm Critical and High findings. The agent can miss issues or report false ones.
- Also run secret, dependency and static code scanners (CodeQL does not cover ColdFusion or classic ASP; consider Fixinator for CFML).
- Keep `security-audit/` private and add it to `.gitignore`.
