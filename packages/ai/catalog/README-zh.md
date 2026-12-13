# 模型目录

`node catalog/generate.ts`（`npm run generate-models`）会抓取上游目录并写出内置模型目录：

- `src/providers/data/<provider>.json`：模型值，按 API 分组（被 git 忽略）
- `src/providers/<provider>.models.ts` 和 `src/models.generated.ts`：类型化包装（已提交）
- 使用 `--json-output <dir>` 时：pi.dev 提供的公开目录 JSON

## 布局

| 路径 | 内容 |
| --- | --- |
| `sources/` | 上游抓取器。`models-dev.ts` 规范化 [models.dev v2](https://models.dev/experimental/v2.0/api.json) 目录；OpenRouter、Vercel AI Gateway、NVIDIA NIM 和 Radius 各有自己的模块。所有源都会在构建任何内容之前抓取。 |
| `providers/<id>.ts` | 每个内置提供商一个文件：其模型来源、API 和 base URL、兼容性默认值、修正，以及上游未列出的模型。在 `providers/index.ts` 中注册新文件。 |
| `families/` | 在每个宿主上都成立的模型族事实，例如 Claude 的 effort 级别或 GPT-6 的思考级别。它们适用于每个提供商的模型。 |
| `define.ts` | `defineProvider()` 以及提供商文件使用的辅助函数。 |
| `build.ts` | 按固定顺序运行提供商定义。 |

## 构建顺序

对每个提供商：

1. `models(ctx)` 返回其聊天模型：映射为 pi 模型的上游条目、数据修正（限制、价格）以及作者编写的模型。`ctx.providerModels(id)` 在此步骤中返回另一个提供商的模型，例如 Azure 从 OpenAI 派生。
2. 每个 API 的 `compat` 默认值会合并到每个模型自己的 compat 之下。然后运行共享规则：对原生发送 effort 级别的 API 应用 models.dev 的 effort 级别，以及 `families/` 中的规则。
3. `finalize(model, ctx)` 应用提供商特定的行为。它在共享规则之后运行，因此其值优先。
4. 图像输入限制会获得默认的缩放配置，然后 `finalizeAll(models, ctx)` 运行跨模型逻辑，例如 Anthropic 允许的 fallback 模型。

## 添加提供商

大多数提供商是在一个 API 上提供的 models.dev 提供商：

```ts
import { defineProvider, modelsDevModels } from "../define.ts";

export default defineProvider({
	id: "example",
	models: (ctx) =>
		modelsDevModels(ctx, "example", { api: "openai-completions", baseUrl: "https://api.example.com/v1" }),
	compat: { "openai-completions": { supportsStore: false } },
});
```

`modelsDevModels()` 保留支持工具的聊天模型，并映射名称、输入模态、成本（包括上下文分层）和限制。用它提供的 `include` 和 `map` 选项来处理提供商特定的过滤和字段。优先在 models.dev 中修正错误的上游数据；本地修正应保持最小，并说明为何存在。

## 已发布的客户端

pi.dev 会把每个已发布目录提供给所有版本不低于 `MINIMUM_PI_VERSION` 的已发布 pi（仓库根目录的 `scripts/model-catalog-minimum-version.mjs`）。已发布的客户端会在数小时内用上它，无需更新 pi，并与自身代码的默认值结合，例如 `src/api/openai-completions.ts` 中的 `detectCompat()`。

因此，目录变更必须与最新发布版的代码兼容，而不只是与同一 commit 中的代码兼容。例如：某个新的代码默认值使某提供商的 `supportsDeveloperRole: false` 变得多余，于是该行从目录中删除。已发布的客户端仍默认 `true`，并开始发送该提供商拒绝的 `developer` 角色。

如果某个目录变更需要新代码，要么让目录与旧代码兼容（添加显式值；不要删除旧客户端依赖的内容），要么在同一 commit 中把 `MINIMUM_PI_VERSION` 设为下一个发布版本。低于最低版本的客户端会保留为其发布的最后一个目录，不再收到目录更新。`npm run check:model-catalog-compat` 只能发现针对最新发布版的类型错误，发现不了行为变化。

## 检查变更

在仓库根目录运行 `npm run diff:model-catalog -- [provider ...]`，会在 `HEAD` 和工作树中分别生成目录，并打印 JSON 差异。
