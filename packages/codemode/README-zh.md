# @earendil-works/pi-codemode

在 QuickJS 虚拟机（编译为 WebAssembly）中运行由模型编写的 JavaScript，其中唯一的能力是调用注入的工具。嵌套的工具调用不会进入 LLM 上下文，只有脚本的输出和返回值会。

脚本使用 `tools`、`ALL_TOOLS`、`text`、`image`、`exit`、`store` 和 `load`，并可以用 `// @options:` 行开头。coding agent 用它实现内置的 `codemode` 工具。它不依赖 pi，也可以单独使用，把任意函数（远程 API、MCP 服务器、应用服务）暴露给模型编写的脚本。

该包运行在两类环境中。每类都有自己的沙箱类，但它们共享同一套 API、同一个脚本环境和同一种结果格式：

| 环境 | 沙箱 | 导入自 | 脚本运行位置 |
| --- | --- | --- | --- |
| Node 和 Bun | `CodemodeSandbox` | `@earendil-works/pi-codemode` | 每次执行一个 worker 线程 |
| Cloudflare Workers 和 Durable Objects | `RemoteCodemodeSandbox` | `@earendil-works/pi-codemode/portable` | 单独部署的 Worker 中的 Durable Object |

参见[在 Node 和 Bun 上使用](#usage-on-node-and-bun)和[在 Cloudflare Workers 上使用](#usage-on-cloudflare-workers)。第三个沙箱 `InlineCodemodeSandbox` 在调用线程上运行脚本，适用于其他运行时，或在可以接受阻塞调用方时用于 Cloudflare。

## 在 Node 和 Bun 上使用

```ts
import { CodemodeSandbox } from "@earendil-works/pi-codemode";

const sandbox = new CodemodeSandbox({
	timeoutMs: 60_000,
	tools: [
		{
			name: "read",
			execute: async (args, { signal }) => {
				const { path } = args as { path: string };
				return await readFile(path, "utf8");
			},
		},
	],
});

const result = await sandbox.execute(`
	const source = await tools.read({ path: "package.json" });
	text("bytes " + source.length);
	return JSON.parse(source).name;
`);

console.log(result.output); // [{ type: "text", text: "bytes 1234" }]
if (result.ok) console.log(result.value); // "@earendil-works/pi-codemode"
else console.error(result.error.kind, result.error.message);

await sandbox.close();
```

`code` 是一个 async 函数的主体：`return` 和顶层 `await` 均可使用。在脚本内部，无论使用哪个沙箱：

- `tools.<name>(args)` 返回一个 promise。参数和结果都会经过一次 JSON 往返。抛异常的工具会以携带相同消息的 `Error` 拒绝。工具名也作为标识符暴露：标识符中不合法的字符会变成 `_`（`toCodemodeIdentifier`），因此 `my-tool` 既是 `tools.my_tool`，也是 `tools["my-tool"]`。
- `ALL_TOOLS` 列出每个工具的 `{ name, description }`，其中 `name` 是标识符。
- `text(value)` 向 `result.output` 追加一个文本项；非字符串值会先做 JSON 字符串化。`console.log/info/warn/error/debug` 追加带 `console: true` 的文本项。
- `image(urlOrItem)` 追加一个图像项。它接受 base64 的 `data:` URL、`{ image_url }`，或图像块（`{ type: "image", data, mimeType }`，MCP 工具和 `@earendil-works/pi-ai` 产生的就是这种形式）。远程 URL 会被拒绝。
- `exit()` 立即成功结束脚本，保留其输出和 store 写入。
- 传给沙箱的 `globals` 会作为顶层函数调用，例如宿主提供的辅助函数 `image(ref)`。它们的行为类似工具，但不会被记录到 `result.calls`。像 `models.classify` 这样的名称会把函数放到一个冻结的 `models` 对象上。使用 `spread: true` 时，`execute` 会收到全部调用参数组成的数组，而不是第一个参数；`signature` 会替换根据 schema 生成的声明。
- `store(key, value)` 和 `load(key)` 同步读写 JSON 值。参见 [存储](#store)。
- 除此之外没有别的：没有定时器、`fetch`、`process`、`require`、模块或 `WebAssembly`。`eval` 和 `Function` 可用，但只会在同一个 VM 内产生更多代码。

`timeoutMs: Infinity` 会禁用截止时间；脚本随后会一直运行，直到自身结束或 `signal` 中止它。如果脚本等待一个没有任何东西能兑现的 promise（没有挂起的工具调用，且 VM 没有定时器或 I/O），它会立即失败而不是挂起。

`memoryLimitBytes` 限制 VM 的堆大小。超出限制的分配会在脚本内部以 `InternalError: out of memory` 失败。

中止、超时和 `close()` 会请求终止 worker，但不等待 worker 退出。在 Bun 上，诸如耗时较长的 `String.prototype.indexOf` 这类内置函数可能不会轮询 QuickJS 的中断处理器，因此其 worker 可能在函数返回前持续计算。停止操作在请求终止后会 unref worker，因为 `terminate()` 在内部会 ref 它。这并不保证计算已经停止。在 Bun 1.4.0 上，即使有 `unref()`，挂起的 `terminate()` 仍可能延迟宿主进程退出；取消结果和 `close()` 不会等待它。

限制并发数的宿主可以用 `onWorkerStarted(exited)` 跟踪 worker 的实际生命周期，该回调会为 `execute()` 或 `start()` 启动的每个 worker 调用。其 promise 在该 worker 退出时兑现，而不是在脚本结果结束时：

```ts
const workers = new Set<Promise<void>>();
const sandbox = new CodemodeSandbox({
	onWorkerStarted(exited) {
		workers.add(exited);
		void exited.then(() => workers.delete(exited));
	},
});
```

在 `exited` 兑现前一直占用一个并发槽位。`close()` 不会等待这些 promise。

要实施准入限制，请传入 `acquireWorker()`。它在 WASM 加载之后、每次创建 worker 之前同步运行。抛出异常可在不启动 worker 的情况下拒绝本次执行；否则返回一个释放回调。沙箱会在 worker 实际退出时或 worker 构造函数失败时调用它一次。在多个沙箱实例间共享预留状态，并且不要在脚本结果结束时释放它。

## 存储（Store）

`store`/`load` 让脚本在多次执行之间保留值。沙箱本身不持久化任何内容：把当前值作为 `options.store` 传入，成功的结果会以 `result.storeWrites`（`{ set, delete }`）报告脚本所做的更改。失败的执行不报告任何写入。

```ts
const result = await sandbox.execute(`store("runs", (load("runs") ?? 0) + 1)`, { store: saved });
if (result.ok) {
	for (const key of result.storeWrites.delete) delete saved[key];
	Object.assign(saved, result.storeWrites.set);
}
```

`load` 返回副本，因此修改它不会改变 store。存储 `undefined` 会删除该键。单个值最多 `MAX_STORE_VALUE_CHARS`（256 Ki）个 JSON 字符，所有值合计最多 `MAX_STORE_TOTAL_CHARS`（1 Mi）；更大的写入会在脚本内部抛出 `RangeError`。

## 源码格式

`parseCodemodeSource()` 接受一个脚本，其首行可以是选项行：

```js
// @options: {"max_output_tokens": 2000, "timeout_ms": 30000}
const source = await tools.read({ path: "package.json" });
text(JSON.parse(source).name);
```

支持的字段有 `max_output_tokens`（输出的 token 预算）和 `timeout_ms`（硬性截止时间）。沙箱不会对它们采取行动，由调用方决定。选项行会被替换为空行，因此堆栈跟踪中的行号仍与输入匹配。空输入、无效 JSON、未知字段、没有代码的选项行，或出现在首行之外的选项行都会抛出 `CodemodeSourceError`。`CODEMODE_SOURCE_GRAMMAR` 是供支持语法约束工具输入的提供商使用的 Lark 语法。两者也可从轻量的 `@earendil-works/pi-codemode/source` 入口获得。

## 打包后的 Node 和 Bun 宿主

默认情况下，`CodemodeSandbox` 从已安装的包中加载 `quickjs-wasi/quickjs.wasm`，并启动与本包模块相邻的 worker 文件。宿主被打包时这两者都不在磁盘上，因此需要同时传入：

```ts
import { CodemodeSandbox, loadQuickJSWasm } from "@earendil-works/pi-codemode";

const sandbox = new CodemodeSandbox({
	tools,
	// Compiled once per path and cached.
	wasm: loadQuickJSWasm(pathToQuickJSWasm),
	// A file of your build containing `import "@earendil-works/pi-codemode/worker";`
	workerUrl: new URL("./codemode-worker.js", import.meta.url),
});
```

`workerUrl` 接受 URL 或字符串。对于 Bun 编译的可执行文件，请把 worker 作为额外的构建入口，并以字符串形式传入其相对源码路径，例如 `"./src/codemode-worker.ts"`；Bun 会从其内嵌模块图中解析这种形式。

## 在 Cloudflare Workers 上使用

`CodemodeSandbox` 需要 Node 或 Bun。它在 worker 线程中运行每个脚本，并从磁盘读取 QuickJS 二进制文件。Cloudflare Workers 两者都没有，且无法在运行时编译 WebAssembly。另外两个沙箱具有相同的 API、相同的脚本环境和相同的 `CodemodeResult`，区别只在于 VM 的运行位置：

| 沙箱 | VM 运行位置 | 适用场景 |
| --- | --- | --- |
| `CodemodeSandbox` | worker 线程 | Node 和 Bun |
| `RemoteCodemodeSandbox` | 另一个 isolate，通常是单独 Worker 中的 Durable Object | 运行 agent 会话的 Durable Object |
| `InlineCodemodeSandbox` | 调用线程 | 其他任何支持 WebAssembly 且可接受阻塞调用方的地方 |

从 `@earendil-works/pi-codemode/portable` 导入后两个沙箱，该入口不包含 Node 导入。在 Cloudflare 上，`@earendil-works/pi-codemode/cloudflare` 提供可部署的 Durable Object 和由 Wrangler 编译的 QuickJS 模块。

### 为什么要单独的 Worker

QuickJS 同步运行，因此进行计算的脚本会一直占用其线程，直到它 await 一个工具。在 Cloudflare 上实测（2026 年 10 月），有两种部署位置下，一个计算十秒的脚本会让发往会话对象的所有其他请求都被延迟整整十秒：

- 会话的 Durable Object 内部
- 由该对象加载的 Dynamic Worker 中

在单独部署的 Worker 的 Durable Object 中，延迟约为 50 ms。因此 `RemoteCodemodeSandbox` 把工具和调用记录留在会话中，只把 VM 送到沙箱 Worker。每次工具调用都会通过 Workers RPC 回到会话。

### 部署沙箱 Worker

完整配置见 [`examples/cloudflare`](https://github.com/earendil-works/pi/tree/main/packages/codemode/examples/cloudflare)。沙箱 Worker 只有一个文件：

```ts
// sandbox/src/index.ts
export { CodemodeSandboxDurableObject as CodemodeSandbox } from "@earendil-works/pi-codemode/cloudflare";

export default {
	fetch: () => new Response("Not found", { status: 404 }),
};
```

```jsonc
// sandbox/wrangler.jsonc
{
	"name": "pi-codemode-sandbox",
	"main": "src/index.ts",
	"compatibility_date": "2026-04-22",
	"workers_dev": false,
	"preview_urls": false,
	"migrations": [{ "tag": "v1", "new_sqlite_classes": ["CodemodeSandbox"] }],
	"limits": { "cpu_ms": 60000 }
}
```

在沙箱 Worker 的项目中安装 `@earendil-works/pi-codemode` 并运行 `npx wrangler deploy`。Wrangler 会把 QuickJS（约 640 KB）打包为一个编译好的 WebAssembly 模块。该对象没有路由，不保存状态，也从不使用其存储。

### 从 agent 的 Worker 中使用

用 `script_name` 绑定该类。绑定由 agent 自己的 Worker 导出的类会重新带来上述阻塞问题。

```jsonc
// agent/wrangler.jsonc
"durable_objects": {
	"bindings": [
		{ "name": "CODEMODE_SANDBOX", "class_name": "CodemodeSandbox", "script_name": "pi-codemode-sandbox" }
	]
}
```

然后替换沙箱。工具、除 worker 专属的 `wasm`、`workerUrl`、`acquireWorker` 和 `onWorkerStarted` 之外的选项，以及结果都保持不变：

```ts
import type { CodemodeSandboxDurableObject } from "@earendil-works/pi-codemode/cloudflare";
import { RemoteCodemodeSandbox } from "@earendil-works/pi-codemode/portable";

interface Env {
	CODEMODE_SANDBOX: DurableObjectNamespace<CodemodeSandboxDurableObject>;
}

// Before: new CodemodeSandbox({ tools, timeoutMs: 60_000 })
const sandbox = new RemoteCodemodeSandbox({
	tools,
	timeoutMs: 60_000,
	remote: () => env.CODEMODE_SANDBOX.getByName(sessionId),
});
const result = await sandbox.execute(code, { signal, store });
```

在 agent 的 Worker 中从 `/portable` 导入沙箱。导入 `/cloudflare` 会同时在那里打包 QuickJS。`remote` 每次执行调用一次，用于选择运行它的 Durable Object。

- **每个会话一个对象**，`getByName(sessionId)`，让同一会话的脚本集中在一起。同一会话的两个脚本在一个线程上轮流执行。
- **每次执行一个对象**，`getByName(crypto.randomUUID())`，让每个脚本独立运行。

用 `wrangler dev -c agent/wrangler.jsonc -c sandbox/wrangler.jsonc` 在本地运行两个 Worker。

### Cloudflare 上的限制

- **中断预算。** 当脚本在进行计算而不调用工具时，任何定时器都无法运行，`Date.now()` 也不会前进。永不主动让出的脚本只受中断预算限制，不受 `timeoutMs` 限制。QuickJS 在运行期间会轮询中断处理器，沙箱统计轮询次数。超出预算后，执行会以 `kind: "timeout"` 失败。
   - 默认的 `DEFAULT_INTERRUPT_BUDGET` 为 100,000 次轮询，在 Apple M 系列笔记本上约相当于紧凑循环的 2 秒，在 Cloudflare 上约为 10 秒。
   - 请让预算低于 Worker 的 `cpu_ms` 限制（默认 30 秒）。触及该限制会重置整个对象，而不是让单个脚本失败。
- **内存。** 默认每个 VM 最多使用 32 MiB。一个 isolate 中的所有 VM 共享其 128 MB。
- **修改限制。** 无论客户端请求什么，Durable Object 都会按其自身限制为每个请求设上限。要修改这些限制，请在沙箱 Worker 中继承它：

```ts
import { CodemodeSandboxDurableObject } from "@earendil-works/pi-codemode/cloudflare";

export class CodemodeSandbox extends CodemodeSandboxDurableObject {
	protected maxInterruptBudget = 200_000;
	protected maxMemoryLimitBytes = 64 * 1024 * 1024;
}
```

- **中止与超时。** `timeoutMs` 和 `signal` 会立即在调用方结束执行，错误为 `kind: "timeout"` 或 `kind: "aborted"`。远程 VM 会在下一次工具调用时停止。当时正在计算的远程 VM 会继续运行，直到调用工具或用尽预算。
- **计费。** 每次执行是一次 Durable Object 请求。执行期间，沙箱对象按 wall-clock 时长计费，包括等待工具的时间。

### 在调用线程上

当可以接受阻塞调用方时，例如在只服务一个请求的无状态 Worker 中，可以改为在调用方线程上运行 VM。无需额外部署任何东西：

```ts
import { createInlineCodemodeSandbox } from "@earendil-works/pi-codemode/cloudflare";

const sandbox = createInlineCodemodeSandbox({ tools, timeoutMs: 60_000, interruptBudget: 50_000 });
const result = await sandbox.execute(code);
```

`createInlineCodemodeSandbox()` 把 Wrangler 编译的 QuickJS 模块传给 `InlineCodemodeSandbox`。使用其他打包器时，从 `/portable` 导入 `InlineCodemodeSandbox`，并把你自己的编译模块作为 `wasm` 传入。

- **阻塞。** 进行计算的脚本会阻塞调用方，直到它 await 一个工具或用尽 `interruptBudget`。
- **栈。** QuickJS 的栈保护被降低到 `INLINE_MAX_STACK_SIZE`，使其在调用方更小的栈耗尽之前触发。

## 面向模型的声明

工具和 global 可以携带 `description`、`inputSchema` 和 `outputSchema`（JSON Schema）。`renderDeclarations()` 会把它们转换成 TypeScript 声明，用于面向模型的工具描述：

```ts
renderDeclarations({ tools: sandbox.tools, globals: sandbox.globals });
// declare const tools: {
//   /** Read a file */
//   read(args: {
//     path: string;
//   }): Promise<string>;
// };
```

属性描述会变成 `//` 注释。类型无法表达的约束以标签形式跟在后面，例如 `// @integer @minimum 1 @default 20`；当类型超出大小限制时，这些标签会最先被丢弃。schema 只用于塑造声明，值不会按其校验。本地引用（`#/$defs/...`、`#/definitions/...`）会被展开；递归引用和远程引用会渲染为 `unknown`。

## 发现

工具很多时，可以在提示中列出命名空间，让脚本自行查找其余内容。`@earendil-works/pi-codemode/discovery` 基于工具和命名空间目录实现发现用的 global；把它们注册为 spread global：

```ts
import { DISCOVERY_GLOBALS, discover } from "@earendil-works/pi-codemode/discovery";

const catalog = {
  namespaces: [{ name: "mcp__github", instructions: "Repositories are owner/name." }],
  tools: [{ ...tool, namespace: "mcp__github" }],
};
const globals = DISCOVERY_GLOBALS.map((name) => ({
  name,
  spread: true,
  execute: (args) => discover(catalog, name, args as unknown[]),
}));
```

`api(...args)` 在一次调用中接受命名空间、按名称的工具以及搜索（`{ query, namespace?, limit? }`），并以紧凑的 TypeScript 作答。名称可以用任意拼写书写：`github`、`GitHub` 和 `mcp__github` 指的是同一个命名空间；`get_me`、`github.get_me` 和 `mcp__github__get_me` 指同一个工具；`notes.list` 和 `list` 会找到命名空间 `notes` 中的 `notes__list`，也就是 `tools.notes.list()` 调用的那个工具（`_` 不是分隔符）。若某个拼写匹配多个工具，则会全部显示。签名超过约 6,000 个字符的命名空间会以其工具名的索引形式显示。搜索结果从第三个起每行一个，前两个会完整显示最多 600 字符的描述；在足够小、可以整体显示的命名空间内搜索时，会整体显示它们，因为第一句话可能漏掉一次调用必须做对的内容。带 `title` 的嵌套对象 schema 会在每次答案中作为具名类型声明一次。`searchTools()`、`describeTool()` 和 `describeNamespace()` 的作答与之前相同。`searchCatalog(catalog, query, limit)` 是它们背后的 BM25 搜索，供自带工具搜索的宿主使用。

要向模型说明它们，请把 `CODEMODE_DESCRIPTION` 用作代码模式工具的描述（可在其后追加宿主特有的内容，例如文档路径），并把 `codemodeSection(catalog, budget, inline?)` 放入名为 `codemode` 的系统提示区段，描述中会引用该区段：没有命名空间的工具名、每行一个带描述的命名空间，以及在 `budget`（估算 token 数）允许范围内给出工具声明，并且总是包含 `inline` 中的工具名。传入模型应当知道的工具和命名空间，例如不含延迟加载的工具。

## 与 pi-agent-core 配合使用

要给 `Agent` 提供一个 codemode 工具，请把它的其他工具暴露给沙箱，并把 `execute()` 包装为 `AgentTool`：

```ts
import type { AgentTool } from "@earendil-works/pi-agent-core";
import {
	type CodemodeJsonSchema,
	CodemodeSandbox,
	type CodemodeTool,
	renderDeclarations,
} from "@earendil-works/pi-codemode";
import { obj, str } from "@earendil-works/pi-schema";

const sandboxTools: CodemodeTool[] = agentTools.map((tool) => ({
	name: tool.name,
	description: tool.description,
	inputSchema: tool.parameters as CodemodeJsonSchema,
	outputSchema: (tool.outputSchema as CodemodeJsonSchema | undefined) ?? { type: "string" },
	execute: async (args, { signal }) => {
		const result = await tool.execute("nested", args as never, signal);
		if (tool.outputSchema && result.structuredContent !== undefined) return result.structuredContent;
		return result.content.map((block) => (block.type === "text" ? block.text : "")).join("\n");
	},
}));

const codemodeTool: AgentTool = {
	name: "codemode",
	label: "Codemode",
	description: `Run JavaScript that calls tools as \`await tools.<name>(args)\`. Output with text() or return.\n\n${renderDeclarations({ tools: sandboxTools })}`,
	parameters: obj({ code: str() }),
	execute: async (_toolCallId, { code }, signal) => {
		const sandbox = new CodemodeSandbox({ tools: sandboxTools });
		try {
			const result = await sandbox.execute(code, { signal });
			const content = [...result.output];
			if (result.ok && result.value !== undefined) content.push({ type: "text", text: JSON.stringify(result.value) });
			if (!result.ok) content.push({ type: "text", text: result.error.stack ?? result.error.message });
			return { content, details: undefined, isError: !result.ok };
		} finally {
			await sandbox.close();
		}
	},
};
```

`result.output` 中的项已经符合 `@earendil-works/pi-ai` 的 `TextContent` 和 `ImageContent` 形状。直接调用 `tool.execute()` 会跳过 agent 的 `beforeToolCall` 和 `afterToolCall` 钩子。若也要让嵌套调用经过它们，请用 `@earendil-works/pi-agent-core` 的 `runToolCall()` 执行每次调用，[mcp-codemode 示例](https://github.com/earendil-works/pi/tree/main/packages/agent/examples/mcp-codemode)就是这样做的。该示例还会在脚本内拒绝失败的嵌套调用，并把 codemode 与 MCP 工具结合。

## 确定性运行

`sandbox.start(code, options)` 运行脚本的方式使宿主可以在重启后再次运行并得到相同行为，例如根据调用结果的持久化日志恢复执行。`execute()` 不受影响。

VM 只在宿主给它输入时运行，且没有定时器或 I/O，因此除了从环境读取的内容之外它是确定性的。`start()` 消除了这一例外：

- **时间：** `Date.now()` 先读取 `startedAt`，之后读取正在处理的结果的 `now`，绝不倒退。`performance.now()` 从 `startedAt` 开始计时。
- **随机性：** `Math.random()` 和 VM 的其他随机数来自 `seed`。
- **时区：** 始终为 UTC，无论宿主如何。
- **垃圾回收：** 不存在 `WeakRef` 和 `FinalizationRegistry`。
- **结果顺序：** 宿主用结果编号（1、2、……）回答每次调用，VM 严格按该顺序应用结果，无论传输层以何种顺序送达。

该运行声明自己的工具和 global，宿主自行回答每次调用：

```ts
const run = sandbox.start(code, {
	startedAt: Date.now(),
	seed: 7,
	tools: [{ name: "read", description: "Read a file" }],
	onStarted: (fingerprint) => {}, // what the VM is: engine versions, prelude hash, limits
	onCall: (call) => {
		// call.id is the VM's own number for the call, in the order the script made them.
		void readFile(call.args).then((text) => run.deliver(nextResult++, Date.now(), call.id, { ok: true, value: text }));
	},
	onIdle: (seq, issued) => {}, // after result `seq` (0: the first run), `issued` calls in total
});
const result = await run.result;
```

除非给出 `timeoutMs`，否则运行没有截止时间。结果编号必须从 1、2、……连续无缺口。相同的脚本、`startedAt`、`seed`、工具（及其 `jsName`）、global 和 store，以相同顺序回答相同结果，在任何指纹相同的 VM 上都会以相同参数发起相同的调用并产生相同的输出。要以脚本无法捕获的错误结束运行，请中止其 `signal`。

## 结果

`execute()` 不会因脚本失败而拒绝。`result.error.kind` 是以下之一：

| kind      | 含义                                                                        |
| --------- | --------------------------------------------------------------------------- |
| `script`  | 脚本抛出异常或解析失败；`stack` 指向 `codemode.js:<line>` |
| `timeout` | 截止时间过期或中断预算耗尽；已请求关闭 VM |
| `aborted` | `options.signal` 触发或调用了 `close()`；已请求关闭 VM |
| `sandbox` | VM 或其传输层失败，例如 wasm trap、缺少 worker 文件，或远程调用失败 |

`result.output` 按脚本产生的顺序保存文本项和图像项，失败的执行也是如此。宿主会保留全部内容直到脚本结束，因此输出限制为 `MAX_OUTPUT_CHARS`（16 Mi）个字符的文本和 base64 图像数据，以及 `MAX_OUTPUT_ITEMS`（100000）个项。超过任一限制时脚本会以 `RangeError` 失败，即使它捕获了该错误。`result.calls` 列出每次工具调用及其 `status: "ok" | "error" | "cancelled"`。脚本返回时仍在运行（未被 await）的调用会通过工具的 `signal` 被中止，并报告为 `cancelled`。

## 工作原理

本节介绍 `CodemodeSandbox`。其他沙箱共享相同的宿主侧、prelude 和 VM，只替换了 worker 线程。参见[在 Cloudflare Workers 上使用](#usage-on-cloudflare-workers)。

每次 `execute()` 都会启动一个 worker 线程（含创建 VM 约 20 ms），由它从编译好的 wasm 模块实例化一个全新的 QuickJS VM。该 VM 是一个独立的 wasm 实例，拥有自己的线性内存。它唯一的导入是一个 WASI shim（时钟、随机数以及 stdout/stderr 写入，worker 会丢弃这些写入）和一个宿主调用入口，因此脚本只能通过 worker 注册的函数触达宿主。

worker 在 VM 内执行一段 prelude，它在闭包中持有唯一的宿主桥接，并在其上构建 `tools`、`console` 和 global。脚本会被编译为 async 函数体。

工具调用以消息形式转发到宿主线程；宿主运行工具并把 JSON 结果回传。截止时间和中止信号由宿主掌握。任一触发时，宿主会设置一个 VM 会轮询的共享中断标志，然后调用 `worker.terminate()`。该标志在 Bun 上是必需的，因为在那里 `terminate()` 无法停止一个正在 wasm 中自旋的线程（`while (true) {}` 或 `while (true) await null`）。

worker 让脚本执行脱离宿主线程：QuickJS 同步运行，因此若脚本在宿主线程上自旋，就会阻塞其事件循环。

## 运行时说明

- Node 和 Bun 支持内存限制、中断，以及针对深层递归的可捕获 `RangeError`（QuickJS 的栈保护已启用；否则 wasm 栈会溢出并 trap）。在 Bun 上，不可中断的内置函数可能延迟 worker 退出；结果不会等待退出。
- 堆栈跟踪使用 QuickJS 的栈帧（`at f (codemode.js:2:31)`），并像 V8 一样加上 `Name: message` 前缀。包装前缀与脚本共享第 1 行，因此行号准确；第 1 行的列号会发生偏移。
- QuickJS 是解释器。胶水代码和过滤工具结果足够快；重度计算比在 V8 中慢。
