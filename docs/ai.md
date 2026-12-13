# `@earendil-works/pi-ai`（`packages/ai`）

统一的 LLM 访问层。把各家厂商的协议、鉴权、模型元数据和流式事件收敛成一套 API，上层（`agent`、`coding-agent`、`durable`、`evals`）只面对 `Models`、`Model` 和 `stream/complete`。

## 解决什么问题

每个厂商的请求格式、流式事件、工具调用分片、思考内容、错误结构都不同。直接对接会让上层代码充满分支。`pi-ai` 做三件事：

1. **协议归一**：`stream` / `complete` 对任意 provider 返回同一种 `AssistantMessageEvent` 流（`text_delta`、`thinking_delta`、`toolcall_delta`、`done`、`error`）。
2. **模型目录**：内置模型清单（上下文窗口、价格、能力、思考级别等），按 provider/model 查询。只收录支持 tool calling 的聊天模型。
3. **鉴权与身份**：按 provider 解析 API key（环境变量、凭据存储、OAuth），统一请求头与 client identity。

## 核心概念

- **Provider**：一个厂商适配器（`openaiProvider()`、`anthropicProvider()`、`googleProvider()` 等），负责发请求、解析流。
- **Models**：注册表。`createModels()` 后 `setProvider(...)`，再 `getModel(provider, modelId)`；`streamSimple` / `completeSimple` 是给上层用的便捷入口。
- **Model**：单个模型的元数据与能力（是否支持图片、思考、工具，价格、上下文长度）。
- **工具调用**：用 `@earendil-works/pi-schema` 描述参数，流里拿到增量 JSON 分片（`partial-json`），结束时得到完整 `ToolCall`。
- **Context 序列化与 handoff**：会话可以序列化并在另一个 provider/model 上继续，用于跨模型迁移。
- **Faux provider**：测试用假 provider，不发真实请求，coding-agent 的测试套件依赖它。

## 主要入口

| 导入 | 内容 |
|---|---|
| `@earendil-works/pi-ai` | `createModels`、`Model`、消息与事件类型、工具定义、`stream`/`complete` |
| `@earendil-works/pi-ai/models` | 模型注册表与目录查询（`Models`、`getModel`） |
| `@earendil-works/pi-ai/providers/*` | 单个 provider 工厂，按需引入以缩小包体 |
| `@earendil-works/pi-ai/api/*` | 直接调用某家 API 实现 |
| `@earendil-works/pi-ai/compat` | 旧版全局 API 的兼容层 |
| `@earendil-works/pi-ai/oauth`、`/lazy-oauth` | OAuth 登录（如 OpenAI Codex、Vertex） |
| `@earendil-works/pi-ai/utils/*` | 底层工具函数（部分只有 `dist/` 导出，Durable 等包会用到） |

## 依赖与位置

- 依赖：`pi-schema`（参数校验）、`pi-telemetry`（请求追踪）、各厂商 SDK（`openai`、`@anthropic-ai/sdk`、`@google/genai`、AWS Bedrock 等）。
- 被依赖：`agent`、`coding-agent`、`durable`、`evals`。
- 模型清单是生成产物：`src/models.generated.ts` **不要手改**，改 `catalog/` 后重新生成（见 `catalog/README.md`）。

## 什么时候用它

需要"用任意模型流式对话 + 工具调用"，但不需要 agent 循环、会话存储或 CLI 时，直接用这个包。

## 相关文档

- `packages/ai/README.md`（完整 API、provider 列表、错误处理）
- `packages/ai/catalog/README.md`（模型目录生成流程）
