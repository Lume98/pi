# `@earendil-works/chord`（`packages/chord`）

跨进程对象运行时。应用由"对象"组成，对象分布在多个进程（服务端、worker、浏览器标签页），并且在插件**热重载**时保持存活。

## 解决什么问题

普通 RPC 里，对象是函数调用的目标；进程重启或代码更新后，状态和连接就丢了。Chord 把对象当作长期存在的东西：

- 对象类型是一份**契约**（JSON Schema 描述）：名字、选择实例的 `params`、所在 host、成员（状态与方法）、版本。
- 插件以 **facet** 形式声明它服务哪些类型、向哪些 registry 贡献什么；工厂只声明，激活由 Chord 做。
- 调用方拿到的是**引用**（reference）而不是对象本身；引用跨进程语义一致，`get` 后完成 hydration，并让对象保活。
- **重载**逐 host 替换运行中的代码，host 继续运行，数据、连接和进行中的工作尽量存活。

## 核心概念

- **Host / Facet / Contract**：`createHost`、`defineFacet`、`local`/`remote`/`method` 与 schema 构建器。
- **Document**：对象拥有的具名 JSON 值，在事务中写入，由 Chord 的 store 持久化。
- **Derive**：从 watchable 计算出的值（`constant`、`mapShared` 等）。
- **Job / Routine**：对象拥有的工作，生命周期长于发起它的调用（`defineJob`）。
- **Principal**：每个调用都有主体；link 会盖上主体，对象按 principal key 隔离。
- **Link**：跨进程连接（`memoryLinkPair`、`ipcLink`、`webSocketLink`）。
- **Registry**：插件贡献的注册表（HTTP 路由、socket、工具等）。
- **Store**：事务性持久化，支持 SQLite（Node、Cloudflare Durable Objects），带迁移、查询、导入导出。

## 主要入口

| 导入 | 内容 |
|---|---|
| `@earendil-works/chord` | 契约、错误、host/facet、document、derive、job、link、registry、store、客户端共享部分 |
| `/http` | Web 标准 `fetch` handler、认证器、安全基线、Node listener |
| `/workers` | 按 host kind 的地址 fork worker，按需启动、空闲停止 |
| `/plugins` | 插件发现、esbuild 构建、求值、watcher、rollout、安装/测试 |
| `/app` | 应用套件：`startServer`、`startWorker`、会话、设备配对、文件、导入导出 |
| `/surfaces`、`/web`、`/react`、`/tui` | Web 与终端客户端的服务端/浏览器端 |
| `/context` | 显式取消、遥测、调用上下文（`BACKGROUND_CONTEXT`、`withCancel`） |
| `/delta` | 事务性 JSON 跟踪、结构 diff、不可变 apply、线上编解码 |
| `/sqlite`、`/sqlite/node`、`/sqlite/cloudflare` | 可移植的 SQLite 抽象与迁移 |
| `/telemetry-sqlite`、`/sync` | 遥测存储；实验性的 store 同步 |

## 依赖与位置

- 依赖：`pi-schema`（契约描述）、`pi-telemetry`（调用追踪）。
- 可选 peer：`esbuild`（插件构建）、`ws`（HTTP/终端）、`react`（React 绑定），只在对应子路径导入。
- 被依赖：`durable`（文档状态）、`env`；`apps/p2`、`apps/p4` 也建立在其上。
- 设计文档：`packages/chord/docs/design.md`（约 500 KB，是全部规则的来源）；还有 `slices.md` 记录分片计划。

## 什么时候用它

要做"有插件、能热更新、对象跨进程存活"的应用后端。只需要单进程 agent 循环时不要用它。

## 相关文档

- `packages/chord/README.md`（入口表、快速开始）
- `packages/chord/docs/design.md`、`packages/chord/docs/slices.md`
