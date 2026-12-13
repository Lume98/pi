# 子代理示例

把任务委派给具有隔离上下文窗口的专用子代理。

## 功能

- **隔离上下文**：每个子代理在独立的 `pi` 进程中运行
- **流式输出**：实时查看工具调用和进度
- **并行流式**：所有并行任务同时流式更新
- **Markdown 渲染**：最终输出以正确格式渲染（展开视图）
- **用量显示**：在每个子代理结果中显示轮次、token、成本和上下文用量
- **中止支持**：Ctrl+C 会传播，杀掉子代理进程

## 结构

```
subagent/
├── README.md            # This file
├── index.ts             # The extension (entry point)
├── agents.ts            # Agent discovery logic
├── agents/              # Sample agent definitions
│   ├── scout.md         # Fast recon, returns compressed context
│   ├── planner.md       # Creates implementation plans
│   ├── reviewer.md      # Code review
│   └── worker.md        # General-purpose (full capabilities)
└── prompts/             # Workflow presets (prompt templates)
    ├── implement.md     # scout -> planner -> worker
    ├── scout-and-plan.md    # scout -> planner (no implementation)
    └── implement-and-review.md  # worker -> reviewer -> worker
```

## 安装

从仓库根目录创建符号链接：

```bash
# Symlink the extension (must be in a subdirectory with index.ts)
mkdir -p ~/.pi/agent/extensions/subagent
ln -sf "$(pwd)/packages/coding-agent/examples/extensions/subagent/index.ts" ~/.pi/agent/extensions/subagent/index.ts
ln -sf "$(pwd)/packages/coding-agent/examples/extensions/subagent/agents.ts" ~/.pi/agent/extensions/subagent/agents.ts

# Symlink agents
mkdir -p ~/.pi/agent/agents
for f in packages/coding-agent/examples/extensions/subagent/agents/*.md; do
  ln -sf "$(pwd)/$f" ~/.pi/agent/agents/$(basename "$f")
done

# Symlink workflow prompts
mkdir -p ~/.pi/agent/prompts
for f in packages/coding-agent/examples/extensions/subagent/prompts/*.md; do
  ln -sf "$(pwd)/$f" ~/.pi/agent/prompts/$(basename "$f")
done
```

## 安全模型

此工具会执行一个独立的 `pi` 子进程，并使用被委派的系统提示与工具/模型配置。

**项目本地子代理**（`.pi/agents/*.md`）是受仓库控制的提示，可指示模型读取文件、运行 bash 命令等。

**默认行为：** 只从 `~/.pi/agent/agents` 加载**用户级子代理**。

要启用项目本地子代理，传入 `agentScope: "both"`（或 `"project"`）。只对信任的仓库这样做。

交互运行时，除非会话的信任上下文报告为受信任、且子代理来自该会话项目的 `.pi/agents` 目录，否则工具会在运行项目本地子代理前请求确认。从其他任务 `cwd` 加载的子代理仍需确认。设置 `confirmProjectAgents: false` 可禁用确认。

## 用法

### 单个子代理
```
Use scout to find all authentication code
```

### 并行执行
```
Run 2 scouts in parallel: one to find models, one to find providers
```

### 链式工作流
```
Use a chain: first have scout find the read tool, then have planner suggest improvements
```

### 工作流提示
```
/implement add Redis caching to the session store
/scout-and-plan refactor auth to support OAuth
/implement-and-review add input validation to API endpoints
```

## 工具模式

| 模式 | 参数 | 描述 |
|------|-----------|-------------|
| 单个 | `{ agent, task }` | 一个子代理，一个任务 |
| 并行 | `{ tasks: [...] }` | 多个子代理并发运行（最多 8 个，4 个并发） |
| 链式 | `{ chain: [...] }` | 顺序执行，支持 `{previous}` 占位符 |

## 输出显示

**折叠视图**（默认）：
- 状态图标（✓/✗/⏳）和子代理名称
- 最后 5-10 项（工具调用和文本）
- 用量统计：`3 turns ↑input ↓output RcacheRead WcacheWrite $cost ctx:contextTokens model`

**展开视图**（Ctrl+O）：
- 完整任务文本
- 所有工具调用及其格式化参数
- 最终输出以 Markdown 渲染
- 每个任务的用量（链式/并行时）

**并行模式流式**：
- 显示所有任务及其实时状态（⏳ 运行中、✓ 完成、✗ 失败）
- 每个任务有进展时更新
- 区分待处理、运行中、已完成、失败和中止的任务
- 把每个已完成任务的摘要返回给父模型，各自有 50 KB 上限
- 子进程在产生输出前退出时，返回来自 stderr/错误消息的失败诊断

**工具调用格式**（模仿内置工具）：
- bash 显示为 `$ command`
- read 显示为 `read ~/path:1-10`
- grep 显示为 `grep /pattern/ in ~/path`
- 等等

## 子代理定义

子代理是带 YAML frontmatter 的 markdown 文件：

```markdown
---
name: my-agent
description: What this agent does
tools: read, grep, find, ls
model: claude-haiku-4-5
---

System prompt for the agent goes here.
```

省略 `model` 时，子代理继承发起会话的当前模型和思考级别。

**位置：**
- `~/.pi/agent/agents/*.md` - 用户级（`agentScope: "user"` 或 `"both"`）
- `.pi/agents/*.md` - 项目级（仅 `agentScope: "project"` 或 `"both"`）

当 `agentScope: "both"` 时，项目级子代理会覆盖同名的用户级子代理。

## 示例子代理

| 子代理 | 用途 | 模型 | 工具 |
|-------|---------|-------|-------|
| `scout` | 快速代码库侦察 | Haiku | read, grep, find, ls, bash |
| `planner` | 实现计划 | Sonnet | read, grep, find, ls |
| `reviewer` | 代码审查 | Sonnet | read, grep, find, ls, bash |
| `worker` | 通用 | Sonnet | （全部默认） |

## 工作流提示

| 提示 | 流程 |
|--------|------|
| `/implement <query>` | scout → planner → worker |
| `/scout-and-plan <query>` | scout → planner |
| `/implement-and-review <query>` | worker → reviewer → worker |

## 错误处理

- **退出码 != 0 或信号终止**：工具返回错误，并保留 stderr/output
- **spawn 错误**：工具返回 spawn 诊断
- **stopReason "error"**：LLM 错误会连同错误消息一起传播
- **中止**：Ctrl+C 发送 SIGTERM，必要时五秒后升级为 SIGKILL，并保留部分详情/用量
- **链式模式**：在第一个失败的步骤停止，并报告是哪一步失败

## 限制

- 折叠视图中输出截断为最后 10 项（展开可查看全部）
- 单个和链式输出上限为 50 KB/2,000 行；完整结果保留在工具详情中
- 并行输出为每个任务保留独立的 50 KB 预算，八个任务合计约 400 KB
- 子代理用量显示在工具详情中，但不计入调用会话的用量总计
- 工具调用开始时，子代理按每个任务的有效 cwd 做快照；相对的 task cwd 值从会话 cwd 解析
- 并行模式最多 8 个任务，4 个并发
