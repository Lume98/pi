# `@earendil-works/pi-coding-agent`（`packages/coding-agent`）

Pi 编码 agent 本体：`pi` 命令行工具和可嵌入的 TypeScript SDK。仓库里最上层、面向最终用户和插件作者的包。

## 解决什么问题

它把 `pi-ai`、`pi-agent-core`、`pi-tui`、`pi-mcp`、`pi-codemode` 组装成一个能实际干活的编码 agent：

- 内置 `read`、`bash`、`edit`、`write` 等文件与命令工具；
- 交互式 TUI、print 模式、JSON 事件流、RPC 四种运行方式；
- 会话管理：保存/恢复、分支、压缩（compaction）、导出 HTML；
- 扩展体系：extensions、skills、prompt templates、themes，可打包为 Pi packages 从 npm/git 安装；
- 模型与 provider 配置、OAuth 登录、MCP server 接入；
- 项目信任、权限与设置管理。

## 核心概念

- **Session**：一次对话及其消息、工具结果、模型选择、工作目录。`session-manager` 负责持久化，`compaction` 在上下文将满时摘要旧消息。
- **Tool**：实现 `pi-ai` 的工具接口，由 agent 循环调用。`src/core/tools/` 下是内置工具。
- **Extension**：进程内插件，可注册工具、命令、UI、事件钩子。`src/extensions/` 是加载器与内置扩展（含 codemode）。
- **Skill / Prompt template**：按需注入的系统提示片段和可复用提示词。
- **Pi package**：以 npm 或 git 分发的扩展/主题/技能集合，`src/core/package-manager.ts` 安装。
- **Mode**：`interactive`（TUI）、`print`、`json`、`rpc`（`src/modes/`）。`rpc-entry` 是独立入口。
- **MCP**：通过 `pi-mcp` 连接外部工具服务器（`src/core/mcp-servers.ts`）。

## 主要入口

| 入口 | 内容 |
|---|---|
| `pi`（bin） | `dist/bundle/cli.js`，打包后的 CLI |
| `@earendil-works/pi-coding-agent` | SDK：会话运行时、工具、扩展 API、设置 |
| `@earendil-works/pi-coding-agent/rpc-entry` | RPC 模式入口 |

## 目录速览

- `src/core/`：会话、工具、扩展、设置、模型、认证、MCP、压缩、导出等核心逻辑。
- `src/modes/`：四种运行模式。
- `src/cli/`：参数解析与子命令。
- `src/bun/`：单文件二进制入口；打包脚本在根目录 `scripts/build-coding-agent-bundle.mjs`。
- `install-lock/`：安装时锁定的依赖清单（`scripts/generate-coding-agent-install-lock.mjs` 生成）。
- `docs/`：面向用户的完整文档（安装、扩展、技能、RPC、SDK、MCP、模型配置等）。

## 依赖与位置

- 依赖：`pi-agent-core`、`pi-ai`、`pi-codemode`、`pi-mcp`、`pi-schema`、`pi-tui`，以及 `undici`、`diff`、`highlight.js`、`jiti` 等。
- 被依赖：`evals`（行为评测）。
- 根 `npm run build` 最后构建它，产出 `dist/bundle/cli.js`。

## 什么时候用它

- 直接使用 Pi：`npm i -g @earendil-works/pi-coding-agent` 或安装脚本。
- 写扩展/主题/技能：读 `packages/coding-agent/docs/extensions.md` 等。
- 在自己的程序里嵌入 Pi：用 SDK 或 RPC 入口。

## 相关文档

- `packages/coding-agent/README.md`
- `packages/coding-agent/docs/index.md`
