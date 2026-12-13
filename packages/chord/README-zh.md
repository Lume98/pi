# @earendil-works/chord

Chord 由**对象**构建应用：这些对象存在于多个进程（服务器、worker、浏览器标签页）中，并在其插件被**重载**时继续运行。

- **对象类型**是一份契约：一个名称、用于选择实例的 params、它所在的 host、它的成员（状态和方法）以及一个版本。契约是用 JSON Schema 描述的运行时值，用 `@earendil-works/pi-schema` 的构建器编写。
- **facet** 是插件针对一个 host 的声明：它提供的类型，以及它对各注册表的贡献。工厂只做声明；Chord 负责激活。
- 每个人拿到的是**引用**，绝不是对象本身。引用是活的，在其 `get` 解析后被水合，本地和跨链接行为一致，并让其对象保持存活。
- **文档**是对象拥有的具名 JSON 值，在事务中写入并持久化在 Chord 的存储中；**派生**从 watchable 计算值；**job** 是拥有所有者的工作，比启动它的调用活得更久。
- 每次调用都有一个 **principal**：链接会打上它，应用为其确定类型，对象按 principal key 保留。
- 一次**重载**在运行中的应用内部替换插件的代码，逐个 host 下发：host 继续运行，数据、连接和正在运行的工作尽可能存活。

设计文档，也就是这一切的规则手册，见 [docs/design.md](docs/design.md)。

## 入口点

| 导入 | 内容 | 运行于 |
|--------|----------|---------|
| `@earendil-works/chord` | 契约（`local`、`remote`、`method`、schema 构建器），错误（`ChordError`、`isChordError`），host 与 facet（`createHost`、`defineFacet`），文档（`defineDocument`），派生与 native（`constant`、`mapShared`），routine 与 job（`defineJob`），链接（`memoryLinkPair`、`ipcLink`、`webSocketLink`），注册表（`defineRegistry`），存储（`openStore`、`defineTable`、查询、导出与导入），以及客户端 surface 的共享部分（`Themes`、`ThemeChoice`、`WebScripts`、`TuiScripts`、消息与语言：`defineMessages`、`Translations`、`LocaleChoice`、`formatTime`、`formatNumber`）。 | Node 与浏览器 |
| `@earendil-works/chord/http` | HTTP：由插件贡献到注册表 `Http` 的路由、wrap 和 socket 构建的 Web 标准 `fetch` 处理器（`createHttp`），认证器（`Authenticators`），作为描述的响应，默认开启的安全基线，Chord 的 Node 监听器和 `nodeRequest`，链接端点。 | Node |
| `@earendil-works/chord/workers` | Workers：`createWorkers` 为 host kind 的每个地址运行一个 fork 出的 worker，按需启动、空闲时停止；`workerMain` 是 worker 的入口；`processLock`。 | Node |
| `@earendil-works/chord/compression` | `nodeCompression`：`createHost({ compression })` 接收的同步压缩器（基于 `node:zlib` 的 raw deflate），因此 host 发出的超过 16 KiB 的 JSON 部分会以 deflate 传输。 | Node |
| `@earendil-works/chord/workers/child` | 仅 worker 一侧：`workerMain` 和 `processLock`，不含 esbuild（worker 入口导入它）。 | Node |
| `@earendil-works/chord/plugins` | 插件：发现、用 esbuild 构建（`buildFacet`）、求值、watcher、rollout、`createPlugins`、`installPlugin`、`testPlugin`、`pluginFile`；`esbuildBuild`，计入 esbuild 的 `build`（Chord 在空闲后停止 esbuild 的服务：同一进程中应用自己的 esbuild 构建都通过它进行）。 | Node |
| `@earendil-works/chord/plugins/runtime` | `createPluginRuntime`：不依赖 esbuild 加载已构建的插件（worker 一侧）。 | Node |
| `@earendil-works/chord/app` | 应用套件：`startServer`、`startWorker`、start-data 对象、会话与所有者登录、设备配对、文件、按地址的导出与导入、可选插件（用户、邀请、临时登录）。 | Node |
| `@earendil-works/chord/surfaces` | 客户端 surface 的服务器一侧：`webSurface`（基础 bundle、插件脚本、页面）和 `tuiSurface`（终端 surface）。 | Node |
| `@earendil-works/chord/web` | web surface 的浏览器一侧：应用 web 入口中的 `startPage`、`followThemes`、`followLanguage`。 | 浏览器 |
| `@earendil-works/chord/react` | 可选的 React 绑定：`HostProvider`、`useHold`、`useWatch`、`useRefState`、`useLive`、`useRegistry`、`usePageState`、`useMessages`、`watchStore`。 | 浏览器 |
| `@earendil-works/chord/tui` | 终端 surface 的沙箱一侧：应用终端入口中的 `startTerminalRuntime`、`BridgeTerminal`、`TerminalTheme`、`TuiScope`。 | Node（沙箱） |
| `@earendil-works/chord/tui/launcher` | 终端启动器，终端客户端的可信一侧：`startTerminal`、`requireSandboxNode`。 | Node |
| `@earendil-works/chord/context` | 显式取消、遥测和调用值：`BACKGROUND_CONTEXT`、`withCancel`、`withAbortSignal`、`withoutAbortSignal`、`withTelemetry`、`traceIn`、`withContextValue`、`awaitWithContext`。 | Node 与浏览器 |
| `@earendil-works/chord/delta` | 事务性 JSON 跟踪器、结构 diff、不可变 apply，以及操作批次的 wire 编码器/解码器。 | Node 与浏览器 |
| `@earendil-works/chord/json` | `JsonValue`、`JsonRepresentation`、`copyJson`、`isJsonValue`。 | Node 与浏览器 |
| `@earendil-works/chord/watch` | watch 类型 `Watchable`、`WatchHandle`、`NativeWatchable`、`NativeWatchHandle`、`WatchCall`、`NativeWatchCall` 和 `WatchEnd`，及其实现 `Watch` 和 `NativeWatch`。 | Node 与浏览器 |
| `@earendil-works/chord/output` | 有界输出流与限速进度：`OutputBuffer`（流的头部或尾部窗口，`OutputLimits`、`OutputSkip`）、`boundOutput`、`sanitizeOutput`、`utf8ByteLength`，以及 `Progress`（变化值的自适应提交）。 | Node 与浏览器 |
| `@earendil-works/chord/telemetry-sqlite` | `createSqliteTelemetry(db, { retentionMs?, maxQueuedSpans? })`：缓冲记录，以及与后端无关的 `TelemetryStore` 查询。 | 任何 SQLite 适配器 |
| `@earendil-works/chord/sqlite` | 可移植的 `SqliteDatabase`、`SqliteExecutor` 和 `SqliteValue`，原子 `applySqliteMigrations(database, migrations, { table })`，`validateSqliteSchemaPrefix`，以及 `BOUND_LIMIT`（`LIMIT +?`：作为参数绑定的 limit，SQLite 只编译一次，而裸的 `LIMIT ?` 每次运行都要编译）。元数据表必须是合法、非保留的 SQLite 标识符；迁移版本从 1 开始且连续。 | 任何 SQLite 适配器 |
| `@earendil-works/chord/sqlite/node` | `NodeSqliteDatabase`、`openNodeSqliteDatabase` 和 `NodeSqliteDatabaseOptions`。 | Node |
| `@earendil-works/chord/sqlite/cloudflare` | `DurableObjectSqliteDatabase` 和结构化的 `DurableObjectSqliteStorage` 绑定类型。 | Cloudflare Durable Objects |
| `@earendil-works/chord/sync` | Sync（实验性）：把存储 outbox 的提交上传到远端一次性创建的 slot（`uploadSession`），在另一份副本上应用（`pullSession`），折叠进快照（`foldSession`）；`FlushScheduler`；远端和同步状态接口，以及为开发和测试提供的、基于 `SyncFileSystem` 的目录实现。 | Node 与浏览器 |

`esbuild`（用于 `/plugins`、`/surfaces` 和 `/workers`）、`ws`（用于 `/http` 和 `/tui/launcher`）和 `react`（用于 `/react`）是可选的 peer 依赖，只在对应位置导入；`/app` 使用除 `react` 之外的全部。

## 快速开始

```ts
import { createHost, defineFacet, local, method, obj, str, constant } from "@earendil-works/chord";
import { BACKGROUND_CONTEXT } from "@earendil-works/chord/context";

const context = BACKGROUND_CONTEXT; // every call takes a context, used for cancellation

// A contract: params select the instance (one object per language), members are state and methods.
const Greeter = local("example.greeter", {
	version: 1,
	params: { language: str() },
	members: { language: str(), greet: method(obj({ name: str() }), str()) },
});

// A facet serves types with factories; a factory only declares and returns the implementation.
const facet = defineFacet((host) => {
	host.serve(Greeter, ({ language }) => ({
		language: constant(language),
		greet: async ({ name }) => (language === "de" ? `Hallo ${name}` : `Hello ${name}`),
	}));
});

const host = createHost({ onError: (error) => console.error(error) });
await host.load([{ name: "@example/greeter", facet }], context);

const german = await host.get(Greeter, { language: "de" }, context); // live: state has values, methods can be called
console.log(german.language.value, await german.greet({ name: "Mario" }, context)); // de Hallo Mario
german.release(); // the last reference released ends the object
await host.close(context);
```

## 文档

- [设计](docs/design.md)：目标设计，每条规则的唯一现行陈述；[决策](docs/decisions.md)：决策日志；[分片](docs/slices.md)：构建计划及其 carry-over。
- [插件与 host](docs/guide-plugins-hosts/book.md)：用插件、HTTP 和 workers 构建一个笔记应用的教程；[插件编写](docs/plugin-authoring.md)：面向编写插件的 agent 的指南。
- [示例](test/examples/)：可运行的参考，每个主题一个。在 `packages/chord` 下运行：`node --conditions=source --experimental-strip-types test/examples/01-objects.ts`。
- 各层的 README 位于 `src/*/README.md` 和 `src/node/*/README.md`；[delta 指南](src/delta/README.md)：`@earendil-works/chord/delta` 的所有权、生命周期、操作和副本契约。

## 显式 Context 遥测

`Context` 始终携带 `telemetry: TelemetrySpan`，与 `abortSignal` 并列。`BACKGROUND_CONTEXT` 和 `TODO_CONTEXT` 使用共享的 no-op span `NOOP_TELEMETRY_CONTEXT`。适配器（`TelemetryContext`）属于 host 并启动根 span；适配器绝不会被放入 `Context`。

```ts
import { BACKGROUND_CONTEXT, traceIn, withTelemetry } from '@earendil-works/chord/context';
import { InMemoryTelemetryContext } from '@earendil-works/pi-telemetry';

const telemetry = new InMemoryTelemetryContext();
await telemetry.startSpan({ name: 'app.request' }, async (span) => {
  const context = withTelemetry(span, BACKGROUND_CONTEXT);
  await traceIn(
    { name: 'app.load' },
    async (child) => {
      child.telemetry.addEvent('cache.miss');
      return traceIn({ name: 'app.read' }, (nested) => readAccount(nested), child);
    },
    context,
  );
});
```

`withTelemetry(span, context)` 派生新的 context；它绝不改变其父级、取消或带类型的值。`traceIn(options, fn, context)` 创建由回调管理的子 span，`fn` 接收其派生的 context。每个 context 都已支持 `telemetry.addEvent()` 和 `telemetry.addLink()`。值、取消、回调结果和拒绝的身份都会保留。并发调用各自保持独立的父级；没有环境中的当前 span。`value()`、`ContextKey` 和 `withContextValue()` 仍受支持。

这些辅助函数作用于独立的 `Context` API。它们尚未对 Chord 的 host、方法或网络帧进行插桩。

## SQLite 遥测

```ts
import { createSqliteTelemetry } from '@earendil-works/chord/telemetry-sqlite';
import { openNodeSqliteDatabase } from '@earendil-works/chord/sqlite/node';
import { renderTrace } from '@earendil-works/pi-telemetry/render';

const db = await openNodeSqliteDatabase('telemetry.db');
const telemetry = await createSqliteTelemetry(db);
try {
  await telemetry.startSpan({ name: 'app.request' }, async (span) => {
    span.addEvent('request.accepted');
    await span.startSpan({ name: 'app.read' }, () => readAccount());
  });
  await telemetry.flush();
  const { traces } = await telemetry.findTraces({ name: 'app.request', limit: 10 });
  for (const trace of traces) console.log(renderTrace(trace.spans));
} finally {
  try { await telemetry.close(); } finally { await db.close(); }
}
```

该适配器可移植地基于 `SqliteDatabase`，不拥有连接。记录过程不执行 SQL。一个一秒定时器在一个事务中刷新已落定的 span 和已完成的十秒指标区间，包括保留期清理。指标按 name/kind/unit/attribute 序列保留 count、sum、minimum 和 maximum，而不是原始样本、桶或 exemplar。`close()` 停止记录并排空部分指标区间，不等待业务回调，也不关闭数据库。迟到的 span 完成会被忽略。

保留期默认为七天。`maxQueuedSpans` 默认为 10,000，计入等待提交的已落定 span，包括在途批次。同一上限独立地约束待处理的指标区间/序列对。溢出会增加 `droppedSpans` 或 `droppedMeasurements`；这些上限约束的是数量，不是字节数或活跃 span。写入失败会永久停止记录：`flush()` 和 `close()` 以原始错误拒绝，且不重试。

该适配器实现 `TelemetryStore`：`findTraces()`、`getTrace()` 和 `findMetrics()` 读取已提交的行，包括适配器关闭后数据库仍打开时。筛选、分页和跨进程 trace 组装见[已存储的遥测](../telemetry/README.md#stored-telemetry)。Schema 表为 `telemetry_spans`、`telemetry_metrics` 和 `telemetry_schema`。

## 跟踪 JSON 增量

从 `@earendil-works/chord/delta` 导入独立的事务跟踪器：

```ts
import { applyImmutable, track } from "@earendil-works/chord/delta";

const tracker = track({ output: "", count: 0 });
const change = tracker.beginChange();
change.state.output += "done\n";
change.state.count += 1;
const prepared = change.prepare();

tracker.adopt(prepared);
const replica = applyImmutable(prepared.base, prepared.ops);
```

`tracker.value` 始终是最新被采纳的不可变修订。prepare 不改变权威；adopt 会校验该 prepare 并交换根指针。被赋值的容器按值复制，未改变的子树可以在修订之间共享。

跟踪器使用可信的不可变所有权，而不是防御性复制或冻结。`track(initial)`、`prepareReplace(value)`、`replicatedState(initial)` 和 `replace(context, value)` 取得无别名的严格 JSON 根的所有权，而不遍历它们。调用方不得修改被转移或已发布的数据。通过 draft 放入的值已被复制，因此该遍历也会在 draft 变更之前拒绝非严格 JSON。已发布的值不会被冻结。进程内消费者可以与提供方共享其容器；修改被消费的值违反契约，并可能破坏权威。在任何可变信任边界处克隆或序列化。

### Watch

`WatchHandle<T>` 是唯一的 watch 接口，由 watch 源实现，例如 Durable 的文档、会话视图和任务图。`watch.value` 在获取时就是该值，直到 `start(listener)` 安装唯一的异步监听器；之后的每次变更以 `(call, context)` 到达，一次一个调用，其中 `call: WatchCall<T>` 以 `kind` 标记（纯数据；context 是第二个参数）：

- `{ kind: "value", value, ops, retired }`：新值，`watch.value` 推进到它；
- `{ kind: "failed", error }`：源现在无法计算其值。watch 保持打开，`watch.value` 保留最后一个值；下一个值以 `[["r", value]]` 到达。

```ts
watch.start(async (call) => {
	if (call.kind === "failed") return showError(call.error);
	render(call.value);
});
```

监听器运行期间（或 `start` 之前）所做的变更会合并在一个调用中到达：最新的值、由 Delta 的 `PendingOps` 折叠的所有变更的 ops，以及最新变更的 context。折叠后待处理 ops 超过 10,000 时，该调用改为得到一次根替换 `[["r", newest]]`。一次失败会丢弃待处理的值，并作为一个 `failed` 调用等待（最新的失败）；其后的值会替换它，作为一个 `[["r", value]]` 调用。

`retired` 表示该 watch 跟随的文档自上一个值调用以来已被退役。它不会结束 watch：该调用携带该地址在退役后显示的内容（由源决定；Durable 文档保留 watch 最后得到的值，不带 ops），之后在那里创建的新文档以 `[["r", value]]` 到达，并与待处理的内容折叠，因此一个调用可以既报告退役又携带新值。

watch 只会永久结束。`stop()` 是幂等的，丢弃待处理的帧，既不中止也不等待正在运行的调用；它和 `closed` 给出 `WatchEnd`，以 `kind` 标记：

- `stopped`：调用了 `stop()`；
- `aborted`：获取该 watch 时使用的 context 被中止；
- `ended`：源已关闭（其所有者结束或关闭）；
- `listener_error` 带 `error`：监听器抛出或拒绝；
- `failed` 带 `error`：源永久失败。

已结束的 watch 会丢弃对其源的所有引用，因此仍被引用的已停止 watch 只让它最后一个值保持存活。

源用 `Watch<T>` 实现句柄，通过 `advance(call, context)`（一个 `WatchCall`：带 `retired` 的值表示退役，或一个失败）、`fail(error, context)`（源可能从中恢复的失败）、`end(end)`（一个 `WatchEnd`，立即，丢弃待处理内容）、`endAfterDelivery()`（不再接收帧，投递待处理内容，然后在最后一个调用返回后以 `ended` 结束；源的 `end()` 仍会先结束它）和 `observeAbort(signal)` 喂入。`NativeWatch<T>` 实现 `NativeWatchHandle<T>`，为进程内值提供相同的生命周期：监听器得到 `NativeWatchCall<T>`（`{ kind: "value", value }` 不带 ops，或 `{ kind: "failed", error }`），按顺序每个值一个调用；待处理值超过 100 个时它们会合并为一个，即可选 `replace()` 的值或最新的值。一次失败会丢弃待处理值；其后的值按顺序投递。
