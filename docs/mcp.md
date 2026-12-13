# `@earendil-works/pi-mcp`（`packages/mcp`）

独立的 Model Context Protocol（MCP）客户端。不依赖官方 MCP SDK；唯一的 Pi 依赖是 `pi-schema`（用于配置 schema）。Pi 的编码 agent 通过它连接外部 MCP server，其他应用也可以单独使用。

## 解决什么问题

MCP 有多种传输（stdio、Streamable HTTP、管道）和两个世代的协议（有 `initialize` 握手的旧版，和 `2026-07-28` 的无状态新版）。自己处理请求关联、初始化、超时、取消、服务端反向请求很容易出错。这个包把传输和客户端核心分开：

- **transport** 只管分帧和 I/O，把单条 JSON-RPC 消息交给客户端；
- **`McpClient`** 管请求关联、初始化、超时、取消、服务端请求和协议级辅助。

## 核心概念

- **传输**：
  - `StdioTransport`：启动子进程（`command`/`args`）。
  - `StreamableHttpTransport`：远程 HTTP，可注入 `fetch`（代理或自定义网络）。
  - `PipeTransport`：对"别处已启动的程序"说 stdio 分帧（例如另一台机器）；`@earendil-works/pi-env` 的 `openProcess()` 直接返回可用的 pipe。
  - 内存测试传输：`@earendil-works/pi-mcp/testing`。
- **协议版本协商**：客户端先发 `initialize`，旧版 server 照常工作；只有当 server 拒绝 `initialize`（JSON-RPC 错误或 HTTP 400）时才发 `server/discover`，若 server 列出 `2026-07-28` 就切到无状态版本。也可显式 `protocol: "2026-07-28"`。都失败时 `connect()` 抛 `McpInitializeRejectedError`。
- **无状态版本行为**：每个请求带协议版本、客户端信息与能力；需要输入的结果（`input_required`）用对应方法的 handler 应答后重发；HTTP 上发 `Mcp-Method`/`Mcp-Name`/`Mcp-Param-*` 头；用 `server/discover` 代替 `ping`。
- **扩展**：`capabilities.extensions` 声明（如 `io.modelcontextprotocol/files` 文件上传）；`onExtensionResult` 处理扩展自己的结果类型并返回 `requestState`。
- **通知**：`listen(filter)` 打开 `subscriptions/listen` 流，接收 `notifications/tools/list_changed` 等。
- **OAuth**：`@earendil-works/pi-mcp/oauth`。
- **配置**：`/config-schema` 提供 MCP server 配置的 JSON Schema。

## 主要入口

| 导入 | 内容 |
|---|---|
| `@earendil-works/pi-mcp` | `McpClient`、三种传输、工具/资源/提示相关类型 |
| `/oauth` | OAuth 客户端流程 |
| `/config-schema` | 配置 schema |
| `/testing` | 测试用传输与辅助 |

```ts
const client = new McpClient({ name: "my-client", version: "1.0.0" });
await client.connect(new StdioTransport({ command: "npx", args: ["-y", "..."] }));
const tools = await client.listTools();
```

## 依赖与位置

- 依赖：`pi-schema`（工具 schema）、`cross-spawn`（可移植地启动子进程）。
- 被依赖：`coding-agent`（MCP server 接入）。
- 协议实现细节在 `src/protocol/`，传输在 `src/transports/`。

## 什么时候用它

需要连接 MCP server 获取工具/资源/提示，又不想引入官方 SDK 或完整 Pi 时。

## 相关文档

- `packages/mcp/README.md`（协议版本、扩展、OAuth、配置格式）
- `packages/mcp/THIRD_PARTY_NOTICES`
