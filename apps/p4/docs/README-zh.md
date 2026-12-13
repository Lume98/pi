# p4：从这里开始

p4 是每人一个 Pi：在个人机器上运行一个服务器，每个会话一个 worker 进程，其余一切都作为插件，构建在 Chord（`packages/chord`：对象、准入、表、列表、重载）和 Durable（`packages/durable`：agent 的运行时）之上。插件在三个宿主上以切面（facet）运行：服务器（`server.ts`）、会话的 worker
（`worker.ts`）和页面（`web.tsx`），并且只通过 p4 的 API 导入它：base 的入口点和内置插件的契约（`plugins.md` §1）。插件是仓库中的一个文件夹，由其唯一的 `plugin("<name>")` 调用命名（内置插件为
`pi.<plugin>`）；一个仓库可以是一个插件，也可以是其 `package.json` 在 `chord.plugins` 中列出的文件夹（`plugins.md` §1，"布局"）。things 层
（base 中的 `src/things`）是共享模型：工作区持有各种 kind 的 thing；授权（grant）把某个 thing 上的一个 tick 赋予一方；
World 回答谁可以做什么，并提供列表。页面是运行在 Elanor 上的 React，面向桌面和手机。

**我们的工作方式**（[process.md](process.md)）：在 main 上做小提交，并且先在由你自己的检出运行、其 agent 编辑该检出的 Pi 中看到它运行
（[developing.md](developing.md)）。Chord 和 Durable 只有得到 Mario 的同意才能改动，其 API 和命名由他决定；base、things 层和 harness 在推送前需经评审。

按顺序完整阅读你任务所在的那一行，"查找"只在需要时阅读。绝不要整篇阅读：`target-api.md`、
`things-decisions.md`、Chord 的设计与决策、Durable 的 spec。除非以
`packages/` 开头，路径都在 `apps/p4/` 下。Token 数按字节 / 3.5 计算。

**核心**（除服务器代码外的每个任务）：本 README 直到"查找"；`process.md`；`developing.md`；`names.md`（需要时看"词汇"）；`plugins.md`；`testing.md` 直到"性能与基准"，减去该任务的跳过项；约 19k。

## 任务

target-api、Chord 和 Durable 是用于查阅文档未解答问题的查找资料。领域文档的"参考代码"给出源码的行范围，
其"不要复制"说明哪些不要复制；文件头历史（issue 键、决策编号）绝不复制。

### 一个 kind：带存储和 tick 的 thing
- **文档：** 对于既无视图也无工具的 kind，只需核心；视图看 `page.md`，工具看 `harness.md`；
  约 16k，两者都需要时 29k。
- **配方：**"我想要最小的插件：一个计数器"（带视图的完整 kind，可照抄）、"我想要带状态和方法的
  kind"、"我想要说明谁可以做什么：tick 及其层级"、"我想要说明谁可以创建一个，以及 create 交出
  什么"、"我想要测试我的 kind 的服务器端"；设置、Pi 中的一个 thing、事件或后续变更只在需要时看。
  它的测试：`testing.md`"一个 kind 的测试"。
- **target-api：** §3、§4、§24；列表看 §14。修改已存储的数据：下一个任务。
- **源码：** notes，范例 kind：`plugins/notes/contract.ts`（`NotesKind`）、`store.ts`（`NotesStore`）、
  `server.ts`（每个调用方的分页列表 `notesList`，即时页面读取 `pageOf`）；测试在 `test/server.test.ts`，其
  plans 与 things 存储的 plans 一起在 `test/things/plans.test.ts`（`notes.ofNotebook` 行）。带数据的
  最小 kind：`plugins/sessions/defaults.ts`。带工具且无视图的 kind：`plugins/tools/`。带
  Settings 部分且无视图的 kind：`plugins/prompt/`。
- **Chord：** 插件编写"传给 Chord 的值"、"实时显示的表"、"其他对象读取的查询"。
- **跳过：** 无视图时跳过 `testing.md`"UI 测试"；`things.md`、`base.md`、`sessions.md`、`apps.md`；Durable。

### 修改表、文档或某个 kind 的已存储数据
- **文档：** 核心、`data.md`；约 19k。
- **配方：**"我想要在 kind 发布后修改它"。
- **target-api：** §4"较旧的持有者"，§23。
- **源码：** `packages/chord/test/examples/22-migrations.ts`（跨越两次部署的表）；Chord 的
  `src/store/table-evolve.ts`、`table-history.ts`；`src/documents/README.md`。
- **Chord：** 设计 §10（其中"表版本"、"`json(…)` 列"、"急切 `rows` 迁移"几条）、§27。
- **跳过：** `testing.md`"UI 测试"；`things.md`、`base.md`、`page.md`、`harness.md`、`sessions.md`、`apps.md`；Durable。

### 接口，或实现某个接口的 kind
- **文档：** 与 kind 相同。
- **配方：**"我想要多个 kind 位于同一个契约之后：一个接口"。
- **target-api：** §7。
- **源码：** `plugins/environments/`（`contract.ts`、`contract.server.ts`、`machines.ts`）；最小的实现型
  kind：`src/api/v1/testing/test-model-provider.ts` 与 `src/api/v1/testing/faux-model-provider/`。
- **Chord：** 插件编写"契约与版本"；设计 §27。**跳过：** 与 kind 相同。

### 工作区 kind（用固定或初始 thing 创建）
- **文档：** 核心，外观看 `page.md`；约 21k。
- **配方：**"我想要一个工作区 kind"。
- **target-api：** §8"工作区 kind"、"工作区由哪些 thing 构成"、"`makes` 与 `make`"。
- **源码：** `plugins/coding/contract.ts`、`project.ts`；`plugins/sessions/session.ts`；一个初始 thing：
  `test/things/kinds.ts`（`Badge` 的"Starter"）。
- **跳过：** `things.md`、`base.md`；Durable。

### agent：kind 的工具、harness 部件、提示词段落、钩子
- **文档：** 核心、`harness.md`；约 24k。
- **配方：**"我想要为我的 kind 提供 agent 工具"、"我想要把文本放进 agent 的提示词"、"我想要测试 agent
  工具"；钩子看"我想要在我的 kind 的工具上加一道关卡"。还没有 kind：复制 `docs/recipes/rc-tally/`。
- **target-api：** §6 及"代码模式"，仅用于查阅 `harness.md` 未解答的问题。
- **源码：** 有行为 kind 的工具：`plugins/notes/worker.ts`、`plugins/sessions/tools.ts`；塑造型部件：
  `plugins/tools/worker.ts`（及其行为工具 `agent-tools.ts`）；单独的提示词段落：`plugins/prompt/worker.ts`；
  通过请求的环境读取文件：`plugins/prompt/project-context.ts`；`plugins/harness/compose.ts`、
  `again-when.ts`、`installed-tool.ts`（`harness.md`"参考代码"）。
- **Durable：** 只在 `harness.md` 已覆盖之外再读：README"工具"、"钩子"、"系统提示词"、"代码模式"；spec §7、§12。
- **跳过：** `testing.md`"UI 测试"；`page.md`、`apps.md`、`things.md`、`base.md`。

### 会话与记录（transcript）
- **文档：** 核心、`sessions.md`（页面工作：其中"记录"、"已读标记"、"陷阱"）；worker
  或 harness 工作看 `harness.md`，页面工作看 `page.md`；约 21k；`harness.md` 另加 7.7k，`page.md` 5.2k。
- **配方：**"我想要创建一个会话并向它发送输入"、"我想要读取会话的记录"、"我想要一个只增不减的
  标记（read-at）"。
- **target-api：** §9。
- **源码：** `plugins/sessions/agent-thing.ts`、`store.ts`（报告围栏）、`start-pass.ts`、`facts.ts`、
  `agent-conversation.ts`；`plugins/transcript/rows.ts`、`live-store.ts`；页面上 `session-view.tsx`、
  `mark-read.ts`、`shown.ts`、`test/session-view.test.ts`（`sessions.md`"参考代码"）。
- **Durable：** worker 工作：README"观察会话"、"忙碌的会话"、"中止与子代理"；spec §9。
- **跳过：** `things.md`、`apps.md`、`base.md`。

### 视图或其他页面 UI
- **文档：** 核心、`page.md`；约 21k。
- **配方：**"我想要为我的 kind 提供视图及其地址片段"、"我想要它在手机和桌面上都正确"、
  "我想要一个由返回关闭的面板"、"我想要内置的设置与分享"、"我想要使用读者语言的文本"。
- **target-api：** §5、§18；地址和面板看 §21"地址"、"返回、重载、链接"。
- **源码：** `plugins/notes/notes-view.tsx`、`src/things/thing-page.ts`、`src/api/v1/web/held.ts`、
  `src/things/lists-page.ts`、`plugins/coding/rail-sections.tsx`（一个列表）（`page.md`"参考代码"）。
- **Chord：** `packages/chord/docs/shared-holds/design.md`；`packages/chord/src/react/`。
- **跳过：** `things.md`、`base.md`、`harness.md`；Durable。

### 应用
- **文档：** 核心、`page.md`、`apps.md`；约 25k。
- **配方：**"我想要一个应用"（模板）、"我想要我的应用的侧边栏保持加载"；只在构建相应内容时看
  "我想要我的应用里每层一个设置界面"、"我想要一个用于首页的应用"或"我想要会话中的一个头部项或侧面板"；coding 应用的
  扩展点看"我想要 coding 应用设置中的一节"、"我想要我的工作区 kind 的行在 rail 中看起来不同"、
  "我想要 coding rail 行上的一个菜单项"、"我想要 coding rail 中我自己的分组"。
- **target-api：** §20 直到"列表中的会话"、"视图"和"设置面板"；§21"视图与应用"、"无法显示
  某个位置的应用"、"由哪个应用或视图绘制"、"地址"、"返回、重载、链接"。
- **源码：** `plugins/coding/web.tsx`（全局，有自己的注册表）、`coding-app.tsx`、`app-frame.tsx`、
  `app-route.ts`、`rail-model.ts`、`settings-route.tsx`（`apps.md`"参考代码"）。
- **跳过：** `things.md`、`base.md`、`harness.md`；Durable。

### 创建 workspace、thing、人员和会话的服务器代码
- **文档：** 本 README 直到"查找"、`process.md`、`developing.md`、`names.md`；`plugins.md` §1；`testing.md`
  "命令"、"什么在哪里运行：分层"、"辅助函数"、"规则"；约 14k，另加配方。
- **配方：**"我想要从服务器代码创建工作区及其中的 thing"、"我想要给一个人角色、邀请他并移除他"、"我想要在单个
  thing 上的角色"、"我想要创建一个会话并向它发送输入"、"我想要针对真实服务器、带模型进行
  测试"。
- **target-api：** 仅用于查阅调用：§8"`makes` 与 `make`"、§10、§11、§9。
- **源码：** `makeThing`、`makeWorkspace`：`src/things/things-object.ts`（由
  `/v1/server` 重新导出）；每个 Pi 一次的种子：`plugins/coding/starter.ts`；测试：`src/api/v1/testing.ts` 中的 `testServer`。
- **跳过：** `plugins.md` 和 `testing.md` 的其余部分；`things.md`、`base.md`、`page.md`、`apps.md`；Durable。

### 理解或调试 things 层
- **文档：** 核心、`things.md`；页面侧看 `page.md`；约 22k，加上 `page.md` 为 27k。
- **target-api：** 所涉及部分的章节：§3、§7、§8、§10、§11、§14、§22。
- **源码：** `things.md` 把每个部分映射到其文件：从 `src/things/store.ts` 的写入路径开始，然后是
  `checks.ts`、`access-rules.ts`、`world.ts`。
- **Chord：** 设计 §10"缓存表"；插件编写"内存中的表：缓存表"；设计 §11"列表"。
- **跳过：** `harness.md`、`sessions.md`、`apps.md`；Durable。

### 理解或调试 base（`src/`、API、runner、测试 harness）
- **文档：** 核心、`base.md`；约 21k。
- **target-api：** §2（入口点）、§19（注册表）。
- **源码：** `base.md` 把每个部分映射到其文件：从 `src/server.ts`、`src/worker.ts`、`src/app.ts`、
  `src/api/v1/`、`plugins/runner/` 开始。
- **Chord：** 设计 §3（宿主、链接、路由）、§6"准入"、§16、§17、§21、§23。
- **跳过：** `things.md`、`page.md`、`apps.md`、`sessions.md`。

### 性能工作：测量、剖析、削减开销
- **文档：** 核心、`performance.md`；页面的开销看 `page.md`，World 的开销看 `things.md`；约 21k。
- **源码：** `bench/skeleton.ts`、`bench/support/result.ts`、`bench/support/memory.ts`、`bench/compare/`；计入统计的工作
  在 `test/things/admission.test.ts`；页面的波次在 `test/open-request-waves.test.ts`
  （`performance.md`"参考代码"）。
- **Chord：** 设计 §29、§30；`src/remote/provider.ts`（流窗口）。
- **跳过：** `apps.md`、`sessions.md`；Durable。

### 评审变更
上面任务对应的路径、`process.md`"评审"、diff 及其提交信息；领域文档的"不要复制"列表。

## 查找

### 文档

| 文档 | Token | 内容 |
| --- | --- | --- |
| `README.md`（直到"查找"）、`process.md`、`names.md` | 6.6k | 文档全图；我们的工作方式；每个事物一个名称 |
| `developing.md` | 3.0k | 从你的检出运行、由其自身 agent 修改的 Pi：设置、应用变更、重启、损坏的 base |
| `plugins.md` | 5.7k | 插件与 kind；共享规则 |
| `data.md` | 2.8k | 修改已存储的数据：版本、迁移、打开旧存储的测试 |
| `testing.md` | 5.6k | 测试 |
| `performance.md` | 4.7k | 基准、剖析、计数器、worker 预算、开销规则 |
| `things.md` | 5.7k | things 层 |
| `base.md` | 4.9k | 服务器、worker、runner、命令、应用变更、API、测试 harness |
| `harness.md` | 7.7k | agent 的 worker 侧 |
| `sessions.md` | 5.0k | 会话与记录 |
| `page.md` | 5.2k | web 切面；Elanor 和 Max 的规范（"外观"） |
| `apps.md` | 4.0k | 应用、框架、设置、切换器 |
| `recipes.md` | 29k | 任务优先的已校验代码，按标题组织 |
| `target-api.md` | 119k | 已确定的设计，按章节；"(ERNDL-…, planned)" 标记尚未构建的部分 |
| `things-decisions.md` | 64k | things 层为何如此，按条目编号 |

### 代码

| 路径 | 内容 |
| --- | --- |
| `src/` | base（重启会改变它）：`bin.ts`（命令）、`server.ts`、`worker.ts`、`app.ts`、`web/` |
| `src/api/v1/` | 插件导入的 API |
| `plugins/` | 内置插件，一个仓库（`plugins/package.json`：`"chord": { "plugins": ["*"] }`，每个插件没有 `package.json`），在 `../README.md` 中各占一行；`notes` 是范例 kind |
| `test/`、`bench/` | base 的测试、其 harness、基准；插件的测试在其 `test/` 中 |

### Chord：哪个问题读什么

`design`：`packages/chord/docs/design.md`；`authoring`：`packages/chord/docs/plugin-authoring.md`。

| 问题 | 阅读 |
| --- | --- |
| 对象、引用、准入、`ctx` | 设计 §5–8；插件编写"谁可以做什么：准入" |
| 传给 Chord 的值 | 插件编写"传给 Chord 的值" |
| 表、缓存表、`tx.check` | 设计 §10 及"缓存表"；插件编写"内存中的表：缓存表"；`src/store/` |
| 查询、列表 | 设计 §11"活查询"、"命名查询"、"列表"；插件编写"实时显示的表"、"其他对象读取的查询"、"保存在内存中的行" |
| 被跟随的成员、事件 | 设计 §11"被跟随的成员与需求"、"事件"；`docs/events/spec.md` |
| 持有（holds） | `docs/shared-holds/design.md`；`src/react/` |
| 文档与迁移 | 设计 §9；`src/documents/README.md` |
| 派生（derives）、原生（natives）、例程（routines）、作业（jobs） | 设计 §12–15 |
| 注册表、切面 | 设计 §16–17 |
| 插件布局：仓库、Chord 对插件的命名、依赖、插件可导入什么 | 设计 §21"加载插件与重载循环"、"插件模型"；插件编写"布局"、"插件可以导入什么" |
| 重载 | 设计 §21；插件编写"重载" |
| HTTP、worker | 设计 §23；`docs/http-workers/book.md` |
| 消息 | 插件编写"消息" |
| 版本 | 设计 §27；插件编写"契约与版本" |
| 遥测、开销模型 | 设计 §29–30 |
| Chord 为什么这样做 | `docs/decisions.md`，按标题搜索 |

### Durable：哪个问题读什么

`spec`：`packages/durable/docs/spec.md`；`README`：`packages/durable/README.md`。

| 问题 | 阅读 |
| --- | --- |
| 术语、记录、任务、提交 | spec §1–2、§5–6 |
| 扩展、工具、钩子、系统提示词 | README"扩展"、"工具"、"钩子"、"系统提示词"；spec §7 |
| 代码模式 | README"代码模式"；`src/codemode/` |
| 设置、环境、重载、观察、忙碌、中止、子代理、子任务、压缩、重置、交接 | README 中对应章节 |
| 与 Chord 配合的文档 | spec §9 |
| 陷阱 | spec §12，在改动 harness 之前 |
