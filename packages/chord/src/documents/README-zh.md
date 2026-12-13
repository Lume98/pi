# documents

文档：定义、对象的 attempt 获得的手柄、对象的文档（在内存中，或持久化在宿主的存储中）、带 key 的 watch 与 `at(key)`、退役，以及跨文档、表和作业运行的事务。

## 应用层（`index.ts`）

```ts
import { defineDocument } from "./index.ts";

const Notes = defineDocument("notes", { schema: obj({ list: arr(Note) }), version: 1, initial: () => ({ list: [] }) });
const Drafts = defineDocument("drafts", { schema: obj({ body: str() }), version: 1, initial: () => ({ body: "" }), keyed: true });
const Prefs = defineDocument("prefs", {
	schema: obj({ theme: str() }), version: 2, initial: () => ({ theme: "light" }),
	migrate: (old, from) => ({ theme: "light" }),          // a stored or in-memory value of an older version
	persist: true,                                          // in the host's store (a local type with empty params)
	checkpointWhen: (value, ops, { deltasSinceBase }) => deltasSinceBase >= 50,   // store a new base, not a delta
});

const notes = self.document(Notes);   // a singleton: a Watchable, `initial()` until written
const drafts = self.document(Drafts); // keyed: get(key, ctx), keys(ctx), watch(key, ctx), at(key) in the factory
const pinned = drafts.at("c1");    // a Watchable of one key (a state member, a derive or `on` source)
await self.tx(async (tx) => {
	(await tx.draft(notes)).list.push({ text });
	(await tx.draft(drafts, "c1")).body = text;
	tx.put(edits, { id, path });     // tables (`store/`) in the same commit
}, ctx);
await drafts.change("c1", (draft) => { draft.body = ""; }, ctx); // one-document shorthand
await notes.retire(ctx);           // back to initial(), watches get `retired: true`
```

- `defineDocument(name, { schema, version, initial, keyed?, migrate?, persist?, checkpointWhen? })`：根是一个 JSON 对象。`initial()` 在声明定义首次使用时对 schema 检查一次（仅在声明版本或指纹变化时重取）。`persist: true` 要求 `checkpointWhen`（类型和声明）以及一个在宿主上有存储的、参数为空的 `local` 类型（P3）。
- 单例手柄：`value`、`watch(ctx)`、`change(fn, ctx)`、`retire(ctx)`。一次退役以 `initial()` 到达 watch，ops 为 `[["r", initial]]`，并带 `retired: true`；在同一事务中的退役和重建是一次根替换，带标志。
- 带 key 的手柄：`get(key, ctx)`（不存在时为 `undefined`）、`keys(ctx)`（码点顺序）、`watch(key, ctx)`（不存在时为 `undefined`；它随退役和重建跟随该地址）、`at(key)`（仅在工厂中：不存在时为 `initial()`，在对象上线前加载，钉住到下一次 attempt 的工厂返回为止）、`change(key, fn, ctx)`、`retire(key, ctx)`。持久化的 key 在对象线上的首次读取时加载（每个 key 一次加载，由其读取方共享），在被读取、钉住或被 watch 期间缓存，空闲十分钟后驱逐；不存在的 key 不缓存。
- `Tx`：`await tx.draft(handle, key?)`（同一事务内同一文档得到同一草稿；冷的持久化 key 会先加载）、`tx.retire(handle, key?)`（不存在时是空操作）、`tx.start(job, args, { key? })`（`jobs/`），以及 `store/` 的表写入与读取（`put`、`update`、`delete`、`updateWhere`、`deleteWhere`、`get`、`page`、`rows`）。每个返回 promise 的 `tx.*` 都必须在回调返回前 await。

规则：

- 文档属于其对象，而不属于 attempt：重试或原生重启会保留它们，新 attempt 的 `self.document` 得到指向同一批文档的手柄（低于槽位版本的手柄被拒绝为 `released/version`）。持久化文档每个对象只加载一次。正在结束的 attempt 的手柄被封闭：它们同步读取，任何占用该线的东西被拒绝为 `released`（封闭之前排队的冷读取也一样）；其打开的事务被丢弃（草稿中止，其回调的结果以 `released/discarded` 拒绝）。
- 一个对象的事务在其线上一次运行一个。一个事务只覆盖它自己的对象。纯内存事务在 Chord 的批处理中同步提交；带持久化文档或表写入的事务进入存储的提交步骤，一旦被接纳，无论其 attempt 发生什么都仍会被收养。
- 回调 resolve 时，已中止的 `ctx` 或正在结束的 attempt 会丢弃事务；抛出也会丢弃它。未变化的草稿不提交任何东西。草稿在事务落定后即被撤销：返回普通值，提交后从手柄读取数据。
- 回调内：只有 `await tx.*`；不可再调用 `self.tx`，不可调用其他对象（不会检测：会挂起）。
- 简写 `handle.change` 和 `handle.retire` 在对象线上由任何持有手柄者执行。只有对象写入它们是一条约定，如同 `tx.draft` 的规则：把手柄留在所有者内部。
- 存储的文档版本更新、`migrate` 抛出或返回 schema 之外的值、或相同版本但指纹不同，都会让对象以 `broken` 失败（在激活时，或在运行中针对带 key 的加载）；数据保留。

## Chord 的各层（`internal.ts`）

- `Documents`：一个对象的文档和线：按名字的槽位、每个工厂之后的 `hydrate(declared, pins, ctx)`（丢弃未声明的内存槽位，接受钉住）、`load(ctx)`（持久化单例和钉住的 key，一个线作业；没有持久化时是 `undefined`）、`tx(fn, token, ctx)`、`fence(token)`（在其封闭处切断 attempt 的事务）、对象结束时的 `seal()` 和 `end()`。
- `SealToken`：每个 attempt 一个；在 attempt 结束时封闭。事务和手柄会检查它。
- `Singleton`、`Keyed`：这些手柄（`slot`、`token`、`version`）；`KeyDeclarer` 是 `at(key)` 用来钉住的东西。
- `KeyedSlot`、`KeySource`：带 key 槽位的驻留者、按 key 的源（`at(key)` 和带 key 成员的目标，带其钉住）以及共享的冷加载。
- `DocumentSlot`、`AnyDefinition`：事务起草和收养的槽位。
- `Transaction`、`Staged`：在事务中暂存的 Chord 自身变更（一个作业的运行记录），与文档在同一次提交中被收养，然后在线空闲后被告知事务如何结束。

目录内部：`definition.ts`（`defineDocument`、版本、指纹、`migrate`）、`slot.ts`（单例槽位与槽位契约）、`keyed-slot.ts`、`address-source.ts`（一个文档地址的帧：变更、根替换、退役）、`persistence.ts`（槽位的存储侧：加载、查找、key、一次提交的写入）、`residency.ts`（带 key 的驻留者及其驱逐：Durable 的空闲结构，每个对象一个定时器）、`handles.ts`、`fence.ts`、`transaction.ts`、`line.ts`（同一时间一个持有者，按顺序）以及 `documents.ts`。

测试：`test/documents/`（每个源文件一个）。示例：`02-documents.ts`、`21-persisted-documents.ts`、`23-keyed-watches.ts`。
