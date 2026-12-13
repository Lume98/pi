# `@earendil-works/pi-agent-core`（`packages/agent`）

有状态 agent 循环。建立在 `pi-ai` 之上，负责"把消息喂给模型、执行模型要求的工具、把结果再喂回去"，并通过事件流把过程暴露给 UI。

## 解决什么问题

`pi-ai` 只负责一次请求。一个真正的 agent 需要：

- 保存对话状态，并在每次请求前裁剪/转换上下文；
- 执行工具调用，把结果作为 `toolResult` 消息插入；
- 支持多轮循环直到模型不再调用工具；
- 允许应用在循环中介入（steering、排队输入、请求前改写、回合结束判定）。

`pi-agent-core` 提供这个循环和状态机，但不包含文件系统工具、CLI 或持久化——那些在 `coding-agent` 和 `durable` 里。

## 核心概念

- **`AgentMessage` vs LLM `Message`**：agent 内部可以带应用自定义消息类型（declaration merging 扩展）；模型只认识 `user`/`assistant`/`toolResult`。`convertToLlm` 在请求前做过滤和转换；可选的 `transformContext` 先做裁剪或注入。
- **事件流**：`agent.subscribe(listener)` 收到 `message_update`（含 `text_delta`、`thinking_delta` 等）、工具开始/结束、回合结束等事件，供 UI 增量渲染。
- **工具**：`AgentTool` = 名称、描述、`pi-schema` 参数、`execute`，以及 `beforeToolCall`/`afterToolCall` 钩子（可拦截、改结果）。支持 `sequential` / `parallel` 两种执行模式。
- **Steering 与 follow-up**：`prompt()` 运行中可再投递输入；`QueueMode` 决定一次处理一条还是全部。
- **`runAgentLoop` / `runAgentLoopContinue`**：低层 API，适合自己管理消息数组、不用 `Agent` 类。
- **Proxy**：`proxy.ts` 提供一个 `StreamFn`，把 LLM 请求转发到自建服务端，由服务端持有密钥，适合浏览器端或移动端应用。

## 主要 API

```ts
const agent = new Agent({ initialState: { systemPrompt, model }, streamFn });
agent.subscribe((event) => { /* 渲染增量 */ });
await agent.prompt("Hello");
```

- `Agent`：`prompt`、`continue`、`state`、`subscribe`、`abort`、思考级别与会话设置。
- `AgentState`：系统提示、模型、思考级别、工具、消息转录、`isStreaming`、`streamingMessage`、`pendingToolCalls`、`errorMessage`。
- `AgentEvent`：UI 需要的全部过程事件。
- 低层：`runAgentLoop`、`runAgentLoopContinue`、`AgentLoopConfig`、`PrepareRequest`、`FinishTurn`。

## 依赖与位置

- 依赖：`pi-ai`、`pi-schema`。
- 被依赖：`coding-agent`（CLI 的会话循环基于它）。
- 与 `durable` 的区别：`durable` 是另一套更重的、把每一步提交到存储的 harness，不建立在 `agent` 之上；两者都直接使用 `pi-ai`。

## 什么时候用它

需要在自己的应用里嵌入一个带工具的 agent，但不想自己写循环、事件和工具执行，也不需要跨进程恢复。

## 相关文档

- `packages/agent/README.md`（事件序列、steering、工具错误处理、proxy 用法）
