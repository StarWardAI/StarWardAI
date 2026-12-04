# 星之遥望 · StarWard

专注于面向真实软件工程与安全评估场景的开源 AI Agent 执行基础设施与原生终端编码智能体。

[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI) · [FluxOs](https://github.com/StarWardAI/FluxOs) · [架构文档](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md) · [English](https://github.com/StarWardAI/StarWardAI/blob/main/README.md)

---

## 一键安装 FluxAgent TUI

需本机已安装 **Node.js >= 22.12** 与 `npm`：

```bash
curl -fsSL https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.sh | bash
```

Windows（PowerShell）：

```powershell
irm https://raw.githubusercontent.com/StarWardAI/FluxAgent-TUI/main/install.ps1 | iex
```

安装完成后，在任意工程目录执行 `fluxagent` 即可启动交互式终端界面，或通过 `fluxagent -p "..."` 运行无头 CI / 管道自动化模式。

---

## 开源项目

| 项目 | 许可证 | 说明 |
| :--- | :--- | :--- |
| **[FluxAgent-TUI](https://github.com/StarWardAI/FluxAgent-TUI)** | Apache-2.0 | 基于 FluxOs 内核构建的原生 TypeScript 终端编码与安全智能体。采用零 React/Ink 依赖的自研帧差分视口渲染引擎（冷启动 `< 50ms`），支持多语言 LSP 语义导航、OS 级内核沙盒、Git Worktree 并发子智能体编排、`RED CHAT` 隔离安全评估模式，以及完整的 JSON / NDJSON 无头流式协议。 |
| **[FluxOs](https://github.com/StarWardAI/FluxOs)** | MIT | 由 10 个独立构建包组成的开源 Agent 执行内核，提供确定性工具契约、OS 沙盒隔离（macOS Seatbelt / Linux `bwrap`）、混合推理与前缀缓存连续性管理、追加式会话事件日志、生命周期 Hooks、MCP/Skills 扩展体系与隔离安全内核。 |

---

## 核心工程原则

- **可控的工具与命令执行** — 基于能力剖面（`read-only` / `workspace-write` / `danger-full-access`）、Shell AST 静态安全分析与 OS 内核级沙盒严格约束每一次文件写入与子进程调用。
- **可核验的执行事实** — 独立记录工具返回、进程退出码、LSP 诊断与验证回执，将客观执行事实与模型表述严格解耦。
- **可恢复的任务状态** — 通过追加式事件日志、对话与代码双轨影子检查点（`/rewind`）及确定性上下文压缩保障长周期复杂任务的稳定性。
- **开放的集成扩展** — 原生支持 MCP 服务、Skills 技能包、16 类生命周期 Hooks、Worktree 隔离并发子代理与无头自动化集成。

---

## FluxOs 内核架构（10 个核心包）

| 层次 | 核心包 |
| :--- | :--- |
| 共享契约与平台底座 | `@fluxos/contracts` · `@fluxos/platform` |
| 模型、工具与外部集成 | `@fluxos/models` · `@fluxos/tools` · `@fluxos/extensions` |
| 智能体执行与安全内核 | `@fluxos/agent-runtime` · `@fluxos/geek` |
| 会话持久化与配置管理 | `@fluxos/conversations` · `@fluxos/profiles` |
| 跨宿主呈现协议 | `@fluxos/presentation` |

各包职责边界与单向依赖规则详见 [FluxOs 架构文档](https://github.com/StarWardAI/FluxOs/blob/main/docs/architecture/packages.md)。
