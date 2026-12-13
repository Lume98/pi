# `@earendil-works/pi-durable`（`packages/durable`）

可持久化、可恢复的 agent harness。会话、模型回合、工具调用和自定义状态在展示之前先提交到存储；进程中途死掉，重新打开存储会从断点继续。

> 实验性包：API 在版本之间可能不通知就变化。

## 解决什么问题

普通 agent 循环在内存里推进，崩溃就丢失当前回合，还可能出现"用户看到答案但没存下来"或"存了但没展示"的不一致。Durable 把每次状态变化都变成一次原子提交，并让长任务成为可恢复的状态机。

## 核心概念

- **Harness**：一个打开的存储加上在其上运行 agent 的机制；所有变更走一条原子提交流水线。
- **Conversation**：不可变 **Entry** 的转录（transcript）。`root()` 首次使用时创建；可以创建更多、可以 fork。
- **Entry**：一条不可变记录，如 `pi.user`、`pi.assistant`、`pi.tool-result`、`pi.system`、`pi.reset`，或应用自己的种类。模型只看到最近一次 reset 之后的条目。
- **Commit**：原子写入。一次提交可以同时追加 entry、修改 document、创建 task，要么全成要么全不成。
- **Document**：与转录一起存储的类型化 JSON；内置的有 agent 选择（`pi.agent`）、provider 会话身份、运行中状态（`pi.live`）、排队输入（`pi.inbox`）、花费（`pi.usage`）。
- **Task**：持久状态机，每一步存 checkpoint。内置 `pi.generation` 负责调模型并拥有其工具调用的 `pi.tool` 任务。
- **Submission**：交给会话的输入或 entry，可以 `wait()` 到完成。
- **Extension**：工具、系统提示片段、钩子、wrapper、任务的命名集合，注册在 **Registry** 里，运行中可替换。
- **Agent**：会话运行时的模型、思考级别、扩展、工具、指令、工作目录；以名字存进 `pi.agent`，每次使用时解析。

## 能力

- **持久化与恢复**：`MemoryStorage`、SQLite（Node/Cloudflare）、JSONL、IndexedDB；崩溃后的模型请求按失败尝试重试。
- **工具**：内置 `bash`、`edit`、`read`、`write`、`image` 等（`src/tools/`），基于 `ExecutionEnv` 抽象，可跑在本地或远程。
- **Code Mode**：把工具打包成脚本能力（`/codemode`）。
- **Tool search**：工具很多时按需发现（`/tool-search`）。
- **压缩、hook、fork、子任务、任务图**、用量与费用统计、遥测（span/event/metric）。
- **图片处理**：`/images`、`/images/fit`、`/images/node`、`/images/cloudflare`，底层用 `@earendil-works/pi-images` 和 photon。
- **测试工具**：`/testing` 提供存储一致性测试、runner、断言。

## 主要入口

| 导入 | 内容 |
|---|---|
| `@earendil-works/pi-durable` | `Harness`、`createRegistry`、内置 entry、`MemoryStorage` 等 |
| `/env`、`/env/node` | `ExecutionEnv` 抽象与 Node 实现 |
| `/storage/*` | memory、sqlite（node/cloudflare）、jsonl、store、indexeddb |
| `/tools`、`/tool-search`、`/codemode` | 工具集与代码模式 |
| `/images*` | 图片读取、缩放、编码 |
| `/testing` | 测试与一致性套件 |

## 依赖与位置

- 依赖：`chord`（文档状态与事务）、`pi-ai`（模型调用）、`pi-codemode`、`pi-schema`、`pi-telemetry`、`diff`、`@earendil-works/pi-images`。
- 被依赖：`env`（在其上实现远程执行环境）。
- 与 `agent` 包并列：`agent` 是轻量内存循环，`durable` 是带持久化和恢复的完整 harness，二者不互相依赖。

## 什么时候用它

需要 agent 在崩溃、重启、长时间等待（如子任务、人工审批）后继续；或需要完整审计、可回放、可 fork 的会话。

## 相关文档

- `packages/durable/README.md`（概念图、持久化与恢复、扩展、钩子、任务图）
- `packages/durable/docs/spec.md`
