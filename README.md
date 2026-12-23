# AI Agent Configuration Templates

Shared engineering instructions and specialist roles for Codex and GitHub Copilot in VS Code. Designed for minimal changes, proportionate testing, and selective, centralized delegation.

## Contents

- [AGENTS.md](AGENTS.md) covers engineering principles, style, testing, and the [shared effort budget](AGENTS.md#shared-effort-budget).
- [Copilot instructions](.github/copilot-instructions.md) point to the shared rules and any applicable language instructions.
- [Language instructions](.github/instructions/) provide Python and TypeScript conventions with `applyTo` patterns.
- [Agent definitions](.github/agents/) cover the Orchestrator, Pragmatic Coder, Focused Debugger, and Reviewer.
- `scripts/install.ps1`: one-time, non-overwriting installation into a repository.

## Install (Windows PowerShell)

From the configuration repository:

```powershell
.\scripts\install.ps1 -Target 'C:\Projects\MyApp' -Language typescript
```

For both languages:

```powershell
.\scripts\install.ps1 -Target 'C:\Projects\MyApp' -Language both
```

To select agents:

```powershell
.\scripts\install.ps1 -Target 'C:\Projects\MyApp' -Language python -Agents orchestrator,pragmatic-coder,focused-debugger
```

The installer **skips existing destination files**, installs the remaining files, and reports which were skipped. It never overwrites. Existing files can be reconciled manually. Files are copied, not linked or auto-updated.

## Installed paths

```text
project/
  AGENTS.md
  .github/
    copilot-instructions.md
    instructions/
      python.instructions.md       # when selected
      typescript.instructions.md   # when selected
    agents/
      orchestrator.agent.md
      pragmatic-coder.agent.md
      focused-debugger.agent.md
      reviewer.agent.md
```

## Using Codex

Open the target repository in Codex and start a new conversation. Codex reads the root `AGENTS.md`, which directs the primary agent to the installed Orchestrator and tells agents how to find language rules. With the Orchestrator installed, you can ask for a task normally or request a specialist explicitly.

For example, try "Delegate a review of my current diff to the Reviewer. Report findings without editing files." Check the subagent activity to see whether Codex delegated the review.

This setup uses general-purpose Codex subagents with instructions from the shared Markdown files. It does not register native Codex agents. Copilot's `tools` field does not restrict Codex permissions, so the Reviewer relies on its written read-only instructions.

When updating manually, copy [the Copilot instructions](.github/copilot-instructions.md) to the same path in the project. If the file already exists, merge the shared guidance and keep the project-specific links.

Merge [AGENTS.md](AGENTS.md) into the project root and preserve local rules. Keep the `Shared effort budget` and `Communication` headings so links from the agents still work. Copy the selected files from `.github/agents/` and `.github/instructions/` into the same paths in the project. Both folders sit two levels below the root, so `../../AGENTS.md` works here and in the installed copies.

## Using GitHub Copilot in VS Code

1. Open the target repository in VS Code with the **GitHub Copilot** agent harness.
2. Select **Orchestrator** as your working agent. It handles simple tasks itself and delegates focused work to the specialists when warranted.
3. In Copilot Chat, verify that subagent invocation is available/enabled (the `agent` / `runSubagent` capability, depending on the interface).
4. Check **Chat: Open Customizations** to confirm the installed agents and instructions are discovered.
5. Add project-specific instructions only as needed. Avoid duplicating or contradicting `AGENTS.md`.

The Orchestrator has the `agent` tool and is instructed to delegate only to the three named specialists; this is **not** an enforced allowlist in the GitHub Copilot harness. Specialists do not delegate further. The [shared effort budget](AGENTS.md#shared-effort-budget) guides the agents. The runtime does not enforce it.

## Documentation

- https://developers.openai.com/codex/guides/agents-md/
- https://developers.openai.com/codex/subagents/
- https://code.visualstudio.com/docs/agent-customization/custom-agents
- https://code.visualstudio.com/docs/agents/run/subagents
- https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference
