# packages 目录总览

这个目录收录 `packages/` 下每个包的中文说明，一个包一个文件。

| 包目录 | npm 包名 | 一句话说明 | 文档 |
|---|---|---|---|
| `agent` | `@earendil-works/pi-agent-core` | 有状态 agent 循环：消息、工具执行、事件流 | [agent.md](agent.md) |
| `ai` | `@earendil-works/pi-ai` | 统一的多厂商 LLM 访问层 | [ai.md](ai.md) |
| `chord` | `@earendil-works/chord` | 跨进程对象运行时：契约、文档、插件热重载 | [chord.md](chord.md) |
| `codemode` | `@earendil-works/pi-codemode` | 沙箱化 JavaScript，唯一能力是调用注入的工具 | [codemode.md](codemode.md) |
| `coding-agent` | `@earendil-works/pi-coding-agent` | Pi 编码 agent 的 CLI 与 SDK | [coding-agent.md](coding-agent.md) |
| `durable` | `@earendil-works/pi-durable` | 可持久化、可恢复的 agent harness | [durable.md](durable.md) |
| `env` | `@earendil-works/pi-env` | 通过 SSH 的远程执行环境（Rust daemon + 客户端） | [env.md](env.md) |
| `evals` | `@earendil-works/pi-evals` | 编码 agent 的行为评测套件（私有包） | [evals.md](evals.md) |
| `mcp` | `@earendil-works/pi-mcp` | 独立的 Model Context Protocol 客户端 | [mcp.md](mcp.md) |
| `schema` | `@earendil-works/pi-schema` | 不用 eval 的 JSON Schema 构建器与校验器 | [schema.md](schema.md) |
| `telemetry` | `@earendil-works/pi-telemetry` | 厂商中立的遥测契约与类型化 schema | [telemetry.md](telemetry.md) |
| `tui` | `@earendil-works/pi-tui` | 终端 UI 框架，差量渲染、无闪烁 | [tui.md](tui.md) |

## 分层关系

大致自底向上：

1. 叶子层：`schema`、`telemetry`、`tui`、`codemode`。
2. 模型层：`ai`（依赖 `schema`、`telemetry`）。
3. agent 层：`agent`（内存循环）与 `durable`（持久化 harness）。
4. 应用层：`coding-agent`（CLI/SDK）、`chord`（应用运行时）、`env`（远程执行）。
5. 配套：`mcp`（协议客户端）、`evals`（评测，私有）。

依赖关系：

- 叶子包：`schema`、`telemetry`、`tui`、`codemode`（只依赖 `quickjs-wasi`）。
- `ai` 依赖 `schema`（工具参数）与 `telemetry`（调用追踪）。
- `agent` 依赖 `ai`、`schema`。
- `chord` 依赖 `schema`、`telemetry`；`esbuild`、`ws`、`react` 是可选的 peer 依赖。
- `durable` 依赖 `chord`、`ai`、`codemode`、`schema`、`telemetry`（另有已发布的 `@earendil-works/pi-images`）。
- `env` 依赖 `chord`、`durable`。
- `mcp` 依赖 `schema`。
- `coding-agent` 依赖 `agent`、`ai`、`codemode`、`mcp`、`schema`、`tui`。
- `evals` 只是 devDependencies 里使用 `ai` 和 `coding-agent`，不发布。

## 怎么选

- 只想调模型：`ai`。
- 要一个带工具循环的 agent，但不要 CLI：`agent`；要崩溃后能恢复：`durable`。
- 要写终端应用：`tui`；要写 Pi 的插件/CLI：`coding-agent`。
- 要写跨进程、可热重载的应用后端：`chord`；远程跑工具：`env`。
- 让模型写脚本编排大量工具、避免工具结果灌满上下文：`codemode`。
- 需要执行模型给的 JSON 参数校验：`schema`。
