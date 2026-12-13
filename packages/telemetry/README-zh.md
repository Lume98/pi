# @earendil-works/pi-telemetry

面向 pi 各包的厂商无关遥测契约与类型化 schema 工具。

本包提供：

- 显式、基于回调的 `TelemetryContext` / `TelemetrySpan` 契约；
- 共享的 `NOOP_TELEMETRY_CONTEXT`；
- 不透明的跨进程传播（propagation）与 span 链接（span links）；
- 计数器、增减计数器（up-down counters）、直方图与类型化指标 schema；
- 参考实现 `InMemoryTelemetryContext`；
- 可序列化的 schema 定义，并可推断出 TypeScript 类型；
- 不包含 exporter、全局当前 span 状态，也不依赖任何遥测后端。

应用可以使用内存中的参考实现，也可以为 OpenTelemetry、Sentry、日志或其他后端提供适配器。pi 各包显式传递遥测上下文，并各自单独定义领域 schema。

## 目录

- [安装](#installation)
- [遥测概念](#telemetry-concepts)
- [核心上下文 API](#core-context-api)
- [适配器契约](#adapter-contract)
- [传播与 span 链接](#propagation-and-span-links)
- [指标](#metrics)
- [空操作上下文](#no-op-context)
- [内存参考适配器](#in-memory-reference-adapter)
- [已存储遥测](#stored-telemetry)
- [适配器一致性](#adapter-conformance)
- [类型化 schema](#typed-schemas)
  - [起始属性与完成属性](#start-and-completion-attributes)
- [Schema 元数据](#schema-metadata)
- [pi 包集成](#pi-package-integration)
- [安全性与可移植性](#security-and-portability)
- [API 参考](#api-reference)
- [开发](#development)
- [许可证](#license)

## 安装

```bash
npm install @earendil-works/pi-telemetry
```

## 遥测概念

遥测描述程序在运行期间做了什么。本包用 span、属性（attributes）、事件（events）、状态（statuses）和显式上下文来建模这些工作：

| 概念 | 通俗含义 |
|---|---|
| **Span** | 一次操作的计时记录，例如加载账户或发起一次 AI 请求。它在工作开始前开始，在工作结束时结束。 |
| **父子 span（Parent and child spans）** | 操作可以包含更小的操作。一次请求 span 可能包含一次缓存查找和一次数据库查询。它们共同构成一棵树，显示时间花在哪里。 |
| **属性（Attribute）** | 附加到 span 上的具名事实，例如 `provider: "openai"`、`cache.hit: true` 或 `item_count: 12`。属性描述操作及其结果。 |
| **事件（Event）** | span 期间某一时刻发生的具名事件，例如 `retry.scheduled` 或 `cache.lookup`。事件没有时长，可以携带自己的属性。 |
| **状态（Status）** | 操作的结果：`ok` 或 `error`。错误状态可以包含错误名称和消息。 |
| **上下文（Context）** | 标识新工作应归入 span 树中哪个位置的句柄。从某个上下文启动 span，会使它成为该上下文的子 span。 |

例如，加载一个账户可能产生如下遥测：

```text
example.account.load                         span
├─ attributes: account.id=123, found=true   facts about the span
├─ event: example.cache.lookup              occurrence during the span
│  └─ attribute: cache.hit=false            fact about the event
└─ status: ok                               final outcome
```

span 是诊断数据，不是业务状态。适配器把这些通用概念转换为 OpenTelemetry、Sentry、日志或其他后端使用的对应概念。

## 核心上下文 API

`TelemetryContext` 围绕一个回调启动 span。回调会收到一个 `TelemetrySpan`，它同时也是子 span 的显式父上下文。上下文可以选择暴露其适配器的 `metrics?: TelemetryMetrics` 和 `propagation?: TelemetryPropagation` 能力；子 span 和提取出的父上下文携带相同的能力。`TelemetryContext` 适配器负责启动根 span；宿主保留这个适配器。调用上下文和 pi-ai 请求选项携带的是 `TelemetrySpan`，绝不携带适配器。只实现 `startSpan()` 的追踪适配器依然有效。

```typescript
import {
  NOOP_TELEMETRY_CONTEXT,
  type TelemetryContext,
} from '@earendil-works/pi-telemetry';

async function loadAccount(
  accountId: string,
  telemetryContext: TelemetryContext = NOOP_TELEMETRY_CONTEXT,
) {
  return telemetryContext.startSpan(
    {
      name: 'example.account.load',
      attributes: { 'example.account.id': accountId },
    },
    async (span) => {
      const account = await readAccount(accountId);
      span.setAttributes({ 'example.account.found': account !== undefined });
      return account;
    },
  );
}
```

把回调收到的 span 传给更低层的工作，即可创建显式嵌套：

```typescript
return telemetryContext.startSpan({ name: 'example.parent' }, async (parentSpan) => {
  return parentSpan.startSpan({ name: 'example.child' }, async (childSpan) => {
    childSpan.addEvent('example.cache.lookup', { 'example.cache.hit': true });
    return performWork();
  });
});
```

没有公开的 `end()` 方法。`startSpan()` 负责收尾，并保持 span 打开，直到回调的值或 promise 落定。对于用正常返回值表示的预期失败，请显式设置状态：

```typescript
return telemetryContext.startSpan({ name: 'example.save' }, async (span) => {
  const result = await save();
  if (!result.ok) {
    span.setStatus({
      status: 'error',
      error: { name: 'SaveError', message: result.reason },
    });
  }
  return result;
});
```

## 适配器契约

适配器实现 `TelemetryContext`，把通用 API 桥接到自己的后端。类型化输入被视为可信；格式错误的输入行为未定义。适配器不需要校验输入，也不需要压制适配器或后端的失败。

回调与记录契约如下：

- 创建一个子 span，并同步调用回调，且只调用一次；
- 在其上下文、子 span 和提取出的父上下文上暴露可选的指标与传播能力，包括惰性的后备 span；
- 保留回调的返回值和拒绝值；同步抛出后返回一个以相同值拒绝的 promise；
- 保持原生 span 打开，直到返回的 promise 落定；
- 把正常完成视为 `ok`，把抛出或拒绝视为错误，除非已显式设置状态；
- 重复调用 `setStatus()` 时以最后一次写入为准；
- 合并 `setAttributes()` 调用，后定义的替换先前的值，`undefined` 被忽略；
- 记录方法是同步的；
- 忽略落定后发出的调用。

适配器可以在内部启用后端原生的环境上下文（ambient context）以支持自动埋点，但 pi 代码始终通过 `TelemetryContext` 参数传递父上下文。exporter 缓冲、刷新、采样、后端 ID 以及后端专属的上下文对象都归适配器负责。用[适配器一致性测试套件](#adapter-conformance)检查这些可观测语义。

## 传播与 span 链接

适配器还可以实现 `TelemetryPropagation`。通过 `context.propagation` 暴露它，使代码能用已有的上下文执行注入或提取。根上下文、span 和提取出的父上下文共享同一个适配器能力对象：

```typescript
interface TelemetryPropagation {
  inject(context: TelemetryContext): TelemetryCarrier | undefined;
  extract(carrier: TelemetryCarrier | undefined): TelemetryContext;
}
type TelemetryCarrier = Record<string, string>;
```

carrier 是不透明的、JSON 安全的字符串映射。其格式由适配器负责；W3C 的 `traceparent` 和 `tracestate` 可以适配，但不是必需的。传输层代码只发送 carrier，绝不发送上下文或 span：

```typescript
const caller = new InMemoryTelemetryContext();
const provider = new InMemoryTelemetryContext();
await caller.startSpan({ name: 'rpc.client' }, async (span) => {
  const wire = JSON.stringify(caller.inject(span));
  await provider.extract(JSON.parse(wire)).startSpan(
    { name: 'rpc.server' },
    (serverSpan) => handleRequest(serverSpan),
  );
});
```

注入返回一个分离的 carrier；对于根上下文、空操作上下文和不支持的上下文则返回 `undefined`。提取返回一个归接收方所有的父上下文。缺失或未知的 carrier 回退到适配器的根上下文。提取只检查必需的 carrier 键是否包含字符串；标识符是不透明的，无需格式校验。两个方法都是同步的。追踪元数据是诊断信息，绝不用于鉴权。carrier 的大小限制由传输边界负责。

链接（link）把工作关联起来，但不改变其父上下文。目标在创建时已知就用 `SpanOptions.links`，span 启动之后就用 `span.addLink()`：

```typescript
await telemetry.startSpan(
  { name: 'activation', links: [{ context: firstGetter, attributes: { reason: 'trigger' } }] },
  async (activation) => {
    laterGetter.addLink({ context: activation });
    await activate();
  },
);
```

链接目标是 `TelemetryContext` 句柄，包括 span 和提取出的远程父上下文。远程链接要先调用 `adapter.extract(carrier)`。已落定的目标仍可被链接和注入；已落定的源会忽略 `addLink()`。链接按顺序追加，复制属性，并忽略根、空操作或不支持的上下文。类型化 span 启动器的回调也支持 `addLink()`；初始链接使用低层的 `startSpan()` API。

`NOOP_TELEMETRY_PROPAGATION` 忽略其参数：注入返回 `undefined`，提取返回 `NOOP_TELEMETRY_CONTEXT`。

## 指标

适配器可以在实现 `TelemetryContext` 和 `TelemetryPropagation` 的同时实现 `TelemetryMetrics`。应用只配置一个适配器，而不是为每种能力分别配置后端。通过 `context.metrics` 暴露共享能力；子 span 会保留它，因此嵌套的模型调用无需单独配置选项即可记录指标。内存适配器还直接实现了这些工厂方法：

```typescript
const bytes = telemetry.counter('network.bytes', {
  description: 'Encoded WebSocket bytes', unit: 'By',
});
bytes.add(encodedSize, { direction: 'out' });

const active = telemetry.upDownCounter('calls.active');
active.add(1);
active.add(-1);

const duration = telemetry.histogram('call.duration', {
  unit: 'ms', boundaries: [1, 10, 100, 1000],
});
duration.record(elapsedMs, { method: 'read' }, currentSpan);
```

工厂方法接收 instrument 名称和可选的 `InstrumentOptions`（`description`、`unit`）。直方图还接受 `HistogramOptions.boundaries`：调用方提供有限、严格递增的桶提示。聚合归后端负责，后端可以转换这些提示。调用方负责提供有限的测量值和非负的计数器增量；增减计数器和直方图可以使用带符号的值。直方图的 `record(value, attributes?, context?)` 可以选择把测量值与一个 span 关联，这种关联称为 exemplar。计数器的 `add(value, attributes?)` 没有上下文参数。

工厂方法和记录方法都是同步的，并信任类型化输入。适配器无需校验测量值、元数据、属性或边界；格式错误的输入行为未定义。`NOOP_TELEMETRY_METRICS` 返回共享的、已冻结的 instrument，它们丢弃所有测量。只记录业务代码已经拿到的值；不要为了遥测而额外序列化或测量数据。

只使用低基数（low-cardinality）属性：方向、方法这类取值有界的值，而不是请求 ID、用户 ID、提示词或任意路径。低层属性包保持开放；这条策略由埋点代码负责，而不是由后端特定的启发式规则负责。

### 类型化指标 schema

`TelemetrySchemaDefinition.metrics` 可选地声明 instrument 名称、种类、元数据以及必需/可选属性。`createTypedMetrics()` 组合一个或多个 schema，并在编译期拒绝重复的指标名、错误的 instrument 种类、未知属性和缺失的必需属性：

```typescript
const schema = defineTelemetrySchema({
  version: 1,
  spans: {},
  metrics: {
    'network.bytes': {
      kind: 'counter', description: 'Encoded bytes', unit: 'By',
      attributes: {
        direction: {
          type: 'string', required: true, values: ['in', 'out'],
          description: 'Direction', cardinality: 'low',
        },
      },
    },
  },
} as const);

const metrics = createTypedMetrics(telemetry, [schema]);
metrics.counter('network.bytes').add(encodedSize, { direction: 'out' });
```

指标定义使用 `kind: 'counter' | 'upDownCounter' | 'histogram'`；只有直方图可以声明 `boundaries`。指标属性使用与 span 相同的标量/数组定义，但拒绝 `cardinality: 'high'`。省略基数标注并不豁免低基数策略。与类型化 span 启动器不同，指标辅助函数会在运行时读取并保留 schema 的 instrument 元数据。它不做运行时属性校验。

`InMemoryTelemetryContext.getMetrics()` 返回有序、分离的 `RecordedTelemetryMeasurement` 快照：`kind`、`name`、可选的 `description`/`unit`/`boundaries`、`value`、复制后的 `attributes`，以及 carrier 形状的 exemplar `context` 或 `null`。这是测量日志，不是聚合后的计数器或分桶；存储无上限。测量时间被私下保留以供存储查询，不会出现在这些快照中。

## 空操作上下文

遥测可选时使用 `NOOP_TELEMETRY_CONTEXT`：

```typescript
import { NOOP_TELEMETRY_CONTEXT } from '@earendil-works/pi-telemetry';

const result = await NOOP_TELEMETRY_CONTEXT.startSpan(
  { name: 'example.operation' },
  () => runOperation(),
);
```

空操作上下文：

- 同步调用回调；
- 保留返回值和异步拒绝，并把同步抛出转换为以相同值拒绝的 promise；
- 使用一个共享的、已冻结的惰性 span，嵌套 span 也一样；
- 在其根上下文和 span 上暴露 `NOOP_TELEMETRY_METRICS` 和 `NOOP_TELEMETRY_PROPAGATION`；
- 不检查也不保留名称、属性、事件或状态。

## 内存参考适配器

`InMemoryTelemetryContext` 是与后端无关的参考实现。它适用于测试、本地诊断，以及有意在进程内捕获遥测且不要 exporter 的应用：

```typescript
import { InMemoryTelemetryContext } from '@earendil-works/pi-telemetry';

const telemetry = new InMemoryTelemetryContext();

await telemetry.startSpan(
  { name: 'example.operation', attributes: { input: 'demo' } },
  async (span) => {
    span.addEvent('example.started');
    span.setAttributes({ output_count: 3 });
  },
);

console.log(telemetry.getSpans());
```

`getSpans()` 按 span 启动顺序返回分离的快照。每个 `RecordedTelemetrySpan` 包含确定性的数字 ID、本地父 ID、carrier 形状的 `context` 和 `parentContext` 快照、有序的 `links`、合并后的属性、有序事件、最终状态、落定状态以及确定性的结束序号。这些规范化快照不暴露时间戳。远程父上下文的 `parentId: null`，但 `parentContext` 非空；根上下文的 `parentId` 与 `parentContext` 都为 `null`。`RecordedTelemetryLink` 包含目标 carrier 和复制后的属性。

该适配器用自己的一套小型 carrier 编解码实现 `TelemetryPropagation`：唯一的 recorder 作用域、确定性的数字 span ID 和继承的 trace ID。carrier 可以经受 JSON 往返，并能在没有共享注册表的独立进程间工作。它的键属于实现细节，不是供其他适配器使用的公开线格式。

该适配器可以安全地当作普通 `TelemetryContext` 使用，但存储无上限且只在进程内。要隔离测试或记录作用域，请创建新实例；除非调用方的数据策略允许，否则不要捕获敏感属性。

## 已存储遥测

`TelemetryStore` 把查询与记录分离。`InMemoryTelemetryContext` 和 `@earendil-works/chord/telemetry-sqlite` 都实现了它：

- `findTraces(query?)` 返回本地存储的完整 trace，最新的 trace 起始时间排在最前。过滤器包括最早存储 span 的 `name`、闭区间的 `startMin`/`startMax`、`errors: true` 以及标量 `attributes`。所有请求的属性必须匹配 trace 中任意位置的同一个 span。分页默认每页 20 个 trace；继续翻页时传入返回的不透明 `cursor` 并保持相同过滤器。起始时间相同时按 trace ID 排序。
- `getTrace(traceId)` 返回一个 trace 或 `undefined`。
- `findMetrics({ name, startMin?, startMax?, attributes? })` 返回带 count、sum、最小值和最大值的指标行。时间边界是闭区间的区间起始时间。内存适配器把每条原始测量映射为其十秒区间内 count 为 1 的行；SQLite 按序列和区间聚合测量。

只返回已落定的 span。trace ID 是根的全局唯一 span ID（`<recorder UUID>:<counter>`），并随父身份一起传播。存储只返回本地可用的 span：远程或已过期的父可能缺失，子 span 也可能在父落定之前出现。分页不是跨请求的快照；延迟落定和保留策略都可能改变某个 trace 最早存储的 span。SQLite 读取已提交的行，不会隐式刷新。

`StoredSpan` 包含 epoch 毫秒的 `startedMs`/`endedMs`、以 `timeMs` 表示的事件偏移，以及同时携带目标 `traceId` 和 `spanId` 的链接。时长使用单调时钟；不同进程的墙上时钟可能不一致。按 trace ID 合并来自多个存储的 span；定义树的是父子关系，而不是时间戳包含关系。

渲染是单独的子路径，不进入根入口图：

```typescript
import { renderTrace } from '@earendil-works/pi-telemetry/render';

const page = await telemetry.findTraces({ errors: true, limit: 10 });
for (const trace of page.traces) console.log(renderTrace(trace.spans));
```

`renderTrace()` 接受已存储的 span，对 ID 去重，把缺失的父视为根，并打印属性、时长、状态、事件偏移和跨 trace 链接。它从不跟随链接，也不查询存储。

## 适配器一致性

`@earendil-works/pi-telemetry/testing` 导出与测试运行器无关的一致性测试套件，按分组用例建模。fixture 提供一个全新上下文，并把其后端已完成的 span 转换为规范化的 `RecordedTelemetrySpan` 快照：

```typescript
import {
  createTelemetryAdapterConformance,
  type TelemetryAdapterFixture,
} from '@earendil-works/pi-telemetry/testing';
import { describe, it } from 'vitest';

const conformance = createTelemetryAdapterConformance(async () => {
  const adapter = createMyTelemetryAdapter();
  return {
    context: adapter.context,
    getSpans: async () => adapter.normalizedSpans(),
    async [Symbol.asyncDispose]() {
      await adapter.close();
    },
  } satisfies TelemetryAdapterFixture;
});

for (const group of new Set(conformance.map((testCase) => testCase.group))) {
  describe(group, () => {
    for (const testCase of conformance.filter((candidate) => candidate.group === group)) {
      it(testCase.name, () => testCase.run());
    }
  });
}
```

该套件检查根上下文、子 span、提取出的父上下文和惰性 span 上的能力同一性，同步的单一接纳，结果与拒绝值的同一性，自动与显式状态，属性合并，事件顺序，落定后的惰性调用，嵌套与并发的父子关系，以及链接。fixture 可以提供 `propagation`，以额外检查 JSON 往返、多次适配器跳转，以及缺失或未知 carrier 的根回退。fixture 也可以提供 `metrics` 和 `getMetrics()`，以检查有序测量、直方图 exemplar 和输入复制。它不测试格式错误的输入，也不要求压制适配器或后端的失败。`getSpans()` 可以在返回前刷新异步 exporter。testing 子路径使用 Node 的断言 API；根遥测包保持运行时中立。

## 类型化 schema

低层 span API 有意接受开放的名称和属性包，使适配器保持通用。领域包可以定义封闭、可序列化的 schema，并从中推断出精确的 TypeScript 类型。

```typescript
import {
  createTypedSpanStarter,
  defineTelemetrySchema,
} from '@earendil-works/pi-telemetry';

export const EXAMPLE_TELEMETRY_SCHEMA = defineTelemetrySchema({
  version: 1,
  spans: {
    'example.read': {
      description: 'Read one resource',
      parents: { kind: 'any' },
      startAttributes: {
        'example.resource': {
          type: 'string',
          required: true,
          values: ['account', 'project'],
          description: 'Resource kind',
        },
      },
      endAttributes: {
        'example.item_count': {
          type: 'number',
          description: 'Number of returned items',
        },
      },
      events: {
        'example.cache': {
          description: 'Cache lookup result',
          attributes: {
            'example.cache.hit': {
              type: 'boolean',
              required: true,
              description: 'Whether the cache contained the resource',
            },
          },
        },
      },
      status: {
        default: 'ok',
        errorWhen: 'The read throws or returns an error result',
      },
    },
  },
} as const);

const startSpan = createTypedSpanStarter(
  telemetryContext,
  [EXAMPLE_TELEMETRY_SCHEMA],
);
```

启动器为每个 span 暴露一个重载，并在编译期检查名称和属性。联合类型的名称在调用前必须先收窄，从而保持每个运行时名称与其属性 schema 之间的对应关系。它的回调会收到一个基于同一组 schema 的子启动器，且已绑定到回调 span：

```typescript
await startSpan(
  'example.read',
  { 'example.resource': 'account' },
  async (span, startChildSpan) => {
    span.addEvent('example.cache', { 'example.cache.hit': true });
    const accounts = await readAccounts();
    span.setAttributes({ 'example.item_count': accounts.length });

    await startChildSpan(
      'example.read',
      { 'example.resource': 'project' },
      async (childSpan) => {
        const projects = await readProjects();
        childSpan.setAttributes({ 'example.item_count': projects.length });
      },
    );

    return accounts;
  },
);
```

### 起始属性与完成属性

`startAttributes` 和 `endAttributes` 描述的是属性通常在何时已知，而不是独立的运行时存储：

| Schema 字段 | 值的记录方式 | 是否必需 |
|---|---|---|
| `startAttributes` | 创建 span 时通过类型化启动器的 `attributes` 参数传入 | 每个定义显式设置 `required: true` 或 `false` |
| `endAttributes` | 之后通过 schema 作用域 span 的 `setAttributes()` 方法添加 | 始终可选 |

两组属性都会成为同一个后端 span 上的普通属性。没有单独的结束属性载荷，也没有结束回调。在前面的例子中，`example.resource` 在 `example.read` 启动时已知，而 `example.item_count` 只有在 `readAccounts()` 返回后才已知：

```typescript
await startSpan(
  'example.read',
  { 'example.resource': 'account' }, // required start attribute
  async (span) => {
    const accounts = await readAccounts();
    span.setAttributes({
      'example.item_count': accounts.length, // optional completion attribute
    });
    return accounts;
  },
); // resolving the callback settles the span
```

“End” 指完成时的补充信息：只要回调仍处于活动状态，结束属性可以在任意时刻设置；不可用时也可以省略。`setAttributes()` 调用零次是合法的。这对早期失败、取消，以及在并非每条路径上都存在的提供商专属数据很重要。

重复的 `setAttributes()` 调用会合并到同一个属性包。对于同一个键，后定义的值替换先前的值，`undefined` 被忽略。schema 作用域的方法只接受当前 span 声明的结束属性。

属性不会结束 span。从回调返回、落定、抛出或拒绝才决定何时落定；真正的结束操作由 `startSpan()` 执行。落定之后发出的适配器调用是惰性的。

启动器可以组合多个独立版本化的 schema：

```typescript
import { AGENT_TELEMETRY_SCHEMAS } from '@earendil-works/pi-agent-core';

const startAgentSpan = createTypedSpanStarter(
  telemetryContext,
  AGENT_TELEMETRY_SCHEMAS,
);
```

内联的 schema 数组会自动保留其元组类型。单独声明的数组应使用 `as const`。数组中字面量重复的 span 名称会在编译期被拒绝；schema 不会在运行时被合并、检查或保留。

由 schema 推导出的类型会拒绝缺失的必需属性、未知键、非法的封闭集合取值、未声明的事件，以及空 schema 上的属性。结束属性始终是可选的补充信息；类型系统不要求调用 `setAttributes()`。

`defineTelemetrySchema()` 是类型化恒等函数。它返回普通的、可 JSON 序列化的数据，不做运行时校验，也不强制父规则。

## Schema 元数据

支持的属性类型有：

- `string`、`number` 和 `boolean`；
- `string[]`、`number[]` 和 `boolean[]`。

属性定义支持：

- `values`：标量值的封闭集合；
- `elementValues`：数组元素的封闭集合；
- `examples`：文档示例；
- `sensitive`：标记需要特殊处理的数据；
- `cardinality`：记录预期的 `low` 或 `high` 基数。

起始属性和事件属性会声明 `required`。结束属性不声明；见[起始属性与完成属性](#start-and-completion-attributes)。

父元数据是描述性的 schema 数据：

- `{ kind: 'any' }`：根或任意调用方 span；
- `{ kind: 'root_or_external' }`：根，或 schema 之外的调用方自有 span；
- `{ kind: 'spans', spans: [...] }`：仅限列出的 schema span。

适配器不需要理解 schema 对象。埋点辅助函数和测试用它们来保持发出的名称和属性一致。

## pi 包集成

包职责有意做了划分：

- `@earendil-works/pi-telemetry` 负责厂商无关契约，空操作与内存参考上下文，schema 工具，以及适配器一致性测试套件；
- `@earendil-works/pi-ai` 通过提供商请求选项中的 `telemetry` 接受父 `TelemetrySpan`，并从其根入口和 `./models` 入口导出 `AI_TELEMETRY_SCHEMA`；
- `@earendil-works/pi-durable` 导出 `DURABLE_TELEMETRY_SCHEMA`，用于简短的任务处理器与提交 span、事件和指标；
- `@earendil-works/pi-agent-core` 保留其现有的 agent 循环与会话埋点和 schema。

```typescript
import { AI_TELEMETRY_SCHEMA } from '@earendil-works/pi-ai/models';
import { DURABLE_TELEMETRY_SCHEMA } from '@earendil-works/pi-durable';
```

AI 和 Durable 的 schema 使用 pi 自有的 `pi.ai.*` 和 `pi.durable.*` 名称。适配器可以把它们转换为后端约定，但不得改变发出的 pi 词汇。

## 安全性与可移植性

遥测是诊断信息，不是持久的应用状态。不要把 `TelemetryContext`、`TelemetrySpan` 或后端原生的 trace 对象持久化到记录、消息、快照或延迟句柄中。注入的 `TelemetryCarrier` 可以跨越传输边界，或作为可选的诊断关联数据存储。更换适配器可能丢失关联；carrier 不是应用状态。

属性值有意限制为原始标量和数组。领域埋点应避免提示词、补全内容、工具参数或输出、文件内容、提供商载荷、请求头、凭据以及自由形式的错误详情，除非其 schema 和数据策略明确允许。

本包不使用 `AsyncLocalStorage` 或其他运行时专属的环境上下文 API。它适用于 Node.js、Bun、浏览器和 worker；后端适配器仍需自行负责运行时兼容性。

## API 参考

### 核心类型与值

| 导出 | 用途 |
|---|---|
| `TelemetryContext` | 启动由回调管理的子 span，并可选暴露适配器的指标/传播能力 |
| `TelemetrySpan` | 记录属性、事件和状态；同时充当子上下文 |
| `SpanOptions` | span 名称、可选的起始属性和链接 |
| `SpanLink` | 上下文目标与可选的链接属性 |
| `TelemetryCarrier` | 不透明的、JSON 安全的字符串映射 |
| `TelemetryPropagation` | 可选的适配器注入与提取能力 |
| `NOOP_TELEMETRY_PROPAGATION` | 用于禁用遥测的共享被动传播实现 |
| `TelemetryMetrics` | 可选的适配器 instrument 工厂 |
| `TelemetryCounter` / `TelemetryUpDownCounter` | 带 `add()` 的 instrument |
| `TelemetryHistogram` | 带 `record()` 和可选 exemplar 上下文的 instrument |
| `InstrumentOptions` / `HistogramOptions` | 描述、单位以及直方图边界提示 |
| `NOOP_TELEMETRY_METRICS` | 共享的被动指标 instrument |
| `RecordedTelemetryMeasurement` | 捕获的测量值与可选 exemplar |
| `SpanAttributes` / `AttributeValue` | 开放的适配器级属性包与支持的取值 |
| `SpanStatus` | 显式的 `ok` 或 `error` 状态 |
| `NOOP_TELEMETRY_CONTEXT` | 用于禁用遥测的共享被动上下文 |
| `InMemoryTelemetryContext` | 具有确定性的进程内记录的参考适配器 |
| `RecordedTelemetrySpan` | 规范化的已捕获 span 快照 |
| `RecordedTelemetryEvent` | 规范化的已捕获事件快照 |
| `RecordedTelemetryLink` | 捕获的目标 carrier 与链接属性 |
| `TelemetryStore` | 已落定 trace 的发现、trace 获取与指标查询 |
| `StoredSpan` / `StoredTrace` | 与后端无关的带时间 span 与 trace 快照 |
| `TraceQuery` / `MetricQuery` | trace 过滤器、分页与指标过滤器 |
| `StoredMetric` | 带 count、sum、最小值和最大值的指标区间行 |

### Schema 定义与类型推导

| 导出 | 用途 |
|---|---|
| `defineTelemetrySchema()` | 用于可序列化 schema 数据的类型化恒等辅助函数 |
| `createTypedSpanStarter()` | 把父上下文绑定到一个或多个 schema 词汇表 |
| `createTypedMetrics()` / `TypedTelemetryMetrics` | 把指标名称、种类、元数据和属性绑定到 schema |
| `TelemetryMetricDefinition` / `TelemetryMetricAttributeDefinition` | 可序列化的 instrument 元数据与低基数属性定义 |
| `SchemaTelemetryCounter` / `SchemaTelemetryHistogram` | 受 schema 约束的记录方法 |
| `TypedSpanStarter` | 精确的启动器类型，回调递归绑定子启动器 |
| `TelemetrySchemaDefinition` | 顶层 schema 结构 |
| `TelemetrySpanDefinition` | span 元数据、父、属性、事件和状态规则 |
| `TelemetryAttributeType` | 支持的标量与数组类型名称 |
| `TelemetryAttributeMetadata` | 描述、敏感性和基数元数据 |
| `TelemetryAttributeDefinition` | 属性类型、允许的取值、示例和元数据 |
| `TelemetryStartAttributeDefinition` | 带必需性标记的起始属性定义 |
| `TelemetryEventAttributeDefinition` | 带必需性标记的事件属性定义 |
| `TelemetryEventDefinition` | 事件描述与属性定义 |
| `TelemetryParentDefinition` | 开放、外部根或有限的 schema 父规则 |
| `TelemetrySchemaSpanName` | 已声明 span 名称的联合 |
| `TelemetrySchemaSpanStartAttributes` | 为单个 span 精确推导出的起始属性 |
| `TelemetrySchemaSpanEndAttributes` | 为单个 span 推导出的可选结束属性 |
| `TelemetrySchemaSpanEventName` | 单个 span 声明的事件的联合 |
| `TelemetrySchemaSpanEventAttributes` | 为单个事件精确推导出的属性 |
| `SchemaTelemetrySpan` | 限定到单个 schema span 的 span 视图 |
| `TelemetrySchemaSpanUnion` | schema 中所有 span 的可辨识联合 |
| `InferStartAttributes` | 从起始定义推导出的必需值和可选值 |
| `InferOptionalAttributes` | 从结束定义推导出的可选值 |
| `InferEventAttributes` | 从事件定义推导出的必需值和可选值 |
| `InferRequiredAndOptionalAttributes` | 供带必需性定义共享的推导工具 |
| `ExactTelemetryAttributes` | 拒绝预期属性集之外的键 |

### testing 子路径

| 导出 | 用途 |
|---|---|
| `createTelemetryAdapterConformance()` | 创建与运行器无关的适配器一致性用例 |
| `TelemetryAdapterFixture` | 单个用例的全新上下文与规范化快照读取器 |
| `TelemetryAdapterFixtureFactory` | 创建隔离的 fixture |
| `TelemetryAdapterConformanceCase` | 测试运行器执行的分组用例 |

## 开发

在本包目录下：

```bash
npm test
npm run build
```

仓库范围的类型检查、格式化、lint 和冒烟检查使用：

```bash
npm run check
```

## 许可证

MIT
