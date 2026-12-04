# 星之遥望 · StarWard

面向软件开发流程的开源 TypeScript 终端编码工具与运行时库。

[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI) · [FluxOs](https://github.com/StarWardAI/FluxOs) · [架构文档](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md) · [English](https://github.com/StarWardAI/StarWardAI/blob/main/README.md)

---

## 安装 FluxAgent TUI

需本机已安装 **Node.js >= 22.12** 与 `npm`：

```bash
curl -fsSL https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.sh | bash
```

Windows（PowerShell）：

```powershell
irm https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.ps1 | iex
```

在项目目录执行 `fluxagent` 启动交互式终端界面，或执行 `fluxagent -p "..."` 运行非交互式命令行模式。

---

## 开源仓库

| 仓库 | 许可证 | 说明 |
| :--- | :--- | :--- |
| **[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI)** | Apache-2.0 | 基于 FluxOs 构建的 TypeScript 终端编码 CLI / TUI，包含行级差分终端渲染器、LSP 代码导航、OS 沙盒隔离、Git Worktree 子代理以及 JSON / NDJSON 命令行输出。 |
| **[FluxOs](https://github.com/StarWardAI/FluxOs)** | MIT | 由 9 个 TypeScript 运行时包组成，提供模型流式调用、文件/Shell/LSP 工具、OS 沙盒（macOS Seatbelt / Linux `bwrap`）、会话存储、配置管理、Hooks 以及 MCP/Skills 扩展。 |

---

## FluxOs 包结构（9 个包）

| 模块分类 | 包名 |
| :--- | :--- |
| 类型定义与平台工具 | `@fluxos/contracts` · `@fluxos/platform` |
| 模型、工具与外部扩展 | `@fluxos/models` · `@fluxos/tools` · `@fluxos/extensions` |
| Agent 循环与子代理 | `@fluxos/agent-runtime` |
| 会话存储与配置管理 | `@fluxos/conversations` · `@fluxos/profiles` |
| Diff 与输出格式化 | `@fluxos/presentation` |

包边界与依赖规则详见 [FluxOs 架构文档](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md)。
