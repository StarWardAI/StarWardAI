# StarWard · 星之遥望

We build open-source AI agent execution infrastructure and terminal-native engineering agents for real-world software engineering and security workflows.

[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI) · [FluxOs](https://github.com/StarWardAI/FluxOs) · [Architecture](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md) · [简体中文](https://github.com/StarWardAI/StarWardAI/blob/main/README.zh-CN.md)

---

## Quick Install — FluxAgent TUI

Requires **Node.js >= 22.12** and `npm`:

```bash
curl -fsSL https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.ps1 | iex
```

Then run `fluxagent` in any project directory to launch the interactive TUI, or `fluxagent -p "..."` for headless CI and Unix pipeline automation.

---

## Open-Source Projects

| Project | License | Description |
| :--- | :--- | :--- |
| **[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI)** | Apache-2.0 | Native TypeScript terminal coding & security agent powered by FluxOs. Zero-React frame-diff viewport engine (`< 50ms` cold start), polyglot LSP navigation, OS-level sandboxing, Git worktree subagent orchestration, isolated `RED CHAT` security assessment mode, and headless JSON / NDJSON streaming CLI. |
| **[FluxOs](https://github.com/StarWardAI/FluxOs)** | MIT | Modular 10-package agent execution kernel providing deterministic tool contracts, OS sandboxes (macOS Seatbelt / Linux `bwrap`), hybrid model reasoning & prompt-cache continuity, append-only conversation journals, lifecycle hooks, MCP/Skills extensions, and tactical security primitives. |

---

## Core Design Principles

- **Controllable Execution** — Explicit capability profiles (`read-only`, `workspace-write`, `danger-full-access`), AST-level shell security analysis, and OS kernel sandboxing govern every file mutation and subprocess.
- **Verifiable Facts** — Tool outputs, process exit states, LSP diagnostics, and verification receipts are tracked independently from model claims.
- **Recoverable State** — Append-only event journals, dual conversation + Git shadow workspace checkpoints (`/rewind`), and deterministic context compaction keep long-horizon sessions resilient.
- **Extensible Runtime** — First-class support for MCP servers, Skills, lifecycle hooks, subagent worktree isolation, and headless SDK/CLI automation.

---

## FluxOs Kernel Architecture (10 Packages)

| Layer | Packages |
| :--- | :--- |
| Shared Foundations | `@fluxos/contracts` · `@fluxos/platform` |
| Models, Tools & Integrations | `@fluxos/models` · `@fluxos/tools` · `@fluxos/extensions` |
| Agent Execution & Security Kernel | `@fluxos/agent-runtime` · `@fluxos/geek` |
| State & Lifecycle | `@fluxos/conversations` · `@fluxos/profiles` |
| Presentation | `@fluxos/presentation` |

Detailed package boundaries and dependency rules are documented in [docs/architecture/packages.md](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md).
