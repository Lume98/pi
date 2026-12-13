# Code mode 实验室

用真实模型对 code mode 做临时评测：通过 pi 的 CLI（本检出的源码）多次运行某个提示，记录模型做了什么（脚本、失败、工具调用、token、成本），检查答案，并比较各次运行。它还会在一个由 42 个真实 MCP 服务器组成的目录上渲染 `api()` 的答案。

不属于 evals 包的 Vitest 套件（`evals/*.eval.ts`）；`lab.ts eval` 也会运行那些。

```sh
cd packages/evals/lab
node lab.ts scenarios                                  # what there is
node lab.ts run radius-members --reps 5 --parallel 5   # default model radius/deepseek-v4.1-flash, thinking high
node lab.ts run invoices --model openai-codex/gpt-6.2-sol --reps 3
node lab.ts run github-release --tag before -- --append-system-prompt "…"   # extra pi args after --
node lab.ts run invoices-direct --presentation none --tag none   # Durable's presentation of directly offered tools
node lab.ts report                                     # one line per results dir
node lab.ts show results/<dir> 2                       # run 2's scripts, outputs and answer
node lab.ts api '["radius", {"query": "list members"}]'
node lab.ts api --bench                                # size of api() answers to fixed searches
node lab.ts eval "codemode, contract in description" --reps 3
```

（Node 26 可直接运行 `.ts`；更旧的 Node 需要加 `--experimental-strip-types`。）

## 一次运行如何工作

`run` 会在一个空的临时目录中，从 `--pi-root`（默认：本检出）启动 `pi-test.sh`，参数为 `--no-session -p --mode json`，除 `builtin:codemode` 外不使用上下文文件、技能、提示模板或扩展，并使用场景的工具。模型和登录信息来自 `~/.pi/agent`（`auth.json`），与 pi 本身相同。

- **模拟场景**（设置了 `catalog` 或 `servers`）会加上 `--no-mcp -e extension.ts`：该扩展完全按 pi 的 MCP 扩展注册真实服务器的方式注册目录中的服务器（名称、带摘要和说明的 namespace、结果 schema、`deferred` 暴露方式），并从场景的 `handlers` 给出应答；其他工具会以 "not connected" 失败。`--tools codemode,mcp__*` 把 `bash` 排除在外，因此模型无法拿模拟世界与真实网络做对照。
- **真实场景**（没有 `catalog`）会加载 `builtin:mcp` 和 `~/.pi/agent/mcp.json`：真实服务器、真实账号。

每次运行会写入 `results/<time>-<scenario>-<model>[-tag]/`：`meta.json`（pi 参数）、`run-N.jsonl`（pi 的 JSON 事件）、`run-N.err` 和 `runs.jsonl`（每次运行一条记录）。记录包含答案和检查判定、code mode 脚本及其输出、按名称的所有工具调用、输入 token（含缓存读写，按请求累加）、输出 token、成本、耗时、`codemode` 提示段的大小，以及失败脚本带来的标志：

| 标志 | 脚本失败的原因 |
| --- | --- |
| `called-namespace` | 它调用了某个 namespace（`tools.mcp__radius({...})`） |
| `missing-member` | 它使用了不存在的工具名（`tools.mcp__github_get_latest_release`） |
| `shadowed-global` | 它声明了某个全局变量的名字（`const api = await api(...)`） |
| `api-misuse` | 它传给 `api()` 的对象既不是搜索也不是 namespace |
| `unconnected-tool` | 它调用了场景不应答的模拟工具 |
| `not-a-function`、`syntax-error` | 如其名 |

## 并行运行与 OAuth

`--parallel N` 会一次运行 N 个。用 OAuth 登录的提供商（`anthropic`、`openai-codex`、`github-copilot`）除非加 `--force`，否则会拒绝：并行刷新 token 可能使登录失效（Anthropic 上曾发生过）。Radius 没有问题。

## 场景

`scenarios/<name>.ts` 导出一个 `Scenario`（`scenario.ts`）：`description`、`prompt`、`check(answer)`，模拟场景还有 `catalog`（`"all"` 或服务器名）、额外的 `servers`、按 `server/tool` 的 `handlers`，以及可选的 `tools`。请使用虚构数据（一个组织、一个仓库），使答案无法来自模型记忆或网络。

| 场景 | |
| --- | --- |
| `radius-members` | DeepSeek 和 GLM 曾栽在其上的提示，面对 42 个服务器中的模拟 Radius（133 个工具） |
| `radius-members-live` | 相同提示，面对真实 Radius MCP 服务器和你的账号（只读） |
| `github-release` | 在 GitHub 的 91 个工具中做一次查询 |
| `invoices` | evals 包的分页发票任务，面对 42 个服务器外加 `billing` |
| `invoices-direct` | 四个账号的分页发票，billing 工具既直接提供也给脚本使用 |
| `checksums` | `./dist` 中的 16 个文件对照只有脚本能读到的清单；hash 通过 `bash` 计算，直接提供 |

场景中的 `direct` 会把模拟工具既直接提供给模型（暴露方式 `direct`），也提供给脚本；`files` 会写入该运行的工作目录。模型能读到关于从脚本调用直接提供的工具的哪些内容，由 `--presentation` 设定；`extension.ts` 描述了每种：`declared`（默认，pi 自己的）、`none`（Durable 的）、`hint`、`pointer`、`typed`、`compact`、`rule`、`feedback`、`unwrap`。

## 目录

`catalog/<server>.json` 保存 42 个公开 MCP 服务器（1,230 个工具）的工具列表：每个服务器的名称、其 `initialize` 指令和 `tools/list`，通过用假凭据启动每个服务器收集。`radius` 是 Radius 的公开 OpenAPI，按其 MCP 网关的方式投影而来。`LAB_CATALOG_DIR` 可让 `catalog.ts` 指向别处。
