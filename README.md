# StarWard · 星之遥望

Open-source TypeScript tools and runtime libraries for terminal coding workflows.

[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI) · [FluxOs](https://github.com/StarWardAI/FluxOs) · [Architecture](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md) · [简体中文](https://github.com/StarWardAI/StarWardAI/blob/main/README.zh-CN.md)

---

## Install FluxAgent TUI

Requires **Node.js >= 22.12** and `npm`:

```bash
curl -fsSL https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.ps1 | iex
```

Run `fluxagent` in any project directory to start the interactive terminal UI, or `fluxagent -p "..."` for non-interactive CLI and CI scripts.

---

## Repositories

| Repository | License | Summary |
| :--- | :--- | :--- |
| **[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI)** | Apache-2.0 | TypeScript terminal coding CLI and TUI built on FluxOs. Includes a row-diff terminal renderer, LSP navigation, OS sandboxing, Git worktree subagents, and JSON / NDJSON CLI output. |
| **[FluxOs](https://github.com/StarWardAI/FluxOs)** | MIT | 9 TypeScript runtime packages for model streaming, file/shell/LSP tools, OS sandboxing (macOS Seatbelt / Linux `bwrap`), conversation storage, configuration profiles, hooks, and MCP/Skills extensions. |

---

## FluxOs Packages (9 Packages)

| Area | Packages |
| :--- | :--- |
| Types & Platform Utilities | `@fluxos/contracts` · `@fluxos/platform` |
| Models, Tools & Extensions | `@fluxos/models` · `@fluxos/tools` · `@fluxos/extensions` |
| Agent Loop & Subagents | `@fluxos/agent-runtime` |
| Sessions & Profiles | `@fluxos/conversations` · `@fluxos/profiles` |
| Diff & Output Formatting | `@fluxos/presentation` |

Package boundaries and dependency rules are documented in [docs/architecture/packages.md](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md).
