# contracts

Chord 对象类型的声明：对象的 state 和方法是什么样子，逐版本而言。

## 面向应用（`index.ts`）

```ts
import { arr, evolve, hostKind, type Implementation, method, obj, remote, str, tickMapping } from "./index.ts";

export const Session = hostKind("session", { id: str() });   // a kind of addressable host, params like a contract's
const Note = obj({ text: str() });
export const NotesV1 = remote("notes", {
	version: 1,
	params: { session: str() },
	hostAddress: ({ session }) => Session({ id: session }),   // where an object lives; not in the fingerprint
	state: { notes: arr(Note) },
	methods: { add: method(Note, str()), clear: method() },
	ticks: {
		write: { label: messages.message("tickWrite"), gives: ["add", "clear"] },   // only for callers granted it
		export: { label: messages.message("tickExport") },                         // a right that is no member
	},
});
export const Notes = evolve(NotesV1, (e) => e.args("add", obj({ text: str(), tag: str() })).renameTick("write", "edit"));
type NotesProvider = Implementation<typeof Notes>; // { notes, add(args, context), clear(context) }
tickMapping(Notes, 1); // Map { export => ["export"], write => ["edit"] }
```

- `remote(name, { version, params, hostAddress, state, methods, events, ticks })`（切片 15，D149）：对每个调用方都是同一种形状，包含
  `state`（schema）、`methods`（`method(args?, result?)`；省略的一侧为 `null`，参数为 `null` 的方法省略参数：`clear(context)`）、
  `events`（对象发出的 JSON 值的 schema，决策"事件：即发即弃的成员"）和 `ticks`（`ticks.ts`），即准入可以授予的内容：每项
  `{ label?, gives? }`，`gives` 指明成员和其他 tick（按它们做类型检查；未知、被给出两次或通过 tick 到达自身时在声明处拒绝），
  `label` 是一条作为数据的消息（`MessageData`，`message.ts`；可选；声明拒绝其他值 `isMessageData`，但不检查目录：
  `messages.message(key)` 按其类型检查），由访问 UI 渲染。某个 tick 给出的成员（已给出，或可授予）只有在一个被授予的 tick
  通过闭包给出它时才对该调用方存在；没有 `gives` 的 tick 是它自身的一项权利。`TickName<C>` 是契约 tick 的联合，
  `GrantedName<C>` 是其 tick 及它们给出的成员的联合。`local(name, { version, params, members })`：一个扁平映射，其中 schema 是
  state，`method(...)` 是方法，`keyed(schema)` 是键控成员，`event(schema)` 是事件成员，`queries(...)` 是命名查询，
  `ordered(Row, { key, order?, direction? })` 是有序成员（`ordered.ts`，ERNDL-1317：行处于全序中，先按 order，再按不在其中的
  键字段，只有一个方向；字符串按码元，`false` 在 `true` 之前；为提供者提供 `compare(a, b)`；有自己的指纹
  节点；由 `evolve` 原样承继，编辑见 [ERNDL-1318 Chord：evolve 和 accepts 对 ordered 与 queries
  成员的编辑](https://linear.app/earendil/issue/ERNDL-1318)），以及 `cached(cachedFacts({ name: { row, key,
  indexes?, ordered? } }))` 是 `cached` 成员（`cached.ts`，ERNDL-1354：所有者按名称的缓存，每个按其行的
  schema、键和读取者可读的索引形式，`byEq` 和 `byPrefix` 来自 `cache-forms.ts`，与 `self.cache` 规范采用
  相同的形式；有自己的指纹节点且含这些形式；由 `evolve` 原样承继）；没有 tick。
- `admission: obj(...)`（仅 remote，可选；切片 14）：该类型的准入除 `granted` 之外交给其工厂的、关于调用方的 JSON 数据
  （`AdmittedOf<C>`：该数据以及 `granted`，一个集合；`AllowedOf<C>` 是 `allow` 接收的内容，其中 `granted` 是一个列表；
  仅 JSON，没有 `bytes()`，没有 `granted` 字段）。永不参与指纹，也永不校验；它有自己的
  指纹（`contractData(contract).admission`），重载的暂存会比较它。`evolve` 的
  `admission(schema)` 会替换它，作为某个版本的最后一次编辑。
- `hostAddress(params) => Address`（仅 remote，必需；没有它是声明错误）：为这些 params 服务该对象的宿主的
  地址（`host/` 的路由表）。调用方计算它并随其持有一起发送，因此中继只按地址
  路由。它不属于规范形式或指纹，`evolve` 会承继它。
- `hostKind(name, params?)`：一种可寻址宿主（`Server = hostKind("server")`、`Session = hostKind("session",
  { id: str() })`）；`params` 遵循下面的 params 策略。调用它生成一个 `Address { kind, params, key }`，其
  键像身份键一样构建（`session|S1`）；两个地址在其键相同时相等。params 在地址被路由或服务时检查
  （`invalid/host_address`），而不是在生成时。应用代码中不要出现宿主名字符串。
- Schema 辅助函数：`str`、`num`、`int`、`bool`、`nul`、`lit`、`oneOf`、`union`、`obj`、`arr`、`map`、`opt`、`bytes`、
  `unknown`、`Schema` 和 `Static`，基于 `@earendil-works/pi-schema` 的构建器：按其接受的值类型化的普通 JSON Schema。
  它们保持契约在计算指纹时所用的形状：`lit` 携带其 JSON `type`，`oneOf(...)` 是 `lit` 的
  联合，`map` 是一个模式属性（`^.*$`），`obj` 是封闭的。`opt(...)` 把对象字段（或表
  列）标记为可选，在其他地方不是 schema。下面词汇表中的任何其他 JSON Schema 对象也可用；
  不可枚举的键（TypeBox schema 的元数据）会被拒绝。`format` 是注解：它属于规范形式
  和指纹，但不检查任何格式。
- 品牌（Brand，ERNDL-1537）：`Brand<B, N>` 以及 `str<T>()`、`int<T>()`、`num<T>()`（`StringSchema<T>`、`IntegerSchema<T>`、
  `NumberSchema<T>`）：普通 schema，类型为 `T`，可以是任何 string 或 number 子类型（`str<WorkspaceId>()`，
  外部品牌如 Durable 的 `int<EntryId>()`；字面量联合是作者的承诺，不是检查）；JSON、检查和
  指纹相同。
  名称会叠加，因此 `WorkspaceId & Brand<string, "session">` 是一个子品牌。仅限类型：应用在一个地方
  用一次类型转换来制造品牌值。示例 101。
- `evolve(previous, (e) => e...)`：通过结构化编辑得到下一个版本（`state`、`addState`、`removeState`、`args`、
  `result`、`method`、`addMethod`、`removeMethod`、`keyed`、`addKeyed`、`removeKeyed`、`event`、`addEvent`、
  `removeEvent`；两种 kind 相同；被移除的成员会离开每个 tick 的 `gives`），remote 契约还有 tick
  编辑 `addTick`、`removeTick`、`renameTick`、`changeTick`、`splitTick`（D149、D153），这些编辑按顺序
  组合；它必须返回传给它的 editor。成员是否由某个 tick 给出，永不因演进而改变，即使经过
  移除和重新添加（一个新的历史基线）；把它移到另一个 tick 也不改变这一点。
- `tickMapping(contract, fromVersion)`：较旧版本的每个 tick 映射到它变成的当前 tick（它自己、
  它的新名称、一次拆分的目标，被移除后则没有）；它没有的名称在当时不是 tick；历史中缺少的版本为
  `undefined`。在声明时按历史组合。`ticksOf(contract)`：当前版本的 tick，已排序，每项
  `{ name, label, gives }`。
- `memberNames(contract)`：契约当前版本的 state 成员、方法和事件成员的名称，
  包括被给出的成员，按声明顺序（`{ state, methods, events }`；不含 local 契约的键控和
  `queries` 成员）：用于应用从存储的引用填充视图实现的辅助函数。
- 类型：`Contract`、`Implementation<C, X>`（工厂返回的内容：对 `local`，每个 state 成员一个 `Watchable`，每个事件成员
  一个 `EventMember`（自有的 `EventSource` 或引用的成员），每个方法一个函数，
  `(args, context)`，无参数时为 `(context)`；对 `remote`，每个成员，被给出的 state 和事件成员为
  构建器 `() => …`；`X` 是方法拿到的上下文类型）、`ParamsOf<C>`、`AcceptsTable<C>`（提供者服务的较旧版本及其映射）、
  `HostKind`、`Address<K>`、`KindShape` 和 `ParamsOfKind<K>`；事件方面有 `EventMember<T>`（`on(listener, ctx)`，引用
  暴露的内容）、`EventSource<T>`（增加 `emit`，`self.events<T>()` 返回的内容）、`EventSubscription`（`stop`）和
  `EventDeclaration`（local 标记的类型）。
- 契约的推断类型所包含的类型全部导出，因此为其契约生成声明的包通过这个入口点
  命名它们：schema 类型（`StringSchema`、…、`oneOf(...)` 的 `LiteralsSchema`）、
  标记的类型（`Method`、`KeyedMember`、`QueriesMember`、`EventDeclaration`）、tick 的类型（`TickDeclaration`、`TicksOf`）以及 `HostKeyed`（带宿主
  kind 的键控成员）。

规则：

- 声明只检查一次，失败时抛出指出路径的 `Error`（`notes.methods.add.args`）。契约
  保留其 schema 自己的副本：声明之后修改 schema 对象不会改变任何东西。
- 在整个历史中，成员名只有一种 kind（state、keyed、method 或 event）；在整个历史中，一个名称要么是成员要么是 tick，
  绝不同时是两者（`kinds` 映射也会记录 `"tick"`）。事件 schema 仅限 JSON（没有
  `bytes()` 叶子：在声明处拒绝）。`ticks` 在 local 契约中是未知键。
- `then`、`release`、`granted`、`state` 和 `retry` 被拒绝作为成员名和 tick 名：引用拥有它们（`then`
  会让被 await 的引用成为 thenable）。
- `$bytes` 只在参数或结果 schema 含 `bytes()` 叶子的方法值中保留：在那里它
  标记链接上的一个字节段（一个自有键 `$bytes` 在跨越这样的链接时会以 `invalid/args` 失败）；其他任何地方它都是
  普通数据。
- 方法参数内的每个对象都是封闭的（`additionalProperties: false`）；`obj()` 总是封闭的，记录
  （`map()`）允许。
- Params 是必需的 `str()`、`int()`、`bool()` 或字符串的 `oneOf(...)`。Params 以及成员是否由
  某个 tick 给出，永不因演进而改变：改变它们是新的历史基线，即一个没有接受任何旧版本的新声明。
  tick 编辑在 `AcceptsTable` 中无需映射。
- `AcceptsTable` 中的映射是直接的（旧版本到当前版本）；添加版本时，更新每个被接受
  版本的映射。被接受版本之后的每次编辑都需要一个映射，即使是空操作编辑。改变的事件
  成员把每个当前值映射回去（`events`，按成员扁平，如 `state`）
  或拒绝该版本的绑定（`"refuse"`）；被移除或新增的成员不需要映射（较旧的消费者收不到
  被移除成员的任何值）。
- 被移除的方法（或被改变的方法）可以由一个替代品 `{ call }` 服务：`call(args, context, current)` 拿到
  旧版本的参数并返回其结果，用于被授予旧方法的调用方（被移除的方法若某个 tick 曾给出：
  通过调用方版本中给出它的 tick）；`current` 是对象当前的方法和 state 成员，按其工厂为该调用方返回的样子
  （`current.run(args, context)`、`current.notes.value`），按当前版本类型化，某个 tick 给出的成员是可选的（仅在被授予时
  存在），其方法接收替代品自己的
  `context`（`call` 在它上面是泛型的：要传下去）。它的调用是提供者自己的代码：没有自己的准入、参数检查
  或计数。
- 契约带有品牌：展开或手工构建的副本在任何地方都会被拒绝。

## 面向 Chord 的各层（`internal.ts`）

- `checkAccepts(contract, accepts)`：校验 accepts 表而不调用映射；返回被接受的
  版本（版本和指纹）。
- `contractData(contract)`：句柄背后的 Chord 拥有的数据（其 `hostAddress`、其各版本及其
  `MembersData`、tick（`TickData`：label、gives、闭包以及闭包给出的成员；`tickNames`：
  准入的索引）、`grantable`（tick 给出的成员）、`grants`（tick 和被给出的成员，已排序：wire 的
  索引）、其 `tickStep`（前一版本的 tick 映射到它自己的，当它改变了某个 tick 名时）、`MethodData`
  和 schema 快照、其 `ParamsData`，以及 `given`：历史发布时是否有某个 tick 给出每个成员）。
  `images.ts`：`imagesAt(data, index)`，把较旧版本的 tick 映射到当前的，在首次使用时组合并按历史
  保留。类型级辅助：`ShapeOf`、`CurrentMembers`、`CurrentTicks`、
  `GivenIn`、`ContractShape`、`Params` 和 `Method`。
- `currentVersion(contract)`、`currentMembers(contract)`、`versionAt(contract, version)`；`grantedMembers(version,
  granted)`：一个被授予 `granted` 的绑定所拥有的成员（按版本和授予共享，按版本一个 `WeakMap`）；
  `grantedAt(contract, version, granted)`：当当前版本授予了 `granted` 时，较旧 `version` 的绑定所拥有的名称（其 tick 通过
  `imagesAt` 读回，每个 tick 仅当它在其中给出的每个成员都被授予时才成立；其被给出的成员按名称；此后通过
  给出它的那些 tick 被移除的被给出成员；`granted` 本身在当前版本；每个版本和授予一个集合，弱保留）；
  `grantIndexes(contract, version, granted)`：该集合的 wire
  索引；`NO_GRANTS`；`takesNoArgs(method)`：其参数 schema 是否为 `null`，因此引用和实现省略参数；
  `MembersImplementation` 是一个形状的成员构成的类型；`memberOrder`（state 成员、方法和事件成员，各自排序）：wire 的索引
  指向的名称。
- 方法的 `args.bytes` 和 `result.bytes`：schema 是否有 `bytes()` 叶子，在声明时确定一次
  （链接随后以字节段编码该方法的值）。
- `kindParams(kind)`：已声明宿主 kind 的 `ParamsData`（路由用它检查地址）。
- `isMessageData(value)`：插件代码是否把消息作为数据交出（tick 的 label、拒绝的消息）。
- `NORMAL_FORM_VERSION`：改变规范形式会改变它和指纹；这是一次链接协议变更。
  指纹是可移植的哈希，不是安全边界。每个成员是其 kind 的一个节点（`{ state }`、`{ args,
  result }`、`{ keyed }`、`{ event }`）：没有键控或事件成员的契约保持其指纹。remote
  契约的 tick 是其成员旁边的 `ticks: [{ name, gives }]`（`ticksNormal`），不含 label。
- L1 中没有任何东西被冻结：Chord 拥有的数据按约定不可变。
