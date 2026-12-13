# `@earendil-works/pi-evals`（`packages/evals`）

Pi 编码 agent 的**行为评测**套件，基于 `vitest-evals`。这是私有包（`"private": true`），不发布到 npm，只在仓库内使用。

## 解决什么问题

模型、提示词、文档和工具装载方式的变化会改变 agent 的实际表现，单元测试测不出来。`pi-evals` 用真实的 Pi 会话跑任务并打分：

- **host 评测**：在真实环境里跑任务（smoke、文档审计）。
- **docs lift 评测**：同一任务分别在"不给文档"和"给文档"的隔离容器里跑，比较提升，用来衡量文档是否有用。
- **负载对比**：例如 `codemode-tools.eval.ts` 用 `codemode` 与 `tool_search` 两种工具装载方式跑同一任务，报告正确率和会话用量。

## 文件约定

- `evals/*.docs.eval.ts`：文档提升评测，`eval:docs` 为每个 case 起 `without_docs` 与 `with_docs` 两个容器并计算 lift。
- `evals/*.eval.ts`（其余）：host 评测。`eval:host` 跑 smoke，`eval:audit` 跑文档审计。
- `src/`：运行器。`cli.ts` 编排对比，`docker.ts` 构建两个镜像、发现 case、跑单个臂，`plan.ts` 展开 `(case, variant, repetition)`，`report.ts` 读 Vitest JSON 并配对计算 lift，`harness.ts` 是 vitest-evals 适配器。
- `docker/`：镜像构建文件。`evals/`：评测与 fixture。`lab/`：实验性场景/目录工具。

## 怎么跑

需要 `PI_PROVIDER` 和 `PI_MODEL`（真实模型，产生费用）：

```bash
PI_PROVIDER=openai-codex PI_MODEL=gpt-5.6-sol npm run eval -w packages/evals
```

单独跑：`npm run eval:host -w packages/evals`、`npm run eval:audit -w packages/evals`、`npm run eval:docs -w packages/evals -- --provider ... --model ...`。

## 依赖与位置

- devDependencies：`pi-ai`、`pi-coding-agent`、`vitest-evals`、`vitest`。
- 根脚本 `npm run eval` 转发到这里。
- 评测文件只写场景、任务与确定性评分；变体、重复、隔离、身份、持久化和报告由外层运行器负责。比较型评分用 `judgeThreshold: null`，低分是数据而不是基础设施失败。

## 什么时候用它

改了提示词、工具、文档或模型路由，想量化对 agent 行为的影响时。普通功能改动不要跑（需要真实模型和费用）。

## 相关文档

- `packages/evals/README.md`
