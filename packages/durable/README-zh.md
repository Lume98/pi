# @earendil-works/pi-durable

> **实验性。** API 在版本之间可能随时变更。

一个持久化的 agent harness。会话、模型轮次、工具调用以及你自己的状态，都会在展示之前先提交到存储。如果进程在一轮中途死亡，重新打开存储会从停止处继续工作；进程死亡时正在进行的模型请求算作一次失败尝试并被重试，因此一直杀死进程的请求最终会终止（见[持久化与恢复](#persist-and-resume)）。

基于 [`@earendil-works/pi-ai`](../ai/README.md) 实现模型访问，基于 `@earendil-works/chord` 实现文档状态。

## 目录

- [安装](#installation)
- [快速开始](#quick-start)
- [概念](#concepts)
- [持久化与恢复](#persist-and-resume)
- [扩展](#extensions)
- [工具](#tools)
- [代码模式](#code-mode)
- [系统提示词](#system-prompt)
- [每个会话的 agent](#per-conversation-agent)
- [设置](#settings)
- [环境](#environment)
- [重载](#reload)
- [观察会话](#watching-a-conversation)
- [忙碌的会话](#busy-conversations)
- [重置与交接](#reset-and-handoff)
- [压缩](#compaction)
- [Agent 事件（实验性）](#agent-events-experimental)
- [钩子](#hooks)
- [更多会话与分叉](#more-conversations-and-forks)
- [中止与子代理](#abort-and-subagents)
- [子任务](#child-tasks)
- [任务图](#task-graph)
- [你自己的状态](#your-own-state)
- [用量与成本](#usage-and-cost)
- [存储](#storage)
- [错误](#errors)
- [示例](#examples)
- [设计文档](#design-documents)

## 安装

```bash
npm install @earendil-works/pi-durable @earendil-works/pi-ai @earendil-works/chord
```

## 快速开始

```typescript
import { BACKGROUND_CONTEXT } from "@earendil-works/chord/context";
import { createModels } from "@earendil-works/pi-ai/models";
import { openaiProvider } from "@earendil-works/pi-ai/providers/openai";
import { AssistantEntry, createRegistry, Harness, MemoryStorage } from "@earendil-works/pi-durable";

const context = BACKGROUND_CONTEXT;

const models = createModels();
models.setProvider(openaiProvider()); // reads OPENAI_API_KEY

const harness = await Harness.open(new MemoryStorage(), { models, registry: createRegistry() }, context);
const root = await harness.root(context, { agent: { model: { provider: "openai", modelId: "gpt-6-sol" } } });

const submission = await root.submit({ type: "input", content: "What is the capital of France?" }, context);
const settled = await submission.wait(context);
if (settled.status === "done" && settled.type === "input") {
	const answer = await root.commit((tx) => tx.entry(AssistantEntry, settled.answer), context);
	console.log(answer?.model?.[0]);
}
await harness.close(context);
```

发生了什么：

- `Harness.open()` 在一个存储后端之上打开一个 Session。`MemoryStorage` 把所有内容保存在内存中。
- `root()` 返回根会话，首次使用时按给定的 agent 选项创建。会话是不可变条目的记录。
- `submit()` 持久地接纳你的输入并返回一个 `Submission`。内置的 generation 任务调用模型并追加回答。
- `wait()` 在输入得到回答（`done`）或失败（`unanswered`，带原因）后兑现。

每个异步调用都接收一个 Chord `Context`，它携带取消信号和当前的 `TelemetrySpan`。`BACKGROUND_CONTEXT` 从不取消，并使用 NOOP span。Harness 拥有根适配器；适配器从不存储在 `Context` 中。取消一次等待只会取消该等待，绝不会取消工作本身。

`HarnessOptions.identity` 设置模型请求如何向提供商标识应用（pi-ai 的 `ClientIdentity`），它合并到 `DEFAULT_HARNESS_IDENTITY`（`{ attribution: PI_ATTRIBUTION }`：OpenRouter、NVIDIA NIM 和 OpenCode 的 attribution 头会标明 pi）之上。它作用于 generation、压缩、钩子和工具，并覆盖宿主创建 `Models` 时使用的身份。传入你应用的 attribution，例如 `{ attribution: { name: "my-app", url: "https://my-app.example" } }`，或传入 `{ attribution: null }` 以不发送任何内容。

`HarnessOptions.telemetry` 接受来自 `@earendil-works/pi-telemetry` 的、由宿主拥有的 `TelemetryContext`，可带 `propagation` 和 `metrics` 能力；省略时为空操作。包根导出的 `DURABLE_TELEMETRY_SCHEMA` 描述了它的类型化 span、事件和指标。属性只包含 ID 和控制元数据，绝不包含消息、参数或结果；ID 指向记录。

- `pi.durable.submit` 覆盖公开的 submit 调用及其提交；对 `admit(tx, draft)` 只覆盖接纳部分，在你提交被存储之前其 `result` 是暂定的，而提交的事件归入你提交的 context。每个输入开启一条新的根 trace，并链接到调用者当前的 span；写入是调用者的子 span。重复的 `requestId` 会保留原有的 submission 和 carrier。内部接纳（例如压缩写入）在各自 phase span 上发出事件，不带 submit span。
- `pi.durable.phase` 覆盖每个任务的一次 run 或 abort phase，包括该 phase 的决策提交，但绝不包括下一个 phase、持久等待或重启。其属性标识任务、phase、存在时的 attempt、`resumed` 和结果。工具 phase 还标识工具和调用。嵌套任务和后台压缩继承创建它的 phase；模型请求会收到该 phase 的 context。钩子不增加 span。
- 失败的 phase 结果会把状态设为 error，并带上固定类别（`task_faulted`、`task_failed` 或 `task_orphaned`）以及结果的诊断消息，截断到 500 个字符（孤立任务则为原因）。诊断可能包含调用者的内容；不记录错误详情或异常名。`aborted` 结果保持状态 `ok`，包括因关闭或取消而中断。
- 每个 `onReport` 报告还会在其当前 span 上发出 `pi.durable.report` 事件。没有 span 时，NOOP span 会丢弃该事件；不会创建根 report span。只记录 `type`（报告的 `kind`）、可选的固定 `reason`、`extension` 和 `task.id`；不包含错误负载。`pi.durable.reports` 仅按 `type` 统计所有报告，包括没有 span 的。时钟失败的报告没有 phase context。`onReport` 回调保持不变。
- 已提交的条目和已结算的 submission 发出 `pi.durable.entry` 和 `pi.durable.submission`。已提交的运行中 phase 变更发出 `pi.durable.checkpoint`；从存储结果应答的嵌套调用发出 `pi.durable.replay`。
- 传播会把可选的不透明 `trace` carrier 存入 submission 和任务的 JSON 中，无需存储迁移。Phase span 会提取其任务存储的 carrier，缺失或未知时从适配器根开始。`TaskOptions.trace` 在缺失时继承创建者的 carrier，接受显式的 carrier 覆盖，或使用 `"root"` 从适配器根开始且不存储 carrier。为多个排队输入启动的一次 run 采用第一个输入的 trace；其首次调用的 phase span 通过不可变的任务 `links` 链接到其他输入。steer 保留在运行中的 trace 内，其 submit span 链接到该 run 存储的 carrier。被重新打开的任务的首次调用在同一条 trace 中带 `resumed: true`。
- 指标记录 `pi.durable.phase.duration`（毫秒；任务、phase、结果）和 `pi.durable.tasks.active`（存活任务；任务名），不带记录 ID。关闭 Harness 会释放其活跃计数。

## 概念

- **Harness**：一个打开的存储，加上在其上运行 agent 的机制。所有变更都经由一条原子提交链，任何内容在提交被存储之前都不会被展示。
- **会话**：一份记录。`root()` 在首次使用时创建根会话；你可以创建更多会话并分叉它们。`Conversation` 句柄不持有状态；按 `id` 比较句柄。
- **条目**：一条不可变的记录，例如用户消息（`pi.user`）、模型响应（`pi.assistant`）、工具结果（`pi.tool-result`）、系统提示词变更（`pi.system`）、重置（`pi.reset`），或你自己的类型。模型看到的是从最新一次重置起的条目。
- **提交**：一次原子写入。`conversation.commit((tx) => ...)` 可以一起追加条目、编辑文档和创建任务；要么全部存储，要么全不存储。
- **文档**：与记录一同存储的类型化 JSON 状态，在提交中变更。内置文档保存每个会话的 agent 选项（`pi.agent`）、面向提供商的会话身份（`pi.provider`）、运行中的 generation 和工具（`pi.live`）、排队的 submission（`pi.inbox`）以及花费（`pi.usage`）。
- **任务**：一个持久的状态机，在每一步保存检查点，因此重启后的进程从最后一个检查点继续。每个任务都有所有者：它的会话，或另一个任务。Harness 以内置任务的形式运行回答：`pi.generation` 调用模型，拥有其工具调用的 `pi.tool` 任务，等待它们，并把 run 交给下一个 generation。
- **Submission**：你交给会话的东西，要么是用户输入，要么是要写入的条目，你可以等待它。
- **轮次与 run**：一个轮次是一次模型响应及其工具调用；一个 run 是从某个输入到其最终回答的各轮次。run 进行期间会话处于忙碌状态。
- **扩展**：命名的工具、系统提示词片段、钩子、包装器和任务的集合。
- **注册表**：本进程安装的扩展。它可以在 Harness 运行期间变化；新工作使用新状态。
- **Agent**：会话运行所用的配置：模型、思考级别、选中的扩展、工具、指令和工作目录。按会话以名称形式存储在 `pi.agent` 中，每次使用时对注册表解析。

一个得到回答的输入，以条目和任务表示：

```text
submit(input) → pi.user
  pi.generation → pi.system (only if the prompt or tools changed), pi.assistant (tool calls)
    pi.tool × n → pi.tool-result × n   (owned by the generation, which waits for them)
  pi.generation → pi.assistant (answer) → submission done
```

## 持久化与恢复

使用 SQLite 或 JSONL 存储，让会话在重启后仍然保留：

```typescript
import { openNodeSqliteStorage } from "@earendil-works/pi-durable/storage/sqlite/node";

const harness = await Harness.open(await openNodeSqliteStorage("./session.sqlite"), { models, registry }, context);
const root = await harness.root(context); // the same root as last time
harness.resume(); // continue any run the last process left unfinished
```

被崩溃或关闭打断的工作会保持待处理。`resume()` 启动任务调度器；提交或等待也会启动它。只展示由另一个进程驱动的会话的进程，用 `readOnly: true` 打开它：打开不会恢复任何东西，并且每次写入、`resume()` 以及每个会运行任务的调用都会以 `ReadOnlySession` 拒绝。该选项覆盖 Harness，而不覆盖在它之前打开的存储：JSONL 存储也要用 `openNodeJsonlStorage(directory, context, { readOnly: true })` 打开，因为可写方式打开 JSONL 会修复写入者可能正在追加的文件（见[存储](#storage)）。SQLite 存储照常打开：SQLite 的文件锁使它在写入者旁边保持安全。每个会话在 `pi.provider` 中都有自己的持久化 UUIDv7，它作为 `sessionId` 转发给 pi-ai，用于提供商提示缓存和会话亲和性。它在重新打开、重试、重置、压缩和模型变更后依然保留；子会话或分叉会获得新的身份。旧版会话在首次 generation 或压缩请求之前会获得并持久化一个身份。

用相同 `requestId` 重试的 submission 会返回已有的 submission，而不是提交两次：

```typescript
const submission = await root.submit({ type: "input", content: "Hello", requestId: "greeting-1" }, context);
// After a restart: the same request ID finds the same submission.
const again = await root.submit({ type: "input", content: "Hello", requestId: "greeting-1" }, context);
// again.id === submission.id
```

`harness.submission(id)` 按 ID 重新获取一个 submission，例如在重启后等待它。

### 睡眠与唤醒

任务通过让 phase 以睡眠状态结束来等待时间。睡眠会被存储，因此任务在此期间不持有调用，能挺过重启，并在 Harness 时钟到达 `until` 时从检查点恢复：

```typescript
const Reminder = defineTask<{ text: string; at: number }, { phase: "wait" } | { phase: "deliver" }, null>({
	name: "app.reminder",
	version: 1,
	initial: () => ({ phase: "wait" }),
	phases: {
		// Resolves once the sleep is stored; the phase ends there.
		wait: (task, runtime, context) => runtime.sleepUntil(task.input.at, { phase: "deliver" }, context),
		deliver: async (task, runtime, context) => {
			await notify(task.input.text);
			await runtime.commit(() => ({ status: "terminal", outcome: { status: "completed", result: null } }), context);
		},
	},
	abort: (_task, runtime, context) =>
		runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});
```

phase 中间不能睡眠：重启后 phase 会从头重跑，所以等待之后的工作放到下一个 phase，它需要的数据放进检查点。从 `runtime.commit()` 返回的 `{ status: "sleeping", until, checkpoint }` 是同一种睡眠，与其他写入一起提交；带上 `signals` 时它还会在信号到来时唤醒（见[信号](#signals)），且 `until` 变为可选。内置任务的重试退避和延迟响应轮询以同样方式睡眠。

Session、调度器及其任务的定时器都经由 `setTimer`（默认 `setTimeout`），时间则经由 `now`（默认 `Date.now`）；同时传入两者即可在假时钟上运行 Harness。Node.js 环境、文件监视器、图像 worker 以及 pi-images 处理器的实例保留自己的定时器。睡眠截止时间以 `now` 存储，因此每个打开同一存储的进程必须使用相同的时钟。调度运行期间，一个定时器在睡眠任务到期时恢复它们，并在此期间让 Node.js 进程保持存活。

进程可能被驱逐的宿主（例如 Cloudflare Durable Object）会自行唤醒它。使用 `onWake` 时，Harness 不为睡眠设置计时器；它在 `harness.wake()` 结果变化时告知宿主：`active` 表示有任务现在可运行或正在运行，`at` 是最早的睡眠时间。宿主保持其 alarm 已设置，并在触发时调用 `resume()`：

```typescript
export class Session extends DurableObject<Env> {
	#harness!: Harness;

	constructor(ctx: DurableObjectState, env: Env) {
		super(ctx, env);
		void ctx.blockConcurrencyWhile(async () => {
			// A fallback before anything can throw: an object whose open or recovery fails is started again.
			const fallback = Date.now() + 60_000;
			const current = await ctx.storage.getAlarm();
			if (current === null || current > fallback) await ctx.storage.setAlarm(fallback);
			const storage = await openDurableObjectSqliteStorage(ctx.storage);
			const onWake = (wake: Wake) =>
				// A failed alarm write resets the object; it arms again when it next starts.
				void this.#arm(wake).catch(() => ctx.abort("Alarm write failed"));
			this.#harness = await Harness.open(storage, { models, registry, onWake }, context);
			// Armed before `resume()` runs anything, as for any call that can start work.
			await this.#arm(this.#harness.wake());
			this.#harness.resume(); // work a lost instance left, and due sleeps
		});
	}

	override async alarm(): Promise<void> {
		await this.#arm({ ...this.#harness.wake(), active: true });
		this.#harness.resume(); // due sleeps and work a lost instance left
	}

	// Arm before any call that can start work (submit, signal, compact, abortTask, abort, a registry change): `onWake`
	// runs after the commit. An early alarm is harmless, a missing one strands the work.
	async submit(conversation: Conversation, input: string, requestId: string): Promise<void> {
		await this.#arm({ ...this.#harness.wake(), active: true });
		await conversation.submit({ type: "input", content: input, requestId }, context);
	}

	async #arm(wake: Wake): Promise<void> {
		// A recovery heartbeat while work runs, never later than the earliest sleep.
		const heartbeat = wake.active ? Date.now() + 60_000 : undefined;
		const at = heartbeat === undefined || wake.at === undefined ? (heartbeat ?? wake.at) : Math.min(heartbeat, wake.at);
		if (at === undefined) await this.ctx.storage.deleteAlarm();
		else await this.ctx.storage.setAlarm(at);
	}
}
```

默认的 `setTimer` 会拒绝仅在 Workers 中释放内存的定时器，因此没有待处理定时器会阻止对象休眠或被驱逐；内存随后在之后的提交中释放。

### 信号

信号是从外部投递给活动任务的类型化 JSON 值：webhook 的结果、某个人的回答。任务在某个 key 上睡眠，期间不持有进程；对这样的任务 `harness.wake()` 不是 `active`，`at` 是其截止时间（如果有）。用 pi-schema schema 定义一种信号，在它的某个 key 上睡眠，并在唤醒后读取值：

```typescript
import { obj, str } from "@earendil-works/pi-schema";
import { defineSignal, defineTask } from "@earendil-works/pi-durable";

const HOUR = 60 * 60 * 1000;
const Answer = defineSignal({ name: "app.answer", version: 1, schema: obj({ text: str() }) });

const AskPerson = defineTask<{ question: string }, { phase: "ask" } | { phase: "answered" }, string | null>({
	name: "app.ask-person",
	version: 1,
	initial: () => ({ phase: "ask" }),
	phases: {
		// Wakes on the answer, or after four hours, whichever comes first.
		ask: (_task, runtime, context) =>
			runtime.commit(
				() => ({
					status: "sleeping",
					signals: [Answer.key("answer")],
					until: runtime.now() + 4 * HOUR,
					checkpoint: { phase: "answered" },
				}),
				context,
			),
		answered: async (task, runtime, context) => {
			// task.state.wake says why: { reason: "signal", signal, key } or { reason: "expired" }.
			const state = await runtime.readSignal(Answer, "answer", context); // { kind: "value", value }, { kind: "expired" }, or undefined
			const text = state?.kind === "value" ? state.value.text : null;
			await runtime.commit(() => ({ status: "terminal", outcome: { status: "completed", result: text } }), context);
		},
	},
	abort: (_task, runtime, context) =>
		runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});

// Whatever shows the question (an inbox, a chat bridge) keeps the task ID and delivers the answer:
const result = await harness.signal(taskId, Answer, "answer", { text: "Yes" }, context);
```

- **结果：** `delivered`（已持久保存）、`duplicate`（该 key 已持有值，例如 webhook 重试）、`invalid`（不匹配 schema）、`closed`（任务已结束或被中止，或截止时间先到）、`not_found`。宿主把 `duplicate` 和 `closed` 作为最终结果回复发送方。`tx.signal()` 在你自己的提交内、其首次表写入之前投递。没有任何机制检查谁发送信号：请在你的宿主中认证发送方。
- **提前信号：** 在任务于该 key 上睡眠之前到达的值会被保留，睡眠立即唤醒。
- **每个 key 一次等待：** 使用某 key 的唤醒会消耗它，第二次在该 key 上睡眠会被拒绝。对同一种信号的第二次等待要使用新 key（`ci-1`、`ci-2`）。
- **小值：** 值存放在任务记录中。对于较大的内容，请发送引用（文档 ID、CI 运行 ID）。
- **在任务上唤醒：** `policy: "any"` 的 `waiting` 状态在 `on` 中某个任务结束后恢复；此时 `task.state.wake` 为 `{ reason: "tasks", ended }`。
- **Submission：** 带 `notify: { taskId, key }` 的 submission 在结算时把内置的 `SubmissionSettled` 信号（即 `wait()` 兑现得到的记录）投递给该任务，这正是工具无需持有进程即可等待子代理的方式（见[停泊的工具](#tools-that-park)）。

### 失败与恢复

**崩溃循环。** 如果某些工作必然会让进程崩溃（在下一个检查点之前耗尽内存或 CPU），否则它会被恢复并永远再次崩溃。宿主在其间死亡的模型请求在 `settings.retry` 下算作一次失败尝试：部分回答会作为 aborted 条目保留，下一次尝试等待退避（显示在 `docs["pi.live"].generation.retry` 中），没有剩余重试时 run 以 `docs["pi.live"].runFailure` 的原因 `interrupted` 结束。正在获取的延迟响应会在下一次尝试时再次轮询，而不是重新请求，并在 run 结束时取消。关闭不是崩溃：它停止的请求会再次发送。其他工作会被计数：打开时对崩溃、驱逐或重置截断的每个任务计数，任务提交的新状态会让计数重新开始。一旦计数达到 `settings.restartLimit`（默认 5；`Infinity` 表示从不因此结束任务），任务不再运行而是结束：工具调用得到错误结果（诊断码 `restart_limit`），压缩失败进入 `compactionFailure`，run 以原因 `restart_limit` 失败（对被打断的请求计费时持续崩溃也一样），你自定义类型的任务进入 `faulted`，报告为 `task_faulted` 并带原因 `restart_limit`。内置任务报告为 `task_interrupted`，以 `interrupted` 结束的 run 也是如此，因此崩溃循环总能到达 `onReport`。进程死亡时正在运行的每个任务都会被计数，而不只是杀死它的那个。被截断同样次数的 abort 处理器也会让其任务进入 `faulted`；被别人中止的 run 仍以 `aborted` 结束，截断信息在 `detail` 中。

**报告。** `onReport(report)` 收到一个 `Report`：`error` 以及 `report.kind` 中发生的事：`storage_failed` 表示让 Harness 失败的错误（Storage 错误，通常是平台重置）；对任务而言是 `task_faulted`、`task_interrupted`（崩溃结束了它，带 `report.reason` 和 `report.restarts`）、`migration_failed`、`task_outdated`（`reason` 为 `missing_task`、`task_too_old` 或 `migration_failed`，即被阻塞任务显示的字样）或 `task_error`，并带 `report.task`（其 `id`、`kind` 和 `conversationId`）以及安装它的扩展（在 `report.extension` 中）；`extension_error` 用于钩子、片段、包装器和工具，带扩展名；`host_error` 用于宿主回调，在 `report.callback` 中命名；以及 `listener_error`。宿主可以把某一类 `task_faulted` 报告喂给自己的断路器。

**失败 run 后排队的输入。** 因模型错误、缺少模型、无可回答内容、轮次上限或崩溃（`interrupted`、`restart_limit`）而失败的 run，会让排在其后的输入一直等到下一个输入到来。`settings.afterFailedRun` 改变这一点：`continue` 像回答之后那样用它们启动下一次 run，`withdraw` 以原因 `run_failed` 把它们结算为 `unanswered`。

**被阻塞的任务。** 因定义缺失或无法迁移而被阻塞的任务，也会在任务图中显示原因；解除阻塞的注册表变更会让 `onWake` 报告 Session 处于 active，因此宿主无需轮询它们。

## 扩展

除内置任务之外，Harness 运行的代码都以命名扩展的形式提供，安装在你的进程拥有的注册表中：

```typescript
import { createRegistry, defineExtension, defineTool, hook, section, ToolTask } from "@earendil-works/pi-durable";
import { CodingTools } from "@earendil-works/pi-durable/tools";

const Coding = defineExtension({
	name: "coding",
	sections: [section("preamble", () => "You are a concise coding assistant.", { tag: false })],
	hooks: [hook(ToolTask, { beforeTool: (call) => (isDangerous(call) ? { block: "Needs approval" } : undefined) })],
});

const registry = createRegistry();
registry.install(CodingTools);
registry.install(Coding);
```

扩展可以带来 `tools`、`sections`、`hooks`、`wraps`（按名称装饰工具或片段）和 `tasks`。默认情况下，每个会话按安装顺序选中所有已安装的扩展。注册表中的任何内容都不会被存储；会话存储的是扩展名。

## 工具

`@earendil-works/pi-durable/tools` 提供 `read`、`write`、`edit` 和 `bash`，以及包含这四者的 `CodingTools` 扩展。它们只通过调用的环境接触文件和进程（见[环境](#environment)）。

`read` 把图像文件作为一个图像块返回，调用它的程序得到 `ImageContent`。限制来自模型的 `inputLimits.images.resize`，默认 2000x2000 像素和 4.5 MB base64。没有图像处理器时，它按原样发送在限制之内的 PNG、JPEG、GIF 和 WebP 文件（尺寸从文件头读取），不做解码，并拒绝更大的文件和其他格式。有处理器时，它解码每张图像：已经正立、在限制之内且符合其声明内联类型（从字节读取）的图像按原样返回，否则按 EXIF 方向校正、把 BMP 转换为 PNG，并缩小和重新编码以适应限制。包内附带两个处理器，都基于 WebAssembly，只有导入时才加载，且以相同方式准备图像（一套策略，`src/images/encode.ts`）：

- **pi-images**（`/images/pi-images`，基于 `@earendil-works/pi-images`）流式处理 PNG 行，并以缩小后的尺寸把 JPEG 解码进区域滤波器，因此从不完整持有一张大源图：一张 1200 万像素的照片在约 0.2 秒内、峰值 18 MiB 内适配到 2000x2000。它的内存随其实例走，实例会为一批图像保留，并在最后一张之后 `idleMs` 丢弃（默认 1 秒；在工作线程中，线程存活多久就保留多久）；被丢弃实例的内存在引擎下一次回收时释放，而空闲进程可能很久不运行回收，因此想立即取回的宿主可传入 `onDropped`，每个被丢弃实例调用一次（在 Node 中配合 `--expose-gc`：`onDropped: () => gc()`，每批一次几毫秒的完整回收）；一个作业在最大图像达到峰值时结算。超过 512 MiB 上限的解压炸弹会像无法解码的图像一样被排除。1200 万像素的 JPEG 远在 Cloudflare isolate 的 128 MB 之内；不带 alpha 的 1200 万像素无损 WebP 峰值达 92 MiB，旁边几乎不剩空间。
- **Photon**（`/images`）解码整张图像并用 Lanczos3 缩放，略更锐利：同一张照片约需 1.4 秒和 229 MiB 的 WebAssembly 内存，且在 Photon 加载期间从不缩减。

```typescript
import { createNodePiImages } from "@earendil-works/pi-durable/images/pi-images/node"; // or /images/pi-images/cloudflare, or createPiImages(module) from /images/pi-images
import { createCodingTools } from "@earendil-works/pi-durable/tools";

registry.install(createCodingTools({ images: await createNodePiImages({ worker: false }) }));
```

图像也会通过其他工具的结果（MCP 工具、代码模式的 `image()`）以及宿主的输入到达模型。`@earendil-works/pi-durable/images/fit` 在存储之前用任意处理器把它们适配到会话模型的限制，因此记录和提供商的提示缓存之后都不会改变。`createFitImagesExtension(images)` 是一个针对模型收到的每个结果的 `afterTool` 钩子，并在 `info` 诊断中说明改动了什么；`fitImage(bytes, mimeType, imageLimits(model), images)` 在宿主提交附件之前适配它，并返回给模型的说明。每张图像都会被解码，与 coding agent 一样，因此损坏的图像绝不会进入记录；无法准备的图像会被排除并附上说明。

```typescript
import { createFitImagesExtension } from "@earendil-works/pi-durable/images/fit";

const images = await createNodePiImages({ worker: false });
registry.install(createCodingTools({ images }));
registry.install(createFitImagesExtension(images));
```

不支持图像输入的模型看到的是占位符而不是图像，这按请求决定，因此在这种模型下读取的图像仍能到达会话后来切换到的视觉模型；`read` 在 `details.imageUnsupportedByModel` 中为 UI 标明这类模型。两个 Node 入口（`/images/node`、`/images/pi-images/node`）默认在工作线程中准备图像，因此大照片绝不会阻塞事件循环；worker 在 30 秒没有图像后退出，释放它持有的内容（`{ worker: false, idleMs }` 在调用线程上准备）。在调用线程上，pi-images 会阻塞其 0.2 到 0.8 秒，并在这一批之后归还内存；Photon 会阻塞一两秒并保留其内存。`/images/cloudflare` 和 `/images/pi-images/cloudflare` 把 WebAssembly 作为 Workers 模块导入并在调用线程上准备；在内存受限的宿主（例如 Cloudflare Workers）上，请使用 pi-images，或除非图像始终很小否则不要引入 Photon。

用 JSON Schema 定义你自己的工具，这里用 `@earendil-works/pi-schema` 构建。`defineTool()` 从 `parameters` 推断 `args` 的类型（通过 pi-schema 的 `Static`；其他 JSON Schema 得到 `unknown`），Harness 在 `execute()` 之前对其强制转换并校验。`api.output()` 流式输出运行中的内容，当 `execute()` 不返回 `output` 时它成为结果：

```typescript
import { num, obj, str } from "@earendil-works/pi-schema";

const count = defineTool({
	name: "count",
	description: "Count from 1 to n",
	parameters: obj({ n: num() }),
	execute: async (args, api) => {
		for (let i = 1; i <= args.n; i++) api.output(`${i}\n`);
		return {};
	},
});
registry.install(defineExtension({ name: "count", tools: [count] }));
```

每次调用都作为独立的持久任务运行。它的意图在 `execute()` 运行之前提交。如果进程在调用中途死亡，重新打开时只有声明了 `replay: "safe"` 的工具才会重跑；否则模型会收到 `interrupted` 错误结果，其中包含到目前为止已提交的输出。连续被截断 `settings.restartLimit` 次的可重放调用会以 `restart_limit` 错误结果结束，而不是再次运行。从 `execute()` 抛出异常会给模型一个错误结果。结果也可以返回 `usage`，它会计入会话的[用量](#usage-and-cost)。它还可以返回 `control: { terminate: true }`：当该轮次的每个结果都要求终止时，run 在不再请求模型的情况下结束。

结果有三个通道：给模型的 `output`、给调用该工具的程序（见[从工具调用工具](#calling-tools-from-tools)）的 `structuredOutput`，以及给 UI 的 `details`。声明了 `structuredOutputSchema` 的工具返回匹配的 `structuredOutput`，由 Harness 校验。调用没有该 schema 的工具的程序会得到其有界输出：单个文本项作为字符串，单张图像作为其 `ImageContent`，没有内容为 `""`，其余情况为内容列表，错误时也一样。`structuredOutput` 始终是工具自己的值：有 schema 的工具的错误结果保留它返回的值，没有 schema 的工具的错误文本放在 `tool_error` 诊断中，抛出的错误消息也是如此。记录只存储 `output` 和 `details`：

```typescript
const lines = defineTool({
	name: "lines",
	description: "Count the lines of a file",
	parameters: obj({ path: str() }),
	structuredOutputSchema: obj({ lines: num() }),
	execute: async (args, api, context) => {
		const text = await readText(api, args.path, context);
		const count = text.split("\n").length;
		return { output: [{ type: "text", text: `${count} lines` }], structuredOutput: { lines: count } };
	},
});
```

缺失、未声明或无效的 `structuredOutput` 会让嵌套调用的结果变成带 `invalid_structured_output` 诊断的错误结果；对于模型发起的调用（它永远看不到该值），该值被丢弃并通过 `onReport` 报告。错误结果可以省略它，程序随后在 `tool_error` 诊断中找到其文本；Harness 自己写入的错误结果（blocked、invalid、interrupted、aborted）不携带它，即使 `afterTool` 钩子返回了也一样，它们的 `diagnostics` 说明出了什么问题；被钩子转为成功的结果会把输出给到无 schema 工具的程序。重写 schema 工具 `output` 的 `afterTool` 钩子也必须重写其 `structuredOutput`。内置的 `bash` 返回 `{ output, truncated, fullOutputPath?, exitCode }`，其中 `output` 是模型看到的保留尾部，用 `api.retainedOutput()` 读取，并且对非零退出以仍携带该内容的错误结果应答。内置的 `read` 把文本文件的文本作为字符串返回，图像作为其 `ImageContent` 返回，代码模式的 `image()` 会显示它。

后安装扩展中同名的工具在两者都被选中时会替换先前的工具，而 `wrapTool()` 装饰胜出的那个工具：

```typescript
const Venv = defineExtension({ name: "venv", tools: [createBashTool({ commandPrefix: "source .venv/bin/activate" })] });
const Timing = defineExtension({
	name: "timing",
	wraps: [wrapTool(createBashTool(), (bash) => ({ ...bash, execute: (args, api, ctx) => timed(() => bash.execute(args, api, ctx)) }))],
});
```

### 从工具调用工具

工具用 `api.executeTool()` 调用另一个工具，就像代码模式脚本或 MCP 桥所做的那样。嵌套调用是它自己的工具任务，由调用它的任务拥有：它会经过校验，运行 `ToolTask` 钩子，保留自己的输出限制和重放策略，并把结果返回给调用者而不是记录：

```typescript
const testsPass = defineTool({
	name: "tests_pass",
	description: "Run the test suite and say whether it passed",
	parameters: obj({}),
	execute: async (_args, api, context) => {
		const run = await api.executeTool("bash", { command: "npm test" }, context, { progress: false });
		// Absent when bash did not finish, for example on a timeout.
		const exitCode = (run.structuredOutput as { exitCode: number } | undefined)?.exitCode;
		return { output: [{ type: "text", text: exitCode === 0 ? "passed" : "failed" }] };
	},
});
```

- 调用者得到嵌套调用的 `taskId`、`structuredOutput`、`details`、`diagnostics`、`usage` 和 `isError`，而不是给模型的 `output`。被阻塞、无效、失败或中止的嵌套调用返回 `isError` 结果。`executeTool()` 本身在 `execute()` 返回之后、调用者被中止时，或 Harness 关闭时拒绝；取消它的 `context` 只会停止等待。
- 钩子能看到嵌套调用的 `call.parent`，因此守卫可以区别对待来自脚本的调用。
- 调用者运行期间，其嵌套调用显示在 `docs["pi.live"].nestedTools` 中，带调用者的 `parentCallId` 和 `parentTaskId`、它们运行时的参数，以及完成后的 `summary`（错误、耗时、用量）；嵌套调用的完整结果在调用者运行期间位于其 `NestedCallDoc` 中。`progress: false` 使嵌套调用的运行中输出不进入 `pi.live`。调用者结算之前，它遗留仍在运行的嵌套调用会被中止，早先尝试留下的也一样。调用者的结果消息不列出其嵌套调用；它们的任务记录保留这些信息。
- 每个嵌套调用都有一个 key，默认是它在调用者嵌套调用中的位置，除非调用者传入 `{ key }`。崩溃后重跑并以相同顺序调用（或传入相同 key）的可重放调用者，会拿回它已经发起的嵌套调用（无论已完成还是仍在运行），而不是重新启动它们。结果提交前被崩溃打断的嵌套调用遵循它自己的 `replay` 策略，因此带外部副作用的可重放工具仍需自己的幂等性。不可重放的调用者永不重跑，因此重启后它未完成的嵌套调用会连同它们拥有的一切在再次运行之前被放弃。
- 嵌套调用的 `usage` 计入它自己的工具；在调用者结果中转交它会重复计数。
- 嵌套结果不会被保留：它们只存在于调用者的任务文档中（`NestedCallDoc`，每个嵌套调用一个，按其 key 索引，保存 `{ taskId, result? }`），直到调用者结算。嵌套调用的任务记录只保留一份小回执。存储的结果正是 `executeTool()` 返回的内容，不含模型的 `output`，因此图像或 `bash` 尾部只存储一次。
- 调用嵌套的深度没有限制；使用默认 `callers` 的工具甚至可以调用自己。在需要的地方限制 `callers`（见下）。

### 停泊的工具

等待外部世界（CI webhook、某个人、慢作业）的工具返回一个停泊（park）而不是结果：`{ kind: "sleep", signals?, until?, checkpoint? }`，或针对该调用拥有的任务使用 `{ kind: "wait", on, policy, checkpoint? }`。调用随后不持有进程。被唤醒后，`execute()` 以相同参数再次运行，`api.wake` 说明原因，`api.checkpoint` 持有它停泊时的数据；在全新调用中两者都是 `undefined`。`cancel` 在调用停泊期间被停止时清理外部工作：

```typescript
const HOUR = 60 * 60 * 1000;
const CiResult = defineSignal({ name: "app.ci-result", version: 1, schema: obj({ status: oneOf(["passed", "failed"]), logUrl: str() }) });
const CiParameters = obj({ ref: str() });

const runCi = defineTool<typeof CiParameters, JsonValue, { buildId: string }>({
	name: "run_ci",
	description: "Run CI on a git ref and report the result",
	parameters: CiParameters,
	replay: "safe",
	async execute({ ref }, api, context) {
		const state = await api.readSignal(CiResult, "done", context);
		if (state?.kind === "value") {
			return { output: [{ type: "text", text: `CI ${state.value.status}: ${state.value.logUrl}` }], isError: state.value.status !== "passed" };
		}
		if (state !== undefined) return { output: [{ type: "text", text: "CI never reported" }], isError: true };
		// A fresh call. The tool's own idempotency key, memoized before the external call, so a rerun finds the same build.
		const runId = await api.memo("ci.run", crypto.randomUUID(), context);
		await webhooks.expect(runId, api.taskId, CiResult, "done", context); // your registry: the webhook signals this task
		const build = await ci.trigger({ ref, idempotencyKey: runId }, context);
		return { kind: "sleep", checkpoint: { buildId: build.id }, signals: [CiResult.key("done")], until: api.now() + 2 * HOUR };
	},
	// Runs when the call is stopped while parked; may run more than once.
	async cancel(_args, api, context) {
		if (api.checkpoint !== undefined) await ci.cancel(api.checkpoint.buildId, context);
		else await ci.cancelByKey((await api.memo<string>("ci.run", context))!, context);
	},
});
```

- **崩溃：** 停泊被存储之前的崩溃会让可重放的 `execute()` 重跑，这也是幂等 key 要先记忆化的原因。调用停泊期间重启不会运行任何工具代码，对不可重放的工具也一样，并保留其嵌套调用和子任务。
- **`cancel`：** 在停泊的调用被中止时、被唤醒的调用在再次停泊前被截断时，以及在唤醒后不可重放的 run 以 `interrupted` 结束之前运行。当 abort 标记拒绝其停泊时，它也会在该 run 自身内运行，携带那次从未被存储的停泊的检查点。在其中 `api.wake` 为 `undefined`，`api.checkpoint` 是最后一次停泊的检查点，且它不能启动嵌套调用或任务。首次运行在停泊前被截断时它不会运行：请通过幂等 key 找到那项工作。
- **并行子调用：** `api.executeTool(name, args, context, { key, wait: false })` 启动一个嵌套调用并立即返回 `{ taskId, result(context) }`；用 `{ wait: { on: [taskId, ...], policy: "any" } }` 停泊并读取 `api.wake.ended`。`api.createTask(task, input, { ownership, key })` 按 key 再次找到同一个任务。唤醒之后，嵌套调用和子任务需要显式的 key，因为位置可能指向其他调用。正常等待 `executeTool()` 时，即使嵌套调用已停泊，调用者的进程也会保留。
- **子代理：** 用 `notify: { taskId: api.taskId, key: "answered" }` 向子会话提交，并在 `SubmissionSettled.key("answered")` 上停泊；子会话结算后的记录就是信号的值。
- **槽位与结果：** 停泊调用的 `pi.live` 槽位是 `sleeping` 或 `waiting`，不带输出；details 和诊断会延续到下一次运行。`durationMs` 是从调用开始算起的整个跨度，包含停泊。破坏规则的停泊（同时有 `sleep` 和 `wait`、已用过的 key、调用并不拥有的任务）会以 `invalid_park` 错误结果结束该调用。包装器从不允许停泊：它们按原样返回基类的停泊。

示例 [40](test/examples/40-tool-waits-for-webhook.ts) 到 [43](test/examples/43-subagent-waits.ts) 用崩溃或 Stop 运行每种模式。

### 谁可以调用工具

工具上的 `callers` 说明谁可以调用它：模型、通过 `executeTool()` 的其他工具，或默认的两者。会话的 `modelTools` 收窄提供给模型的工具范围，但不把它们从工具手中拿走：

```typescript
const codemode = defineTool({ name: "codemode", callers: ["model"], ... }); // scripts cannot start scripts
const search = defineTool({ name: "mcp__github__search", callers: ["tools"], ... }); // never offered to the model

// The model is offered only codemode; its scripts call read, bash, and the MCP tools.
await root.configure({ modelTools: [codemode] }, context);
// The model is offered everything but bash, which scripts may still call.
await root.configure({ modelTools: { remove: [bash] } }, context);
```

`conversation.agent()` 解析两个列表：提供给模型的 `tools`，以及嵌套调用在其中解析的 `callable`。`tools` 仍然决定什么被启用；`modelTools` 不能向其添加内容。

`deferred: true` 的工具在被加载之前不会提供给模型，尽管其他工具随时可以调用它。来自 `@earendil-works/pi-durable/tool-search` 的 `tool_search` 工具（`createToolSearchExtension()`）让模型搜索延迟工具，并用 `control.addTools` 加载匹配项，记录到 `modelTools` 中；已加载的工具在该分支上保持提供，压缩之后也如此，而 `codemode` 片段会排除延迟工具。把它用于大型工具集，例如 MCP 服务器的工具。

### 重启时被放弃的任务

创建者只在内存中等待、且重启后从不恢复的任务，可以用 `abandonOnRestart: true` 创建。后来的 Harness 开始调度并发现它仍然存活时，会在它及其拥有的一切再次运行之前，以 `abortReason: "restart"` 中止它们。不可重放工具的嵌套调用会自动获得这一处理，这类工具用 `api.createTask()` 创建的子任务也一样。以这种方式被放弃的任务若定义缺失，会等待其扩展被安装，因此它的 abort 处理器仍能清理。它的调用者和会话会与它一起等待；`harness.inspect()` 将其显示为被阻塞。随后中止它会像任何中止一样使其成为孤立任务。

## 代码模式

`@earendil-works/pi-durable/codemode` 添加一个 `codemode` 工具：模型编写 JavaScript，在 QuickJS 沙箱（`@earendil-works/pi-codemode`）中以 `await tools.<name>(args)` 调用会话的工具。每次调用都是一次嵌套工具调用，只有脚本的输出到达模型。脚本能挺过重启：它从原处恢复，不会重新运行已完成的调用。

```typescript
import { CodemodeSandbox } from "@earendil-works/pi-codemode";
import { createCodemodeExtension } from "@earendil-works/pi-durable/codemode";

registry.install(createCodemodeExtension({ sandbox: new CodemodeSandbox({ memoryLimitBytes: 256 * 1024 * 1024 }) }));
```

该扩展还添加一个 `codemode` 提示词片段，逐行列出脚本可调用的工具的命名空间，以及模型未被提供的其他工具的名称。对于提供给模型的工具，它只说明脚本从那些结果不解析为其文本的工具中得到什么（`` `tools.bash()` to `{ output, exitCode, ... }` ``），这是它们的声明不会告诉你的。脚本用 `api(...)`（pi-codemode 的 `discover()`）查询 API：某个命名空间的签名，或者在其很大时给出其工具名索引；按名称查工具，返回完整描述；或搜索，`{ query, namespace? }`。答案像任何全局变量一样被记入日志，因此恢复的脚本看到第一次运行所看到的。`searchTools()`、`describeTool()` 和 `describeNamespace()` 对针对它们编写的脚本仍然作答。`inlineBudget`（估算的 token 数，默认 0）在允许范围内把工具声明加入片段。在带来工具的扩展上声明命名空间来把工具分组，`namespace: { name, description, instructions? }`，例如每个 MCP 服务器一个扩展：片段列出每个被选中扩展的命名空间及其一行描述（在它还没有工具时也列出），`api()` 在展示其工具时展示其 instructions。工具也可以改为声明自己的 `namespace`，这样一个扩展可以把工具分到多个命名空间（每个 MCP 服务器一个）；这样的命名空间只在它有工具时被列出，因此片段会随其工具的来去而变化。编写工具描述时让第一句能独立成立（索引和搜索结果只显示它），把契约（格式、id、单位、分页）放进参数和输出字段的描述中，每个签名都会显示这些，并让错误措辞说明如何修复。结果读起来像 coding agent 的：一个头部、脚本的输出，失败时还有已经发起的调用；超过 `max_output_tokens` 的文本会被截断，完整文本在临时文件中。脚本还会得到 `models.*`：模型目录、`models.classify()` 和 `models.generateImages()`，它们作为内部工具的嵌套调用运行（`models: false` 关闭它们）。在 Cloudflare 上改为传入 `RemoteCodemodeSandbox`。脚本运行期间关闭沙箱（例如关闭进程时）不算一种结局：脚本会在下一个进程的沙箱中恢复。失败的嵌套调用会在脚本中以错误文本拒绝，除非工具声明了 schema 并在出错时返回自己的值：`tools.bash` 在非零退出时也会解析为 `{ output, exitCode, ... }`，因此脚本要检查 `exitCode`。`store(key, value)` 和 `load(key)` 按会话保存 JSON 值；分叉看到的是其条目处的值。

脚本运行期间才到达的工具，例如仍在连接中的 MCP 服务器的工具：在它有工具之前，在其扩展上声明 `pending: true` 的命名空间（`namespace`，多个则用 `namespaces`）。它的工具命名为 `<namespace>__<tool>`。当其中还没有任何工具时，片段把该命名空间列为正在连接。脚本此时已经可以调用 `tools.<namespace>__<tool>`（或 `tools.<namespace>.<tool>`，大小写任意）：嵌套调用（带 `namespace` 的 `executeTool()`）在该命名空间的工具中解析名称，等待工具安装，最多一分钟，然后以该工具的名称运行；每次注册表变更都会重新查找。一旦没有声明再把该命名空间标记为 pending，调用它并未带来的工具会以不可用失败，并说明该命名空间有哪些工具；超过一分钟后仍为 pending 的调用会以仍在连接失败。因此扩展在服务器的工具被列出或其连接失败时去掉 `pending`。`api()` 按脚本启动时的工具状态作答，并说明如何访问正在连接的命名空间的工具。

它如何挺过重启：沙箱以确定方式运行脚本（虚拟时钟、带种子的随机数、UTC），工具在把每个结果交给脚本之前先写入日志。重启后，工具再次运行脚本并按相同顺序交给它日志中的结果，因此它用相同参数发起相同调用；这些调用按 key 重新挂接其嵌套调用，然后脚本继续。当脚本走了与之前不同的路径、沙箱的指纹或代码模式版本发生变化，或其中途超过 `timeout_ms` 时，重跑反而会以错误结束该调用。重启时正在运行的嵌套调用遵循它自己的重放策略。

## 系统提示词

系统提示词由被选中扩展的片段构建，在每个请求之前按顺序渲染。片段能看到解析后的 agent、为该请求构建的环境，以及已提交的文档：

```typescript
section("cwd", (input) => input.env?.cwd); // rendered as <cwd>\n...\n</cwd>; undefined omits it
```

会话的 `instructions` 最后渲染，作为片段 `instructions`。片段和工具的变更以位置化系统条目的形式存储在记录中。压缩或重置之后，准备阶段会写入一份完整基线。否则，只有当片段文本或工具声明发生变化时，请求才追加条目（相同内容换个顺序不发送任何内容），并且只携带变化的部分。片段变更在接受位置化系统更新的模型上会保留前面的消息；在其他模型上则会改变开头的提示词。工具变更可能更新请求的顶层工具列表，即使模型支持位置化系统消息也会破坏前缀。每次都返回不同内容的片段（例如当前时间）会随每个请求发送更新。变更的片段保持原位；新片段、移除后回退的片段，或新增或变更的工具排在其他人之后，直到压缩的基线重新按顺序列出它们。

## 每个会话的 agent

每个会话在 `pi.agent` 文档中存储其运行配置。`configure()` 在一次提交中修改它；未设置的字段跟随宿主：

```typescript
await root.configure(
	{
		model: { provider: "openai", modelId: "gpt-6-sol" },
		thinkingLevel: "high",
		extensions: { remove: [Coding] }, // edits the host default; an array selects exactly these, in order
		tools: [readTool, bashTool], // an array enables exactly these; { remove: [...] } drops some
		modelTools: [readTool], // of those, offer the model only read; tools may still call bash
		instructions: "Only read; never edit files.",
		cwd: "/work/repo",
		maxTurns: 50, // tool rounds one run takes at most; unset: no limit
	},
	context,
);
await root.configure({ tools: null }, context); // null clears a field back to the host default
const agent = await root.agent(context); // resolved: model, extensions, tools, sections, cwd
```

扩展和工具以对象传入、按名称存储，因此存储的名称比其代码更长寿：扩展被卸载后，选中它的会话只是不再获得它，直到它再次被安装。`createConversation()`、`fork()` 和 `root()` 接受与 `agent` 相同的变更。任务拥有的会话（例如子代理的会话）从拥有者会话的 agent 的副本开始。分叉从父会话在分叉条目处的 agent 开始。请求的模型、提示词和提供的工具在准备时固定；变更从下一个请求生效。工具调用和钩子按其任务 phase 解析出的 agent 使用，环境在每次使用时从当前 `cwd` 构建，因此 `cwd` 或扩展变更可以影响模型已经发起的调用。

**轮次上限。** `maxTurns` 限制一次 run 进行的工具轮次：达到上限的那一轮仍会运行其工具，随后 run 以 `unanswered` 和 `turn_limit` 结束，与失败的 run 一样（`runFailure`，并由 `settings.afterFailedRun` 决定排在其后的输入）。回答总会结束 run，因此绝不会被截断。计数是 `docs["pi.live"].run.turns`；它挺过重启，且每次 run 都从 0 开始，由 continue 启动的 run 也一样（见[忙碌的会话](#busy-conversations)），因此自动继续的宿主或工具每次都会得到新的预算，必须自己加以限制。`onYield` 继续也会重新开始计数：让 run 继续的扩展要限制自己的循环，用 `api.snapshot` 读取 `pi.live.run.turns` 和 `pi.agent.maxTurns`。`configure()` 对非 1 或更大的整数（或 `null`）抛出 `RangeError`；变更在当前轮次结束时生效，子会话和分叉像 agent 的其他部分一样继承它。

## 设置

由每个会话共享的运行策略作为 `settings` 传入。它在每次使用时读取，从不存储，因此用 getter 可以让它保持实时，例如由设置文件支撑：

```typescript
const harness = await Harness.open(storage, {
	models,
	registry,
	settings: {
		extensions: [CodingTools, Coding], // default selection; absent: every installed extension
		stream: { timeoutMs: 120_000 },
		retry: { maxRetries: 3 },
		compaction: { reserveTokens: 16384 },
		progress: { partialIntervalMs: 100, outputIntervalMs: 100, persistWithinMs: 1_000 },
		toolExecution: "parallel",
		contextRetentionMs: 600_000, // inactive conversations (idle, or all live work parked) keep their context in memory this long (checked lazily where background timers are declined, as in Workers)
		documentRetentionMs: 600_000, // loaded documents nothing observes stay in memory this long after their last use; observed ones always
		get followUpMode() {
			return userSettings.followUpMode;
		},
	},
}, context);
```

## 环境

`env` 为每次工具调用、片段渲染和 `runtime.env()` 构建执行环境。它接收会话 ID、其 agent `cwd` 以及已提交的读取，因此一个函数即可支持每个会话一个目录或每个会话一个容器：

```typescript
import { NodeExecutionEnv } from "@earendil-works/pi-durable/env/node";

const harness = await Harness.open(storage, {
	models,
	registry,
	env: ({ cwd }) => new NodeExecutionEnv({ cwd: cwd ?? process.cwd() }),
}, context);
```

`env` 抛出异常会成为该调用的错误结果。没有环境时，内置工具会以错误结果失败。每次调用使用新的环境对象没有问题：`edit` 和 `write` 按环境的 `id` 和路径串行化对同一文件的修改。自定义 `ExecutionEnv` 设置 `id`，使相同的 id 在相同路径下看到相同的文件，例如每个容器一个 id。

宿主也可以直接使用环境，例如展示项目的文件。`openBinaryReader()` 读取一个已打开文件的字节区间，`openDirReader()` 分页读取目录，带 argv 数组的 `exec()` 无需 shell 运行程序，并报告每个输出块来自哪个流：

```typescript
const status = { stdout: "", stderr: "" };
await env.exec(["git", "status", "--porcelain=v2", "-z"], {
	onOutput: (text, _context, { stream }) => {
		status[stream] += text;
	},
}, context);
```

中止 context 可停止单次调用；`cleanup()` 用于关闭环境。自定义环境可以用 `@earendil-works/pi-durable/testing` 中的 `registerEnvConformance()` 自检，就像下面的存储一样。

有些环境还实现可选的 `listFiles()`：某目录下任意深度的文件和目录，按 `fd` 的方式列出，跳过 git 忽略的内容，并在边界处带 `truncated` 停止。`NodeExecutionEnv` 没有实现；pi-env 的 `RemoteExecutionEnv` 和 `LocalExecutionEnv` 实现了。方法缺失或以 `not_supported` 失败时，调用者退回自己的遍历：

```typescript
const listing = await env.listFiles?.(".", { exclude: ["node_modules"], maxEntries: 50_000 }, context);
```

## 重载

安装与已安装扩展同名的扩展会在一步之内原地替换它：

```typescript
registry.install(await loadCodingExtension()); // same name "coding": replaces the installed one
```

`registry.uninstall(extension)` 移除该名称的已安装扩展，无论它是哪个对象。

已经开始的工作保留它当时采用的代码：运行中的工具调用在其旧实现下完成，每个任务 phase 在 phase 开始时从注册表解析一次钩子和 agent。下一个 phase、请求或调用使用新代码。重启之后，请再次安装相同的扩展；扩展 `tasks` 中待处理的任务会在其安装后恢复。

## 观察会话

UI 需要的一切都是已提交状态。`watch()` 返回会话结构视图的 watch：附加时的值，然后是每次触及它的提交及其 Chord 操作，一次一个回调：

```typescript
const watch = await root.watch(context);
render(watch.value); // the state at attachment
watch.start(async (call) => {
	if (call.kind !== "value") return; // Durable's watches end on a failure; they never send a failed call
	const { value, ops } = call;
	// value.entries: a window over the transcript, newest last; value.before: the entry just before it
	// value.docs["pi.live"]: the run, the running generation (streamed partial, retry, deferred), tool calls (output,
	//   details), compactions, and why the last run ended without an answer (runFailure)
	// value.docs["pi.inbox"], value.docs["pi.usage"], value.docs["pi.agent"], value.docs["pi.provider"]
	render(value);
	await send(ops); // for example to a remote client that applies them
});
// later: await watch.stop();
```

视图的 `entries` 是一个窗口，因此首次取值和重连都不必付出整份记录的代价。watch 以最新的 50 个条目开始；新条目被追加，一旦窗口将持有超过 100 个，最旧的会在一次 splice 中离开，保留最新的 50 个。`watch(context, { min, max })` 改变边界。`from` 选择首次取值从何处开始（正如 `transcript.resume` 在断开之后所做的）；watch 附加之后提交的每个条目都会被追加，因此越过最新条目的 `from` 从空开始并接收后续内容。压缩摘要和重置与其他条目一样在原位；摘要的 `head` 说明它所概括的条目在哪里结束。`conversation.context()` 给出模型看到的当前记录。

`ConversationTranscript` 保留客户端在窗口之外已经看到的内容：对视图的每个值调用 `merge()`，并渲染它返回的 `items`，即客户端的整份记录，顶部带一个"加载更早内容"标记，在客户端因停顿或重连而漏掉条目的地方带一个"加载更多"空隙：

```typescript
import { ConversationTranscript } from "@earendil-works/pi-durable";

const transcript = new ConversationTranscript((query, limit, ctx) => root.entries(query, limit, undefined, ctx));
const watch = await root.watch(context);
render(transcript.merge(watch.value));
watch.start(async (call) => {
	if (call.kind === "value") render(transcript.merge(call.value));
});

// When a marker scrolls into view:
render(await transcript.loadEarlier(context)); // the page before the oldest entry
render(await transcript.fillGap(gap, context)); // the next page of a gap item

// Reconnect after a drop: only what was missed, when it fits the window, otherwise the newest entries and a gap.
const resumed = await root.watch(context, transcript.resume);
```

条目一经提交就不再改变，因此 merge 只会添加；没有添加任何内容的 merge 返回同一个 `items` 数组。见 `test/examples/31-transcript.ts`。

watch 是 Chord 的 `WatchHandle`（由 `@earendil-works/chord/watch` 导出；Durable 重新导出它）。监听器每次调用收到一个 `WatchCall`，按 `kind` 标记，以及最新提交的 context：`{ kind: "value", value, ops, retired }`。Chord 的 watch 还有 `{ kind: "failed", error }` 调用，用于源可恢复的失败；Durable 的失败是最终的，因此 Durable 的 watch 从不发送这种调用，而是直接结束。watch 只结束一次，`closed`（或 `stop()`）给出按 `kind` 标记的 `WatchEnd`：`stopped`、`aborted`（其获取 context 被中止）、`ended`（Harness 关闭，或任务文档的任务结束）、`listener_error`，或 `failed`（Harness 失败）。已结束的 watch 保留其最后一个值，并且不再引用 Harness。

需要在与 Durable 内存同一步中变更的适配器（例如视图之上的 Chord source），改为附加同步观察者而不是 watch：`harness.observeConversation(id, observer, context)`、`harness.observeTaskGraph(observer, context)` 和 `harness.observeDoc(token, ...scope, observer, context)` 返回当前的 `value` 和 `detach()`，并在之后的每次变更时以 `WatchCall`（始终是 `value` 调用）调用 `observer.advance(call, context)`，未折叠，在内存采纳它时调用：存储提交时在存储的 commit 内，延迟提交时立即（在存储之前）。文档观察者在其地址上的每次变更都收到一次调用，因此一个退役并重建该文档的提交会给出两次；当注册表变更改变任务的 `blocked` 原因时，任务图也会在没有提交的情况下推进。变更可能在 `observeXXX()` 的 promise 兑现之前到达；其 ops 从观察的 `value` 开始应用。`observer.end(end)` 只来一次，带一个 `WatchEnd`：Harness 关闭时为 `ended`，对任务文档而言则是在结束其任务的提交退役之后立刻，Harness 失败时为 `failed`。`advance` 只记录变更：不 await、不调用 Harness、不抛出，并且要快，因为每次提交都要等它。抛异常（或返回被拒绝的 promise）的会被报告、detach 并以 `listener_error` 结束。Watch 构建在这些观察者之上。

回调运行期间落地的提交会在下一个回调中一起投递：最新的视图和所有提交的操作，折叠后（追加合并为一个字符串拼接，同一字段的多次设置保留最后一个）。待处理操作超过 10,000 个时，回调改为收到一个根替换 `[["r", view]]`，持有完整的最新视图（含其窗口）。晚加入或重连的客户端从当前视图开始；不会重放任何内容。

部分回答和工具输出默认最多每 100 毫秒提交一次，watch 立即看到每次提交。存储则更晚且一起获得它们，作为延迟提交（见[你自己的状态](#your-own-state)）：在下一次读取 `pi.live` 的提交时，例如回答或工具结束时，最晚在 `settings.progress.persistWithinMs`（默认 1,000 毫秒）之后。崩溃最多丢失约这一窗口的回答或工具输出；在第一秒内崩溃的流可能不留下 aborted 条目，且该次尝试的用量不会被记录。`settings.progress` 改变间隔；存储位于远程的宿主可以降低提交频率，例如 `{ partialIntervalMs: 500, outputIntervalMs: 500 }`。

## 忙碌的会话

run 正在处理输入期间，会话处于忙碌状态。向忙碌的会话提交会把 submission 排入会话的收件箱，即视图中的 `docs["pi.inbox"]`：

```typescript
await root.submit({ type: "input", content: "Also run the tests" }, context); // follow-up (default)
await root.submit({ type: "input", content: "Use pnpm, not npm", whenBusy: "steer" }, context);
await root.submit({ type: "input", content: "Only if idle", whenBusy: "reject" }, context); // throws ConversationBusy
await root.submit({ type: "input", content: "Only if busy", whenBusy: "steer", whenIdle: "reject" }, context); // throws ConversationIdle when idle
await root.submit({ type: "write", entry: { kind: "app.note", data: "user opened a file" } }, context);
```

- **Steer** 放在当前工具轮次之后，并加入正在运行的工作。
- **跟进输入（follow-up）** 在 run 回答时放置，并启动下一次 run。
- **`whenIdle: "reject"`** 在没有 run 工作时拒绝输入，因此它绝不会启动自己的 run。与 `whenBusy: "steer"` 一起使用时，它 steer 当前 run 或抛出 `ConversationIdle`。已回答并等待其 [run 结束后任务](#work-at-the-end-of-a-run) 的 run 仍在工作，因此这类输入会排队并启动下一次 run。
- **`admit(tx, draft)`** 在你自己的提交内接纳，规则相同，并返回 submission 的 ID。你的检查、接纳和写入要么一起存储，要么全不存储：

  ```typescript
  const id = await harness.commit(async (tx) => {
    const chat = await tx.doc(MyChat, root.id); // your own conversation document
    if (chat.muted.includes(userId)) throw new Error("Muted");
    const id = await root.admit(tx, { type: "input", content: text, whenBusy: "steer", whenIdle: "reject" });
    chat.sent.push({ id, userId }); // your own state, same commit
    return id;
  }, context);
  ```

  在提交自身的表写入（`appendEntry()`、`createTask()`、另一次接纳）之前调用它，每次提交只能一次：否则它在所有路径上都会抛出 `ReadAfterWrite`。文档可以在它之前和之后读写。拒绝（`ConversationBusy`、`ConversationIdle`）在任何写入之前抛出，因此你可以捕获它。在你的提交被存储之前，接纳是暂定的：如果你的回调随后抛出，就不存在 submission。任务和工具通过 `api.conversation(id)` 在各自的提交中做同样的事；接纳放置的条目携带任务的 `byTaskId`。
- **写入** 追加条目，不向模型询问任何内容。只含 `kind` 和 `data` 的写入不会改变模型看到的内容，因此会立即追加（即使在一轮中途），且从不排队：聊天消息一发送就出现在记录中。因此它可能出现在更早提交但仍排队的条目之前，除了排在排队的重置之后的情况，在那里它会等待，以便重置不会隐藏它。带 `model`、`head` 或 `edits` 的写入像 steer 一样等待下一个边界。
- `await submission.abort(context)` 撤回排队的 submission。
- [设置](#settings) 中的 `steeringMode: "all"` 和 `followUpMode: "all"` 会一次放置所有排队项，而不是每轮一个。

如果 run 失败，排队的项会留在收件箱中，直到下一个输入、排队的写入或 continue 按最旧优先放置它们。

当 run 结束时没有回答，`docs["pi.live"].runFailure` 会在下一次 run 开始之前说明原因：`model_error` 和 `no_model`（`detail` 中是错误文本或缺失的模型）、`aborted`、`reset`、`interrupted`（模型回答时宿主停止，且没有剩余重试）、`faulted`、`orphaned` 和 `restart_limit`（run 的任务无法继续）、`turn_limit`（某个工具轮次达到会话的 `maxTurns`），或 `nothing_to_answer`（下面的 continue 没有找到可回答的内容）。run 的输入也在其中，已结算为 `unanswered`；结算的原因相同，只是孤立 run 的输入携带其成为孤立的原因（`missing_task`、`task_too_old`、`migration_failed`），而 `no_model` 在那里没有 `detail`（spec §8.2）。

要在不输入消息的情况下恢复这样的 run，请提交一个 continue。它在当前上下文上启动 run，因此模型会回答被停止的 run 留下的用户消息或工具结果：

```typescript
const live = await harness.snapshot(LiveDoc, root.id, context);
if (live?.run === undefined && live?.runFailure !== undefined) {
	const resumed = await root.submit({ type: "continue" }, context); // throws ConversationBusy while busy
	await resumed.wait(context); // done with the answer, or unanswered like any run
}
```

continue 从不排队：run 工作期间它会抛出 `ConversationBusy`，因为是否有可继续的内容取决于该 run 如何结束。失败 run 留下的排队项会先被放置并加入该 run。没有可回答内容的上下文（空的，或以回答结尾，包括因输出限制被截断的文本回答）会在不发送请求的情况下结束 run，以 `nothing_to_answer` 结算为 `unanswered`。带工具调用的被截断回答可以继续：其调用从未运行，因此上下文以其错误结果结尾。工具可以通过 `api.conversation(id)` 继续它们拥有的会话，就像它们向其提交一样。

输入以 `pi.user` 条目放置。要以其他形式展示它，给它一个带你的类型和数据的 `entry`；模型仍把 `content` 视为用户消息：

```typescript
await root.submit(
	{
		type: "input",
		content: "ann: can you check the build?",
		entry: { kind: "chat.mention", data: { author: "ann", text: "can you check the build?" } },
	},
	context,
);
// placed as { kind: "chat.mention", data: { author: "ann", ... }, model: [{ role: "user", content: "ann: can you check the build?" }] }
```

它的行为与其他输入相同：启动 run、steer、跟进或拒绝，并得到回答。排队期间，其收件箱项携带该条目。以 `pi.` 开头的类型按约定保留给 pi 核心（Durable 和基于它构建的 pi 应用）；请用你自己的前缀命名。

## 重置与交接

`reset()` 开启新的上下文。模型不再看到更旧的条目，但它们留在存储中：

```typescript
await root.reset(undefined, context);                                  // start from nothing
await root.reset("We were fixing the flaky login test. Continue.", context); // start from a handoff note
```

忙碌时，重置像写入一样排队。在工具轮次期间放置它时，当前 run 会结束：其输入以原因 `reset` 结算为 `unanswered`，排队的输入在新上下文中运行。

工具可以返回 `control: { handoff: "..." }`，用其文本写入同样的重置，但 run 会继续：下一个模型请求在新上下文中开始，submission 以该最终回答结算。排队的写入和 steer 落在交接文本之后，跟进输入等待 run 结束，排队的 `reset()` 仍会结束 run。当该轮次的每个调用也返回 `terminate: true` 时，run 改为在交接之后结束。

## 压缩

压缩缩减模型所见的内容：它概括更旧的条目，并追加一个 `pi.compaction` 条目，持有摘要并充当它保留的第一个条目的头部。更旧的条目留在存储中。

```typescript
const id = await root.compact("Keep the failing test names", context); // manual, with optional instructions
const { outcome } = (await harness.waitForTask(id, context)).state;
if (outcome.status === "completed" && outcome.result.submissionId !== undefined) {
	const placed = await (await harness.submission(outcome.result.submissionId, context))!.wait(context);
	console.log(placed.status); // "done", or "unanswered" with reason "stale"
}
```

摘要生成期间会话继续工作。会话空闲时摘要立即放置，否则在下一个轮次边界放置。Esc（`abort()`）取消手动压缩。

generation 也会自行压缩，由[设置](#settings)控制：

```typescript
settings: {
	compaction: {
		enabled: true, // automatic compaction; manual compact() always works
		reserveTokens: 16384, // above contextWindow - reserveTokens, the next request waits for a compaction
		keepRecentTokens: 20000, // roughly how much recent context stays verbatim
		backgroundTokens: 32768, // this far below that, a compaction starts in the background; 0 disables it
		modelOverrides: {
			// exact "provider/modelId"; each field set here replaces the one above for that model
			"local/small-32k": { reserveTokens: 4096, keepRecentTokens: 8000, backgroundTokens: 4096 },
		},
	},
}
```

固定的 token 数很少能同时适合 32k 和 1M 的上下文窗口；`modelOverrides` 让一个 harness 服务两者。会话当前的模型在阈值检查时、上下文溢出之后，以及压缩选择概括什么时挑选条目。

一个会话可以有自己的压缩设置，形状相同，像 `maxTurns` 一样存储在它的 agent 中：

```typescript
await root.configure({ compaction: { enabled: false } }, context); // no automatic compaction here, on any model
await research.configure(
	{ compaction: { keepRecentTokens: 60000, modelOverrides: { "local/small-32k": { keepRecentTokens: 12000 } } } },
	context,
);
await root.configure({ compaction: null }, context); // back to the settings
```

每个字段来自第一个设置它的层：会话的 `modelOverrides` 条目、设置的 `modelOverrides` 条目、会话自己的字段，然后是设置。因此模型专属值胜过通用值，同一层级上会话胜过 harness：上例中，`research` 在任何地方都没有覆盖的模型上保留 60000 个 token，在 `local/small-32k` 上保留 12000 个；若它没有自己的条目，在该模型上会得到设置的 8000。例外是会话上的 `enabled: false`，它同样胜过设置的模型覆盖。变更会整体替换已存储的设置；`configure()` 对不是 0 或更大整数的 token 数抛出 `RangeError`。子会话和分叉像 agent 的其他部分一样继承它。

当提供商因上下文过长而拒绝请求时，generation 会压缩并重试一次。会在当前上下文起点之前切掉的摘要，在放置时以 `stale` 结算，因此当多个摘要同时在途时，切得最远的那个保持生效。摘要花费计入 `pi.usage`。`CompactionTask` 上的 `beforeCompact` 钩子可以拒绝或提供自己的摘要。

当 generation 在阻塞阈值处等待的压缩失败时，generation 也失败，且不发送请求：其输入以 `model_error` 和 detail `Compaction failed: <error>` 结算为 `unanswered`。没有找到可压缩内容或被拒绝的压缩则让请求继续进行。

运行中的压缩列在 `docs["pi.live"].compactions` 中，带其 `trigger`（`manual`、`threshold` 或 `overflow`）、attempt 和重试退避。最新的失败留在 `docs["pi.live"].compactionFailure`（任务、trigger、错误）中，直到某次压缩产生摘要。

## 钩子

钩子让扩展在选中它们的会话中观察或调整内置任务：

```typescript
import { GenerationTask, hook, ToolTask } from "@earendil-works/pi-durable";

const Guard = defineExtension({
	name: "guard",
	hooks: [
		hook(ToolTask, { beforeTool: (call) => (call.name === "bash" ? { block: "bash is disabled here" } : undefined) }),
		hook(GenerationTask, { onYield: (answer) => (needsMoreWork(answer) ? { kind: "continue", continue: "Keep going." } : undefined) }),
	],
});
```

- **Generation：** `beforeRequest`（替换某个请求的消息）、`beforeProviderRequest`（替换某个请求的提供商请求体，例如设置提供商专属字段）、`afterResponse`、`onYield`（用另一条用户消息继续 run，或返回决定回答是否成立的任务）、`afterTools`（在一轮工具完成后运行；可以返回在该轮结束前运行的任务），以及 `afterRun`（在 run 结束前运行的任务）。任务用 `hookTask()` 构建（见下）。
- **工具：** `beforeTool`（阻止、重写参数或让调用等待，见下）和 `afterTool`（替换结果）。`afterTool` 能看到工具任务写入的每个结果，也包括 Harness 自己写入的错误结果（unavailable、invalid、blocked、interrupted、restart limit、aborted），可按其诊断码区分；超过 `settings.restartLimit` 后它不再运行。中止时它在 abort 处理器内运行，因此慢钩子会延迟 `abort()`。

要把钩子限制在某些会话，只在那些会话中选中其扩展，例如用 `configure({ extensions: { add: [Guard] } })`。

钩子读取已提交的文档（`api.snapshot()`）和会话的原始历史（`api.entry()`、`api.entries()`），后者从不会被压缩改变。

### 工具运行前的门禁

`beforeTool` 钩子可以返回 `{ sleep: { signals?, until? } }`，让调用在运行前停泊，例如等待某人批准。每次唤醒都会从头重新运行调用的检查，包括每个 `beforeTool` 钩子，因此门禁用 `api.readSignal()` 读取其 key，并通过、阻止，或在新 key 上再次睡眠：

```typescript
const Approval = defineSignal({ name: "approvals.decision", version: 1, schema: obj({ allow: bool() }) });
const DAY = 24 * 60 * 60 * 1000;

const Approvals = defineExtension({
	name: "approvals",
	hooks: [
		hook(ToolTask, {
			beforeTool: async (call, api, context) => {
				if (call.name !== "bash" || !isRisky(call.arguments)) return undefined;
				const key = digest(call.arguments); // other arguments, another question
				const state = await api.readSignal(Approval, key, context);
				// One deadline per question: later passes reuse the memoized one.
				const until = await api.memo(`approvals.until.${key}`, api.now() + DAY, context);
				if (state === undefined) return { sleep: { signals: [Approval.key(key)], until } };
				if (state.kind === "expired") return { block: "No approval within a day" };
				return state.value.allow ? undefined : { block: "Not approved" };
			},
		}),
	],
});
```

- 第一个 `block` 或 `sleep` 会终止这条链。只有一整轮检查结束时既没有 block 也没有 sleep，调用才会执行；此后，`beforeTool` 不再为它运行。
- 在此期间调用的槽位是 `sleeping`；展示问题的任何东西用 `harness.signal()` 和该槽位的任务 ID 投递回答。
- 安装或移除扩展，以及重新打开 Harness，都会唤醒停泊的门禁，因此由当前安装的门禁决定。如上所述记忆化截止时间，并让门禁的副作用保持幂等：它在每次唤醒时都会再次运行。
- 批准绑定到它当时看到的参数；之后重写参数的重写钩子可能用无人批准过的参数运行该调用。请相应地安排这些扩展的顺序。
- 破坏规则的睡眠（既没有 `until` 也没有信号、已经服务过一次等待的 key）会以 `invalid_park` 错误结果结束该调用。

### run 结束后的工作

`afterRun` 钩子在 run 回答之后启动持久工作，无需工具调用：例如在编辑过文件的 run 之后运行项目的测试。它返回用 `hookTask()` 构建的任务，generation 把它们创建为自己的子任务，并在 run 结束前等待它们：

```typescript
import { defineExtension, GenerationTask, hook, hookTask, ToolResultEntry } from "@earendil-works/pi-durable";

const TestsAfterEdits = defineExtension({
	name: "tests-after-edits",
	tasks: [RunTests], // a task of yours, defineTask(): runs the tests, then commits its result
	hooks: [
		hook(GenerationTask, {
			afterRun: async (run, api, context) => {
				// The run's own entries, also those a compaction summarized.
				const range = { minEntryId: run.first, maxEntryId: run.last, order: "ascending" } as const;
				const { items } = await api.entries(range, 1000, undefined, context); // page with `next` for longer runs
				const edited = items.some((entry) => {
					const message = entry.model?.[0];
					return ToolResultEntry.is(entry) && message?.role === "toolResult" && message.toolName === "edit";
				});
				return edited ? { tasks: [hookTask(RunTests, { command: "npm test" })] } : undefined;
			},
		}),
	],
});
```

- **时机：** 在最终回答或 `terminate` 轮次之后，不在 `onYield` 继续维持 run 时，也绝不在失败或中止之后。
- **回答优先：** 在询问钩子之前，回答已提交、run 的输入已结算为 `done`，因此 `Submission.wait()` 在回答处兑现。
- **完成前保持忙碌：** `pi.live.run` 保留，`run.afterRun` 列出这些任务，因此会话保持忙碌，`waitForIdle()` 包含它们；Stop 会中止它们；崩溃会恢复它们。在它们存在之前崩溃会再次询问钩子；一旦存在，就绝不会问两次。
- **此期间的输入：** steer 和跟进输入排队，并在任务完成后启动下一次 run；`whenBusy: "reject"` 和 continue 会抛出 `ConversationBusy`。
- **给模型的结果：** 任务在其提交之前拿到会话句柄，即 `const handle = (await runtime.conversation(runtime.conversationId, context))!`，并在其中用 `handle.admit(tx, draft)` 接纳一次写入或跟进输入（例如说"测试失败了：……"），且要在自己的表写入之前。两者都在 run 结束时放置：写入排在所有排队的用户输入之前，跟进输入按队列顺序与其他项一起。跟进输入会启动一次修复 run，它会以新的轮次预算再次询问 `afterRun`，因此请在扩展中限制这类循环。
- **损坏的请求**（未安装的任务或内置任务、非 JSON 输入、抛出异常的 `initial()`）会针对钩子的扩展通过 `onReport` 报告并跳过；run 仍然结束。

### 回答成立之前的工作，以及一轮之后的工作

`onYield` 和 `afterTools` 钩子以同样方式返回用 `hookTask()` 构建的任务，作为 generation 的子任务：

```typescript
const Reviewer = defineExtension({
	name: "reviewer",
	tasks: [Review, AskToGoOn], // tasks of yours
	hooks: [
		hook(GenerationTask, {
			// Review completes with a YieldDecision: { continue: "Explain your reasoning." } sends the agent back.
			onYield: async () => ({ tasks: [hookTask(Review, null)] }),
			// AskToGoOn completes with an AfterToolsDecision: { terminate: true } ends the run after this round.
			afterTools: async () => ({ tasks: [hookTask(AskToGoOn, null)] }),
		}),
	],
});
```

- **`onYield` 任务决定回答是否成立。** 回答已在记录中，但 run 的输入保持打开，因此 `Submission.wait()` 和每个调用者只会看到任务允许成立的回答。任务从 `docs["pi.live"].run.yield.answer` 读取回答的条目。按创建顺序，第一个以持有有效用户输入的 `{ continue }` 完成的任务会让 agent 在同一次 run 中继续工作，除非期间排入了用户消息或重置；无效的会传给下一个任务。用它做审查；对已成立回答的后续工作（例如投递它）请用 `afterRun`。
- **`afterTools` 任务在该轮结束前运行。** 以 `{ terminate: true }` 完成的任务会结束 run，就像所有调用都要求终止的那一轮；想让 agent 改变方向的任务在其终结提交中提交一个 steer。除 `null` 或 `AfterToolsDecision` 之外的任何结果都会被报告并忽略。
- **停泊：** 这些任务可以在信号（例如某人的回答）上睡眠，因此 Session 在等待期间不持有进程。

## 更多会话与分叉

```typescript
const other = await harness.createConversation({ ownership: { kind: "ownerless" } }, context);
const fork = await root.fork(entryId, { ownership: { kind: "ownerless" } }, context);
```

分叉看到父会话直到 `entryId` 的条目，并独立继续。它保留父会话在该条目处的 agent，但获得新的提供商会话身份。两者都接受 `agent` 和 `init`，在创建提交中生效。

## 中止与子代理

`await root.abort(context)` 停止一个会话：排队的输入被撤回（排队的写入保留），其当前工作中的每个任务被中止，调用在会话空闲后兑现。

会话可以由任务**拥有**。子代理工具在 `api.commit()` 内用 `ownership: { kind: "task", taskId: api.taskId }` 创建其子会话，然后通过 `api.conversation(id)` 驱动它：

```typescript
const Subagent: Extension = defineExtension({
	name: "subagent",
	tools: [
		defineTool({
			name: "subagent",
			description: "Delegate a self-contained task to a subagent and get its answer back.",
			parameters: obj({ task: str() }),
			replay: "safe", // a rerun after a crash finds the same child and submission
			execute: async (args, api, context) => {
				const child = await api.commit(async (tx) => {
					// The ownership index remembers the child, so a rerun reuses it.
					const existing = (await tx.scanConversations({ ownerTaskId: api.taskId }, 1)).items[0];
					if (existing !== undefined) return existing.id;
					// Starts as a copy of this conversation's agent: model, extensions, tools, cwd.
					const created = await tx.createConversation({ ownership: { kind: "task", taskId: api.taskId } });
					// A cheaper model, and no subagents of its own.
					await configure(tx, created.id, { model: haiku, extensions: { remove: [Subagent] } });
					return created.id;
				}, context);
				await api.details({ conversationId: child }, context); // lets a UI attach to the child
				const request = { type: "input", content: args.task, requestId: `subagent:${api.taskId}` } as const;
				const settled = await (await (await api.conversation(child, context))!.submit(request, context)).wait(context);
				return { output: [{ type: "text", text: settled.status }] };
			},
		}),
	],
});
```

被拥有的工作属于其拥有者：

- 中止该调用会中止子会话。调用失败也一样：`execute()` 抛出，或崩溃打断了不可重放的调用。
- 只有子会话空闲后，父会话才空闲。
- 用 `{ background: true }` 创建的任务是一道边界：它拥有的工作能在父会话的中止中存活，也不会让父会话保持忙碌。`root.abort(context, { background: true })` 也会中止它。

示例把两种模式都作为产品代码展示：

- [`21-subagent-foreground.ts`](test/examples/21-subagent-foreground.ts)：上面的工具，返回子会话的回答。UI 通过调用的 `details` 找到子会话，并把子会话的事件缩进打印在该调用之下。
- [`22-subagent-background.ts`](test/examples/22-subagent-background.ts)：一个 `subagent` 工具背后的持久子代理，支持启动、发消息（steer 或跟进）、等待、停止和列出。每个子会话由一个后台锚点任务拥有，因此父会话的 Esc 和空闲等待绝不会波及它。每条消息由一个后台报告任务投递，该任务在回答到达后把它作为跟进输入回传给父会话；request ID 防止重启后重复发送消息或报告。

## 子任务

任务可以拥有子任务（用 `ownership: { kind: "task", taskId }` 创建），并通过提交 `waiting` 状态来等待它们：

```typescript
pay: async (task, runtime, context) => {
	await runtime.commit(async (tx) => {
		const payments = [];
		for (const card of task.input.cards) {
			payments.push(await tx.createTask(Payment, { card }, { ownership: { kind: "task", taskId: task.id } }));
		}
		// Resume in `decide` once every payment is done; the first failure aborts the rest.
		return { status: "waiting", checkpoint: { phase: "decide", payments }, on: payments, policy: "failFast" };
	}, context);
},
decide: async (task, runtime, context) => {
	const outcomes = await runtime.outcomes(task.state.checkpoint.payments, context);
	// ...commit the checkout's own outcome
},
```

- **等待：** 任务在等待期间不运行代码。`allSettled` 在 `on` 中每个任务完成后恢复；`failFast` 在第一个子任务失败时也会中止其他子任务；`any` 在某个任务完成后恢复，`task.state.wake`（`{ reason: "tasks", ended }`）列出已结束的任务。`on` 也可以指定其他任务，配合 `allSettled` 或 `any`。
- **结束：** 在其拥有的工作仍在运行时完成的任务处于 `completing`：其结果已决定，但要等那项工作完成后才成为终结状态，`waitForTask()` 也才返回。失败或中止的结果会先中止那项工作。
- **中止：** 中止自底向上运行。中止一个任务会先中止它拥有的工作，其自身的 abort 处理器只在那项工作完成后才开始，因此每个任务撤销自己的影响。

[`23-child-tasks.ts`](test/examples/23-child-tasks.ts) 运行一个带四笔支付的结算：一张被拒绝的卡、一个被取消的结算，以及支付运行期间的一次重启。

## 任务图

`harness.watchTaskGraph(context)` 把 Session 的每个存活任务作为一个值来观察，用于任务面板或调试，类似会话的 `watch()`。每个节点都有其拥有者边（`owner` 任务，或对由会话拥有的任务为无）、其状态、是否为 `background` 或被 abort 标记，以及它拥有的会话。

```typescript
const graph = await harness.watchTaskGraph(context);
graph.start(async (call) => {
	if (call.kind !== "value") return;
	for (const node of Object.values(call.value.tasks)) {
		const status = node.state.status === "waiting" ? `waiting on ${node.state.on.join(", ")}` : node.state.status;
		console.log(`${node.id} ${node.kind} ${status}`, node.owner ?? `conversation ${node.conversationId}`);
	}
});
```

任务在创建它的提交中出现，在使其终结的提交中离开。状态是已提交的状态：`pending`、`running`、`waiting`（带 `on` 和 `policy`）、`sleeping`（带 `until` 和它等待的 `signals` key，若已设置），以及 `completing`（带所持结果的状态）。重启后，原本为 `running` 的任务在再次运行之前显示为 `pending`。待处理任务是否因定义缺失而被阻塞不属于任务图的一部分；`harness.inspect()` 会报告这一点。任务图只列存活任务：一旦子代理的拥有者任务是终结的，其会话中后来的任务就是顶层节点，而会话的 `ConversationRecord.owner`（也在其视图的 `conversation` 中）将它链接到父会话。[`23-child-tasks.ts`](test/examples/23-child-tasks.ts) 在支付运行时打印结算的树。

## 你自己的状态

文档是与条目一起提交的类型化 JSON 对象。定义一个文档，并在提交中编辑它：

```typescript
import { defineDoc } from "@earendil-works/pi-durable";

const Todos = defineDoc<{ items: string[] }>({
	kind: "app.todos",
	version: 1,
	scope: "conversation",
	history: "latest", // or "rewindable" to read old values with snapshotAsOf()
	fork: "initial", // what a fork starts with: "initial", "current", or "asOf"
	initial: () => ({ items: [] }),
	checkpointWhen: () => false, // required: true stores this change as a complete base, bounding replay
});

await root.commit(async (tx) => {
	(await tx.doc(Todos, root.id)).items.push("write docs");
}, context);
console.log(await harness.snapshot(Todos, root.id, context));
```

丢失代价很小的提交（例如你自己的流式进度）可以立即展示、稍后存储：

```typescript
await root.commit(
	async (tx) => {
		(await tx.doc(Todos, root.id)).items.push("draft"); // a document like Todos: latest, fork "initial"
	},
	context,
	{ persistence: { kind: "deferred", withinMs: 1_000 } }, // without withinMs: settings.progress.persistWithinMs
);
```

watch 和视图立即看到它。存储会在下一次读取或写入该文档的提交时、在文档离开内存之前、关闭时，以及最晚约 `withinMs` 之后获得它；`observeCommits()` 那时看到它，内容正是被存储的内容（提交退役的文档只显示为它的退役）。崩溃会丢失尚未存储的内容，因此不要在这种值上派生出任何持久内容，除非在一个读取它的提交内。只有除了现有 `history: "latest"` 且 `fork: "initial"` 的文档之外什么都不改变的提交才会被延迟；其中的任何其他内容（例如条目、新文档或任务状态）会立即存储。

`harness.watchDoc()` 像上面的视图一样观察单个文档。文档 watch 跟随其地址：退役是一次带 `retired: true` 的调用，值是 watch 最后收到的值（在退役提交本身中做出的变更不会显示），且不带 ops，之后在那里创建的文档以 `[["r", value]]` 在同一次 watch 上到达。任务文档的 watch 随其任务以 `ended` 结束：在结束该任务的提交的退役调用返回之后，或者在 Harness 关闭时该调用从未被投递（watch 从未启动）；它的观察者在退役之后立刻收到 `end({ kind: "ended" })`。`HarnessOptions.conversationCreated(tx, conversation)` 在每个创建或分叉会话的提交中运行，包括工具的原始 `tx.createConversation()`，因此每个会话都能得到你的文档；`createConversation()`、`fork()` 和 `root()` 中的 `init` 在同一提交中写入每次调用的数据。扩展的工具、片段和钩子通过 `api` 或 `input.read` 读取自己的文档，并把缺失的文档视为其默认值（[`10-extension-state.ts`](test/examples/10-extension-state.ts)）。

## 用量与成本

每个会话在 `docs["pi.usage"]` 中保存 token 和成本总计：模型响应按 `provider/model` 统计，报告用量的工具结果按工具名统计。失败和中止的尝试也计入。整个 Session：

```typescript
const usage = await harness.usage(context); // { models: { "openai/gpt-6-sol": Usage }, tools: {...} }
```

## 存储

| 后端 | 导入 | 说明 |
|---|---|---|
| Memory | `MemoryStorage`，来自包根 | 不持久化任何内容。 |
| IndexedDB | `IndexedDbStorage.open(name)`，来自 `@earendil-works/pi-durable/storage/indexeddb` | 仅浏览器可用的存储，位于一个 IndexedDB 数据库中。 |
| SQLite | `openNodeSqliteStorage(file)`，来自 `@earendil-works/pi-durable/storage/sqlite/node` | 一个数据库文件。WAL 模式加 `synchronous = NORMAL`：提交能挺过进程崩溃；最新的提交在断电或宿主故障时可能丢失。 |
| JSONL | `openNodeJsonlStorage(directory, context)`，来自 `@earendil-works/pi-durable/storage/jsonl/node` | 一个目录中的仅追加文件。传入 `{ fsync: true }` 以在写入标记之前把某次提交写入的文件（以及该提交创建的目录）刷到磁盘，传入 `{ readOnly: true }` 以查看另一个进程正在写入的目录。它还会把整个历史保留在内存中，因此内存随之增长；长期运行的 agent 请使用 SQLite。 |
| Cloudflare Durable Object | `openDurableObjectSqliteStorage(ctx.storage)`，来自 `@earendil-works/pi-durable/storage/sqlite/cloudflare` | 一个由 SQLite 支持的 Durable Object 的 SQLite 存储；提交就是它的存储事务。 |

在浏览器中，用 `await IndexedDbStorage.open(name)` 打开 IndexedDB 存储。同一时间必须只有一个拥有者持有该数据库；
请在其生命周期内使用 [Web Lock](https://developer.mozilla.org/docs/Web/API/Web_Locks_API)，而不是在竞争的标签页或 worker 中打开
它。持久保留很重要时，调用 `await navigator.storage.persist()`。

SQLite 存储在共享数据库时可以为表和索引建立命名空间：向
`SqliteStorage.open(database, options)`、`openNodeSqliteStorage(path, options)` 或
`openDurableObjectSqliteStorage(ctx.storage, options)` 传入 `{ prefix: "pi_" }`。存储把带前缀的名称渲染进其 SQL，因此适配器
无需支持。前缀必须是 SQLite 标识符，且不能以 `sqlite_` 开头；宿主可能保留更多前缀，例如
Durable Objects 中的 `_cf_`。改变前缀不会迁移已有数据。

通过 Cloudflare 适配器、用同一存储对象打开的多个 Pi 存储会自动共享一个
操作队列。要与宿主表共享数据库，请创建一个适配器并把它同时用于 Pi 和所有宿主查询；
直接调用存储会绕过队列，并可能随某个 Pi 事务一起回滚：

```typescript
const database = new DurableObjectSqliteDatabase(ctx.storage);
const piStorage = await SqliteStorage.open(database, { prefix: "pi_" });
await database.exec("CREATE TABLE IF NOT EXISTS host_notes (text TEXT)");
await database.run("INSERT INTO host_notes (text) VALUES (?)", text);
```

一个进程一次写入一个存储；没有跨进程锁。打开 JSONL 存储也会写入：它截断残缺的行和未确认的 sidecar 记录，并移除后续提交已不再需要的 sidecar 记录。因此，观察由另一个进程写入的目录时要用 `{ readOnly: true }` 打开：这种打开不写入任何内容，在内存中跳过相同记录，持有打开时已提交的状态，其 `commit()` 以 `JsonlStorageReadOnlyError` 拒绝。与提交竞争的只读打开会被重试。可移植的 SQLite 和 JSONL 核心（`/storage/sqlite`、`/storage/jsonl`）不依赖 Node API 运行，例如在 Bun 或 Cloudflare Durable Objects 中，只要有异步的 `SqliteDatabase` facade 或来自 `@earendil-works/pi-durable/env` 的 `FileSystem`。

SQLite 适配器实现基于 promise 的 `exec`、`run`、`get`、`all`、`transaction` 和 `close`。`run`、`get` 和 `all` 接受 SQL 文本加位置绑定；适配器可以按 SQL 文本缓存预处理语句。事务回调接收一个事务句柄；事务内的所有工作都必须使用它，句柄在回调结算时过期。适配器必须排队无关操作和其他事务，直到该事务完成，因此在回调内调用 `database` 自身永远不会结算：

```typescript
await database.transaction(async (transaction) => {
	await transaction.exec("CREATE TABLE example (value TEXT)");
	await transaction.run("INSERT INTO example (value) VALUES (?)", "stored atomically");
});
```

自定义后端的 `commit(batches, receive, context)` 按顺序存储 `batches`，每个作为一次带自己 seq 的原子提交，并对照先前批次留下的状态检查，尽可能减少往返。它会在自己的检查（全局 ID、文档动作、副本解析）拒绝的第一个批次处停止：它之前的批次保持存储，它和之后的批次不存储。一旦它们持久化，它就按顺序同步地为每个已存储批次调用 `receive(index, seq)`，然后以 `{ stored, refused? }` 兑现；对未知结果（连接丢失、语句或 `COMMIT` 失败）则拒绝。`receive` 是持久性回执：Session 之后一次一个地发布每个批次，因此内存和每个视图绝不会显示部分日志。`receive` 不调用任何 Storage 方法，也从不抛出。自定义后端可以用任何兼容 Vitest 或 Jest 的运行器运行共享一致性测试套件，它也检查这一点：

```typescript
import { registerStorageConformance } from "@earendil-works/pi-durable/testing";
import { describe, expect, it } from "vitest";

registerStorageConformance({ describe, expect, it }, "My Storage", async (use) => {
	const storage = await openMyStorage();
	try {
		await use(storage);
	} finally {
		await closeMyStorage(storage);
	}
});
```

包根会加载 pi-schema，因为工具任务用 pi-ai 的 `validateToolArguments()` 校验参数。

## 错误

三条规则决定错误的后果：

1. **存储错误会终结 Harness。** 遇到它的调用以该错误拒绝。此后的一切以及每个待处理的等待都以 `SessionFailed` 拒绝（其 `cause` 是那个错误）；watch 以 `failed` 结束；运行中的任务收到其 abort 信号；`onReport` 收到一次错误。Harness 随后自行关闭。不会重试任何东西；自定义存储自行重试其瞬时失败。重新打开即可恢复：提交是原子的，因此存储是一致的，用相同 `requestId` 重新提交会找到一个已被接纳的 submission。
2. **无效读取只会让该调用失败：** 对于错误的游标、未知的会话或文档未保留的历史，存储读取会抛出 `StorageRequestError`。被你取消的读取也只让自己失败。这一豁免只覆盖读取：来自 `commit()` 或 `mintId()` 的任何错误（包括 `StorageRequestError`）都像规则 1 那样终结 Harness。
3. **你的代码只会让其自身单元失败：** 抛出异常的任务 phase 会让该任务进入 faulted，抛出异常的工具得到错误结果，抛出异常的钩子会被报告并跳过（`beforeTool` 会阻止该调用），抛出异常的提交回调会回滚该提交。抛出异常或返回被拒绝 promise 的监听器会被报告，其他监听器仍会运行。例外是宿主 `RegistryReader` 的 `snapshot()` 抛出：没有它 Harness 无法调度，因此会像存储错误一样让 Harness 失败。

`harness.closed` 在 Harness 关闭后兑现（由 `close()` 或存储错误之后），因此宿主可以这样在失败时重启：

```typescript
harness.closed.then((end) => {
	if (end.kind === "failed") reopen(end.error);
});
```

失败会自行关闭 Harness；`closed` 在该关闭完成后兑现，即使存储无法干净关闭。关闭会等待运行中的任务代码返回，因此忽略其 abort 信号的代码会延迟 `closed`。

## 示例

可运行的示例位于 [`test/examples`](test/examples)。在此包目录下这样运行一个：

```bash
node --conditions=source --experimental-strip-types test/examples/13-chat.ts
```

| 示例 | 展示 |
|---|---|
| [13-chat](test/examples/13-chat.ts) | 一个问题与一个回答 |
| [15-real-model](test/examples/15-real-model.ts) | 从 OpenAI 流式获取回答 |
| [16-coding-tools](test/examples/16-coding-tools.ts) | 在 JSONL 存储上使用工具的一轮 |
| [17-print](test/examples/17-print.ts) | 打印模式：提交提示词，打印回答 |
| [18-json](test/examples/18-json.ts) | JSON 模式：在 SQLite、JSONL 或内存上，原始的视图操作，或每次变更追加的条目和 `pi.live` |
| [19-inbox](test/examples/19-inbox.ts) | 忙碌时的 steer、跟进输入、写入和撤回 |
| [20-late-join](test/examples/20-late-join.ts) | 在 run 中途附加视图：运行中工具的输出，然后是流式回答 |
| [21-subagent-foreground](test/examples/21-subagent-foreground.ts) | 一个可重放的子代理工具，其子会话由该调用拥有，子会话的记录显示在该调用之下 |
| [22-subagent-background](test/examples/22-subagent-background.ts) | 持久子代理：启动、steer、停止、列出、回传回答，且重启安全 |
| [23-child-tasks](test/examples/23-child-tasks.ts) | 拥有并等待四笔支付的结算：failFast、中止、重启 |
| [24-compaction](test/examples/24-compaction.ts) | 一段长对话分别在后台、手动以及上下文溢出后压缩 |
| [25-coding-agent](test/examples/25-coding-agent.ts) | CodingTools、来自设置对象的实时设置、跟随会话目录的环境 |
| [26-plan-mode](test/examples/26-plan-mode.ts) | 作为扩展实现的只读计划模式，带自己的文档，用 `configure()` 切换 |
| [27-reviewer](test/examples/27-reviewer.ts) | 一个审查会话，带自己的模型、扩展、工具、目录和审查循环 |
| [28-sandbox-per-conversation](test/examples/28-sandbox-per-conversation.ts) | 每个会话一个环境，从应用文档中查找 |
| [29-tool-override](test/examples/29-tool-override.ts) | 为某些会话提供同名 bash，以及一个对胜出的 bash 计时的包装器 |
| [30-reload-and-restart](test/examples/30-reload-and-restart.ts) | 在调用中途重载扩展，以及存储的选项挺过重启 |
| [31-transcript](test/examples/31-transcript.ts) | 客户端在窗口化视图上的记录：实时追加、带空隙的停顿、加载该空隙和更早的分页，以及用 `from` 恢复 |
| [32-tests-after-edits](test/examples/32-tests-after-edits.ts) | 一个 `afterRun` 钩子，在每次编辑过文件的 run 之后运行测试，失败时启动修复 run，输入则等待它们 |
| [33-turn-limit-and-continue](test/examples/33-turn-limit-and-continue.ts) | 每个会话的轮次上限、`runFailure`，以及在不输入用户消息的情况下继续 |
| [34-submit-in-commit](test/examples/34-submit-in-commit.ts) | 用 `admit(tx, draft)` 和 `whenIdle: "reject"` 在宿主自己的提交中接纳访客的 steer |
| [35-durable-on-the-store](test/examples/35-durable-on-the-store.ts) | Chord 宿主存储中的 `StoreStorage` 上的 Harness，与某个 Chord 对象自己的表相邻：一个提交队列、一个 id 分配器、一次导出 |
| [36-durable-views](test/examples/36-durable-views.ts) | 一个 Chord 对象用 `self.follow` 跟随 Durable 视图：其帧和一个读取所跟随值的成员 |
| [37-harness-registry](test/examples/37-harness-registry.ts) | Chord 对象中的 Harness：通过 Chord 注册表贡献的扩展，以及在一个 Harness 关闭时移动到下一个的跟随者 |
| [38-signals](test/examples/38-signals.ts) | `defineSignal()`、每个 `harness.signal()` 结果，以及提前信号立即唤醒睡眠 |
| [39-ask-a-person](test/examples/39-ask-a-person.ts) | 一个带截止时间、等待某人回答的任务：得到回答，然后过期且迟到的回答被拒绝；睡眠期间的 `wake()` |
| [40-tool-waits-for-webhook](test/examples/40-tool-waits-for-webhook.ts) | 一个在其 webhook 信号上停泊的 CI 工具：停泊前的崩溃（幂等记忆化）以及停泊期间的 Stop（`cancel`） |
| [41-tool-polls](test/examples/41-tool-polls.ts) | 一个按时间停泊、带退避轮询慢作业的工具 |
| [42-parallel-children](test/examples/42-parallel-children.ts) | `executeTool(..., { wait: false })` 和 `policy: "any"` 的停泊，跨多次唤醒按 key 收集结果 |
| [43-subagent-waits](test/examples/43-subagent-waits.ts) | 一个子代理工具停泊在 `SubmissionSettled`（`notify`）上，而其子会话停泊等待某个人 |
| [44-approval-gate](test/examples/44-approval-gate.ts) | 一个按参数索引、带记忆化截止时间的 `beforeTool` 批准门禁，每次唤醒都询问的第二个门禁，拒绝与过期 |
| [45-review-on-yield](test/examples/45-review-on-yield.ts) | 一个 `onYield` 审查任务，其 `{ continue }` 把 agent 送回继续工作，以及排队的用户消息胜过它 |
| [46-after-tools-terminate](test/examples/46-after-tools-terminate.ts) | 一个 `afterTools` 任务询问某个人是否继续：先 steer，然后 `{ terminate: true }` |
| [47-fit-images](test/examples/47-fit-images.ts) | 在存储之前把图像适配到模型限制：用 `fitImage` 处理附加照片，用 `fit-images` 扩展处理工具的截图 |
| [00](test/examples/00-conversation.ts)–[12](test/examples/12-recovery.ts) | 底层各层：会话、文档、分叉、watch、Harness、agent 配置、重载、扩展状态、任务、恢复 |

调用 OpenAI 的示例需要 `OPENAI_API_KEY`；其余大多数使用 faux provider。

## 设计文档

- [`docs/spec.md`](https://github.com/earendil-works/pi/blob/main/packages/durable/docs/spec.md)：规范性规范

基准测试：`npm run bench:storage`、`npm run bench:storage:memory`、`npm run bench:tool-output` 和 `npm run bench:nested-tools`。

## 许可证

MIT
