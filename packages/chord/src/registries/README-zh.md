# registries

注册表（设计 §17，切片 8）：插件之间的扩展点。定义插件共享一个 token，并用 `compose` 提供它；各 facet 和宿主生命周期对象作出贡献；读取方跟随组合后的值。

## 应用层（`index.ts`）

```ts
import { defineRegistry, keyedEntries } from "./index.ts";

// Shared by every plugin, as a contract: identity and types only.
export const Http = defineRegistry<HttpContribution, Router>("chord.http", { version: 2 });

defineFacet((host, self) => {
	host.serve(Http, {                                                      // the defining plugin: the one provider
		compose: (table, { report }) => routerOf(keyedEntries(table, (c) => c.routes, report)),
		accepts: { 1: { contribution: (old: HttpV1) => upgrade(old), value: (router) => routerV1(router) } },
	});
	self.contribute(Http, { routes: { "GET /notes": exportNotes } });       // while this plugin is loaded
});
host.serve(Mcp, (_, self) => {                                            // local, empty params: may contribute (R21)
	const ext = self.writable(mcpExtension([]));
	self.contribute(Extensions, ext);                                       // from live until it fails, ends or restarts
	self.retryOn(self.registry(Models));                                    // a new model wakes it while failed (rare changes)
	return {};
});
host.serve(Server, (_, self) => {
	const router = self.registry(Http);                                     // a dependency; `.value` at use
	return { request: async (req, ctx) => router.value.route(req, ctx) };
});
```

- `defineRegistry<C, V>(name, { version })`：一个 token。`name` 遵循类型名的规则（`[a-z0-9@/._-]`），`version` 是该插件所针对构建的版本。`C` 是贡献者给出的内容，`V` 是读取方得到的内容。
- 在定义插件的 facet 中调用 `host.serve(R, { compose, accepts? })`（`host/`）。`compose(table, { report })` 是纯且同步的，并且总是返回一个值（内置的兜底值）；`report({ message, plugins })` 报告它解决的一次冲突，作为 `registry_conflict`，每段冲突一次（上次良好组合已报告过的冲突不再报告）。它在 `load` 的各 setup 末尾运行（每个被 serve 的注册表一次，空表也算），之后按需运行：表的变化会标记它，它在被读取时组合；或者当有人 watch、observe 或等待它时，在改变该表的批处理中组合（在该提交的收养之后）；未变化的表（每个条目都相同）不组合任何东西。抛出的 `compose` 是所有者自己的 bug：每段失败报告一次 `registry_failed`，watch 收到一次 `failed` 调用，只要其组合所基于的每个贡献仍在表中，`.value` 就保留上次良好的组合（在此之前，或其中之一离开之后，它抛出该错误：失败或结束的贡献者可能已关闭其条目所持有的原生对象；决策 5，切片 7a）；下一次良好组合是一次值调用，即使其值相同。
- 表（`RegistryTable<C>`）：每个存活的贡献者一个 `RegistryEntry { plugin, type?, version, value }`，先按插件名、再按 type 排序（facet 的条目在前）：绝不用加载顺序。旧版本的贡献用 `accepts[version].contribution` 按每个贡献值适配一次；更新的版本，或没有适配器的旧版本，会被排除，并报告一次 `contribution_refused`。Chord 的 watchable 贡献（可写值、派生、文档、引用成员、另一个注册表的值）会被跟随：它的变化标记表；失败或结束的贡献（某个注册表的 `compose` 抛出也一样，尽管其读取方保留它上次良好的值），或其适配器抛出，会被排除，且每段失败报告一次 `contribution_failed`，并在恢复后回归。其他一切都是普通值，无论它有哪些方法（包括 `undefined`）。
- 读取方：`self.registry(R)`（一个声明的依赖，`host/`）和 `await host.registry(R, ctx)` 给出一个 `RegistryValue<V>`：一个原生 watchable（`.value`、`watch`）外加 `observe(observer, ctx)`，即其组合的同步观察者（Durable 的形态，供 `registryReader` 使用）。token 比提供方旧的读取方，用 `accepts[version].value` 得到映射回来的组合，每次组合一次，且只在被读取或被跟随期间；抛出异常的映射只让该版本失败（`registry_failed`，只要它所映射的组合所基于的每个贡献仍在表中，就保留其上次良好的映射：决策 5 对每个版本都成立）。没有映射、或比提供方更新的读取方得到 `contract_mismatch`。映射只在有读取方或跟随者期间保留。没有提供方时注册表没有值（`unavailable/undeclared`）；它的贡献在表中等待。没有可用值的读取方 attempt 会停靠为 `failed { waiting }`（`host/`），在值变为可用时被唤醒；`host.registry` 以同样方式等待，直到其 `readyTimeout`。
- `keyedEntries(table, entriesOf, report)`：每个条目带 key 的项组成的映射，按插件名先到者保留某个 key，重复项通过 `compose` 的 `report` 报告；`orderedEntries(table, itemsOf, orderOf?)`：每个条目的项按表顺序，或按 `orderOf`。两者都保留每个项的 `plugin`（以及 `type`）：贡献是另一个插件的代码，所以使用点要捕获它的抛出和拒绝，报告该插件，然后继续。
- 注册表携带原生对象：条目的存活时间与其贡献者完全相同，上次良好组合的存活时间不长于它所基于的贡献；使用点在每次使用时查找，不保留任何东西。

## Chord 的各层（`internal.ts`）

- `RegistryRecord`：每个注册表和宿主一个（`ChordHost.registryRecord(name)`，由首次使用创建）：提供方（`serve`）、按表顺序的贡献（`add`、`remove`，在批处理内）、最后的表与组合（`start()`：脏时立即组合；组合期间的读取是循环，`invalid/cycle`：读取它的那个贡献被排除，因此注册表环在其首次组合时就被捕获，审计 A2）、每段失败的报告，以及按读取方版本的值（`value(version)`）；`close()` 在宿主关闭时调用。
- `RegistryContribution`（`contribution.ts`）：一个贡献者的贡献，是其源的 `Dependent`；`entry(version, provider)` 是它的表条目（只要值不变就是同一个对象），被排除时为 `undefined`。
- `RegistryValueSource`：每个读取方版本一个 `FollowedSource`；`read()` 注册一个读取方（一个声明了它的 attempt，直到其引用被释放：期间保留旧版本的映射）；`wait(waiter)` 注册一个 `RegistryWaiter`（一个停靠的 attempt、一个等待中的 `host.registry`），在值是否可用发生每次变化时、以及在其不可用期间其错误的每次变化时，用 `dependencyMoved()` 告知（在批处理内：只做记录；错误按值比较：版本不匹配在每次读取时生成），宿主关闭时用 `closed(error)` 告知（`released/closed`：等待结束）；等待者算作跟随者，因此变化会为它们组合。宿主关闭时它保留最后一次启动，并释放记录（和宿主）。`RegistryRecord.composedFrom` 和 `inTable` 为映射提供决策 5 所检查的来源信息。
