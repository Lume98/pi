# store

存储（slice 6a）：每个 host 一个，由应用通过后端打开（SQLite：`chord/sqlite/node`，Durable Objects 的存储），
持有该 host 的表、持久化文档和发件箱（outbox）；一个提交队列只把提交步骤串行化，把排在运行中步骤之后的提交
写入同一个后端事务（组提交，S18）；即时表迁移；导出与导入。

## 面向应用（`index.ts`）

```ts
import { defineTable, evolveTable, importStore, json, openStore, query, sqliteBackend } from "./index.ts";

const store = await openStore(sqliteBackend(await openNodeSqliteDatabase(path)), ctx, { outbox: true });
const host = createHost({ store, onError });          // one open host per store; the app closes the store after it

const EditsV1 = defineTable("edits", {
	version: 1,
	columns: { id: str(), path: str(), at: int(), done: bool({ default: false }), meta: opt(json(Meta, { version: 1 })) },
	key: ["id"],
	indexes: { by_path: ["path", "at"] },
});
const EditsV2 = evolveTable(EditsV1, (t) => t.add("dir", str({ default: "" })).rows((row) => ({ dir: dirname(row.path) })));

host.serve(History, (_, self) => {                     // a local type with empty params (P3)
	const edits = self.table(EditsV2);                 // created or migrated at activation
	const q = query(EditsV2).where((e) => prefix(e.path, "src/")).orderBy((e) => e.at, "desc");
	return {
		add: async (row, ctx) => self.tx(async (tx) => tx.put(edits, row), ctx),
		list: async ({ after }, ctx) => edits.page(q, 50, ctx, { after }),
	};
});

for await (const part of store.export(ctx)) write(part);              // or encodeJsonl(store.export(ctx))
const copy = await importStore(sqliteBackend(db), decodeJsonl(bytes), ctx);
```

- `openStore(backend, ctx, { outbox? })`：存储自身的 schema 迁移、一次 UTF-8 检查、metadata 只读取一次；
  `outbox` 打开发件箱（从当前 `lastSeq` 起）或关闭它；省略时保留已存储的设置。失败会关闭后端。
  `store.lastSeq`、`store.outbox`（`read(afterSeq, limit, ctx)` 从其下界读起，`trim(throughSeq, ctx)`）、
  `store.close(ctx)`（幂等；等待运行中的步骤；`ctx` 只结束调用方自己的等待）。
- `defineTable(name, { version, columns, key, indexes? })`：`str int num bool` 的扁平列、它们的 `opt(...)`、
  `json(schema, { version, migrate? })`（一个 JSON 单元格，访问时迁移）；默认值；key 列为非 `opt` 的
  `str`/`int`，索引列为非 `opt` 的 `str`/`int`/`bool`（`bool` 自 ERNDL-1317 起）。`evolveTable(prev, (t) => t…)`
  追加下一个版本：在可选的数据步骤（`rows(fn)` 或 `update({ where?, set })`）之前是 `rename`、`add`、`json`，
  之后是 `drop`、`index`、`dropIndex`。
- 查询：`query(Table).where((t) => cond).orderBy((t) => col, dir)`，配 `eq ne lt lte gt gte inArray isNull prefix
  and or not`（遵循 SQL 的 `NULL` 规则）；页为 `{ items, next? }`，游标不透明；`rows()` 以 100 为一页，或当
  其条件的列表绑定更多值时按这些值分页（每这么多行绑定一次该列表）；`count`。
- 实时查询：在所属对象的工厂中 `self.query(table, q, limit)`，一个最多 `limit` 行的可观察对象（watchable），
  在激活时运行，并在每个可能改变它的提交的提交步骤中再次运行（`live-query.ts`；`host/` 描述了规则）。不适用于
  每秒写入数百次、且有许多读取无法被任何提交排除的表。
- 列集合（column set，slice 14，`column-set.ts`）：`defineColumns(name, { columns, key, indexes? })` 命名一张表
  的列，其他插件可以读取；该表把 `...Set.columns` 展开进来，并声明 `exposes: Set`。查询随后可以测试
  `exists(Set, { setColumn: column }, (t) => cond)`（`existsNode` 以数据形式接收条件），或按 key 连接一行，
  `query(T).join(Set, (row) => ({ key: row.column }))`，这是由它自己的表驱动的内连接。表只在等于集合的 key 或
  声明的索引时才被匹配。`compile(Set, cond)` 以数据形式给出条件，`query(T).whereNode(Set, node)` 在接受前检查
  整个节点。
- 存储的读取（slice 14）：`store.reads`（`reads.ts`）按其使用的表为每个已注册的读取（`read.ts`；它保留什么：
  范围或计数的 `ranged.ts`，列表窗口的 `window.ts`）建立索引，无论谁拥有它，并保留列集合的绑定和尚未就绪的表。
  写入了表的事务暂存 `ReadRefresh`：在其提交步骤内，它从提交索引取出其写入可能涉及的读取（`read-index.ts`，
  slice 15 §3：条件用 `eq` 或
  `inArray` 固定自身列的读取按这些值归档，最多 32 种组合，并按它上次结果的 key 归档；带 key 的写入的候选是
  持有其 key 的读取、写入后该行匹配的桶所对应的读取（当某个桶固定了 key 之外的列时，在该步骤内按 key 读回），
  以及未建索引的读取：计数、没有等值条件或两次使用同一张表的读取、没有结果的读取；批量写入涉及它那张表的每个
  读取），运行跳过测试（`skip.ts`：`update` 赋值的列、读取保留的 key，然后一次带 key 的探查，即该读取自己的
  语句、限定于被写入行可配对的行），并重新运行其余的读取。`read-plan.ts` 针对绑定编译查询，检查每一列和每个
  匹配，并渲染语句；`open-query.ts` 在绑定变化时让查询保持编译状态，连同它的一个读取（一个范围、一个计数或
  一个列表窗口）；列表窗口（`window.ts`：其进度、运行与跟随；`window-rows.ts`：其按顺序、key 与配对保存的行，
  由拼接（splices）改变，D61）跟随提交时依据的是它写入的行，而不是跳过测试；`page.ts` 用游标读取一页（表句柄的
  `page` 和一个命名查询的）。计数器：`chord.query.runs`、`chord.query.probes`、`chord.query.skips`、
  `chord.query.rows`。
- 缓存表（ERNDL-1354）：在所属者的工厂中 `self.cache(table, { columns?, indexes?, ordered? })` 把表的行保留在
  内存中（`cache.ts`），按在行自身缓存列上声明的索引归档（形式来自契约：`byEq(...columns, { where? })`、
  `byPrefix(column, { eq?, where? })`：在每个以 `/` 结尾的前缀下，包含它自身的值，限定在相等的 `eq` 值之内；
  `cache-index.ts`）以及有序索引（`{ by: byEq(...), order, direction? }`，`cache-ordered.ts`），各自镜像一个表
  索引（没有则被拒绝）；读取是同步的（`get`、`index(n).get(...)`、`ordered(n).rows(...)`、`size`、`rows()`：
  所有行，ERNDL-1395）。它按 key 顺序加载所有行，每条语句 1,000 行，在提交队列的一个轮次内完成（其尝试的结束
  会中止它；有序条目只排序一次），然后加入 `store.caches`（`caches.ts`）。提交的步骤无需协助即可让它保持最新
  （`cache-step.ts`）：带 key 的写入声明其 key，批量写入先选取其条件的 key，然后在写入之后读回已改变 key 的
  最终行，每张表一条语句、把 key 绑定为一个 JSON 数组（`TableSql.getManyColumns`）；这些变化是该步骤在其所属组
  overlay 中的部分（`cache-overlay.ts`），并在 `COMMIT` 之后被采纳，逐提交进行，在提交的批次内（路由未变的行
  就地替换），随后变更流（`subscribe`，在所属者的 `CachedTable` 上公开；抛错的监听器会被移除并上报）通知它们，
  接着每个所属者的提交流（`cache-commit.ts`、`self.subscribeCommit`、ERNDL-1389）带着它所有已改变的缓存一次
  通知其监听器。key、索引和 `intern` 的列中的文本值在所属者的 `interner.ts` 中被驻留（interned）。
  使用 `map`（ERNDL-1380）时，缓存持有所属者对每一行的记录（`TableCache.recordOf`：已解码、已映射，其 key、
  索引和 intern 字段与存储值核对过）；某一行的索引条目是 `OneRow`，从其第二行起是 `Map`（`cache-index.ts`）。
  使用 `where`（ERNDL-1390）时只保留存储其值的行（`TableCache.holds`，在解码之前判断）：通过其列的表索引再通过
  key 的其余列加载，读回的行若在其外则视为不存在（离开它的行是删除，进入它的行是插入），批量写入若未赋值它的
  任何列则只选取被保留的行（`heldTerms`，写作 `+"c" = ?`）。
  步骤检查（`tx.check((read) => …)`，同步，`cache-check.ts`）在该步骤中最先运行，通过 overlay 读取缓存
  （`CacheView`，其 `rows()` 先是组未改变的已采纳行，再是组内的行）；抛出即拒绝提交。计数器：
  `chord.cache.loaded`、`.read_back`、`.splices`、`.bytes_moved`。
- `self.tx` 中的写入：`put`（upsert）、`update(key, set)`、`delete(key)`、`updateWhere(where, set)`、
  `deleteWhere(where)`；`set` 是值或表达式（`add sub max min concat replacePrefix coalesce when`）；key 列永不
  改变。`tx.get` 能看到事务自身对单个 key 的写入，批量写入之后则不能（W10）。
- 文本按码点以 UTF-8 比较（`compareText`）；拒绝 NUL，孤立的代理项（lone surrogates）会被替换。
- `store.export(ctx)` 从其第一次 `next()` 起到它结束、被关闭或 `ctx` 中止期间持有提交队列；各部分：manifest、
  每张表的 `table` 写入、`put` 与 `index` 写入、实时文档、`end`。`importStore` 检查每一部分（一个信任边界），
  并在一个后端事务中应用归档；JSONL 经 `encodeJsonl` 与 `decodeJsonl`。

## 面向适配器（`../index.ts`，标记为 internal）

Durable 的 `StoreStorage` 把其记录保存在存储中：`StoreOwnerTables` 声明并准备一个所属者的表（被认领，
`"<owner>:<table>"`），`OwnerTable` 在暂存时编码行，在一个步骤中写入它们（`put`，带一个步骤时间戳列），并通过
只编译一次的查询读取它们（`prepare`、`prepareFirst`、`prepareGet`、`reader`）；文档引擎的写入
（`insertDocument`、`writeContent`、`retireRecord`）以及在某个点的读取（`findDocument`、`loadContent`、
`listDocumentEntries`、……）；`store.commitSeries` 在一个后端事务中存储多个提交，每个各有一个 seq，每个提交的
检查（抛出即拒绝它并结束该系列，之前的提交已存储）在其写入之前；`store.batch` 是所附属 host 的批次，适配器
在其中发布其提交；`store.mintId()` 与 `store.ids` 是唯一的分配器（D3）；`store.claims` 持有可能冲突的东西；
`store.readTransaction` 在一个状态上读取多个查询。步骤自身的错误是一次拒绝（提交以该错误 reject，存储继续）；
`refusalOf` 为 Chord 的所属者对其分类。`applyBatch(store, commits, ctx)` 重放发件箱提交（同步层的入口）：
在调用时及其轮次时，若某个所属者持有认领，或存储已分叉，则被拒绝，且在它应用期间不取得任何认领。

## 面向 Chord 的层

`ChordStore`（`store.ts`：`commit(staged, fence, ctx)`、`read(fn, ctx)`（按 Durable 的 `GuardedStorage` 加以
防护）、用于导出的 `take()`、`settled()`（调用之前排队的每个提交都已落定：workers 组件在发布 worker 的退出
之前等待它）、catalog），提交的 `Step` 与 `StagedWrite` 及其 `WriteOrder`（`step.ts`），文档引擎
（`engine.ts`），catalog（`catalog.ts`），写入词汇（`writes.ts`、`table-writes.ts`），行与列（`rows.ts`、
`columns.ts`、`json-column.ts`），编译后的 where/set 词汇（`expression.ts`）及其 JS 求值器（`evaluate.ts`），
SQL（`sql.ts`），表句柄与事务的表变更（`table-handle.ts`、`table-changes.ts`），实时查询及其在提交步骤中的
重跑（`live-query.ts`），表历史与迁移（`table.ts`、`table-evolve.ts`、`table-history.ts`、
`table-migration.ts`），发件箱（`outbox.ts`），归档（`archive.ts`、`export.ts`、`import.ts`、`applier.ts`、
`jsonl.ts`），存储的 SQL schema（`schema.ts`）与后端（`backend.ts`）。

测试：`test/store/`（每个源文件一个文件；`cache-world.ts` 是缓存表的世界与对照 oracle，`cache.worker.ts` 是
`rows()` 的分配计数）；基准测试在 `test/bench/store.ts`、`test/bench/live-query.ts` 和 `test/bench/cache.ts`
（结果在 `docs/benchmarks.md`）。示例：`20-tables.ts`、`22-migrations.ts`、`25-export-import.ts`、
`90-cached-tables.ts`、`91-cache-records.ts`、`93-commit-changes.ts`、`94-archived-rows.ts`、
`95-cache-rows.ts`。
