# host

宿主、切面（facet）、对象、原生（native）与引用：提供 `local` 和 `remote` 类型服务的宿主，涉及失败与重试、
主体（principal）、tick 及其给出的成员、指向子宿主和父宿主的链接以及经路由指向可寻址宿主的链接（彼此之间还有中继）、
心跳、方法处理器的 `ctx`、(切片 4b) 撤销、跨宿主的环、在场（presence）、
保活计数、每个部分的大小限制与源端压缩、(切片 5) 例程（routine）与对象的作业
（在此声明，在 `jobs/` 中构建）、(切片 6a) 宿主的存储：表、持久化文档以及激活时的即时表
迁移（在 `store/` 和 `documents/` 中构建），以及会失败的活对象，还有 (切片 8) 注册表
（在此提供、贡献和读取，在 `registries/` 中构建）、可写量（writable）、唤醒信号（`retryOn`）与根作用域
（`host.root`）。

## 面向应用（`index.ts`）

```ts
import { broken } from "../data/index.ts";
import { createHost, defineFacet, sleep } from "./index.ts";

const facet = defineFacet<AppPrincipal>((host) => {     // a facet declares only: types to serve
	host.serve(Notes, (_, self) => {                       // empty params: activated at load, lives until close
		const notes = self.document(NotesDoc);
		const info = self.get(SessionInfo, {});
		const watcher = self.open(                          // a native: opened during activation, closed at the end
			async (ctx) => watchDir(info.dataDir.value, ctx.abortSignal),
			async (w, reason) => w.close(),
		);
		self.on(info.dataDir, async ({ value: dir }, ctx) => watcher.value.follow(dir, ctx));   // first the current value; never a failure
		self.onLive(async (ctx) => {                        // once live; its ctx is aborted when the object ends
			for (;;) { await sleep(HOUR, ctx); await compact(ctx); }
		});
		return {
			notes,
			count: self.derive([notes], ([n]) => n.list.length),
			add: async ({ text }, ctx) => {
				await self.tx(async (tx) => { (await tx.draft(notes)).list.push({ text }); }, ctx);
				return null;
			},
			rescan: async (ctx) => watcher.value.rescan(ctx),
		};
	});
	host.serve(Remote, (_, self) => {
		self.open(async (ctx) => {
			const config = readConfig();
			if (!config) throw broken(new Error("no remote configured"));   // retrying is pointless
			return connect(config, ctx.abortSignal);                        // a throw here is retried with backoff
		}, (c) => c.close());
		return {};
	});
	host.serve(Draft, ({ conversation }, self) => {        // params: lives while referenced
		const store = self.get(Notes, {});                  // live before this object is
		return { summary: self.derive([store.count], ([c]) => `${conversation}: ${c}`) };
	});
	host.serve(NotesView, (_, _principal, _admitted, self) => {   // remote: one object per principal key
		const store = self.get(Notes, {});
		return { count: store.count, add: (args, ctx) => store.add(args, ctx) };   // `add` given by `write`: owners
	}, { admit: (_, principal) => constant(principal.kind === "guest" ? allow({}) : allow({ granted: ["write"] })) });
});

const host = createHost<AppPrincipal>({
	principal: { kind: "server" },                         // what this host's own requests act as
	onError: (error) => log(error),
	closeTimeout: 30_000,
	readyTimeout: 60_000,
});
await host.load([{ name: "@app/notes", facet }], ctx);    // published, then every host-lifetime object's first outcome
const notes = await host.get(Notes, {}, ctx);             // live and hydrated; waits through loading, transient, waiting
await notes.add({ text: "milk" }, ctx);
notes.release();
const draft = host.hold(Draft, { conversation: "c1" }, ctx);   // a reference at once: loading, then live
(await draft.state.watch(ctx)).start(async (call) => call.kind === "value" && render(call.value)); // loading, live, failed, ended
// failed { waiting }: "waiting for X: …", not this object's fault; it goes on when X is live
if (draft.state.value.kind === "failed") draft.retry();  // a Retry button
host.accept(link, { principal: { kind: "guest", session: "S1" } }, ctx);   // a child's link, authenticated by its entry point
await host.close(ctx);                                    // closes links, then natives with reason "close"
```

可寻址的宿主与路由（切片 4a）：服务器把 worker 类型的持有路由到其地址对应的 worker。

```ts
export const Server = hostKind("server");
export const Session = hostKind("session", { id: str() });
export const Notes = remote("notes", { version: 1, params: { session: str() },
	hostAddress: ({ session }) => Session({ id: session }), state: { … }, methods: { … } });

const server = createHost<P>({ address: Server(), principal: { kind: "server" }, onError });
server.route(Session, {                                   // before load, one route per kind
	authorize: (principal, address) => principal.kind === "owner" || principal.session === address.params.id,
	resolve: async (address, context) => {                // once at a time per address; context aborted at close
		// No `signal: context.abortSignal`: it aborts at host close and would kill the worker (an `error` on the child);
		// the worker exits when its link closes.
		const child = fork("worker.ts", [], { serialization: "advanced" });
		child.send({ id: address.params.id });             // the app's own start message
		return { link: ipcLink(child), principal: { kind: "worker", session: address.params.id }, trusted: true };
	},
}, ctx);                                                  // ctx: the parent of the route's work
await server.load(serverFacets, ctx);
wss.on("connection", (ws, req) => server.accept(webSocketLink(ws), { principal: authenticate(req) }, ctx));

// worker.ts: connect first (W6), then load
const worker = createHost<P>({ address: Session({ id }), principal: { kind: "worker", session: id }, onError });
worker.connect(ipcLink(process), { principal: { kind: "server" }, trusted: true }, ctx);
await worker.load(workerFacets, ctx);

// a tab: tab → server (relays, parses nothing) → route(Session) → worker
const notes = await tab.get(Notes, { session: "S1" }, ctx);
```

权限与内务（切片 4b）：

```ts
type Revocation = { grant: string } | { session: string };
const server = createHost<P, Revocation>({
	address: Server(), principal: { kind: "server" }, onError,
	revokedBy: (p) => (p.kind === "guest" ? [{ grant: p.grant }, { session: p.session }] : []),   // the same on every host
	compression: nodeCompression,                          // Node only: `src/node/compression.ts`
});
server.revoke({ grant: "g1" }, ctx);                    // ends g1's objects here and on every worker, closes g1's links
host.serve(Notes, ({ session }, principal, self) => {   // in a facet: `host.references` is the facet's host's too
	const viewers = self.derive([host.references(Notes)], ([refs]) => refs.filter((r) => r.params.session === session).length);
	…
});
(await worker.activity.watch(ctx)).start(async (call) => call.kind === "value" && supervise(call.value)); // { references, calls, jobs, lingering }
server.accept(webSocketLink(ws), { principal, limits: { part: 16 * MiB, decoded: 64 * MiB } }, ctx);
```

- `createHost<P, R>({ address?, principal?, principalKey?, telemetry?, onError, closeTimeout?, readyTimeout?,
  reloadDrainTimeout?, heartbeat?, revokedBy?, compression?, callWindow?, eventWindow? })`；`R` 是应用的撤销
  类型（JSON）。`callWindow`（10,000）是它在其未被视为受信任的链接上宣告的调用窗口（受信任链接上没有：见
  `remote/`）；`eventWindow`（32）是它自己的 `event` 消息在每条链接和每个来源上保持未确认的条数（窗口满时会丢弃一次
  flush 的事件，见下文）。`address`（`Session({ id: "S1" })`，见 `contracts/` 的 `hostKind`）使宿主可寻址：它只提供
  放在该地址的对象；没有地址就是客户端。带 `principal` 的宿主以自己的请求充当该主体；没有它的宿主
  （客户端）没有主体。宿主只有同时具备主体和地址时才提供远程类型（否则 `serve` 远程类型会在 `load` 时抛出）。
  `principalKey` 把主体
  映射为身份的一部分（默认是 L1 的规范 JSON；每个宿主上是同一个函数）。`closeTimeout`（30 秒）
  限定每个原生的关闭以及结束对象调用的排空；`readyTimeout`（60 秒）限定每次激活
  尝试（包括等待上一个实例拆除的时间；因依赖而驻留期间暂停），并且是 `get` 和
  `host.registry` 的默认截止时间。`reloadDrainTimeout`（5 秒，最多为 `closeTimeout`）限定
  重载时重启的旧尝试：它的旧工作以及其后继的就绪（见下文 `host.reload`）。
  `heartbeat: { ping?, close? }`：静默 `ping` 毫秒（15 秒）的链接
  会收到 `ping`，静默 `close` 毫秒（30 秒）的链接（含其握手）会被关闭（其引用转为 `loading`）；
  每个宿主一个间隔定时器（`min(ping, close) / 10`），仅在有链接时运行。阻塞事件循环
  超过 `close` 的处理器会被对端关闭链接（每个关闭方报告一次，`link_closed
  { reason: "heartbeat", role }`，并在 `chord.links.closed { reason }` 中计数）；它自己迟到的 tick 把未运行的时间
  （阻塞、笔记本休眠）算作非静默，因此它的链接会立即 ping 而不是关闭。
- `revokedBy(principal) => R[]`：什么会撤销某个主体；其撤销键是每个值的规范 JSON，
  每个主体对象计算一次（弱缓存）。`host.revoke(r, ctx)`，同步：其主体以 `r` 为键之一的每个远程对象
  立即结束，无论还剩多少引用（R11）：每个持有者得到 `forbidden`，原因为
  `revoked`（UI 可以显示"访问已撤销"；经链接的持有同时收到 `gone`），运行中的调用随之中止
  （调用方被拒绝），进行中的激活被放弃；随后的拆除与任何结束相同（排空、以 `end` 原因关闭）。
  不持有任何东西的该主体请求也结束，无论尚未绑定还是从未绑定：在发布之前到达的持有、
  在此被拒绝的持有（`failed { waiting }`）、等待其路由链接的中继持有（各自收到 `gone`）、
  在此创建但仍未绑定的引用，以及本宿主对该主体在其路径上的远程引用，
  包括仍在解析的路由或断开的链接（`ended`，若在提供方处持有则在提供方释放）：之后的链接不会再次持有它们。
  然后每条路由链接都会收到 `revoke { revocation }`，由子宿主用自己的 `revokedBy` 应用（并继续向下传给
  自己的路由链接），每个主体被它撤销的子链接会关闭（中继会为此向上游发送
  `closed { origin }`，在 `revoke` 之后）。绝不针对本宿主自己的主体，绝不针对父链接；在父链接以外的任何链接上
  到达的 `revoke` 都被忽略；不会向之后建立的链接重放任何内容。撤销是一种
  结束，不是黑名单：之后对该主体的持有（新的认证）会绑定新对象。本地对象没有
  主体，永不被撤销。
- `host.references(Type)`（也存在于切面的 `host` 上）：一个 JSON 可观察量 `{ params, principal?, incarnation }[]`，此处对
  `Type` 对象的每个引用一项：本宿主的绑定（`host.get`、`self.get`、`ctx.get`）或在此提供服务的链接上的持有。
  `principal` 是该引用的主体（本地类型没有）；`incarnation` 是其调用方的化身（通过中继的
  标签页自身的化身，本宿主自己的引用是本宿主的化身；`ctx.get` 的引用是该调用的）。条目在引用绑定时
  加入、在引用结束时移除，都在发生的那一批中（链接断开是一次离开，
  derive 立即看到）；滞留对象没有条目。该列表在第一次 `references(Type)` 时构建（包含当时
  已有的引用）并保留；被监听期间，一批的变化会一次折叠进已发布的列表（移除和新增各一个
  splice op：一次撤销许多持有是一个列表和一个帧），否则在下次读取时构建。在提交的链接发送时
  （传输发送失败）发现的离开会落入下一批，因此一次提交对每条链接和每个来源仍是一条消息。
- `host.activity`：一个 JSON 可观察量 `{ references, calls, jobs, lingering }`：经链接到达并在此放置的持有，
  从到达直到结束，无论是否绑定（等待缺失提供方的持有会让 worker 保持存活；
  `host.references` 只列出已绑定的引用；中继的持有在其目的地计数）、在此运行的方法调用（本地和远程）、在此运行或
  结束的作业运行、在最后一个引用之后滞留的对象。在工作发生处计数；一个微任务轮次的变化是一次发布
  （`[["r", counts]]`），慢的监听者会得到最新的计数；无人监听或 derive 时不调度任何东西。
  Chord 负责计数；应用的主管（supervisor）负责决策。
- `compression`：一个同步的 `Compression`（`{ deflate(bytes), inflate(bytes, limit) }`，见 `link/`）：本宿主
  对它产生的每个超过 16 KiB（UTF-8）的 JSON 部分做 deflate，无论哪种链接（包括 IPC），且仅在能压缩时
  （值、ops、结果、实参；绝不压缩 params，绝不压缩发往其父链接的实参），并就地 inflate 它拥有的已压缩部分。
  子链接拒绝已压缩的部分（协议错误：客户端从不发送它们，而一个小部分可能 inflate 到 64 MiB）。没有压缩时
  （浏览器）它发送未压缩内容，并异步 inflate（`DecompressionStream`），仅限它拥有的部分，
  在其 id 和目的地已知且线上大小通过检查之后，取链接的解码限制和持有上标注的限制中较小者，
  按顺序暂扣该链接其后的消息；ack 在消息应用之后发出，因此慢的 inflate 就像慢的消费者一样形成背压。
- **跨宿主的环（Q5）：** 每个对象实例在第一次尝试时获得一个实例 id（uuidv7）；某个身份的新对象
  就是新实例。激活期间发起的持有会携带等待它的实例 id 链（激活对象的链，
  它来自创建它的那次持有，或来自在此声明它的对象，再加上自己的 id；最多最后 32 个）；仅从受信任链接
  采信，中继原样转发。提供方拒绝这样的持有：其链中命名了它将要绑定的实例且该实例正在激活：broken
  `invalid/cycle`，已知时用标签命名该环（"app.a(1) → … → app.a(1)"）；对链中某次激活的本地
  `self.get` 以同样方式拒绝。以 `invalid/cycle` 失败的依赖会使其依赖者以该错误变为 broken（否则它会等待一个永不
  恢复的环）。这个缺口（owner，2026-10-29：不做探测）：链在其对象创建时固定，因此跨宿主、对象同时
  启动形成的环无法检测，且没有依赖截止时间时它会一直驻留；驻留时间超过其 `readyTimeout` 的尝试，无论阻塞者是谁
  （审计 A11），每个驻留轮次报告一次（`parked_long`），不会有任何失败。环是插件缺陷：见下文的编写规则。
- `onError(error: HostError)` 接收后台所有失败，按 `kind` 区分（值为 `FailureCause` 时为 `failure`，
  否则为 `error`；位置是 `{ kind: "on" | "onLive" | "native", position }`，从 1 开始）：
  `activation_failed`（`object`、`failure`：每次失败的尝试）、`object_failed`（`object`、`failure`：一个活对象
  失败，切片 6a）、`storage_failed`（`error`：宿主存储停止；宿主自行关闭）、`derive_failed`
  （`object`、`member?`、`error`：某 derive 的计算抛出，每个失败轮次一次，无论是否被监听；当它是
  暴露的状态成员时给出 `member`）、`query_failed`（`object`、`query`、`error`：活读取的运行在其对象变为活之后失败，
  每个失败轮次一次；该成员在成功运行前保持失败；对 `self.query`，`query` 是表的名称，
  否则是命名查询的标签）、`close_failed`（`object`、`native` 位置、
  `error`：无人等待时抛出的关闭）、`close_timeout`（`object`、`native`：关闭在其 `closeTimeout` 时仍在运行，可能泄漏）、`drain_timeout`（`object`：调用在 `closeTimeout` 时仍在运行，对重载的重启则是 `reloadDrainTimeout`；它们的原生照样关闭）、
  `listener_error`（抛出的 watch 监听器或事件监听器：其订阅结束）、`event_mapping_failed`
  （`object`、`member`、`version`、`error`：面向旧消费方的事件映射抛出；该 emit 仅对该
  版本丢弃；每个失败轮次一次）、`delivery_failed`（抛出的帧投递或链接 flush）以及
  `protocol_error`（`error`：关闭链接的原因，见 `link/`）、`link_closed`（`reason: "heartbeat"`、`role`：
  心跳关闭了一条对端静默超过 `close` 的链接；此处的持有者等待 `loading`；切片 15 §4）以及 `resolve_failed`（`address`：其键、`error`：某
  路由的 `resolve` 被拒绝；该地址的持有者随之以 `waiting` 失败）、`routine_failed`（`object`、`routine`：其位置、
  `error`：例程调用抛出，或其 watch 无法取得；源的失败调用永远不会到达例程）、`job_failed`（`object`、`job`、
  `id`、`error`：运行抛出，中止之后不算）、`job_finish_failed`（相同：`finish` 抛出；会重试）以及
  `job_dropped`（`object`、`job`、`id`：被阻塞的运行未执行 `finish` 就被丢弃，因 `abort` 或其对象结束）、
  `parked_long`（`object`、`waitingFor`：按声明顺序第一个阻塞者的标签，某个引用或 `registry
  <name>`、`state`：`loading` 或 `failed`、`since`：驻留的时间；每个驻留轮次一次，包含其钉住的键的加载，
  切片 7a，审计 A11）、`unbound_long`（`waitingFor`：某个类型的名称或 `registry <name>`、`error`：
  原因、`since`：发布之后未绑定等待的请求，5 秒后一次：在此创建的引用或在此为某个名称
  被拒绝的持有，位于未绑定索引中，以及被等待但尚无值的注册表值，每个值一次等待；每个宿主
  一个定时器，`unbound-clock.ts`）、`transaction_cancelled`（`object`、`error`：启动文档变更或事务时所用
  上下文的 abort 原因，该上下文在提交前结束：`fn` 返回的根、取消的调用方（包括调用方对象结束）；除
  拒绝之外；不是当其自身对象的结束取消它时：中止来自它为了结束自己的工作而中止的信号，而失败就是
  那次取消，ERNDL-1190）、`registry_undeclared`（`registry`、
  `plugins`：在发布时，或当宿主生命周期对象的贡献进入时，一个有贡献、但此处没有提供方的注册表；
  仅在其贡献插件变化时再次报告）（决策"等待中的错误只报告一次"），以及
  注册表的错误（切片 8，每个轮次一次）`registry_conflict`（`registry`、`message`、`plugins`：`compose` 解决的冲突）、
  `registry_failed`（`registry`、`error`：`compose` 或旧版本的 `value` 适配器抛出）、
  `contribution_failed`（`registry`、`plugin`、`type?`、`error`：可观察的贡献失败或结束，或其
  适配器抛出）以及 `contribution_refused`（`registry`、`plugin`、`type?`、`version`）。抛出的 `onError` 会被
  忽略。
- **注册表**（切片 8，`registries/`）：切面用 `host.serve(R, { compose,
  accepts? })` 提供它定义的注册表（每个宿主一个提供方；第二次 serve 在 `load` 时抛出）；切面的 `self.contribute(R, value)`
  （其 setup 的第二个参数，`FacetSelf`）在插件加载期间位于表中，宿主生命周期对象的贡献（`local`、
  空参数：`StoreSelf.contribute`；其他工厂会抛出，R21）从 `live` 起直到它失败、结束或重启，
  在任何人看到它变为活之前进入，在其封存时离开。每个注册表每方一个值；Chord 可观察量（一个
  源、一个常量、一个文档句柄、一个引用成员、一个可写量、一个注册表值）通过该
  批次被跟随，其他任何东西都是普通值，无论它有什么方法（注册表承载原生）；互相读取的注册表
  形成的环在某次 compose 时被捕获（审计 A2）：在 compose 期间被读取的注册表抛出
  `invalid/cycle`，读取它的贡献被排除并报告 `contribution_failed`，其余正常工作。每个
  提供服务的注册表在 `load` 的 setup 结束时组合一次，早于任何对象激活。
  `self.registry(R)` 是声明的依赖：在其版本上没有可用值时（没有提供方：
  `unavailable/undeclared`；首次 `compose` 或版本映射抛出；提供方不提供的版本：
  `contract_mismatch`）尝试驻留为 `failed { waiting }` 并指出该注册表，其值是否可用的每次变化
  都会唤醒它。`host.registry(R, ctx, { readyTimeout? })` 以相同方式等待到其截止时间（在 `load` 之前：
  立即 `not_ready`），并以最后一个错误拒绝。上一次良好组合只在它构建所用的每个贡献
  仍在表中时保留（失败或结束的贡献者会丢弃它：`.value` 抛出，直到 `compose`
  成功）。
- **唤醒信号**（`self.retryOn(...sources)`，D2）：注册表值（接受常量且从不唤醒；其他任何东西抛出：引用的成员、
  该尝试的可写量、`ref.state`）。对象从工厂返回起跟随它们（早于水合、引用和原生，因此失败的 open 仍然拥有它们），
  直到下一次尝试的声明替换它们或它结束。新值会重试失败的对象（`transient` 或 `broken`），如同 `ref.retry()`
  所做，在批次之后；激活期间的新值会被记住，若该尝试失败就立即重试；活期间的值
  被忽略；失败调用不唤醒任何东西；因对象自身贡献离开（它在活时失败了）而形成的组合不会唤醒它。唤醒之间没有退避：
  只在变化很少的源（模型、harness）上唤醒对象，而不是在每个事件上（每条消息一次的可写量设置会每条消息重试失败对象）。
- `host.root(fn, ctx, { principal? })`（切片 8 D3）：以处理器的 `Ctx<P>` 调用 `fn(ctx)`：宿主的主体（省略
  `principal` 时）或给定的主体（显式 `undefined` 表示匿名，切片 10）、本宿主的化身、`ctx` 的遥测、链接到 `ctx` 的信号、
  `ctx.get`。当 `fn` 落定、`ctx` 中止或宿主关闭时，作用域被封存：其引用被释放（它们的调用以 `released` 拒绝），
  等待中的 `ctx.get` 放弃，之后的被拒绝为 `released/settled`，其信号中止。中止会立即拒绝
  `host.root`（不配合的 `fn` 继续运行，并在下次使用 Chord 时失败）；已中止的 `ctx` 不运行
  `fn`；`host.close` 立即以 `released/closed` 拒绝它，如同其对象结束时方法的调用方；在 `close` 之后
  它以 `released/closed` 拒绝。不计入 `host.activity`。
- `host.load([{ name, facet }], ctx)`：每个宿主一次；运行每个 setup 并在一个批次中发布它们（提供的类型和
  注册表、注册表组合一次、贡献；然后每个有贡献但没有提供方的注册表被报告为 `registry_undeclared`）；
  在此之前到达的持有在未绑定索引中等待（`loading`），并在批次之后放置（它们从不等待屏障：两个宿主的
  对象互相需要对方的类型时启动不会死锁）。然后它激活每个空参数类型，并在每个类型获得首个结果时
  完成（决策 (a)）：活、因自身原因失败、驻留且没有任何阻塞者是此处尚未获得首个结果的对象（仍在加载的键控钉住算作
  此处；等待另一个宿主或等待失败依赖会结束第一轮），或已结束（`close` 让等待中的 `load` 落定）；之后的重试
  不会阻塞它。每个插件（决策"启动和重载时按插件处理"）：setup 抛出或在声明时被拒绝的插件
  （重名、较早插件已提供的类型或注册表、此处没有主体或地址的远程类型、`checkAccepts`）会被排除
  （不是 npm 名称的名称是编程错误：`load` 和 `reload` 在任何变化之前抛出）；`load` 以
  `{ failed: [{ plugin, error }] }` 完成，且从不关闭宿主；其消费方等待 `failed { waiting }`。
- `host.reload([{ name, facet }], ctx)`（切片 7b，自 7c 起按插件）：完整的新插件集合；暂存按插件运行
  新代码（未变化和失败的插件保留其已加载条目，其 setup 不再运行）。新代码失败的插件
  （其 setup、针对记录式 `self` 的工厂、声明错误、另一个插件已提供的名称）保留旧代码（新增的插件被排除），
  暂存再次在不含它的情况下运行；然后，一个已变化的插件，其记录的请求会因这样的插件而无法绑定（其旧代码提供该名称，或
  无人提供它），也保留旧代码（闭包规则），直到不动点；请求的检查方式与绑定相同，包括提供方的
  宿主地址。`reload(facets, ctx, { failed })` 命名调用方因其新代码此前失败而作为已加载切面传入的插件
  （一次构建、一次评估：插件组件）：闭包规则同样适用。
  报告在 `failed` 中列出它们全部；其余提交。提交前 `ctx` 的中止以 `aborted` 拒绝并且
  不做任何改变；提交后，它只结束对报告的等待：`aborted` 带 `details.committed`
  （`CommittedReload`：按插件名称的 `added`、`changed`、`removed`、`failed`），提交保留。报告的
  `objects` 给出每个受影响对象的命运：`ended`（其类型被移除；持有者等待 `not_served`）、`retried`（它原本
  不是活）、`restarted`，或 `parked { cause }`（一次重启，其后继记录的请求发现了失败；一次
  重试，其新尝试等待依赖）。每个活对象都重启（决策"重载重启每个受影响对象；旧工作在旧代码上完成"）：**旧工作**
  （提交时运行的调用，以及它们通过其 `ctx` 引起的每个调用，在此宿主上或经受信任链接标记 `old`）在打开的旧尝试上运行；
  针对新代码已移除版本的旧工作 getter 会绑定该尝试或立即失败；新调用在新代码的
  闸门处等待。旧尝试在该工作排空且其后继的请求（如暂存所记录）就绪后封存，受
  `reloadDrainTimeout` 限制（届时仍在运行的方法被以 `released` 中断）；然后其原生
  关闭（`reload`），后继运行其工厂。旧尝试所绑定版本的消费方在此期间看到对象
  `live`。被其自身旧尝试阻塞的旧工作等待会立即以 `unavailable/reload_cycle` 失败。
  方法内打开的根采用该方法的 `ctx`（`withoutAbortSignal(ctx)`），因此其调用也是旧工作。
- `host.hold(Type, params, ctx, { readyTimeout? })`：立即得到一个引用（`Reference<C>`：其 `granted` 为空，给出的成员在
  首次绑定前都存在），它跟随其对象直到被释放且从不拒绝：对象激活、重试或因进行中的依赖而驻留时
  `loading`，以及没有父链接或它断开时；对象失败且没有尝试运行，或没有匹配的东西时 `failed`
  （`waiting`：它去的地方不提供、另一个版本；当某次发布提供它时绑定），或其对象因失败的依赖而驻留时；
  `live`。只有无效参数（`invalid/params`）和 `load` 之前（`not_ready`："call host.load
  first"；无事可加载的客户端调用 `load([])`；`get`、`host.registry` 和根的 `ctx.get` 同理）
  才会立即抛出。在 `load` 之前到达其链接的持有等待发布（`loading`）。抛出或拒绝的 `hostAddress` 或
  `authorize`，或其参数未通过其 kind 检查的宿主地址（`invalid/host_address`），
  使引用 `broken`。本地类型从不跨越链接。在此创建的引用（`host.get`/`hold`、
  `self.get`、`ctx.get`）或链接上到达的持有去向何处，仅由地址决定（`Destination`；地址是
  参数的契约 `hostAddress`，由调用方计算；持有携带它以被路由，而提供该类型的宿主会再计算一次）：

  | 情况 | 去向 |
  | --- | --- |
  | 一个本地类型；地址属于本宿主的远程类型，无论此处是否提供；命名本宿主地址的持有 | 此处，按此处提供的类型检查（见下文） |
  | 地址属于本宿主有路由的 kind | 经该路由的链接（参数按该 kind 检查，先执行 `authorize`；拒绝时为 `forbidden`） |
  | 其他情况（远程类型） | 经父链接，无论是否已打开；在父链接*上*到达的持有绝不会被送回：`unavailable` |
  | 到达的持有且没有父链接 | `unavailable` |

  在此放置的请求只按此处提供的类型检查（绝不按别处的同名注册）：
  未提供（或作为另一种 kind 提供），或不是调用方的版本和指纹，或提供方自己的 `hostAddress` 把这些参数放在
  另一个宿主（代码偏斜；对到达的持有和在此发起的远程请求同样检查），它就等待为未绑定 `failed { waiting }`（`unavailable`、`contract_mismatch`、`invalid/host_address`），
  在此宿主上按其名称索引（`unbound.ts`），直到某次发布唤醒它（被拒绝的持有也可由 `retry` 唤醒，
  它会重跑其启动：`loading`，然后 `bound` 或 `failed`）；无效参数、环，以及抛出（其自身代码）的提供方
  `hostAddress` 是 `broken`，从不索引。到达后继续转发的持有被中继（`remote/`）：本宿主
  作为到达持有的调用方在上游持有它，并在两者之间转发，不解析 params、实参、
  结果或状态。
- `host.get(Type, params, ctx, { readyTimeout? })`：一个持有，等待直到活。每个 getter 对其整个等待只有一个截止时间，
  发布和重连也算在内。broken 失败会立即以该错误拒绝它；经过 `loading`、`failed { transient }`、`failed { waiting }` 和
  断开时它继续等待，并在其截止时间以最后一个失败的错误拒绝（尚无失败时为 `unavailable` "did not become live within …"）。
  截止时间已过或上下文被取消的 getter 只释放自己的引用。
- `host.serve(Type, factory, { linger? })`（在切面的 setup 中）：带参数的活对象在其最后一个引用被释放后
  保持活 `linger` 毫秒（默认 0），连同其文档和依赖；该时间内再次引用会复用它，否则它结束。
  在最后一个引用离开时处于等待、激活或失败状态的对象会立即结束；失败的状态成员不会结束滞留对象；
  `host.close` 会立即结束滞留对象。
- `limits: { part?, decoded? }`：用于 `accept`、`connect` 以及路由 `resolve` 的结果：针对链接上到达内容的每个部分，
  其线上大小和 inflate 后大小（受信任链接上没有，否则 16 MiB 和 64 MiB，除非另行设置）。
  在部分被解析或 inflate 之前检查；超过限制时只有它的持有或调用失败（`too_large/part`：实参使其调用失败，
  结果使其调用失败，快照或状态部分使其持有失败，消费方在提供方处释放它；该失败是最终的：
  引用离开其路径，重连不再持有任何东西，只有 `ref.retry()` 会重新放置它并以新 id 持有它），链接保留。中继
  在准入链接上检查 `part`，并把该链接的解码限制标注到上游持有上（`limit`，仅在父链接上
  采信）；该持有上的调用继承它，执行 inflate 的宿主在 inflate 时执行自己与标注值中较小者。中继不检查来自
  上游的应答：解析某个部分的一端按其自身链接的限制检查它。限制按 UTF-8 字节计数；字节段不是部分
  （传输的上限约束它们）。
- `host.accept(link, { principal, trusted?, codec? }, ctx)`：来自子宿主的链接（`codec`：默认 `binaryCodec`，
  两端相同；`trusted` 跳过消息 schema 检查，见 `link/`）。在其上到达的每个持有和调用都以 `principal` 行事，
  由本宿主盖章（其持有上的主体字段被忽略）；其调用以子宿主的化身作为 `ctx.incarnation`。`ctx` 是在其上到达
  工作的父（其取消被丢弃：链接一直存活到关闭）。每条链接都承载两个方向：本宿主也可以经它持有类型。
- `host.connect(link, { principal, trusted?, codec? }, ctx)`：父链接。上一条仍打开时它抛出（仍在关闭中也算）；
  那条关闭后（一次断开），`connect` 接受下一条。父路径上未释放的每个远程引用都会以该链接自己的 id 再次
  在其上持有（见 `remote/`）。`principal` 是父是谁；在其上到达的持有可以指明它们代表谁行事（`principal`、`incarnation`），
  本宿主予以采信。在 `load` 之前连接可让引用远程类型的工厂无需等待即可变活（W6）。
- `host.route(Kind, { authorize, resolve }, ctx)`，在 `load` 之前，每个 kind 一次（`ctx`：其 `resolve` 调用和在其链接上到达
  工作的父，带它们的遥测；宿主关闭时对它们中止）：本宿主如何到达 `Kind` 的宿主。`authorize(principal, address)`
  对经它路由的每个持有以其主体身份运行，在任何东西启动之前（`false`：broken `forbidden`；抛出：以该错误 broken）。
  `resolve(address, context)` 返回 `{ link, principal, trusted?, codec?, opened?, refused? }`，即该地址的链接（角色 `route`；
  `opened(incarnation)` 在其握手时以另一端宿主的化身调用一次，早于该宿主发送的任何其他内容被处理：
  workers 组件会记录它）；它对每个地址至多同时运行一次，之后的持有等待它，`context` 只在宿主关闭时中止
  （它之后返回的链接被拒绝）。其持有在此期间全部被释放的 `resolve` 会完成，其链接被保留。在地址仍被挂起时
  完成的 `resolve` 不服务任何人（ERNDL-1293）：链接被拒绝（路由调用 `refused()`，然后关闭链接；两者都不得抛出，
  链接的关闭监听器也不得），因此启动器像停止一样停止该 worker；该拒绝不被报告，也不是该地址的失败；
  如果地址之后仍被挂起，持有者等待 `failed { waiting }` "suspended"。在为某个持有者完成 resolve 之前解除的挂起
  （一次 `retry`、最后一个持有者释放后又来的新持有）照常取用其链接；一次拒绝之后地址会再次解析（D120）；
  最后一个持有者的释放所解除的挂起，若在完成时无人持有该地址，则拒绝该链接（或让拒绝通过），地址消失（D131）；
  被取用的链接绝不调用 `refused`。路由没有定时器（切片 10 R2）：一次拒绝（`resolve_failed`）、链接已关闭，
  或链接在其握手前关闭，都会使该地址的持有者以该错误 `failed { waiting }`（它们留在其路径上：它的下一条链接会绑定它们）；
  只有出现新持有、`retry`，或一条完成握手的链接在被持有时断开后之一，地址才会再次解析。它返回一个
  `RouteHandle`：`retry(address)` 结束该地址的失败和挂起，并在被持有时立即解析；`recover(address)` 与 `retry` 相同，
  但挂起中的地址保持原样（一次上线（rollout）会让已停止的地址保持停止）；`suspend(address)` 在其有持有者时不为它解析任何东西
  （链接消失后，它们以 `waiting`、"<key>: suspended" 失败），随其最后一个持有者被遗忘，并返回它是否挂起
  （`false`：无人持有它）。`resolve` 在 worker 加载之前返回链接（worker 先连接）：等待其 `load` 可能死锁。
  Chord 只在 `host.close`、心跳和协议错误时自行关闭路由链接。当本宿主经路由链接持有时，它会发送每个持有代表谁
  （`remote/` 中的表）：一个客人的处理器 `ctx.get` 某个 worker 类型时，会以该客人身份到达 worker。
- `host.close(ctx)`：中止每个路由的 `resolve`，先关闭其链接（子链接、路由，然后父链接，不发出 `gone`），
  结束每个远程引用（`released/closed`，挂起的调用随之被拒绝）、每个仍未绑定的请求（等待发布或提供方）
  以及每个等待中的 `host.registry`（`released/closed`，立即，不等下面的慢关闭），然后立即结束每个
  对象（调用以 `released/ended` 失败，`self.tx` 抛出；文档在它完成前仍可读），中止挂起的打开，等待已在进行的结束，
  然后逐个对象排空和关闭，最后变为活的先关（依赖者先于其依赖），原因 `close`。每个调用返回同一个关闭。
  它以一个由抛出的关闭组成的 `AggregateError` 拒绝。它不等待无视其中止的打开：该值到达时会被关闭
  （抛出则为 `close_failed`）。
- `defineFacet<P>(setup)`：`setup(host)` 只声明，同步：`host.serve(Type, factory, options?)` 和
  `host.references(Type)`。切面没有文档、例程、原生或作业（切片 6a）：状态和工作属于
  对象。面向 `P` 的宿主只接受为恰好 `P` 类型化的切面。
- `createHost({ store?, ... })`（切片 6a）：宿主的存储（`store/` 中的 `openStore`），由应用打开、一次
  交给一个打开的宿主（否则 `invalid/args`）并在其之后关闭。后端错误会停止存储：宿主报告一次 `storage_failed`
  并自行关闭。空参数的 `local` 类型随后可以声明 `self.table(definition)`（每个表名一次）、对其的活查询
  （`self.query(table, q, limit)`，见下文）以及持久化文档（`defineDocument(..., { persist: true, checkpointWhen })`）；
  其他类型会拒绝它们（P3），运行时工厂也会拒绝。其激活先加载持久化单例和钉住的键，然后创建或
  迁移其表（期间暂停 `readyTimeout` 截止时间，之后以剩余预算继续），然后运行其活查询，然后绑定其引用。
- `self.query(table, q, limit)`（决策"对对象自有表的活查询"）：`q` 的行（最多 `limit` 行，按它的顺序）的 JSON 可观察量，
  基于该工厂声明的表；它是状态成员、derive 源、`on` 源。在激活时运行（失败会使其 `broken`），并在
  写入该表的对象的每次提交的提交步骤中、在该提交的写入之后再次运行，作为该提交批次中的 diff 发布
  （`store/live-query.ts`）；不写任何表的提交不会运行任何查询（`chord.query.runs` 统计运行次数）。
  对本次尝试保持不变；在声明时拒绝（`invalid/args`）没有正整数 `limit`、查询另一个表或该工厂
  未声明的表的情况。运行失败（某行其代码无法读取）会使其成为失败成员，如同抛出的
  derive：一次失败调用，`query_failed` 一次，下次成功运行时 `[["r", rows]]`；对象保持活。
  它不是原生：重载的重启会在后继激活时再次运行后继的活查询。
- 命名查询（切片 14；`named-query.ts`、`query-reader.ts`、`read-declarations.ts`）：`local` 契约用 `queries(Item,
  { name: argsSchema })` 列出它们；表的所有者为其成员返回 `self.queries(table, { map, reads?, partnerReads? }, { name:
  builder })`（未列出的查询是私有的，以 `[argsSchema, builder]` 给出）。宿主上的任何对象在其工厂中用
  `self.liveQuery(ref.member.name, args, { first })`（`{ rows, more }`）或
  `self.count(ref.member.name, args)`（精确，每次运行读取每一匹配行）读取一个，或在任何地方用 `page(args, n,
  ctx, { after })`。引用的 `queries` 成员在首次使用时生成每个命名查询的句柄（`ReferenceQuery`）
  并作为自有属性保留；其标签在被请求时构建（切片 15 §5）。`args` 可以是可观察量：成员在新实参的读取运行
  之前保留其行。读取者在激活期间打开，在成员检查之后、原生之前（等待中的尝试不持有
  任何读取者）；失败的首次运行会让对象驻留为 `failed { waiting }`，直到之后的运行成功；被拒绝的实参和抛出的 builder 会使其
  `broken`。提供方的重启不会重启其读取者：它们读取后继的查询并给出一帧，行相等时不给出。
  `self.query` 传入命名查询、`self.liveQuery` 传入表，都会抛出并指明另一个。
  **外观（facade）**（决策"外观重新暴露引用的命名查询"，ERNDL-1290，D115；`query-facade.ts`）：
  `queries` 成员可以是一个引用的（`persons: store.persons`），其契约用所有者的实参和条目 schema 列出一个子集
  （在成员检查时检查）；其读取者穿过每个外观读取所有者的声明，并共享所有者的读取。读取者被通知 `instance`、`moved
  { members }` 或 `gone { members }`，只取自己成员的：外观的尝试跟随它重新暴露的每个成员的引用（不是每个
  读取者），并把其源的变化作为该成员的变化传给其持有者；它结束时通知 `gone`，其读取者保留最后的值
  （列表会放开其窗口；其 `more` 是后继的），直到后继的路径被通知。路径上的缺口（读取者再次读取时，
  解析它按路径上的状态回答 `loading`，D125）不是失败：读取者等待下一次移动；路径上失败的提供方或引用
  以及 builder 自身的错误会使其失败，而失败会结束缺口。
- 列表（切片 14，决策"列表是其查询的行，经由一个末端"；`list.ts`、`list-window.ts`、
  `store/window.ts`）：`self.list(name, [[namedQuery, args]], { first })` 为 `{ rows, moreAfter }` 的状态成员
  以及方法返回 `{ value, more }`。列表是从其顺序开头到某个末端位置的查询行（没有末端时是所有行；`moreAfter` 表示
  "它有末端"）：一次存储读取，一个窗口，它按每次提交写入的行跟随该提交（查询语句被限制为某个写入行
  能与之配对的部分）并只改变那些行，以拼接的形式由其帧作为 ops 发送（`store/window-rows.ts`，D61），或对无法
  跟随的写入一直运行到其末端。`more` 把末端往后移 `first` 行。对象按名称跨尝试保留列表的末端
  （`ChordObject.listMemory`）：相同的查询、顺序和实参经由它打开，其他实参则是第一页。目前只支持一个源。拼接的
  ops（放回一个键的行会发送它们自己的 diff）在 `list-ops.ts` 中，与基于有序源的列表共享。整体读取的列表
  （ERNDL-1411）：不带选项的 `self.list(name, source)` 返回 `WholeList<T>`，`{ value }`，基于命名查询或
  有序成员；其页（`WindowPages`，`read-declarations.ts` 中的 `pagesOf`）是 `{ kind: "whole" }`，因此其窗口的
  首次运行读取每一行（`LIMIT -1`）或取源的所有行，它永远没有末端，没有东西向它请求页；其对象根据声明
  不为它保留末端（`ListLifecycle` 的构造函数、`keptFor` 与 `keep`）：它总是整体打开，而有页的后继打开第一页，
  即使它从未显示过值。
- 每个列表的生命周期（D241；`list-lifecycle.ts`）：`ListLifecycle` 是两种列表的基类，持有列表的名称、
  页（每页 `first` 行，或整个列表）、`more` 请求、其对象保留的末端、它读取的东西停止服务期间的缺口，以及它的失败、
  退役、暂停（会结束缺口，D3）、尝试的结束和 `more` 的等待；每个列表保留其窗口和 `ask`。
- 基于有序源的列表（ERNDL-1317，D231，D232；`ordered-source.ts`、`ordered-member.ts`、`ordered-window.ts`、
  `ordered-list.ts`、`sorted-splices.ts`）：本地契约的 `ordered(Row, { key, order, direction })` 成员由
  `self.ordered(attach)` 实现，即另一运行时的行按该成员的顺序排列（其值是整个数组，每次变化是一次带 ops 的调用），
  仅在某个列表读取它时挂接；基于引用有序成员的 `self.list(name, ref.rows, { first })`（`ReferenceOrdered`，
  如同命名查询一样通过绑定解析）为每个列表保留一个窗口：经由一个末端的行，按升序裁剪到它的顶层拼接
  （其他任何内容整体取用），`more` 在其调用时从源的行读取，`moreAfter` 精确。同一提供方对象的多个屏幕共享其源。
  `sortedSplices(before, after, ordered)` 让整体重算的提供方给出其 ops。`self.ordered(attach, {
  project })`（ERNDL-1381）改为持有所有者的值，按其行的顺序，每个窗口投影它显示的值；这样的源会立即应用
  每次调用（从不排队），因此其所有者可以就地拼接。有序源和有序列表的失败在微任务上报告，在失败的调用被应用之后。
  `self.ordered(over, attach)`（ERNDL-1399）为某个可写量持有的值而挂接：该源是它的依赖者，
  每个新值会放开该挂接、把每个窗口重新作为第一页启动（其列表把它移到新输入的读取，`OrderedRead.input`，每个输入一个
  token）并挂接新输入。重新暴露有序成员的外观，以及基于对象自身源的列表，都会被拒绝（列表只能通过指向其提供方的
  引用来读有序成员）。
- 缓存表（ERNDL-1354；`cached-table.ts`、`cached-member.ts`，存储的 `cache*.ts`）：表所有者工厂中的 `self.cache(table, spec)`
  （`AttemptCaches`）检查其 spec，在表准备之后、宿主数据闸门中、对象变为活之前加载每一行（加载失败为 `broken`），
  并随尝试结束（其读取抛出，进行中的加载停止，存储不再使其保持最新；后继会重新加载）；一个尝试的缓存
  共享一个驻留池（interner）和一个提交馈送：`self.subscribeCommit(listener)`（ERNDL-1389；`attempt.ts`，存储的
  `cache-commit.ts`）在改变其中任何一个的每次提交时被调用一次，该馈送由第一个 `self.cache` 或
  `self.subscribeCommit` 创建，随尝试结束，在暂存中不起作用。`cached` 成员由该尝试自己的缓存按名称实现（`checkCached`：名称、自有
  缓存、行、键以及每种声明的形式；重新暴露的引用读取句柄被拒绝）；引用的成员
  （`ReferenceCached`）每个缓存有一个读取句柄，没有自己的读取，在步骤检查的 `read` 处通过
  绑定解析到服务实例的缓存（`resolveCached`），没有时为 `unavailable`。暂存会像激活一样检查 spec
  和成员。
- 准入（切片 14；`admission.ts`、`route-admission.ts`）：远程契约可以声明 `admission: schema`；其
  类型以 `host.serve(Type, (params, principal, admitted, self) => …, { admit })` 提供服务。
  `admit(params, principal, self)` 在每次尝试中最先运行，声明它读取什么（用 `at(key)` 的 `self.get`、
  `self.registry`、`self.derive`、`self.liveQuery`），并返回 `allow(value)` 或
  `deny(reason, message?)` 的可观察量。尝试因这些请求而驻留，并在拒绝时显示 `failed { denied }`
  （`forbidden(reason, { message })`，message 作为给人员的数据放在 `details.message` 中，是决定的一部分；
  不是 `MessageSchema` 的消息会 broken；getter 立即拒绝，依赖者显示该拒绝并随之痊愈，不产生
  `parked_long`）。从其 allow 起，它会按改变它的那一批的 flush 跟随该决定：相等的值（规范 JSON）不改变
  任何东西，仅加载的源保留最后的决定，另一个值封存该尝试（调用 `unavailable`）并由新的一个准入，拒绝则封存它
  （调用 `forbidden/revoked`；其引用保留最后的状态：值、`ref.granted` 及其给出的成员），失败的源或抛出的
  决定会封存它，新尝试驻留为 `failed { waiting }`。重建会保留准入的请求直到下一次尝试的绑定。
  失败的已准入对象仍跟随拒绝（以 `failed { denied }` 取代其失败，保留最后的值，退出在场，不运行其工厂），
  并由另一个允许的值重试。`self.job` 在已准入的工厂中被拒绝。在场从首次 allow 起列出持有者，直到拒绝；
  决定变化的滞留对象会结束。重载的暂存运行新的 `admit`，并仅在准入指纹相等的值下演练新工厂。
  `host.route(Kind, { authorize, resolve, admit })`：路由在解析或转发任何东西之前，对每个主体键和
  地址以持有询问一次决定（只有当它在被确定期间所读的内容都没有变化时才通知裁决）；失败的源让这些持有
  仅绑定在地址的链接上，并在它恢复之前不向新链接转发任何东西；拒绝在上游释放这些持有，允许则让它们显示
  `loading` 并在 `ping`/`pong` 屏障之后再次转发它们（这依赖 `resolve` 返回地址最终提供方的链接）；其 `admit`
  只读取应用 API 拥有的契约。
- `host.deleteHostData(address, ctx, { plugin })`（切片 14）在一个提交中只删除该插件的对象在该地址上拥有的东西：
  它现在提供的那些类型的文档和表。
- 代码无法读取的表或文档（更新的版本、被就地编辑的历史、失败的 `rows` 步骤或
  `migrate`）会使对象 `broken`；活对象的读取失败则在活时失败（`object_failed`），为其下一次尝试保留
  其文档。
- 工厂 `(params, self) => implementation` 用 `self.document`、`self.derive`、`self.get`、`self.open`、
  `self.on`、`self.onLive`、`self.job`（`jobs/`）、`self.registry`、`self.writable` 和 `self.retryOn`（见下文）声明，
  并用 `self.tx` 写入。它每个尝试运行一次。实现恰好具有契约的成员：状态成员是 JSON 可观察量
  （文档句柄、derive、引用成员、常量），方法为 `(args, ctx) =>
  Promise<result>`，或无参数方法的 `(ctx) => Promise<result>`（引用也省略它们：
  `notes.clear(ctx)`）。远程工厂 `(params, principal, self)`（有准入时为 `(params, principal, admitted, self)`）
  获得其对象所属的主体并返回每个成员，tick 给出的状态或事件成员以
  builder `() => …` 给出，仅在获得授权时于工厂之后立即调用；给出的方法仅在获得授权时暴露
  （切片 15 §1.3，D149）。
- **例程**（§14）：`self.on(source, fn)` 和 `self.onLive(fn)` 在对象变为活之后立即在同一轮中启动（该轮中
  被准入的方法调用可能先于第一次 `on` 调用运行），并在它结束时停止：其 ctx 以结束的错误中止，排空等待其运行中的
  调用（每个都在其处理器运行之前被准入：处理器可能在首次 await 之前结束自己的对象）。对象结束后不再启动任何调用，
  而在启动时结束其对象的例程（释放最后一个引用的 `onLive`）之后不再启动任何调用。每个调用获得自己的
  ctx（远程类型为对象的主体，本地类型为宿主的主体；宿主的化身；调用落定时释放的 `ctx.get`）。它们不计入 `host.activity`。
  - 对 JSON 可观察量的 `on`（其 watch 是 Chord 共享的 `Watch`：文档、derive、引用成员、
    常量、Durable 视图）以值调用 `fn(call, ctx)`，其参数为 `{ kind: "value", value, ops, retired }`；对原生可观察量（其 watch 是共享的 `NativeWatch`：
    `ref.state`、注册表值）为 `fn({ kind: "value", value }, ctx)`，如重载的类型所示。失败调用永远不会到达 `fn`：
    例程等待下一个值（失败在发生处报告，derive 的失败为 `derive_failed`）。首次调用以
    `[["r", value]]` 获得当前值，然后每次变化一次调用；调用从不重叠，调用期间（包括首次调用和重试）
    的每次变化都折叠为一次下一次调用（最新的值；对 JSON 是其折叠的 ops，若任何变化是退役则为 `retired`），
    在忙碌调用之后一个宏任务发起，以便其 watch 仍缓冲的每个值先被取走（原生 watch 每个微任务重放一个），
    且没有任何东西会中止它。抛出的调用会被报告（`routine_failed`）并开始退避，调用改变了源时也一样
    （写入自己的源又抛出的处理器永远不会喂给自己）：1 秒后、翻倍到 60 秒，它用最新的值或上次调用的值
    作为整个值调用，若失败的调用带有 `retired` 则再次带上；退避期间的变化会立即调用。任何调用都会取消
    待定的重试，而成功的调用会重置退避。源结束（已结束对象的文档、被释放的引用）会结束例程且不报告；
    无法取得的 watch 会以一次报告结束它（`routine_failed`）。一次退役（Durable 文档的；Chord 自己的文档从
    切片 6a 起以这种方式退役）是一次 `retired: true` 的调用，例程继续。
  - `onLive(fn)` 只被调用一次：返回即结束它，抛出会被报告并在同样的退避之后重启它（至少运行一分钟之后重置）；
    中止（对象结束）不是错误。
  - `sleep(ms, ctx)` 在 `ms` 后完成，并在 `ctx` 中止后以中止原因拒绝，同时清除其定时器和
    监听器（超过 2^31-1 毫秒的延迟会串联定时器）；`untilAborted(ctx)` 在 `ctx` 中止后完成。例程
    和处理器只通过接收其 ctx 的调用来等待。
- 处理器中的 `ctx`（`Ctx<P>`）：`principal`（调用方，如其持有的链接所盖章，或如父链接的持有
  所指明；本地对象的处理器上是宿主的）、`incarnation`（经链接时为调用宿主的，经中继时为源宿主的，
  否则为本宿主的，R20）、`get(Type, params, { readyTimeout? })`（一个引用，以
  `ctx.principal` 视角、带 `ctx.incarnation`，也可经路由；处理器落定时释放；之后
  `get` 抛出 `released`）、中止信号（调用方取消或释放，或对象结束）、遥测（宿主记录时为处理器的
  `chord.method` span）以及 `trace(name, attributes, fn)`（`fn` 在带子 ctx 的子 span 中：
  相同的主体、信号和引用；切片 9）。
- `self.open(open, close, { closeTimeout? })` 返回一个 `Native<T>`：其 `value` 从其 open 落定起直到其 close 开始都可读；
  之前抛出 `not_ready`，之后抛出 `released`。`open(ctx)` 获得一个在尝试被放弃时中止的上下文；`close(value, reason, ctx)` 获得
  `{ kind: "end" | "close" | "reload" }`（end：最后一个引用消失或失败的尝试；close：`host.close`；reload：切片 7）以及一个在其
  `closeTimeout` 中止的上下文。当重试无意义时，从 open 中抛出 `broken(error)`。
- 引用具有契约的成员、`state`、`retry()` 和 `release()`。远程引用具有其普通成员、其 tick 在绑定已授权时给出的成员
  （类型中是可选的）以及 `granted`（它最后一次看到为活的绑定在其版本上给出的 tick 和成员：
  旧消费方的 tick 会回溯历史读取，每个仅当它在那里给出的每个成员都已授权，而此后被移除的成员通过曾给出它的 tick 读取，
  `Target.grantedFor`；在它加载、等待、失败或被拒绝期间以及结束后保留；每个给出的成员在它首次变为活或被拒绝之前都在）。
  它缺少的成员会失败：未授权时为 `forbidden`，否则为 `invalid/member`。
- `ref.state`（首次访问时创建的 `NativeWatchable<RefState>`）：`{ kind: "loading" } | { kind: "live" } | { kind:
  "failed"; cause; retryAt }`（`retryAt`：对象的退避窗口结束的时间，`broken` 或 `waiting` 原因为 `undefined`）`|
  { kind: "ended"; error }`（永久：其持有者释放它时为 `released` 且无原因，其对象结束时为 `released/ended`，宿主关闭时为
  `released/closed`，`forbidden/revoked`）。watch 获得当前状态，然后每次变化；引用结束时它以
  `ended` 结束。引用在各状态下的行为：

  | 状态 | 调用 | 状态成员 |
  | --- | --- | --- |
  | `loading` | 驻留：变为活后按发起顺序发送，每个直到引用的 `readyTimeout`（`unavailable/park_timeout`） | 最后的值；首次绑定前读取抛出 `not_ready`，`watch` 等待首个值 |
  | `live` | 运行 | 可读 |
  | `failed` | 立即以原因的错误拒绝 | 曾变为活的本地对象（它在活时失败，或重试失败）：最后的值，新的 `watch` 在它们处打开，直到新尝试变为活之前没有帧；否则读取抛出原因的错误，已有 watch 保持打开 |
  | `ended` | 抛出其 `error` | 其最后的状态：每个成员的读取在结束时给出的内容（此前读过与否，都在放开前取一次；没有的成员抛出 `error`，自己失败的成员给出其失败，给出的成员也如此，若最后的活动授权缺少它），以及 `granted`；watch 以 `ended` 结束，新的 `watch`、`on` 或 `followMembers` 以 `error` 拒绝 |

  被拒绝的引用以同样方式保留其最后状态（对其 watch 一次 `failed` 调用），直到下一次允许再次绑定它。已结束的引用只保留普通值
  （没有源、实例、副本或批次）；活对象对已结束依赖的 derive 在其最后的值上计算。

  引用变为活之后发起的调用绝不会超过排队中的调用（处理器在它们发送期间发起的调用排在其后）。驻留的调用在即将发送时按其截止时间检查，
  也按它发送时所用的绑定检查；当调用方取消（以原因拒绝）、引用失败（原因的错误）或被释放（`released`）时，它也会离开队列。
- 引用是唯一的间接层（2026-10-29 的决策）：消费方对 `ref.member` 的 watch 和 derive 通过引用的成员挂接
  （`reference-source.ts`），后者把它们直接传给对象实例自己的文档或 derive。当引用的目标变化时（重载、重试或重启后的新实例；
  移除并重新提供后的新对象；另一个授权），它把它们移到那里并发送一帧（从最后值起的 diff，失败之后为整体）。
  当它不指向任何东西时，它保留最后的值：加载期间没有调用，失败期间一次 `failed` 调用；新绑定缺少的成员会失败
  （未授权时为 `forbidden`）。失败的活实例的成员（自己的和重新暴露的）会被跟随，直到它已准入的提交发布，
  然后全部保持（审计 A10），如同重启时排空的实例。引用在键控成员上持有的键（`at(key)`、`watch(key)`）是它自己的
  （`reference-keys.ts`）：只要对象存在，它们就跟随被钉住的实例（成员的规则），在每个新的活实例上重新
  钉住，其最后的值保留到该钉住加载；依赖者工厂的钉住在依赖者变为活之前加载。旧消费方通过实例针对其版本的共享映射读取
  （`adapted.ts`）；它们调用提供方替换的方法时，会在该尝试中运行其 `{ call }`，以该尝试暴露的成员作为 `current`
  （`Attempt.call`），仅当提供方有替代时才保留。
- `ref.retry()`：失败的对象（broken 也是）现在获得一次尝试，跳过其退避窗口；指向它的每个引用都转为 `loading`。一个驻留的
  `failed { waiting }` 会把它传下去（见上文）。其他情况下尝试运行期间被忽略，变为活之后和释放之后也被忽略；经链接时
  它是一条携带跳数预算（`hops`）的 `retry` 消息。
- **事件**（决策"事件：即发即忘的成员"；`events.ts`、`reference-events.ts`）：`self.events<T>()` 声明该尝试的一个 `EventSource<T>`
  （任何工厂；暂存中不起作用；尝试封存后 `emit` 抛出 `released`）；工厂用自己的事件源或引用的事件成员实现事件成员
  （重新暴露：值和 `at` 原样转发）；其他任何东西都会使对象 `broken`。`emit(value)` 是即时的，没有事务工作
  （`await self.tx(...)`，然后 emit），`at` 盖上本宿主的 `Date.now()`。引用的事件成员只有 `on(listener, ctx)`：一个立即安装的订阅，
  无论是否绑定，直到 `stop()`、`ctx` 中止或引用被释放（已释放的引用以 `released` 拒绝，已中止的 `ctx` 以其原因拒绝）。一条规则：emit 在宿主的事件 flush 列表中等待，flush 是首次入队时的微任务；提交同步 flush，因此 flush 之前发布的状态先发送。
  每个绑定在建立时取宿主的 emit 计数器（链接上的持有在其 `bound` 时，引用在绑定到实例并显示其为活时），
  并且只在其保持该绑定期间获得之后的条目：加载、失败或绑定到没有该成员的实例时没有，新实例上不重放任何东西
  （其订阅移到那里），对 emit 之后建立的绑定也没有（同一轮也算）。flush 每条链接和每个来源发送一条 `event` 消息（`remote/`），
  然后在重入屏障之外按条目顺序、再按订阅顺序调用监听器；它们 emit 的内容进入下一次 flush；抛出的
  监听器会被报告（`listener_error`），其订阅结束。事件成员不是可观察量（不是 derive 或 `on`
  源、不是状态成员、不是被跟随的贡献），也不添加在场条目。旧消费方每个 emit 按其版本映射一次
  （`adapted.ts`）；已移除的事件永远不会到达它。没有事件成员的契约每个绑定没有额外开销：其引用上没有事件记录，
  没有事件节点，共享空名称列表。持有者在 `stop()` 之后保留的订阅既不保留其源，也不保留其引用。

规则：

- 每个 (type, params) 一个对象，远程类型则每个 (type, params, 主体键) 一个对象。空参数的本地类型
  从 `load` 存活到 `close`，无论是否失败；其他每个类型从其第一个引用（一次 get、链接上的一次持有）
  到其最后一次释放，无论是否失败。`load` 从不激活远程类型。
- **同宿主引用的主体：** `host.get` 以宿主的主体行事；`ctx.get` 以 `ctx.principal`；远程对象工厂中的
  `self.get` 以该对象的主体行事，本地对象工厂中则以宿主的主体行事。经
  路由链接时它们随持有一起传递；经父链接时父方以本宿主的身份行事（向上是一个边界：
  代表用户对服务器行事的 worker 把用户作为数据传递，由服务器对象决定）。
- **激活**，一次尝试：工厂；单例文档水合；发起其请求（绑定引用、读取注册表）；驻留直到每个依赖变为活（见下文）；
  然后它自己的步骤：按声明顺序依次打开原生（打开者可以读文档、引用和更早的原生，不能读 derive）、挂接被跟随的
  源、检查成员、计算 derive；变为活。自身步骤未在 `readyTimeout` 内完成的尝试（驻留时间不计）会被放弃：其打开者的上下文
  被中止，它打开的东西被关闭（`end`），之后落定的打开会被立即关闭。
- **驻留的尝试**（依赖模型 §3，切片 7a；`dependencies.ts`）：依赖是一个 `self.get` 引用（本地或远程）、一个 `self.registry` 值
  或一个键控钉住（`ref.member.at(key)`，在引用变为活后加载）；`self.follow` 是自己的一步。当其中一个不为活时，
  尝试驻留，其对象显示 `loading`（全部在进行中）、`failed { waiting }` 并带 `unavailable` "waiting for X: <root cause>"
  （X 是第一个失败的；根因通过 X 的消息找到；总是这两者，因此一圈等待的尝试一轮后即落定；在 500 个字符内，
  先裁剪 X 的标签；X 的错误作为 `cause`），或因某个依赖的错误而 `broken` 失败：该依赖因环、因权限（`forbidden`：
  某个 `authorize` 拒绝了它）或已结束而失败。getter 的截止时间以它显示过的最后一个原因拒绝，即使在依赖回落到 `loading` 之后。
  没有定时器运行（没有依赖截止时间、没有退避；`readyTimeout` 截止时间暂停）；工厂不再运行；依赖的每次变化（其状态、按值的新原因、
  其首个结果）都会让它在造成该变化的批次之后再次检查一次；一旦全部为活，它继续自己的步骤，而依赖在此之后离开 `live`
  不改变任何东西。对驻留的 `failed { waiting }` 对象调用 `ref.retry()` 会传递给其失败的依赖（审计 A5）：
  在一个宿主上，一次重试的遍历保持一个已访问集合（菱形会让共享依赖只重试一次）；跨链接时，`retry` 消息携带
  跳数预算（`hops`：从第一个宿主起 16，每过一个宿主减一，为 0 时不发送），因此跨宿主的等待环会把它传一圈直到预算耗尽，
  不启动任何尝试，而跨宿主的菱形可能把共享依赖重试两次（无害）：`broken` 或 `transient` 的会启动一次尝试，
  驻留的会把它传下去，索引中等待的请求保持不动，链接上被拒绝的持有会重跑其启动；`retryOn` 唤醒在驻留期间
  不做任何事。最后一个引用离开的驻留对象会立即结束。
- **防环的编写规则**（依赖模型 §7；环是插件缺陷，而跨宿主同时启动的环只会被报告，`parked_long`）：(1) 工厂只声明对象需要的东西，
  绝不声明反过来需要它的类型；(2) 反向引用和偶发查找放进方法和例程（`ctx.get`）；(3) 数据通过状态和注册表向上流动，
  而不是互相 `self.get`；(4) 服务器上的宿主生命周期对象绝不在其工厂中声明 worker 类型。
- **失败**会成为带 ChordError 的 `FailureCause`；kind 来自失败的地方：工厂、单例的 `initial()`、成员检查（作为状态的
  原生可观察量也算）、首次 derive 计算或依赖环为 `broken`；抛出的 open 或失败的 `self.follow` 挂接为 `transient`，除非它抛出了
  `broken(error)`；`readyTimeout` 为 `transient`；失败的依赖不是依赖者的失败（它以 `failed { waiting }` 驻留，见上文），
  因环、因权限（`forbidden`）或已结束而失败的依赖会使其 `broken`。键控文档的
  `initial()` 在之后的事务中运行，只使该事务失败。环（`a(1) → b(1) → a(1)`）会使其上的每个对象失败。
- **重试：** 每个对象一次只有一个尝试。transient 失败按身份退避后重试：1 秒、翻倍到 60 秒，成功即重置；其窗口内某个身份的
  新对象会等待窗口结束。broken 失败只由 `ref.retry()`（以及重载，切片 7b，`retryOn`，切片 8）重试；其结束之后的新对象
  立即尝试。失败的尝试在其原生关闭后释放其引用；下一次尝试创建新的引用。失败依赖的依赖者完全不重试：
  它驻留，并在依赖变为活时继续（自己没有退避）。
- **结束：** 立即拒绝事务，并以 `released` 拒绝运行中调用的调用方，中止其处理器的上下文，例程和作业运行的也一样
  （其等待者被拒绝）；然后排空（处理器、例程调用和运行自己的 promise，包括运行的 `finish`，最多到 `closeTimeout`）、
  按相反顺序关闭原生（每个最多到其 `closeTimeout`；抛出永远不会阻止其他）、丢弃文档（在此之前可读）、分离
  derive、释放引用、结束对其成员的每个 watch（`ended`）。该身份的新实例或尝试只在此之后开始；get 会等待。
- 调用先按绑定检查方法（给出的未授权方法为 `forbidden`，否则 `invalid/member`），然后按提供方的当前版本检查实参
  （`invalid/member`、`invalid/args`）；在一个宿主上，实参和结果按引用传递。
- **释放**以 `released` 拒绝通过引用发起的调用，并中止其处理器的上下文，在一个宿主上和经链接时都是如此。get 需要提供方的
  版本和指纹（`contract_mismatch`、`waiting`）；未提供的类型是 `unavailable`（`waiting`）；两者都等待到 getter 的截止时间；
  已关闭的宿主是 `released`。
- 通过引用取得的 watch 在引用被释放时结束，即使其他方仍使对象保持存活。
- 失败的错误会在其 `stack` 被读取之前让栈帧的接收者保持存活（V8），其中包括它失败的尝试（原生已关闭、文档已丢弃）。
  对象保留最后一次失败的错误，直到它变为活或结束；应用记录 `onError` 收到的错误并丢弃它们。

原生的模式（文档，无需构建任何东西）。在有进行中工作时重启原生（R16）：一次重启（重载，切片 7）关闭旧原生，
然后打开新原生，一个接一个。两种模式让进行中的工作保持存活：

- **后台排空：** `close` 分离旧资源并立即返回；资源在其工作结束时就地自我释放，或最迟到原生 `closeTimeout` 之后
  （代码模式的沙箱）。然后 Chord 立即打开新原生；调用方在开始时查找当前资源（每次使用时 `watcher.value`）。
- **经注册表替换**（切片 8）：资源是一个注册表贡献；读取者总能找到当前的那个，而必须等待的读取者会可取消地等待，直到有一个存在。

跟随迁移（设计 §6）的原生完全不重启：该原生是一个稳定管理器，只打开一次；会话位置上的例程（切片 5）
切换它管理的资源（被监听的目录）并递增一个世代，因此来自旧位置的迟到事件会被丢弃。

可运行示例，每个一个主题，位于 `test/examples/`（从 `packages/chord` 用
`node --conditions=source --experimental-strip-types test/examples/<file>` 运行）：`01-objects.ts`（契约、切面、
引用、调用、生命周期）、`02-documents.ts`（单例和键控文档、事务、简写）、
`03-derives.ts`（derive、`mapShared`、对其他对象的 derive）、`04-watches.ts`（帧、忙碌监听者的折叠、
退役、取消、释放）、`05-errors.ts`（无效实参和参数、未知成员、契约不匹配、已释放的引用、
环、抛出的工厂）、`06-natives.ts`（按顺序打开、`not_ready`、关闭原因、抛出和缓慢的关闭）、
`07-failures.ts`（transient 和 broken 失败、退避、依赖恢复、`readyTimeout`、启动屏障）、
`08-remote.ts`（两个宿主、共享存储上按主体的 tick 成员、副本）、`09-calls.ts`（经链接的调用、
字节、错误、`ctx.principal`、取消、释放）、`10-drops.ts`（任何链接之前的持有、`ref.state`、驻留的
调用、一次断开和重新持有）、`11-linger-and-retry.ts`（`linger`、失败的引用、`ref.retry()`）、
`12-routes.ts`（地址、宿主地址、到进程内 worker 的路由、客人的 `ctx.get` 经它到达）、
`13-relay.ts`（标签页、服务器和经 WebSocket 与 IPC 的 fork worker、worker 经其核心
切面传入的启动数据、§18）、`14-flow-control.ts`（慢的标签页：在提供方处折叠，以及经中继在 worker 处按来源折叠，同时快的标签页继续
接收）、`15-revocation.ts`（一个被撤销的授权：其标签页的链接关闭，其在
worker 上的对象结束）、`16-presence-and-activity.ts`（来自 `host.references` 的观看者计数、离开、主管
监听的活动）、`17-limits-and-compression.ts`（压缩或不压缩的 500 KB 快照、超过限制的部分、
压缩炸弹）、`18-routines.ts`（带重试的协调式 `on`、带 `sleep` 的周期性 `onLive`）以及
`19-jobs.ts`（带限流状态文档的 shell 作业、`running` 的按主体视图、一次中止和一次链式
作业），以及（切片 6a）`20-tables.ts`（表、写入、页、计数）、`21-persisted-documents.ts`（跨两个
宿主、同一存储文件的文档）、`22-migrations.ts`（`evolveTable` 和激活时的即时迁移）、
`23-keyed-watches.ts`（`watch(key)`、`at(key)`、`retired` 标志）、`24-keyed-members.ts`（被消费方按
键钉住的键控成员）以及 `25-export-import.ts`（JSONL 中的归档和一次导入），以及（切片 7a）
`31-parked-dependencies.ts`（缺失的提供方到达：显示原因，没有定时器）和 `32-startup.ts`（两个
在启动时本会死锁的宿主），以及（事件）`67-events.ts`（一个不断滴答的服务器对象、两个客户端、一个慢的客户端的
事件被丢弃而其状态整体到达）。

## 面向 Chord 的各层（`internal.ts`）

供 `remote/` 使用：`ChordHost`（`place` 决定到达的持有去哪里，此处还是经路径中继；`serving` 找出在此放置的持有绑定到的
对象；`relays` 和 `relayOrigin`（本宿主按编号为其转发持有的那些来源）；`published`、`index`/`unindex`（未绑定索引）、
`closing`、`linkOpened`、`unlink`）、`AnyHost`（无论主体类型如何的宿主：`ChordHost<P>` 在 `P` 上不变）、
`Target`（绑定所绑定的东西，由 `ChordObject` 和 `remote/` 的 `RemoteObject` 实现）、
`ChordObject`（`state`、`retry`）以及 `Holder`（持有对象的东西：一个绑定，或链接上的一个持有：对象的 `state` 变化时调用
`moved()`，新的持有者也会自己读取它；`end(error)`）、`Binding`（`moved`、`end`）、
`CheckedParams`、`Caller`（引用创建者或持有来源的主体和化身）、带 `LOADING`、`LIVE` 的 `RefState`、`RetryWalk` 和 `retryWalk`（本宿主上一次重试的遍历，带其跳数预算）、`Serving`（在此放置的持有绑定到什么，或它为何等待）以及
`UnboundRequest`（未绑定索引所持有的东西）。`ChordHost` 上还有供 `remote/` 使用的：`revoke`（父方的 `revoke` 消息）、`compression`、`count(kind,
delta)`（保活计数）、`cycle(chain, id, closing)`（用标签命名一条链的 `invalid/cycle` 错误）、
`unplaced`（因部分超过限制而失败的远程引用的路径）以及 `pathOf(Type, params, principal)`
（在 `retry` 时重新放置一个）。

目录内部：`ChordHost`（类型、按身份索引的对象、切面、批次、退避映射、新实例等待的结束、
其链接和心跳定时器、其路由和父路径、发布和未绑定索引；`reference` 创建请求的绑定，`bind` 把它绑定到此处的对象或经
路径的远程对象，或让它等待，`acquire` 为调用方取得一个）、`UnboundIndex`（尚不能绑定的请求，按名称索引）、
`UnboundClock`（`unbound_long` 报告：尚未报告的等待按启动顺序排列，最早的等待一个定时器）、
`checkDependencies` 和 `ParkedLong`（驻留尝试的依赖说明了什么；`parked_long` 报告）、
`Destination`（引用或到达的持有去哪里，按地址：此处、路由的路径或父方的；在此服务的持有是否
在此放置）、`Route`（每个路由 kind 一个：按地址的 `Path`，至多一个运行中的
`resolve`，其失败和挂起；地址在其有持有者、一条链接或一个运行中的 `resolve` 期间保留）、
`ChordObject`（每个身份一个：其跨尝试的状态（驻留尝试所显示的内容）、其首个结果、持有者、
驻留期间传递的重试、用其实例 id 和创建时所用链进行的环检查、滞留、结束和撤销、其运行中和正在结束的作业运行的计数，
后者像引用一样使其保持存活：`countRuns`、其活期间的贡献及其唤醒信号）、`RetryWakes`（对象的 `retryOn` 订阅）、
`RootScopes`（打开的 `host.root` 作用域，每个只封存一次）、`Activity`（`host.activity`：计数器，每个微任务轮次一次发布）、
`References`（一个类型的在场列表）、`RevocationKeys`（每个主体的键，在 `WeakMap` 中）、
`Attempt`（一次激活：它是工厂的 `self`，运行带失败种类的各步骤、接受调用、在变为活后启动其例程和作业、
排空和关闭）、`Routines`（某个所有者的例程：先声明，然后为 `RoutineOwner` 启动一次；每个 `on`
用监听器从不抛出也从不等待的 watch 跟随其源：它保留最新的帧，JSON ops 由 Delta 的 `PendingOps`
折叠，例程从中一次发起一个调用，首次调用和重试也算；其状态是带标签的：启动中、空闲、调用中、带定时器的退避、已结束）、
`sleep`、`NativeHandle`（一个原生：打开一次、关闭一次，迟到的值会被立即关闭；`within` 限定关闭或排空）、`Backoff`（按身份的
窗口以及每个何时结束，不持有对象）、`Binding`（引用到其对象或远程对象的链接：其状态、声明它的对象、
其按引用的 watch、事件 tap、调用、驻留的调用以及状态的等待；被释放后只保留其名称）、`HostEvents`（`host.events`：emit 计数器、
等待事件 flush 的列表、flush：访问 tap、发送链接消息、然后调用监听器）、`EventNode`（事件源
及其 tap，每个是某个绑定的计数器值和投递：`OwnEventSource`、`ReexposedEvents`、旧
版本的 `MappedEvents`、远程对象的成员）、`Subscription`（`on` 的监听器直到停止）、
`ReferenceEvents` 和 `ReferenceEventTaps`（引用的事件成员，以及每个用到的成员的订阅和
在其指向的实例上被挂接的重新暴露节点）、`ParkedCalls`（引用在加载期间发起的调用队列，每个一个定时器）、
`ReferenceState`（`ref.state`，一个原生源：其原生 watch，每次变化都会通知；对其的 derive
被标记）、`CallContext`（处理器或根作用域的 `ctx`）、`withLinkedAbortSignal`（调用或 get 的上下文，由调用方和某个长期信号
（其引用的或该尝试的）中止，仅在它落定前关联：在 Node 24.16.0 之前，`AbortSignal.any` 在其源存活期间为每次调用保留清理条目）、`grantedImplementation`（远程工厂的返回为某个授权暴露的内容：共享、冻结、空原型上的对象，提供方有替代时它会作为 `current` 得到该替代）、`checkImplementation`（成员
检查，包括重新暴露的 `queries` 成员对照其源的 schema）、`QueryFacade`（外观的尝试
对其源的命名查询所跟随的内容）、`setUp`（运行一个切面的 setup）、
`resolveWatchable`（成员检查，Q14）、`contributionOf`（Chord 跟随的贡献，环检查）以及 `nextDelay`（每个退避共享的 1 秒到 60 秒翻倍）。环检查用已访问集合跟随激活对象的等待，
与等待数呈线性。
