# Pi evals

Pi 的编码 agent 的行为评测，用 `vitest-evals` 构建。

## 文件约定

评测定义平铺在 `evals/` 下：

- `*.docs.eval.ts` 是文档提升（documentation-lift）评测。`eval:docs` 在隔离的 `without_docs` 和 `with_docs` 容器中运行每个用例，并报告提升。
- 其他 `*.eval.ts` 文件是宿主评测。`eval:host` 运行冒烟套件；`eval:audit` 运行文档审计。它们是普通的 vitest-evals 套件，不是配对比较。

Runner 代码位于 `src/`：

- `cli.ts` 编排一次比较
- `docker.ts` 构建两个镜像、发现用例，并运行一个隔离臂
- `plan.ts` 把用例展开为 `(case, variant, repetition)` 任务
- `report.ts` 读取 Vitest JSON、配对臂并计算提升
- `harness.ts` 是 vitest-evals 适配器

评测套件及其 fixture 位于 `evals/` 下。镜像构建文件位于 `docker/`。

## 运行评测

宿主冒烟评测、按需的文档审计和文档提升评测都需要 `PI_PROVIDER` 和 `PI_MODEL`。

```bash
PI_PROVIDER=openai-codex PI_MODEL=gpt-5.6-sol npm run eval -w packages/evals
```

这会运行宿主冒烟评测，然后运行文档比较。文档审计仍需显式调用，因为它会扫描每个文档页面。`--` 之后的额外 CLI 标志只传给 `eval:docs`。

仅宿主冒烟：

```bash
PI_PROVIDER=openai-codex PI_MODEL=gpt-5.6-sol npm run eval:host -w packages/evals
```

文档审计：

```bash
PI_PROVIDER=openai-codex PI_MODEL=gpt-5.6-sol \
  npm run eval:audit -w packages/evals
```

## 比较工具装载

`evals/codemode-tools.eval.ts` 在两种装载中运行一个任务：带 `api()` 的 codemode，以及 `tool_search`。该任务需要的信息多于每个工具的第一句话（发票是分页的，账户按 slug 寻址，金额是整数分），而十一个命名空间的工具都不重要。两种装载拿到相同的工具和一份命名空间列表。第三种变体运行 codemode，但把分页和 slug 约定放在参数描述中，而不是工具的。每次运行报告正确性和该会话的用量；从 Vitest 的 JSON 报告读取它们：

```bash
PI_PROVIDER=anthropic PI_MODEL=claude-opus-5-5 npx vitest run --config vitest.evals.config.ts --project host \
  evals/codemode-tools.eval.ts --reporter=json --outputFile=/tmp/loadouts.json
```

## 运行文档比较

从仓库根目录：

```bash
npm run eval:docs -w packages/evals -- \
  --provider openai-codex \
  --model gpt-5.6-sol
```

`PI_PROVIDER` 和 `PI_MODEL` 提供相同的默认值。两个值都必需。

默认每个变体运行一次。在衡量稳定性时显式增加重复次数：

```bash
npm run eval:docs -w packages/evals -- \
  evals/extensions.docs.eval.ts \
  --runs-per-variant 5
```

`PI_EVAL_RUNS_PER_VARIANT=5` 等价。Vitest 过滤器在发现阶段应用：

```bash
npm run eval:docs -w packages/evals -- -t "adds the model"
```

Runner 会：

1. 为 Docker 构建临时挂载仓库，用仓库的 consumer-install 机制打包当前 workspace 包，然后从暂存的运行时创建独立的 `without_docs` 和 `with_docs` 镜像。
2. 在两个镜像中发现所选用例，并要求队列完全相同。
3. 在执行前规划每个 `(case, variant, model, runNumber)` 臂。
4. 在全新容器中运行每个臂。失败或缺失的臂会被记录，规划的队列继续。
5. 存在报告时，通过 `@vitest-evals/core/node` 读取原生 Vitest JSON。
6. 配对精确的臂并写出比较报告。受阻的配对不给出头条提升；进程以非零退出。

重复顺序按运行编号交替，以减少顺序偏差。

## 文档变体

`without_docs` 省略 coding-agent 的 `README.md`、`CHANGELOG.md`、`docs/` 和 `examples/`，然后从默认系统提示中移除 Pi 的文档路由部分。

`with_docs` 包含这些文件并使用未改动的默认提示。

两个变体安装相同的本地 workspace tarball。现有的 npm overrides 确保 coding-agent 内部的 Pi 依赖也来自当前仓库而不是注册表。内部依赖包的文档和源文件被对称移除，使它们不能充当替代指令。启动时校验镜像允许列表，并验证安装的 coding-agent 包从 `dist/` 解析。评测定义、评测器辅助函数、fixture 和 Vitest 配置归 root 所有，在 harness 永久降为无特权 UID 后不可读。每次运行都会得到新的 home、agent 目录、workspace、会话目录和容器文件系统。

文档评测默认只允许 `read`、`write`、`edit`、`grep`、`find` 和 `ls`。它们不暴露 shell 或 web 搜索工具。提供商流量仍需要容器网络访问，所以仅靠 Docker 无法证明 agent 写入的任意代码从不使用网络。

## 结果

每次调用会创建一个被忽略的 `.eval/<timestamp>_<id>/` 目录，其中包含：

- `protocol.json`：模型、镜像 ID、用例、任务和协议摘要。
- `expected-runs.json`：完整的规划队列。
- `observations.jsonl`：规范化的结果和遥测。
- `tasks/*/vitest.json`：每个隔离臂的原生 JSON。
- `<variant>/sessions/*/session.jsonl`：原生 Pi 会话。
- `report.json` 和 `report.txt`：配对比较。

只有两个臂都恰好产生一个分数时，该配对才计入通过率提升。缺失、重复、跳过、待定、未评分或出错的臂会阻塞该配对。如果评测集中任何配对受阻，则不给出头条通过率。缺失的遥测保持不可用，而不按零处理。

报告会标出无提升、负增量、饱和的对照组或处理组，以及观察到的抖动。一次重复无法确立稳定性。

工件可能包含提示、响应、生成的代码和工具输出。

## 编写评测

每个用例使用一个普通的 `describeEval(...)` 套件和一次显式的 `run(...)` 调用：

```ts
import { describeEval, StructuredOutputJudge } from "vitest-evals";
import { createPiDocumentationEvalHarness } from "../src/harness.ts";

const harness = createPiDocumentationEvalHarness();
const judge = StructuredOutputJudge({ expected: { ok: true }, match: "strict", allowExtras: false });

describeEval("Target workflow", { harness, judges: [judge], judgeThreshold: null }, (it) => {
  it("completes the task", async ({ run }) => {
    await run("Complete the target task.");
  });
});
```

外层 runner 负责变体、重复、隔离、身份、持久化和报告。评测文件只应包含场景设置、模型任务和确定性评分。

用 `judgeThreshold: null` 进行比较评分。低分是数据，不是基础设施故障。Vitest 断言只留给被破坏的套件不变式。
