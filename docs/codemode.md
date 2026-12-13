# `@earendil-works/pi-codemode`（`packages/codemode`）

在沙箱里运行模型写的 JavaScript。沙箱的唯一能力是调用注入的工具：工具调用发生在脚本内部，**不会进入 LLM 上下文**，只有脚本的输出和返回值会。

## 解决什么问题

让模型直接调用几十个工具时，每次调用及其结果都要作为消息塞进上下文，既贵又容易把上下文挤满。Codemode 让模型写一段脚本，在循环里调用工具、过滤和聚合结果，最后只返回摘要。

沙箱用 QuickJS（编译为 WebAssembly），因此：

- 没有 `fetch`、定时器、`process`、模块、`require`、`WebAssembly`；
- `eval`/`Function` 只在同一个 VM 内产生更多代码；
- 可设 `timeoutMs` 与 `memoryLimitBytes`。

## 核心概念

- **工具注入**：`tools.<name>(args)` 返回 Promise，参数和结果做一次 JSON 往返；名字里非法标识符字符变成 `_`，所以 `my-tool` 也可写作 `my_tool`。
- **脚本全局**：
  - `ALL_TOOLS`：所有工具的 `{ name, description }`。
  - `text(value)`、`image(urlOrItem)`、`console.*`：追加输出项。
  - `exit()`：立即成功结束，保留已有输出与 store 写入。
  - `store(key, value)` / `load(key)`：同步读写 JSON 值，用于跨多次执行传状态。
  - `globals`：宿主函数，像工具一样可调用，但不记录在 `result.calls`。
  - `// @options:`：脚本首行可覆盖超时等选项。
- **三种沙箱**：
  - `CodemodeSandbox`：Node/Bun，每次执行一个 worker 线程。
  - `RemoteCodemodeSandbox`（`/portable`）：Cloudflare Workers/Durable Objects，脚本跑在单独部署的 DO 里。
  - `InlineCodemodeSandbox`：调用线程内执行，用于其他运行时或可接受阻塞的 Cloudflare 场景。

## 主要入口

| 导入 | 内容 |
|---|---|
| `@earendil-works/pi-codemode` | `CodemodeSandbox`、`InlineCodemodeSandbox`、工具与结果类型 |
| `/portable` | `RemoteCodemodeSandbox`（Cloudflare） |
| `/cloudflare`、`/worker` | Cloudflare 适配与 worker 入口 |
| `/discovery` | `api()`、`searchTools()`、`describeTool()`、`describeNamespace()`：给模型看工具声明与命名空间目录 |
| `/declarations` | 由 schema 生成 TypeScript 声明、渲染工具示例 |
| `/names` | `toCodemodeIdentifier` 等命名规则 |
| `/source` | 脚本源码处理 |

## 依赖与位置

- 依赖：只有 `quickjs-wasi`。**不依赖任何 Pi 包**，可独立用于暴露任意函数（远程 API、MCP server、应用服务）。
- 被依赖：`coding-agent`（内置 `codemode` 工具）、`durable`（`/codemode` 集成）。
- `discovery` 里的 `api()` 是脚本被引导使用的主入口，旧的 `searchTools()` 等仍保留以兼容旧脚本。

## 什么时候用它

- 工具很多，想让模型按需发现（`api()` 只展示相关声明）。
- 需要把多步工具调用压缩成一次模型交互。
- 需要在不信任的脚本里执行编排逻辑，只允许调用白名单工具。

## 相关文档

- `packages/codemode/README.md`（脚本环境、输出项、Cloudflare 部署、性能与取消语义）
