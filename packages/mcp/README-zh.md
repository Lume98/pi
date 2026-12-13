# @earendil-works/pi-mcp

一个小型、独立的模型上下文协议（Model Context Protocol）客户端。它不依赖官方 MCP SDK，也不依赖其他 pi 包。

本包提供一个与传输无关的客户端核心、stdio 与 Streamable HTTP 传输、一个通过管道连接到在别处启动的程序的 stdio 传输，以及一个内存内的测试传输。

## 用法

```typescript
import { McpClient, StdioTransport } from "@earendil-works/pi-mcp";

const transport = new StdioTransport({
	command: "npx",
	args: ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"],
});
const client = new McpClient({
	name: "my-client",
	version: "1.0.0",
	roots: [{ uri: "file:///workspace", name: "workspace" }],
});

await client.connect(transport);
const tools = await client.listTools();
const result = await client.callTool("search", { query: "MCP" });
await client.close();
```

对于远程服务器，使用 `new StreamableHttpTransport({ url, headers })`。可以为代理或自定义网络注入 fetch。

MCP 传输负责分帧和 I/O。它把单条 JSON-RPC 消息投递给 `McpClient`；客户端负责请求关联、初始化、超时、取消、服务器请求和协议级辅助函数。

### 协议版本

MCP `2026-07-28` 是一个无状态修订：没有 `initialize` 握手，也没有会话，每个请求都在 `_meta` 中携带协议版本以及客户端的信息和能力。更早的修订以 `initialize` 开始。

`McpClient` 先发送 `initialize`，因此所有更早修订的服务器看到的仍是它们一直看到的内容。同时支持两种修订的服务器会响应它，并停留在较早的修订上。只有当服务器拒绝 `initialize`（以 JSON-RPC 错误，或通过 HTTP 状态 400）时，客户端才会发送 `server/discover`，并在服务器列出 `2026-07-28` 时使用该修订。当 `server/discover` 也失败时，`connect()` 以 `McpInitializeRejectedError` 失败（`rejection`、`discoverError`）。有些只支持 `2026-07-28` 的 stdio 服务器在拒绝 `initialize` 后会退出，或在该进程上拒绝 `server/discover`；以 `protocol: "2026-07-28"` 连接的新进程可与它们配合，pi 的 coding agent 就是这样做的。`protocol: "2026-07-28"` 跳过 `initialize`，只使用无状态修订，对同时支持两种修订的服务器也是如此。

在无状态修订上，客户端会：

- 用输入请求方法的处理器（来自 `roots` 的 `roots/list`，或用 `setRequestHandler` 注册的处理器）响应要求输入的（`resultType: "input_required"`）结果，并携带这些答案重新发送该请求。没有对应处理器的输入会使请求失败。
- 通过 HTTP（具有 `sendsHeaders` 的传输）时，发送 `Mcp-Method`、`Mcp-Name` 以及工具的 `x-mcp-header` 注解所要求的 `Mcp-Param-*` 头，略去注解无效的工具（通过 `onError` 报告），并在服务器报告头不匹配时重新列出一次工具。
- 当设置了该选项时，在每个请求中按 `logLevel` 请求日志消息。
- 用 `server/discover` 做 ping，因为该修订没有 `ping`。

#### 扩展

MCP 扩展（例如用于文件上传的 `io.modelcontextprotocol/files`）在 `capabilities.extensions` 中声明，该字段随每个请求发送；`serverCapabilities.extensions` 保存服务器支持的内容。扩展自身结果类型的结果会使请求失败，除非该请求指定了 `onExtensionResult`。其处理器接收完整结果，执行扩展要求的工作，并返回用于继续的 `requestState`；客户端携带该 `requestState` 重新发送同一个请求（相同的 params 和 headers，新的 id）。如果处理器抛出异常，或后续尝试失败，则不会再次发送。

```typescript
const client = new McpClient({
	name: "my-app",
	version: "1.0.0",
	capabilities: { extensions: { "io.modelcontextprotocol/files": { upload: {} } } },
});
await client.connect(transport);
const result = await client.callTool("save_to_folder", args, {
	onExtensionResult: async ({ resultType, uploads, requestState }, { signal }) => {
		if (resultType !== "upload_required" || typeof requestState !== "string") throw new Error("Unexpected result");
		await uploadFiles(uploads, signal); // the host checks the targets and sends the bytes
		return { requestState };
	},
});
```

`listen(filter)` 打开一个 `subscriptions/listen` 流，这类服务器需要该流才能向 `onNotification` 监听器发送如 `notifications/tools/list_changed` 的通知。它在服务器确认该流后兑现（resolve），并给出它同意的通知类型；`closed` 在流结束时结算，`close()` 结束它。

### 在别处启动的 stdio 服务器

`PipeTransport` 在由其他东西启动的程序（例如在另一台机器上）之上使用 MCP 的 stdio 分帧。`open` 启动该程序，把它的 stdout 和 stderr 接到给定的处理器，并返回一个 `McpPipe`（`write`、`closeStdin`、用于杀死的 `close`，以及一个 `exited` promise）。`@earendil-works/pi-env` 的 `openProcess()` 无需适配器即可返回一个：

```typescript
import { openProcess } from "@earendil-works/pi-env";
import { PipeTransport } from "@earendil-works/pi-mcp";

const transport = new PipeTransport({
	open: (handlers) => openProcess(connection, { cwd, argv, ...handlers }),
});
await client.connect(transport);
```

关闭传输会关闭程序的 stdin；如果程序在 `closeTimeoutMs`（默认 2000）之后仍未退出，则将其杀死。程序结束时传输关闭。

### 供 LLM 使用的工具

`toLlmContent(result)` 把 `CallToolResult` 转换为供模型使用的文本和图像内容，形状与 `@earendil-works/pi-ai` 的 `TextContent` 和 `ImageContent` 一致。文本和图像直接传递，内嵌的文本和图像资源被展开，音频、资源链接和二进制资源变成简短的文本占位符。没有内容块但有 `structuredContent` 的结果会变成其 JSON。

把 MCP 工具包装为 `pi-agent-core` 的 `AgentTool`：

```typescript
import type { AgentTool } from "@earendil-works/pi-agent-core";
import { toLlmContent } from "@earendil-works/pi-mcp";

const tools: AgentTool[] = (await client.listTools()).map((tool) => ({
	// Providers allow at most 64 characters of [A-Za-z0-9_-].
	name: `mcp_${tool.name}`.replace(/[^A-Za-z0-9_-]/g, "_").slice(0, 64),
	label: tool.title ?? tool.name,
	description: tool.description ?? tool.name,
	// Providers require an object schema, and some reject one without `properties`.
	parameters: { ...tool.inputSchema, type: "object", properties: tool.inputSchema.properties ?? {} },
	execute: async (_toolCallId, params, signal) => {
		const result = await client.callTool(tool.name, params as Record<string, unknown>, { signal });
		// MCP reports tool failures in the result instead of as a protocol error.
		return { content: toLlmContent(result), details: undefined, isError: result.isError === true };
	},
}));
```

对于像 pi 的 coding agent 那样命名工具的应用：`createMcpToolName(server, tool, isTaken)` 构建 `mcp__<server>__<tool>`，限制在提供商接受的字符和 64 字符长度内，对长名称以及 `isTaken` 报告为已被其他工具使用的名称附加哈希后缀。`mcpNamespace(server)` 是某服务器工具名的前缀。`normalizeMcpInputSchema()` 把输入 schema 转换为带 `properties` 的对象 schema，`limitMcpContent(content, saveOutput)` 通过截去中间部分，把面向模型的文本限制在 `MCP_OUTPUT_MAX_BYTES`（20KB）以内；给出 `saveOutput` 时，它会存储完整文本并返回模型可读取它的路径。`toMcpModelContent(server, result, { saveOutput, readResourceTool })` 像 pi 那样为模型转换结果的各个块：文本块作为文本，二进制资源通过 `saveOutput` 保存，资源链接指向 `readResourceTool`。`createMcpResultSchema(tool.outputSchema)` 是面向程序（例如 code mode 脚本）的输出 schema，这些程序会拿到工具的完整 `CallToolResult`，其中工具自己的输出 schema 作为 `structuredContent`。

[mcp-codemode 示例](https://github.com/earendil-works/pi/tree/main/packages/agent/examples/mcp-codemode) 还会转发进度、传递 `structuredContent`，并让 `@earendil-works/pi-codemode` 脚本调用这些工具。

### OAuth

`@earendil-works/pi-mcp/oauth` 提供 MCP OAuth 客户端的一个子集，不依赖官方 SDK：

```typescript
import { McpClient, StreamableHttpTransport } from "@earendil-works/pi-mcp";
import {
	adaptOAuthProvider,
	authorizeMcp,
	McpOAuthAuthorizationRequiredError,
	McpOAuthProvider,
	OAuthCallbackServer,
} from "@earendil-works/pi-mcp/oauth";

const serverUrl = "https://mcp.example.com/mcp";
const callback = await OAuthCallbackServer.listen();
let authorizationUrl: URL | undefined;
const oauth = new McpOAuthProvider({
	serverUrl,
	redirectUrl: callback.redirectUrl,
	clientMetadata: { client_name: "My MCP client" },
	onRedirect: (url) => {
		authorizationUrl = url;
	},
});

const connect = () => {
	const client = new McpClient({ name: "my-client", version: "1.0.0" });
	return {
		client,
		connected: client.connect(
			new StreamableHttpTransport({ url: serverUrl, authProvider: adaptOAuthProvider(oauth) }),
		),
	};
};

const first = connect();
try {
	await first.connected;
} catch (error) {
	if (!(error instanceof McpOAuthAuthorizationRequiredError)) throw error;
	const state = await oauth.state();
	const result = callback.waitForCallback(state);
	// Open authorizationUrl in the user's browser here.
	const { code } = await result;
	await authorizeMcp(oauth, { serverUrl, authorizationCode: code });
}

const { client, connected } = connect();
await connected;
```

为持久化凭据，把 `McpOAuthStateStore` 注入 `McpOAuthProvider`。本包不会打开浏览器，也不会选择凭据的存储位置。

#### 分两半的登录

`startMcpSignIn()` 和 `completeMcpSignIn()` 执行 pi 使用的登录，两者被拆分，使后半段可以在另一个请求中用同一个状态存储运行（一个 `McpOAuthServerStore`：带刷新锁的状态存储）。调用方选择重定向 URI：回环地址，或它自己的 https 回调路由。`startMcpSignIn()` 会先在存储的刷新锁下尝试刷新已存储的 token，因此绝不要持有该锁时调用它；它的 `redirect` 结果是纯数据，应用可以在响应到达前持久化它。向 `completeMcpSignIn()` 传入相同的选项，包括你选择的重定向 URI（不是 `started.redirectUrl`，那可能是针对该 MCP 服务器的变体）。

```typescript
import { completeMcpSignIn, responseFromRedirectUrl, startMcpSignIn } from "@earendil-works/pi-mcp/oauth";

const signIn = { serverUrl, store, settings: {}, redirectUrl: "https://app.example/mcp/callback", clientName: "My app" };
const started = await startMcpSignIn(signIn);
if (started.kind === "redirect") {
	// Send the browser to started.authorizationUrl; keep `started` until the response arrives.
	// Later, a callback route builds { code, state, iss } from its query; a pasted URL goes through:
	const response = responseFromRedirectUrl(pastedUrl, started);
	await completeMcpSignIn({ ...signIn, authorization: started, response });
}
```

对于在同一台机器上的浏览器，`listenForLoopbackSignIn()` 启动一个回环回调服务器并返回其重定向 URI，`waitForLoopbackSignIn()` 等待其上的响应，或等待粘贴的重定向 URL。`clientMetadataDocuments` 让支持 Client ID Metadata Documents 的授权服务器通过应用发布的文档来识别应用，而不是注册客户端。`createMcpAuthProvider()` 是连接所用的匹配 `AuthProvider`：它刷新已存储的 token，并在用户必须登录时抛出 `McpOAuthAuthorizationRequiredError`。

OAuth 实现改编自 MIT 许可的 Model Context Protocol TypeScript SDK v1.29.0。其许可证包含在 `THIRD_PARTY_NOTICES/` 下。

### 配置

`validateMcpServerConfig(name, entry, options)` 校验 MCP 客户端共享的 `mcpServers` 形状中的一个条目：stdio 服务器（`command`、`args`、`env`、`cwd`）、Streamable HTTP 服务器（`url`、`headers`、`oauth`），以及 `enabled`、`description`、`timeout` 和 `protocol`。它返回 `{ kind: "stdio" | "http", config }` 或 `{ kind: "invalid", error }`。它不认识的字段留在 `config` 中，类型为 `unknown`，由应用随后检查，在相关处依 `kind` 而定。解析 `${VAR}` 引用和相对路径留给应用。`oauth.clientRegistration: "cimd"` 仅在提供 `options.checkMetadataDocumentCallback` 时被接受，该回调检查应用的 Client ID Metadata Documents 列出了该回调。

```typescript
import { validateMcpServerConfig } from "@earendil-works/pi-mcp";

for (const [name, entry] of Object.entries(file.mcpServers)) {
	const result = validateMcpServerConfig(name, entry);
	if (result.kind === "invalid") errors.push(result.error);
	else if (result.config.shared !== undefined && typeof result.config.shared !== "boolean") {
		errors.push(`server "${name}": shared must be a boolean`);
	} else servers.set(name, result);
}
```

对于没有 `command`、`url` 或 `type` 的条目，`isMcpServerOverride(entry)` 为 true，应用会把它们视为覆盖另一个文件中定义的服务器的少数字段。

`@earendil-works/pi-mcp/config-schema` 具有与 JSON Schema 相同的形状，用 [`@earendil-works/pi-schema`](../schema/README.md) 构建；上面的配置类型由它派生。`McpStdioServerSchema` 和 `McpHttpServerSchema` 是封闭的条目 schema，例如用于配置文件的编辑器 schema。添加自有字段的应用使用同一份 pi-schema 副本，从属性映射（`mcpStdioServerProperties`、`mcpHttpServerProperties`、`mcpServerBaseProperties`、`mcpOAuthProperties`）构建其条目。它不表达跨字段规则（传输选择、端口一致、`cimd`）：对已加载文件的检查仍然是 `validateMcpServerConfig`。

```typescript
import { mcpServerBaseProperties, mcpStdioServerProperties } from "@earendil-works/pi-mcp/config-schema";
import { bool, obj, opt } from "@earendil-works/pi-schema";

const StdioEntrySchema = obj({ ...mcpStdioServerProperties, ...mcpServerBaseProperties, shared: opt(bool()) });
```

## 支持的协议面

- MCP 协议版本 `2025-11-25`，接受协商 `2025-06-18`、`2025-03-26` 或 `2024-11-05` 的服务器
- 对拒绝 `initialize` 的服务器使用无状态修订 `2026-07-28`（见[协议版本](#protocol-versions)），包括 `server/discover`、多轮请求和 `Mcp-*` HTTP 头
- 初始化与 `notifications/initialized`
- ping
- 分页的 `tools/list`
- `tools/call`，包括结构化内容
- 进度通知与超时续期
- 请求取消
- Streamable HTTP 会话、带重连的服务器到客户端 GET 流，以及用 `Last-Event-ID` 恢复中断的响应流
- 按规范关闭 stdio（关闭 stdin，然后 SIGTERM，然后 SIGKILL），作用于服务器的整个进程组
- 通过调用方提供的管道使用 stdio（`PipeTransport`）
- 服务器的 `ping` 和 `roots/list` 请求
- 通过通用通知 API 的日志和工具列表变更通知
- OAuth 受保护资源和授权服务器发现
- PKCE 授权码流程、动态客户端注册、token 刷新（并发的 401 共享一次刷新），以及针对 `insufficient_scope` 的升级授权

批量 JSON-RPC 消息、旧版 HTTP+SSE、服务器、sampling 和 tasks 不属于初始核心。

## 测试

`@earendil-works/pi-mcp/testing` 导出 `createInMemoryTransportPair()`，用于客户端和适配器测试。
