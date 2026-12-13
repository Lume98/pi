# Chord Delta

Chord Delta 为有序副本生成不可变的 JSON 修订和精确的操作批次。从
`@earendil-works/chord/delta` 导入它。

不可变性是一份所有权契约。不会冻结任何东西，也不做防御性复制，
因此非法修改不会被检测到。它会静默地破坏状态。

```ts
import { applyImmutable, applyImmutableBatches, track } from "@earendil-works/chord/delta";

const initial = { output: "", entries: [] as { id: number }[] };
const tracker = track(initial); // `initial` is transferred: never mutate it again

const change = tracker.beginChange();
change.state.output += "done\n"; // the draft is mutable only while the change is open
change.state.entries.push({ id: 1 }); // placed values are cloned; the caller keeps its object
const prepared = change.prepare(); // draft handles are unusable from here on

// tracker.value, prepared.base, prepared.value, and prepared.ops (including paths
// and payloads) are immutable by contract.
tracker.adopt(prepared); // tracker.value === prepared.value

// Shares containers with prepared.base and the op payloads: never mutate it either.
const replica = applyImmutable(prepared.base, prepared.ops);
```

## 修改权

| 值 | 可以修改吗？ |
| --- | --- |
| 传给 `track()`、`prepareReplace()`、`replicatedState()` 或 `replace()` 的根 | 不可以。所有权已转移给 tracker。 |
| `change.state` 及从它读出的句柄 | 可以，但仅在该变更打开期间。在 `prepare()`、`abort()` 或另一次采纳之后，任何使用都会抛出异常。通过其元素已从草稿中移除的句柄进行的写入会被忽略。 |
| 赋给或插入草稿后的外部值 | 可以。草稿存储的是经过校验的克隆。 |
| `tracker.value`、`prepared.base`、保留的较旧修订 | 不可以。 |
| `prepared.value`、`prepared.ops`、op 元组、路径、排列、载荷 | 不可以。载荷可能与 `prepared.value` 的部分是同一批对象。 |
| `applyImmutable()` / `applyImmutableBatches()` 的输入和结果 | 不可以。结果与两个输入共享容器。 |
| 来自复制状态和 cell 的值（`value`、监听器值、进程内句柄） | 不可以。进程内消费者可能共享提供者的容器。 |
| 传给 `apply()` 的可变副本 | 只能通过 `apply()` 修改，且使用它独占的批次。在批次之间编辑它的代码会破坏收敛。 |
| 传给 `apply()` 的批次 | 已被消费。`apply()` 把载荷容器采纳进副本。为恰好一个副本使用一份分离的副本，之后绝不再触碰它。 |

## 重放批次

不可变重放是首选的进程内路径。一个批次可以分发给任意数量的不可变副本：

```ts
let replica = tracker.value; // shared with authority; never mutated
// For each adopted batch, in order:
replica = applyImmutable(replica, prepared.ops); // replica must equal prepared.base
```

当只需要一个有序积压的最终结果时，重放它的批次而不要拼接它们的操作。整个调用共享一个写时复制
作用域，因此不会暴露任何中间修订，也不存在可以安全保留的中间修订：

```ts
replica = applyImmutableBatches(
  replica,
  queuedFrames.map((frame) => frame.ops),
);
```

当每个中间修订都会被发布或保留时，使用分开的 `applyImmutable()` 调用。

可变重放需要为每个副本提供分离的起始根和每个批次的分离副本。绝不要把一个内存内批次
应用到两个可变副本：

```ts
import { apply } from "@earendil-works/chord/delta";

const detach = <T>(value: T): T => JSON.parse(JSON.stringify(value)) as T;

let replica = detach(tracker.value); // exclusively owned starting root
// For each adopted batch, in order:
replica = apply(replica, detach(prepared.ops)); // fresh copy for this replica only
// Only apply() may change `replica`; do not edit it in application code.
```

为每个副本解析单独序列化的消息也是一种有效的分离方式。
`decode()` 不复制载荷，因此把一个内存内的 `WireOp[]` 解码给两个
可变副本会让它们互相别名。

## 慢消费者

`PendingOps` 保存某个消费者尚未取走的批次（仍在运行的 watch 监听器、
窗口已满的链接），并在它们等待期间进行折叠，因此它交出的内容以更少的 op
重放出相同的值：

```ts
import { PendingOps } from "@earendil-works/chord/delta";

const pending = new PendingOps();
pending.push(prepared.ops); // for each adopted batch, while the consumer is busy
// When the consumer is ready again:
const batch = pending.take();
const ops = batch.kind === "ops" ? batch.ops : [["r", tracker.value]];
```

- 叶子 op（追加，或设置一个原始值）会折叠到其路径上最后一个待处理的叶子
  op 中：`a` + `a` 合并，`s` 替换 `s` 或 `a`，字符串 `s` 之后的 `a`
  会追加进它。`["a", ["text"], "he"]`、`["s", ["n"], 1]`、`["a", ["text"], "y"]`
  变成 `["a", ["text"], "hey"]`、`["s", ["n"], 1]`。
- 任何其他 op（`p`、`m`、`d`、`t`、对象或数组的 `s`）会终止向之前 op
  的折叠，因为它可能改变某条路径所指的内容；`r` 会丢弃它们。
- 折叠后待处理 op 超过 10,000 个时，只保留 `replace`：所有者把
  当前值作为 `[["r", value]]` 发送。
- 单个批次按收到时的原样交出；收到的批次和 op 元组永不被
  修改，因此同一个批次可以供给其他消费者。
- 它折叠 tracker、`diffRevisions()` 和 `appendText()` 的 op；它不
  校验也不规范化手写的 op。

## 该做与不该做

- 要构建全新的根再转移它；在摄取边界校验不可信的根。
- 要在修订之间保持结构共享，例如 `replace(ctx, { ...state.value, changed })`。
- 在把任何已发布的值交给可能修改它的代码之前，要克隆或序列化。
- 要用 `prepare()` 或 `abort()` 了结每个变更。
- 不要在转移的根中把同一个容器用在两处。
- 不要修改 tracker 拥有的、已发布的值，或从批次收到的任何内容。
- 不要让草稿句柄存活到其变更之后，也不要放入已了结的句柄。
- 不要从 op 的形状推断含义。只有结果值具有契约效力。

## 根与放置

完整根是被信任的。`track()` 和 `prepareReplace()` 以 O(1)
取得所有权，从不遍历树。根必须是无别名、无环的严格 JSON：稠密的
普通数组、具有可枚举自有数据属性的普通对象或 null 原型对象、
字符串、布尔值、有限数字和 `null`。违反这些要求的行为未定义。
例如，被两个键共享的容器可能使
`prepared.value` 与副本从 `prepared.ops` 计算出的结果不一致。

草稿中的放置会被复制，这次复制遍历同时完成校验。放置来自属性写入、索引写入、`push`、`unshift`、`splice`、`fill` 和
`copyWithin`。非严格值会在草稿改变之前抛出 `TypeError`；
例如 `push(valid, invalid)` 不会插入任何内容。被拒绝的值包括：
环、访问器（永不调用）、symbol 键、类实例、稀疏或
非普通数组、函数、bigint、`NaN`、无穷大和 `undefined`。
null 原型对象被接受并保留。放置一个草稿句柄会克隆
其当前内容。把一个值放在多个路径上会得到相互独立的
容器。

`undefined` 规则：

- `draft.obj.key = undefined` 会删除 `key`。
- `arr[i] = undefined`、`push(undefined)`、`unshift`、`splice` 以及用 `undefined` 的 `fill` 会抛出异常。
- 放置的对象或数组内部任何位置嵌套的 `undefined` 都会抛出异常。它不会像 `JSON.stringify` 那样被丢弃。

数组保持稠密。写入超过下一个索引以及删除元素都会抛出异常。
增大 `length` 会插入 `null`；缩小它会移除元素。

## 生命周期

`tracker.value` 是最近采纳的修订。`beginChange()` 在它之上打开一个覆盖
草稿，且从不修改它。草稿可以跨 `await` 保持打开。
未用 `prepare()` 或 `abort()` 而被丢弃的草稿会被其
tracker 引用，直到 tracker 下一次 `beginChange()` 或 `adopt()`。
`prepare()` 生成候选值和 op，不改变权威。
`adopt()` 检查该准备并交换根指针。

从一个修订可以打开或准备多个变更。采纳其中一个会使其他全部失效：打开的草稿
变得不可用，其 `prepare()` 抛出异常，已准备的竞争者被 `adopt()` 拒绝。
`adopt()` 还会拒绝外来的、已中止的和已被消费的准备。`prepare()` 之后调用
`Change.abort()` 或 `Prepared.abort()` 会阻止采纳。候选值仍可
读取。

空操作批次：

- 空的 `ops` 表示 `prepared.value === prepared.base`。被恢复为原值的写入以及深度相等的容器赋值通常规范化为空。
- 相等性忽略键顺序和原型。深度相等的赋值保留前一修订的顺序和原型，即使草稿显示的是新的。
- 结构性的数组编辑即使结果深度相等，也可能发出非空的精确批次。
- 采纳一个空操作仍会推进 `tracker.revision` 并使竞争者失效。复制状态不发布空操作。

`prepareReplace(value)` 是整根操作，不是 diff。如果 `value` 与当前根
深度相等，`ops` 为空并保留当前根
（比较可能遍历两棵树）。否则 `ops` 为 `[["r", value]]`，
`prepared.value === value`，因此副本会收到完整的根。

数组修改方法：`push`、`pop`、`shift`、`unshift`、`splice`、`reverse`、`sort`、
`fill` 和 `copyWithin`。持有的句柄会随重新索引跟随元素。

## 操作

路径由对象键和非负整数数组索引组成。

| 元组 | 含义 |
| --- | --- |
| `["r", value]` | 替换整个值。 |
| `["s", path, value]` | 设置对象属性或数组元素。 |
| `["d", path]` | 删除对象属性或移除数组元素。 |
| `["a", path, text]` | 向字符串追加。 |
| `["t", path, count]` | 从字符串前端移除 `count` 个 UTF-16 码元。 |
| `["p", path, index, remove, items]` | 对数组执行 splice。 |
| `["m", path, permutation]` | 重排数组：`new[i] = old[permutation[i]]`。 |

批次是精确的，但不是规范的。同一个变更可能使用不同的元组，
大型编辑集可能折叠为区域 splice、某个祖先的 `s` 或 `r`。

保留键：tracker 从不把 `__proto__`、`constructor` 或
`prototype` 作为路径段发出。在此类键处或其下的修改会折叠为对最近安全祖先的一次设置，或在根处折叠为 `r`。`apply()`、`applyImmutable()`、`applyImmutableBatches()` 和 `decoder()` 用 `UnsafePathError` 拒绝
这些段。
应用器把值写为自有数据属性，绝不通过原型 setter。应用器检查 op 形状和路径安全性，但不检查载荷的严格性。Chord 的
远程状态应用从 JSON 帧解码的批次，因此其载荷是严格
JSON；来自任何其他来源的批次请校验其载荷。

`encoder()` 把重复的路径驻留为 `WireOp` 元组；`decoder()` 校验
并还原 `Op` 元组。为每个有序状态流使用一对 encoder/decoder。
路径 ID 跨批次延续，`r` 会重置两个字典。解码或
应用出错后，丢弃 decoder 和副本，从后续的 `r` 恢复。

## 增长字符串：使用 `appendText`

陷阱：通过草稿向字符串追加，每次变更的代价是字符串的整个长度，而不是你所追加内容的长度。

```ts
const change = tracker.beginChange();
change.state.message.text += chunk;   // looks like O(chunk)
const prepared = change.prepare();     // emits ["a", ["message", "text"], chunk], but costs O(text.length)
```

草稿的代理只能看到最终的新字符串，永远看不到块，因此 `prepare()` 通过检查新字符串以旧字符串开头来还原这次追加。该检查会读取整个字符串，而且 V8 会先把用
`+=` 构建的字符串（rope）复制成一块平坦的数据。没有快速路径：在 Node 24 和 26 上测得，20,000 次变更各追加 40
个字符、最多到 800 KB，带检查约需 2.4 s，不带检查约需 1 ms。因此把 N 个块流入一个
字符串，总代价是 O(N x length)：二次方。

解决办法：把块直接交给 Delta。

```ts
import { appendText } from "@earendil-works/chord/delta";

appendText(change.state.message, "text", chunk);   // records ["a", path, chunk]: O(chunk), no compare, no copy
```

- `appendText(parent, key, text)` 接收父草稿和一个类型恰好为 `string` 的键（不是可选，也不是
  字符串字面量类型），因此编译器会拒绝 `appendText(block, "type", …)`。
- 一个变更中对同一个键的多次追加会变成一个 op。该变更中对同一键的普通赋值或删除会退回比较，普通写入之后的追加也是如此。
- 追加的文本会被复制成独立的字符串，因此 op 和新值都不会让更大的字符串保持存活。
- 在字符串通过追加跨多次变更增长的任何地方使用它（流式回答、工具输出、日志）。一次性的
  赋值用 `=` 即可。
- 派生（derive）无法使用它：`diffRevisions()` 比较的是它未写入的两个修订，因此产生增长字符串的派生每次投递都要付出 O(length) 的代价。

## 限制与陷阱

- 不冻结。修改任何不可变值都会静默地破坏状态。
- 通过草稿向字符串追加（`draft.text += chunk`）每次变更的代价是 O(字符串长度)；请使用 `appendText`
  （"增长字符串"一节）。
- 进程内共享：本地句柄、cell 订阅者和 `replicatedState` 订阅者都会收到提供者的容器。消费者的一次修改就会破坏权威并使远程副本分叉。
- 大型扁平数组内部的一次变更会为新修订复制该数组的指针存储。
- 放置校验在批量插入时耗费时间和内存。在一项对 100k 个三字段对象执行 unshift 的基准中，它增加了约 19 ms 和 20 MiB 的瞬时堆内存。
- 草稿读取经过代理。在一次测量中，20,000 次热的嵌套读取经过 tracker 约耗时 9 ms，而在原始对象上为 0.08 ms；可用 `node --expose-gc packages/chord/test/delta-traversal.bench.ts --quick` 比较。
- 把外部代理作为放置、会修改草稿的参数强制转换回调、非原始类型的数组索引以及非数字的比较结果都超出契约。会修改、prepare、abort 或 adopt 的排序比较器同样如此。行为未定义。
- 对象身份不会被复制。每条路径都是独立的值放置。
- 一个 tracker 就是一条修订序列。投递顺序和持久化属于外围协议。
