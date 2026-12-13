# `@earendil-works/pi-telemetry`（`packages/telemetry`）

厂商中立的遥测契约与类型化 schema 工具。定义"怎么记录 span、事件、指标"，但**不包含 exporter**，也不依赖任何遥测后端。

## 解决什么问题

直接依赖 OpenTelemetry/Sentry 会把库和某个后端绑死，还会引入全局 current-span 状态。`pi` 的做法是显式传递 `TelemetryContext`：

- 每个异步操作接收一个 context，从中 `startSpan` 创建子 span；
- 应用自己提供适配器（OpenTelemetry、Sentry、日志等）；
- 不记录任何东西时用 `NOOP_TELEMETRY_CONTEXT`，无开销。

## 核心概念

| 概念 | 含义 |
|---|---|
| Span | 一次操作的时间记录，有开始/结束、状态 |
| Parent/Child | span 形成树，表示时间花在哪 |
| Attribute | 附加在 span 上的事实，如 `provider: "openai"` |
| Event | span 内某一时刻发生的事，无持续时间 |
| Status | `ok` 或 `error`（可带错误名和消息） |
| Context | 新工作应挂到 span 树的哪个位置 |

## 主要 API

- **契约**：`TelemetryContext`（`startSpan`，可选 `metrics`、`propagation`）、`TelemetrySpan`（`addEvent`、`addLink`、`setAttributes`、`setStatus`）、`SpanOptions`、`SpanStatus`、`SpanLink`。
- **传播**：`TelemetryCarrier`（不透明的 JSON 可序列化数据）、`TelemetryPropagation.inject/extract`，用于跨进程（如 Durable 的 task JSON）传递 trace。
- **指标**：`TelemetryMetrics` 提供 counter、up-down counter、histogram；`createTypedMetrics` 绑定 schema 得到类型化指标。
- **空实现**：`NOOP_TELEMETRY_CONTEXT`、`NOOP_TELEMETRY_METRICS`、`NOOP_TELEMETRY_PROPAGATION`。
- **参考实现**：`InMemoryTelemetryContext`（`src/memory.ts`），记录 `RecordedTelemetrySpan` 等，供测试和使用方查询。
- **类型化 schema**：`defineTelemetrySchema`、`TelemetrySchemaDefinition`、`createTypedSpanStarter`；属性名、必填性、事件名和取值域都能从 schema 推导出来。
- **已存储的遥测**：`StoredSpan`、`StoredTrace`、`StoredMetric`、`TraceQuery`、`MetricQuery`、`TelemetryStore`，是与存储后端无关的读接口；`chord` 的 `@earendil-works/chord/telemetry-sqlite` 实现它。

## 入口

| 导入 | 内容 |
|---|---|
| `@earendil-works/pi-telemetry` | 契约类型、NOOP、内存实现、`createTypedMetrics`、schema 类型工具 |
| `/render` | 把记录渲染成文本（调试/终端展示） |
| `/testing` | 适配器一致性测试套件 |

## 依赖与位置

- 无依赖。
- 被依赖：`ai`、`chord`、`durable`。
- 约定：属性里只放 ID 和控制信息，不放消息、参数或结果；需要时用 ID 指向转录。

## 什么时候用它

写需要可观测性的库或应用，又想保持后端无关；或者想给自己的领域定义类型化的 span/指标 schema。

## 相关文档

- `packages/telemetry/README.md`（概念表、适配器契约、传播、指标、schema、安全与可移植性）
