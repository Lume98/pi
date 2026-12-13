# workers

workers 组件（slice 10 §3、§4，design §23，决策“Slice 10's points”）：每个 host kind 的每个地址对应一个 fork 出的 worker 进程，由拥有该地址的路由按需启动，空闲时停止，绝不自行重启；它从该 kind 的 worker base fork 而来，由 `build` 打包一次（一次启动会等它）；它的插件由服务器构建并下发。`workerMain` 是 worker 一侧。仅限 Node。导出为 `@earendil-works/chord/workers`；仅 worker 一侧（`workerMain`、`processLock`，以及为应用自带 runner 提供的错误与报告的跨界传递 `crossed`、`uncrossed`、`crossedReport`、`uncrossedReport`，还有把 worker 所运行的内容与一次 rollout 的集合做比较的 `startSetOf`、`sameStart`、`runsAll`）导出为 `@earendil-works/chord/workers/child`，它不加载 esbuild：worker 入口导入的就是它。runner 中能说明是谁关闭了它的进程链接，是根包中的 `TellingLink`。

## 面向应用（`index.ts`）

```ts
// server.ts
const workers = createWorkers(server, Session, {
	kind: "worker", entry: "./worker.ts", execArgv: ["--import", resolver], env: { … },      // bootstrap
	baseDir: join(dataDir, "cache", "workers", "session"), compileCache: join(dataDir, "cache", "node"),   // optional
	authorize: (principal, address) => app.mayReach(principal, address),                   // the route's (synchronous)
	principal: (address) => ({ kind: "worker", session: address.params.id }),
	start: (address, ctx) => app.startData(address, ctx),                                  // JSON, before each start
	lock: (address) => `app:${dataDir}:worker:${address.key}`,                             // one live worker per address
	idleMs: () => app.idleMs(),                                                            // 5 min by default
	store,                                                                                 // the server host's (required)
	plugins,
	onOutput: (address, stream, chunk) => logs.append(address.key, stream, chunk),
	onError: (error) => log(error),                                                        // WorkersError
}, ctx);
workers.state                                   // { [address key]: WorkerState }, a JSON watchable
await workers.build()                           // { kind: "built", inputs } | { kind: "failed", error }; never rejects
await workers.stop(Session({ id }), ctx);       // suspended while held, then stopped
await workers.retry(Session({ id }), ctx);      // a failed or suspended address starts again (if held)
await plugins.rollout([plugins.step("server", server), workers.step("workers")], built, ctx);
await workers.close(ctx);

// worker.ts (imports `workerMain` from "@earendil-works/chord/workers/child")
workerMain(async ({ address, start, parent, plugins, onClose }, ctx) => {
	const host = createHost({ address, principal: { kind: "worker" }, store, onError });
	onClose((ctx) => host.close(ctx));                                    // closers run in reverse order
	host.connect(parent, { principal: { kind: "server" }, trusted: true }, ctx);   // first: `started` goes out now
	await plugins.load(host, { kind: "worker", core: [{ name: "@app/core", facet: core(start) }] }, ctx);
	return { busy: harness.activeTasks };                                 // extra keep-alive counts
}, { hostPackages: { "@earendil-works/chord": chord }, redact: (error) => ({ message: redacted(error) }), onError });
```

- **路由：** `createWorkers` 自己调用 `host.route(Kind, …)` 并保留其 `RouteHandle`。失败地址的 `resolve` 会立即以已存储的失败拒绝（其持有者看到 `failed { waiting }`，不会 fork 任何东西）；内核每次新的持有都会报告一次该拒绝（`resolve_failed`），所以每个打开失败会话的标签页都会增加一条 `onError` 记录。
- **worker base**（决策“Workers start from the base code the server booted with”）：`createWorkers` 在 `build` 时把 `entry` 及其导入的 base 代码打包一次（esbuild；kit 在服务器开始监听后立即调用它，一次启动会等待它，若无人启动它则自行启动），并让每个 worker 从该快照 fork，因此在 build 之后对应用源码的修改（可能只改了一半）在服务器重启前不会到达任何 worker。无法构建的 base 会让每次启动都失败（`worker_failed`，带 esbuild 的错误；持有者得到 `worker failed to start`）；`build` 解析为 `failed`。内联的内容：应用的文件，以及链接进 `node_modules` 的 workspace 包（按它们的真实路径）。外部内容由 Node 在每次 fork 时从 build 解析出的文件加载：Node 内置模块，以及 `node_modules` 下解析到的每个包（原生插件、读取自身文件的包）。导入按子进程的 Node 方式解析（`execArgv` 中的 `--conditions`、仅 `main`、`tsconfig.json` 的 paths）；每个被导入的模块都会执行（`sideEffects: false` 不会丢弃任何东西）；`import.meta.url`、`.dirname`、`.filename`、`__dirname` 和 `__filename` 指向各模块的源文件。在每个 esbuild 能跟进的动态 `import()`（字面量 specifier）处分割：入口模块及其静态导入的 chunk 在每次 fork 时加载；懒加载的模块连同它导入的包，是 Node 在 worker 首次导入它时加载的 chunk（pi-ai 的 provider API 及其 SDK）。入口图与某个懒加载 chunk 共享的模块会移入共享 chunk，它在导入它的 chunk 自身模块之前运行：模块仍在其导入之后运行，但互不导入的两个模块运行顺序可能与未打包时不同（esbuild 的分割；base 代码不得依赖兄弟顺序）。变量 specifier 仍是 Node 在运行时相对于模块源文件（其 `import.meta.url`）解析的导入：它位于快照之外，所以必须进入快照的 base 代码要用字面量 specifier 导入。ES 模块经过压缩（空白与语法；名称保留，因此 `name` 就是未打包代码看到的值：每个 worker 都持有 base 的文本），带内联 source map，fork 时 `--enable-source-maps` 排在应用的 `execArgv` 之前（堆栈跟踪会指出源文件）。bundle 留在内存中直到第一次 fork，第一次 fork 把它的文件写入一个私有目录：给出 `baseDir` 时用它（组件打开期间归组件所有：先清空；kit 用 `<dataDir>/cache/workers/<kind>/`），否则新建一个临时目录；若某个清理器删除了其中一个文件则重新写入（每次 fork 时检查，写入新的临时目录或再次使用 `baseDir`；worker 运行期间被删除的 chunk 会让该 worker 对它的导入失败）；`close` 在每个 worker 退出或被杀掉后删除该目录（正在停止的 worker 的 closer 可能仍会导入懒加载 chunk）。在 `close` 之后结束的 build 不写入任何东西：kit 在组件 close 之后才释放 data 目录的锁，因此之后某次启动的组件那时可能已拥有 `baseDir`。使用 `compileCache` 时每次 fork 都会得到 `NODE_COMPILE_CACHE`（除非 `env` 设置了它）：Node 在 fork 之间保留 bundle 及其加载的包的编译代码，在 `baseDir` 保持不变时还会在启动之间保留（示例 53 中，这占第一次 fork 启动约 18 ms 的一部分）。已构建 base 的 `inputs` 把构建所依据的文件映射到 esbuild 读取的字节的哈希（module-location loader 是它所处理的源文件的唯一读取者）：kit 的 `base` 会指出每一个有差异的文件，apply 把它们回答为“需要重启”（apply 不会重启任何 worker：重启服务器才会应用它）。Node 入口静态图的同一记录（kit 对服务器自身代码的记录）是 `chord/surfaces` 中的 `nodeBaseInputs`，在 surfaces 的 base 子进程中扫描。
- **按地址：** 子进程的事件（`started`、`ready`、`idle`、`fatal`、它的退出、它被本方关闭的链接）在发生时记录到该子进程上（旧子进程的迟到事件不改变任何东西）；启动和停止依次执行。一次启动会等到上一个子进程的退出被发布，并以期间记录的崩溃拒绝；一次停止在 `shutdown` 之前记录其意图，因此它导致的退出不算崩溃。
- **一次启动：** 应用的 `start(address, ctx)`（会被 `close` 中止），然后是 fork（`serialization: "advanced"`、分离的进程组、worker base 的文件加上 `--enable-source-maps` 和 `execArgv`、服务器环境叠加 `env`：worker 继承服务器的每个变量，包括密钥，除非应用以精简的环境启动服务器；stdout 和 stderr 通过管道：保留 stderr 尾部，没有 `onOutput` 时两者都镜像到本进程自身），随即建立其 IPC 链接，启动消息 `{ address, start, scripts, lock }`（`scripts`：该 kind 当前的集合，`plugins.scripts(kind)`）。子进程取得锁（不轮询地等待旧持有者），建立其父链接，并在应用的主机连接时发送 `started`；此时 `resolve` 返回链接。启动计时器（60 秒）覆盖应用的 `start` 钩子、fork、锁和连接（ERNDL-1296；到那时仍未启动的钩子或子进程会让启动失败），从不覆盖 `started` 之后的加载。`ready`（在应用函数返回后，带空闲状态和加载报告）使 worker 变为 `running`。
- **退出在其链接的工作结束后发布**（决策“A worker's exit is published after its link's work ended”）。当 worker 进程退出（停止、崩溃、被杀）时，按此顺序：(1) 它的链接被关闭（`process.ts`，在告知退出之前；IPC 通道只在其自身事件上自行关闭，有时更晚）：worker 已发送但尚未处理的内容被丢弃，它发起的调用被中止，因此在某个调用的 `ctx` 下、尚未到达提交点的事务会被拒绝；(2) 这些调用已在服务器存储中排队的提交会落定（`store`，传给服务器 `createHost` 的那个：排队的提交忽略其调用方的中止；它是必需选项，以免被遗忘，只有没有 store 的 host 才为 `undefined`）；(3) 退出显示在 `state` 中（条目消失，或转为 `failed`），`stop` 解析，该地址的下一次启动继续。因此已退出 worker 报告的任何内容都不会被处理，也不会在 `state` 表明它已消失之后落地，且在此之前不会有后继者运行：**插件和应用不需要自己做陈旧 worker 检查**（principal 中或报告参数中都没有 generation）。未覆盖的情况：服务器转发到另一个 host 的调用在该 host 收到取消时在那里被取消；报告在其调用的 `ctx` 之外启动的工作（一个 job、一个后台 context）属于该工作自己。
- **incarnation：** worker 的 `state` 条目携带 `incarnation`，即其 host 的 incarnation（它发起的每个调用的 `ctx.incarnation`），从其链接的握手（路由的 `opened`）开始：在它的第一个调用被处理之前就已存在，对它启动时远早于 `ready` 发起的调用也一样；握手之前不存在。对于跨 worker 运行保留的数据：把 `ctx.incarnation` 与报告一起存储，并与 state 中的比较。
- **失败会保留**（R2）：崩溃（无人要求的退出）、`fatal` 或失败的启动会让该地址保持 `failed`（`worker_failed` 一次，退出时 `worker_exited`），直到 `retry` 或一次到达 workers 的 rollout。
- **丢失的链接会被恢复**（决策“A lost worker link is recovered from”）：被本方关闭的链接（心跳、协议错误：子进程被停止，宽限 5 秒，然后杀掉）或子进程在其仍存活时关闭的链接（宽限后杀掉）。`ready` 之后其退出算一次停止：`worker_link_lost { address, error }`，被持有的路由会再次解析，得到一个全新的 worker。在该地址上次恢复后一分钟内的第二次会使其失败（公开错误 `worker lost its link`），`ready` 之前的也一样。
- **保活：** 子进程在其空闲状态翻转时报告：`host.activity` 的 `references`、`jobs` 和 `lingering`，以及应用的 `busy`（一个数字记录的 JSON watchable）全都为零，且没有 reload 在运行；本地调用不发送任何内容。服务器会停止自 `ready` 起空闲达到 `idleMs()` 的 worker（每秒检查）。一次停止：`shutdown`；子进程中止其 context，按逆序运行其 closer 并退出（3 秒后强制）；服务器在 5 秒后杀掉整棵进程树。
- **`state`：** 每个地址键为 `{ status: "starting" | "running" | "stopping", pid, startedAt, incarnation? }` 或 `{ status: "failed", error: { message, code?, reason? }, at }`；停止后没有条目。该错误是公开的（决策“worker errors in public”）：`fatal` 按子进程 `redact` 处理后的样子，否则是固定消息（`worker failed to start`、`worker exited (SIGSEGV)`、`worker exited (code 1)`）；持有者看到相同内容。完整错误和 stderr 尾部只发给 `onError`（`worker_failed { address, error, stderrTail }`）。一次启动的每个应用钩子（`start`、fork、`lock`、`principal`）都在该边界内；抛错的 `authorize` 会拒绝该持有（`forbidden`）并被报告为 `authorize_failed`，其错误同样私有。
- **`stop(address, ctx)`：** 先 `RouteHandle.suspend`，然后停止：持有者看到 `failed { waiting }`（“已挂起”），直到它们最后一次 release；之后的持有会按需启动它；`retry` 立即解除它。在一次启动运行期间请求的停止属于该次启动（ERNDL-1293）：在地址仍处于挂起状态时，路由会拒绝该启动返回的链接；而在它返回链接之前就关闭自身链接的子进程会在宽限期后回收（5 秒，而不是 60 秒的启动计时器；宽限期在结束时读取停止请求，因此关闭之后请求的停止也算），同时其启动的拒绝不服务任何人；两者最终都算停止，而非失败（没有 `worker_failed`，没有 `resolve_failed`）。在该次启动期间为某个持有者解除挂起（一次 `retry`、最后一次 release 后跟一次新的持有）会在路由接受该启动的链接并清除标记时丢弃停止（D120、D131）；在其链接之前就死亡的子进程之后会跟一次新的启动（路由再次解析）。仅有最后一次 release 会保留停止（路由拒绝该链接）。对一个无人持有的地址的停止不挂起任何东西、不标记任何启动中的子进程，并停止该次启动产生的 worker。
- **`close(ctx)`：** 在 `start(address)` 中等待的启动被中止，worker base 的文件被删除，每个子进程被停止，新的启动以 `released/closed` 拒绝；host 的 close（该路由的 context）也会关闭它，此后任何退出都不算失败。
- **`step(name)`**（§4）：清除它之前的失败并恢复被持有的那些（`RouteHandle.recover`：失败后被停止的地址保持停止直到 `retry`；它们的启动会加载此 step 的集合；一旦 ready，以各自的加载报告列为 `{ kind: "reloaded", host, report }`，或 `{ kind: "failed", host, error }`），然后并行地把该 kind 当前的集合下发给每个未运行它的 worker，每个子进程同时只有一个未完成的 reload：`{ kind: "reloaded", host, report }`、`{ kind: "stopped", host }`（期间被干净地停止）或 `{ kind: "failed", host, error }`（崩溃、reload 失败、链接丢失）。每个地址的 step 按到达顺序轮流执行（轮次在到达时预定，无论启动处于哪个阶段）。worker 是否运行该集合在其轮次时根据它运行的内容决定（`runs`，随 `ready`、`reloaded` 和 `reload_failed` 发送；`ready` 之前是它启动消息中的构建，因此没有 rollout 会等待启动中 worker 的 `ready`；ERNDL-1296）：相同插件目录中相同摘要的相同插件（来自另一个根的相同脚本会绑定另一个 `pluginFile`：它会被下发；ERNDL-1548）不下发任何内容，也不列出；`ready` 之后，一个只运行了其中一部分的集合（某个插件在 reload 或其启动时失败，或它的构建失败）会再次下发；在它之前，未变化的启动集合不下发任何内容，其中构建失败的也不下发。启动尚未记录其集合的 worker，以及被另一个 step 恢复的启动，会在它们启动后判定，仍在 60 秒的启动计时器内；任何其他在其 fork 之前的启动会自行读取最新的集合。启动仍在回退中的失败会在该启动落定后恢复；对失败地址的一次新持有的 resolve 会同步抛出其失败。step 的 context 只约束它的等待（中止会把等待者以中止的错误列出；迟到的回复仍会释放子进程的槽位）。
- **子进程**（`workerMain`）：读取启动消息，取得锁，建立其父链接（在应用的 `connect` 时发 `started`），给应用 `plugins`（`WorkerPlugins.load(host, { kind, core })`，基于下发的脚本，加上子进程自己的 `hostPackages`），在应用函数返回后应用 `reload` 消息（关闭期间不应用），并随 `ready`、`reloaded` 和 `reload_failed` 发送其运行时运行的内容（`PluginRuntime.runs`）。`shutdown`、父进程的断开、`SIGTERM` 和 `SIGINT` 会中止其 context，并运行到目前为止注册的 closer，在启动期间也一样。未捕获的错误或抛错的函数会发送带 `redact(error)` 的 `fatal` 并以 1 退出。
- `processLock(name, ctx)`：锁（Linux 上是抽象 socket，Windows 上是命名管道，macOS 和 BSD 上是目录上的 flock），在持有者退出时由内核释放。`processLockState(name, ctx)` 读取它而不取得它。

## 示例

`test/examples/`：`41-workers`（首次持有时启动、空闲时停止的 worker）、`42-worker-crash`（崩溃后保持失败，Retry 使其恢复）、`43-rollout`（一次修改被下发到服务器及其 workers）、`76-worker-reports`（一个上报后退出 worker：报告绝不会在退出之后落地；跨运行保留的内容会打上 incarnation 标记）、`80-process-locks`（锁的状态；被杀掉的持有者的锁立即释放）。

## 目录内容

`base.ts`（worker base：一次性打包的入口）、`child.ts`（worker 一侧作为自己的入口点）、`control.ts`（跨越边界的控制消息和错误）、`lock.ts`（进程锁）、`process.ts`（服务器视角下的一个 fork worker）、`runs.ts`（worker 运行的内容与 rollout 集合的比较）、`workers.ts`（组件：路由、按地址记录、空闲停止、rollout step、state）、`main.ts`（`workerMain`）。
