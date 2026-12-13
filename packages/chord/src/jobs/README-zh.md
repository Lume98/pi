# jobs

内存中的 job（§15，slice 5）：一次调用启动、存活超过该调用的自有工作（owned work），采用 Durable 的三明治
结构：intent（一个事务）、run（任意效果）、finish（在当前代码上的一个事务）。持久化是 slice 6，重载规则是
slice 7。

## 面向应用（`index.ts`）

```ts
import { defineJob } from "./index.ts";

const ShellState = defineDocument("chat.shell.state", { schema: obj({ output: str() }), version: 1, initial: () => ({ output: "" }) });
const ShellJob = defineJob("chat.shell", {
	version: 1,
	args: obj({ command: str(), author: Author }),          // closed, JSON only: checked at every start
	result: obj({ exit: int(), output: str() }),            // not validated
	state: ShellState,                                      // optional: one document per run
	concurrency: 1,                                         // optional: running plus finishing runs per object
});

host.serve(ChatStore, (_, self) => {
	const entries = self.document(Entries);
	const shell = self.job(ShellJob, {
		run: async ({ command }, ctx) => {                  // outside transactions; ctx.jobId, ctx.state
			const out = new OutputBuffer({ maxBytes: 64 * 1024, maxLines: 2_000, retain: "tail" });
			const write = async () => { const text = out.snapshot().text; await ctx.state.change((d) => { d.output = text; }, ctx); return text.length; };
			const progress = new Progress(write, report, 100);   // the author throttles state changes
			try { return { exit: await runProcess(command, ctx.abortSignal, (chunk) => { out.push(chunk); progress.mark(); }), output: out.snapshot().text }; }
			finally { await progress.stop(); await write(); }    // the last output reaches outcome.state, after an abort too
		},
		finish: async (outcome, tx) => {                    // one transaction with the cleanup: only `await tx.*`
			(await tx.draft(entries)).list.push(entryOf(outcome));
			tx.start(notify, { text: outcome.args.command }); // chaining: atomic with this outcome
		},
	});
	return {
		shells: shell.running,                              // a JSON watchable: views filter it
		runShell: async ({ command, author, requestId }, ctx) =>
			(await shell.start({ command, author }, ctx, { key: requestId })).id,
		abortShell: async ({ id }) => { shell.abort(id); return null; },
	};
});
```

- `defineJob(name, { version, args, result, state?, concurrency?, accepts?, persist? })`：`args` 是封闭的
  （每个对象 `additionalProperties: false`）且不含 `bytes()`（`running` 携带它们）；`state` 是一个单例定义；
  `concurrency` 是正整数；`accepts` 为 `{ [older version]: { args, result } }`，两个都是函数，现在就会检查，
  从 slice 7 起使用；`persist: { resume: "rerun" | "abandon" }` 在 slice 6 之前被拒绝。声明失败时抛出
  `Error` 并指出路径（`chat.shell.accepts[2]: not an older version`）。
- 在对象的工厂中（不在 facet 中）`self.job(Job, { run, finish? })`，每个 job 名称一次：一个 `JobHandle`。
  - `start(args, ctx, { key? })`：在对象所在线上执行一个事务；提交后以 `Run { id, outcome(ctx) }` 解析。只有
    存活的对象接受 start（之前为 `not_ready`，结束后为 `released`）。
  - `self.tx` 内的 `tx.start(job, args, { key? })`（以及 `finish` 中）：同样，与事务的其他写入一起；立即返回
    其 `Run`。被丢弃事务的 `Run` 以 `released` reject。
  - 顺序：先检查 args（`invalid/args`；每个定义一次编译后的检查）；若某 key 属于未落定的运行（包括同一事务中
    更早启动的、以及被阻塞的），则返回该运行，不比较 args；达到 `concurrency` 上限（运行中和正在 finish 的运行
    加上事务中更早的 start）时为 `unavailable/busy`；然后是运行（id 为 uuidv7）及其状态文档（`initial()`）。
    该事务正在为其执行 `finish` 的运行不计入这两者：`finish` 可以再次启动同一个 job，甚至用同一个 key，并得到
    一个新运行。只做去重的 start 不提交任何东西。
  - `outcome(id, ctx)`：等待一个未落定的运行；已落定或未知的 id 以 `gone` reject。
  - `abort(id)`：触发运行中运行的信号（在 `run` 开始之前也是：它以已中止状态开始）；丢弃被阻塞的运行（没有
    `finish`；其 record、key 和状态文档都被移除；`job_dropped`；其等待者以 `aborted` reject）；对正在 finish
    的运行和未知 id 忽略。
  - `running`：每个未落定运行一个条目，按 start 顺序，`{ id, version, key?, args, state, phase: "running" |
    "finishing" } | { id, version, phase: "blocked", reason: "finish_failed" }`（`state` 只在有状态文档时出现）。
- `run(args, ctx)`：`ctx` 是处理器的 `Ctx`（远程类型是对象的 principal，本地类型是 host 的；host 的
  incarnation；`ctx.get` 在 `run` 落定时释放）加上 `jobId`，若有状态文档还有 `state: { value, change(fn, ctx) }`。
  其 abort 信号在 `abort(id)`、对象结束和 `host.close` 时触发。`ctx.state.change(fn, ctx)`：一个只起草该运行
  文档的事务，在去掉其 abort 信号的 `ctx` 下（运行自身的 ctx 也可以），在 `run` 运行期间（abort 之后也可）被
  接受，一旦落定则以 `released/settled` 拒绝；在 `run` 落定之前获准的变更会在 outcome 被记录之前提交。每个
  变更都是一次提交（被观察时也是一条消息）：请限流并 await 或捕获它们。
- Outcomes：`{ id, args, state } & ({ kind: "done", result } | { kind: "failed", error })`，`error` 为
  `{ kind: "threw", error }`（`run` 抛出：上报 `job_failed`；任何非 ChordError 或 PluginError 的错误会变成
  `internal` 的 PluginError，并携带其消息）或 `{ kind: "aborted", reason: "abort" }`（`run` 在其信号触发后抛出；
  abort 之后返回的 result 会保留）。
- `finish(outcome, tx)` 在 `run` 落定时运行（`phase: "finishing"`）；其提交删除 record 和 key，并 retire 状态
  文档；没有 `finish` 时提交只做清理。抛出不会改变任何东西：1 秒后重试，翻倍至 60 秒，每次失败上报
  `job_finish_failed`；连续五次之后该运行变为 `blocked`：outcome、state 和 key 保留，不计入 concurrency，其
  等待者继续等待（它们自己的 ctx 会结束等待）。
- `run.outcome(ctx)` 在 `finish` 提交后解析；调用方的 ctx 只结束其等待，之后不再保留它的任何东西（不对其信号
  注册监听器）。被保留的 `Run` 用运行如何落定来回答迟到的等待；rejection 的错误会保留其栈的接收者（结束该运行
  的事务），直到其 `stack` 被读取（V8），与所有错误一样。
- Keep-alive：运行中和正在 finish 的运行让对象保持存活（是一个计数，不是引用：绝不出现在 `host.references`
  中）；没有引用的对象在其最后一次运行落定后结束（在其 `linger` 之后），并丢弃被阻塞的运行（`job_dropped`）。
  运行在其 start 的提交步骤中被计数，在提交发布之前（发送时关闭的 link 可能释放最后一个引用），也在同一提交的
  任何运行落定之前（链式启动另一个 job 的 `finish` 让对象保持存活）。对象 linger 期间启动的运行会让它继续
  存活。`host.activity.jobs` 对它们计数。
- 对象的结束（revocation、`host.close`、最后一次 release）：运行的信号以结束的错误触发，drain 等待 `run` 和
  当时正在运行的 `finish`（受 `closeTimeout` 限制；在 `run` 运行之前获准，而它可能结束自己的对象），
  此后不再有任何 finish（其提交被拒绝，不上报），等待者以结束的错误 reject；被阻塞的运行在每个结束时都被丢弃
  （`job_dropped`）。`running` 之后读取为 `released`，不保留任何运行。

## 面向 Chord 的层（`internal.ts`）

- `Job`：一个对象的一个 job（`Attempt` 为 `self.job` 创建它）。对象存活后 `live()`，结束时 `seal(error)`，
  其文档被丢弃时 `end()`；`stage(tx, args, ctx, options)` 是 `start` 与 `tx.start` 在事务内的工作。其记录只在
  暂存变更中改变（`documents/` 的 `Staged`）：`create`、`outcome`、`delete`、`block`、`drop`，在提交步骤中被
  采纳（新的运行在那里计数）；提交之后的操作会启动 `run`（排队，在事务落定之后）、让等待者落定、取消运行计数
  并上报。job 只在记录了什么时才暂存（`Transaction.staged` 读取它目前暂存的内容）。
- `JobOwner`：job 对其对象所需要的东西：label、host、caller、对象的 context（不含 abort 信号）、documents、
  `admit`（drain）和 `countRuns`（keep-alive 与 `host.activity.jobs`）。
- 内部：`JobRun`（一个运行：record、phase、其当前的 `Invocation`、`running` 条目、覆盖其可分离等待者的 `Run`
  句柄；一个 `Invocation` 是 `run` 的一次调用，带有自己的 seal token、abort 信号和 join，由其 ctx 及其落定
  捕获，因此被 seal 替换掉的 invocation 绝不会为下一个写入或记录）、运行状态（按运行 id 的带 key
  `DocumentHandle`，与 `self.document` 的区分开，缺失期间绝不起草）以及 `Running`（`running` 的列表，每次变更
  复制一份；被观察时它记录每次变更的 op，运行的 state op 在其条目下重新定路径，每批作为一帧投递）。

持久化的 job（slice 6b）：`local` 类型中、参数为空的 `persist: { resume: "rerun" | "abandon" }`。每个未落定
运行的 record（`stored.ts`）是 `chord.jobs` 中的一个文档，其 state 是 `chord.job-states` 中的一个
（`persisted.ts`、`run-states.ts`）；运行在 `run` 之前被预留（`running`），崩溃后计数（连续五次以
`restart_limit` 结束），由 close writer 在 drain 之后写回 `stopped`，在下一个存活 attempt 中恢复（按
`resume`）；record 每个对象加载一次，只在加载失败后再次加载，其他版本或 fingerprint 的 record 在其 state 被
解码之前就被阻塞；`abort(id, ctx)` 被存储并加入当前 invocation；
`ctx.state.change(fn, ctx, { persistence: { kind: "deferred" } })` 保留一个变更（其 op 折叠在 `PendingOps` 中），
直到下一个立即变更、outcome、close writer 或它的截止时间（每个对象一个定时器）。
