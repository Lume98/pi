# state

Watchable（JSON 和原生）、派生、可写值以及批处理：值如何变化、如何互相计算，以及如何到达各自的 watch。

## 应用层（`index.ts`）

```ts
import { constant, mapShared } from "./index.ts";

const title = mapShared((note: Note) => note.text.slice(0, 20)); // called once per new note object
const titles = self.derive([notes], ([n]) => title(n.list));
const info = constant({ dataDir: "/data" }); // a watchable that never changes
const watch = await titles.watch(ctx);
watch.start(async (call, ctx) => {
	if (call.kind === "failed") return showError(call.error); // the watch stays open
	render(call.value);
});
```

- `Watchable<T>`（来自 `src/watch.ts`）：`value` 和 `watch(ctx)`，后者返回 Chord 的 `WatchHandle`：获取时的值，然后每个改变了它的批处理调用一次 `(call, ctx)`，按顺序，前提是监听方跟得上；它忙时到达的批处理会折叠进下一次调用（最新的值，以及自上次调用以来的操作，由 Delta 的 `PendingOps` 折叠）。一次调用是 `{ kind: "value", value, ops, retired }` 或 `{ kind: "failed", error }`（源此刻无法计算其值：watch 保持打开，`watch.value` 保留最后的值，下一个值以 `[["r", value]]` 到达）。值都是 JSON。watch 只会永久结束（其所有者结束、`stop()`、上下文中止、监听器抛出异常）。
- `constant(value)`：一个永不变化的 watchable；可作为状态成员或派生源。
- 原生源（`NativeWatchable<T>`，W4）：按身份比较的进程内值，从不使用操作（ops），从不是状态成员（返回它的工厂会以 `broken` 失败，Q14）：`self.writable(initial)`、注册表的组合值（`self.registry`，`registries/`）以及 `ref.state`。它们是派生源（`self.derive([writable, doc], …)` 接受两种类型；结果是 JSON）和 `on` 源。watch 在每次改变该值的批处理中收到一次调用，每个新值按顺序；一次失败（某个注册表的 `compose` 抛出）在每段失败期间是一次 `failed` 调用，watch 保持打开。`observe(observer, ctx)` 挂接一个同步观察者（Durable 的形态：在批处理内调用 `advance(call, ctx)`，只做记录；`end(end)`），这也算作在 watch。`ref.state` 把每个状态都交给它的 watch，而不是每个批处理一个。
- `Writable<T>`（`self.writable(initial)`）：`set(value)`；相同的值（按身份）不通知任何人，只花一次比较；在批处理内它在该批处理中被标记，在批处理外它自己打开一个；在派生计算或 `compose` 内它抛出 `invalid/reentrant`。它属于其 attempt：attempt 结束后 `set` 抛出 `released`，它的 watch 以 `ended` 结束，其值仍可读取。
- `mapShared(f)`：映射一个数组，每个对象元素（按身份）调用一次 `f`，只要元素还是同一个对象就复用其结果，因此对列表的派生会保持未变化部分完全相同，其差异计算也更廉价。

规则：

- `self.derive(sources, compute)`：派生没有名字；错误用暴露它的成员名来命名它，或用它的位置（`derive #2`）。其 `compute` 是同步且纯的；它只读取自己声明的源。抛出的派生只让自身和基于它的派生失败：对它们的读取会抛出，它们的 watch 在每段失败期间收到一次 `failed` 调用（再次抛出的重算不报告），并保持打开，其所有者每段失败期间报告一次 `derive_failed`（在它的 attempt 激活期间不报告：`activation_failed` 覆盖该情况）。它在之后源的每次变化（以及它读取的成员重新绑定）时重算，并在算出值后立即恢复：其 watch 以 `[["r", value]]` 收到该值，若某源文档在这段失败期间被退役则带 `retired`。
- 在失败的源上打开的 watch 从它最后的好值开始，并把失败作为第一次调用，之后是恢复；从未有过值的源（自其绑定起就失败的远程成员）会以它的错误拒绝 `watch`。在失败的源上的 `on` 例程等待它的下一个好值；排在其忙碌调用之后的值，若随后发生失败则被丢弃。
- 未被 watch 的派生只在被读取时计算。读取一次 `.value` 不会让它被 watch。
- 在提交的收养（adoptions）内以及任何派生计算中，`self.tx`、`watch`、`release`、`get`、`load` 和 `close` 抛出 `invalid/reentrant`。原始的 `constant(...)` 不属于任何宿主，因此它自己的 `watch` 不做检查；通过引用访问时会检查。
- 抛出的帧投递（某个派生的值不是 JSON）以 `delivery_failed` 报告给 `onError`；该提交的其他帧仍会投递。抛出的 watch 监听器以 `listener_error` 报告。

## Chord 的各层（`internal.ts`）

- `Batch`，每个宿主一个，报告 `BatchError`（`listener_error`、`delivery_failed`；watch 收到 `reportListener`）：`commit(adopt, ctx)` 运行一个提交的收养，然后为它们改变的每个被 watch 的源投递一帧，然后运行在此期间用 `flushing(flush)` 列出的刷新（一个 link 每个批处理发送一条状态消息，W1）；`within(adopt, ctx)` 把变更收养进当前运行的提交，或作为它自己的提交，或在某提交的刷新正在发送时作为下一个提交（presence 与 keep-alive 计数：发送期间发现的离开会落入那里）；`run(work)` 设置重入标志（可嵌套）；`compute(work)` 还标记一次纯计算（派生、`compose`），其中 `assertNotComputing(operation)` 拒绝变更；`assertOutside(operation)`；`count(counter)` 在宿主的指标上统计派生和注册表工作（`chord.derive.computes`、`chord.derive.diffs`、`chord.registry.composes`、`chord.registry.adapts`）。`changed(source)` 接受任何 `Delivered`（JSON 或原生源）。
- `Source`：宿主上一个变化的值（单例文档、派生、副本），带它的 watch、订阅者和依赖者（`Dependent`：派生，以及把变化传给自己成员的成员源；保存在 `Dependents` 中，没有集合时它持有零个或一个，并像集合迭代那样告知对象：`add`、`delete`、`clear`、`size`、`invalidate()`、`sourceRetired(visited)`）。子类在提交改变它们时调用 `changed()`，并实现 `deliver(ctx)`（`publish` 一个值，`failWatches` 一个可恢复的失败，`endWatches` 永久结束）。`openWatch(ctx)` 是不带 Promise 的 `watch`。`subscribe(subscriber)`：一个 `Subscriber`（对一个 link 的持有、一个成员源）采用 watch 自己的 sink 形态，在每个改变该源的批处理内同步调用 `advance(call, ctx)`（值调用或失败调用），并在源结束时调用 `end(end)`；订阅者算作在 watch，因此它跟随的派生会在该批处理中重算。
- `Derive`：用其原始源声明；`attach(resolve, report)` 在激活时解析它们（并丢弃原始列表；`report` 收到它计算的一次失败，每段失败一次），`detach(error)` 在其对象结束时（之后的读取永久抛出 `error`），`invalidate()` 来自它的源（失败的派生也一样：它在下次读取时重算）。
- `FirstOutcomes`：对源首次结果的一次性等待（一个持有者只有在成员有值或失败后才水合：§27 的承诺成员、一个 hold 声明的跟随集合）。`has(source)` 回答源是否已有结果，若没有则成为它的依赖者（只带标志，不跟随任何东西）；被等待源的首次变化结束所有等待，并在批处理之后通知所有者一次，由所有者再次询问；`drop(source)` 停止等待一个已消失的源（其实例已分离），不通知任何东西；`end()` 停止等待且不通知。`MemberDemand`（`host/`）和远程对象的引用（`remote/`）使用它。
- `followValue(source, apply, ctx)`：应用 `source` 的一个 watch 获取的值，然后应用之后每个值（`failed` 调用不应用任何东西），直到 `ctx` 中止；监听器在第一次 `apply` 之前启动，该次调用可能停止跟随者；抛出异常的第一次 `apply` 会停止 watch 并以该错误拒绝。用于活动语言和主题的跟随者（`surfaces/`）。
- `Constant`：`constant()` 背后的类。`DeriveSource` 是 Chord 所跟随的 JSON watchable（一个状态成员）：一个 `Source` 或一个 `Constant`；`DeriveInput` 是派生所读取的内容：这些以及 `NativeSource`。
- `NativeSource`：原生源的基类，派生和注册表表所读取的内容：`dependents`、`start()`（`NativeStart`：一个值，或一个失败及其最后的好值）、`changed()`（在批处理内：标记依赖者）和 `end()`（丢弃它们和批处理）。`FollowedSource` 通过批处理添加跟随者：`openWatch`、`observe`（其中止监听器在结束时移除）、`subscribe(observer)`（Chord 自己的跟随者，也可以没有值：`retryOn`）、`deliver(ctx)`（当它的跟随者还有另一个值时的那个新值，每段失败一次失败；一旦无人跟随则不保留任何东西）。`WritableSource` 是可写值，其所有者（`WritableOwner`）是 attempt 的上下文和封条检查，在 attempt 结束时释放；`ref.state`（`host/`）是一个普通的 `NativeSource`，把每个状态交给各自的 watch。
