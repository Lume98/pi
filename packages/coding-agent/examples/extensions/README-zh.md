# 扩展示例

pi-coding-agent 的示例扩展。

## 用法

```bash
# Load an extension with --extension flag
pi --extension examples/extensions/permission-gate.ts

# Or copy to extensions directory for auto-discovery
cp permission-gate.ts ~/.pi/agent/extensions/
```

## 示例

### 生命周期与安全

| 扩展 | 描述 |
|-----------|-------------|
| `permission-gate.ts` | 在危险 bash 命令（rm -rf、sudo 等）之前请求确认 |
| `project-trust.ts` | 演示用于用户/全局扩展和 CLI 扩展的 `project_trust` 事件 |
| `protected-paths.ts` | 阻止写入受保护路径（.env、.git/、node_modules/） |
| `confirm-destructive.ts` | 在破坏性会话操作（clear、switch、fork）之前确认 |
| `dirty-repo-guard.ts` | 存在未提交的 git 变更时阻止会话变更 |
| `gondolin/` | 把内置工具和 `!` 命令路由到 Gondolin 微虚拟机（micro-VM） |

隔离环境的配置与限制见[在隔离环境中运行 Pi](../../docs/containerization.md)。

### 自定义工具

| 扩展 | 描述 |
|-----------|-------------|
| `todo.ts` | 待办列表工具 + `/todos` 命令，带自定义渲染和状态持久化 |
| `hello.ts` | 最小的自定义工具示例 |
| `question.ts` | 演示用 `ctx.ui.select()` 以自定义 UI 向用户提问 |
| `questionnaire.ts` | 多问题输入，问题之间用标签栏导航 |
| `tool-override.ts` | 覆盖内置工具（例如为 `read` 增加日志/访问控制） |
| `dynamic-tools.ts` | 在启动后（`session_start`）和运行时通过命令注册工具，带提示片段和工具专属的提示指引 |
| `structured-output.ts` | 最终的结构化输出工具，返回 `terminate: true`，让 agent 在该工具调用处结束 |
| `built-in-tool-renderer.ts` | 为内置工具（read、bash、edit、write）提供自定义紧凑渲染，同时保留原有行为 |
| `minimal-mode.ts` | 覆盖内置工具渲染以实现极简显示（折叠模式下只显示工具调用，不显示输出） |
| `truncated-tool.ts` | 包装 ripgrep，并提供正确的输出截断（50KB/2000 行） |
| `ssh.ts` | 通过 SSH 用可插拔的操作把所有工具委派到远程机器 |
| `subagent/` | 把任务委派给上下文窗口隔离的子代理（subagents） |

### 命令与 UI

| 扩展 | 描述 |
|-----------|-------------|
| `preset.ts` | 通过 `--preset` 标志和 `/preset` 命令为模型、思考等级、工具和指令提供命名预设 |
| `plan-mode/` | Claude Code 风格的 plan mode，用于只读探索，带 `/plan` 命令和步骤跟踪 |
| `tools.ts` | 交互式 `/tools` 命令，用于启用/禁用工具并持久化到会话 |
| `handoff.ts` | 通过 `/handoff <goal>` 把上下文转移到新的聚焦会话 |
| `qna.ts` | 通过 `ctx.ui.setEditorText()` 把上一条回复中的问题提取到编辑器 |
| `status-line.ts` | 通过 `ctx.ui.setStatus()` 在页脚显示轮次进度，使用主题色 |
| `github-issue-autocomplete.ts` | 叠加一个自定义自动补全提供者，用 `gh issue list` 预加载未关闭的 issue，从而补全 `#1234` |
| `widget-placement.ts` | 通过 `ctx.ui.setWidget()` 的放置位置在编辑器上方和下方显示 widget |
| `hidden-thinking-label.ts` | 通过 `ctx.ui.setHiddenThinkingLabel()` 自定义折叠后的思考标签 |
| `working-indicator.ts` | 通过 `ctx.ui.setWorkingIndicator()` 自定义流式处理中的工作指示器 |
| `model-status.ts` | 通过 `model_select` 钩子在状态栏显示模型变更 |
| `snake.ts` | 贪吃蛇游戏，含自定义 UI、键盘处理和会话持久化 |
| `tic-tac-toe.ts` | 与 agent 对战的井字棋，工具使用 `executionMode: "sequential"` 以避免共享光标状态的竞态 |
| `send-user-message.ts` | 演示扩展用 `pi.sendUserMessage()` 发送用户消息 |
| `timed-confirm.ts` | 演示用 AbortSignal 自动关闭 `ctx.ui.confirm()` 和 `ctx.ui.select()` 对话框 |
| `rpc-demo.ts` | 演练所有 RPC 支持的扩展 UI 方法；配合 [`examples/rpc-extension-ui.ts`](../rpc-extension-ui.ts) 使用 |
| `modal-editor.ts` | 通过 `ctx.ui.setEditorComponent()` 实现类似 vim 的自定义模态编辑器 |
| `rainbow-editor.ts` | 通过自定义编辑器实现动态彩虹文字效果 |
| `notify.ts` | agent 结束时通过 OSC 777 发送桌面通知（Ghostty、iTerm2、WezTerm） |
| `titlebar-spinner.ts` | agent 工作时在终端标题显示盲文点阵 spinner 动画 |
| `summarize.ts` | 用 GPT-5.2 总结对话并显示在临时 UI 中 |
| `custom-footer.ts` | 通过 `ctx.ui.setFooter()` 自定义页脚，显示 git 分支和 token 统计 |
| `custom-header.ts` | 通过 `ctx.ui.setHeader()` 自定义页头 |
| `overlay-test.ts` | 测试浮层（overlay）合成，含内联文本输入和边界情况 |
| `overlay-qa-tests.ts` | 全面的浮层 QA 测试：锚点、边距、堆叠、溢出、动画 |
| `doom-overlay/` | 以 35 FPS 作为浮层运行的 DOOM 游戏（演示实时游戏渲染） |
| `shutdown-command.ts` | 添加 `/quit` 命令，演示 `ctx.shutdown()` |
| `reload-runtime.ts` | 添加 `/reload-runtime` 和 `reload_runtime` 工具，展示安全的 reload 流程 |
| `interactive-shell.ts` | 通过 `user_bash` 钩子以完整终端运行交互式命令（vim、htop） |
| `inline-bash.ts` | 通过 `input` 事件转换在提示中展开 `!{command}` 模式 |
| `input-transform-streaming.ts` | 通过 `streamingBehavior` 对中途 steering 跳过昂贵的输入预处理 |

### Git 集成

| 扩展 | 描述 |
|-----------|-------------|
| `git-checkpoint.ts` | 每个轮次创建 git stash 检查点，以便在 fork 时恢复代码 |
| `auto-commit-on-exit.ts` | 退出时用最后一条 assistant 消息作为提交信息自动提交 |

### 系统提示与压缩

| 扩展 | 描述 |
|-----------|-------------|
| `pirate.ts` | 演示用 `systemPromptAppend` 动态修改系统提示 |
| `claude-rules.ts` | 扫描 `.claude/rules/` 文件夹，并在系统提示中列出规则 |
| `custom-compaction.ts` | 自定义压缩，对整个对话做摘要 |
| `trigger-compact.ts` | 当上下文用量超过 100k token 时触发压缩，并添加 `/trigger-compact` 命令 |

### 系统集成

| 扩展 | 描述 |
|-----------|-------------|
| `mac-system-theme.ts` | 让 pi 主题与 macOS 深色/浅色模式同步 |

### 资源

| 扩展 | 描述 |
|-----------|-------------|
| `dynamic-resources/` | 用 `resources_discover` 加载技能、提示和主题 |

### 消息与通信

| 扩展 | 描述 |
|-----------|-------------|
| `message-renderer.ts` | 通过 `registerMessageRenderer` 自定义消息渲染，带颜色和可展开详情 |
| `entry-renderer.ts` | 通过 `appendEntry` 和 `registerEntryRenderer` 实现仅 TUI 的会话条目渲染 |
| `debug-provider.ts` | 用 `/debug-provider` 切换原始 provider 流捕获，并在仅 TUI 的会话条目中检查每条 assistant 消息 |
| `event-bus.ts` | 通过 `pi.events` 实现扩展间通信 |

### 会话元数据

| 扩展 | 描述 |
|-----------|-------------|
| `session-name.ts` | 通过 `setSessionName` 为会话选择器命名会话 |
| `bookmark.ts` | 通过 `setLabel` 为条目添加标签，以便 `/tree` 导航 |

### 自定义提供商

| 扩展 | 描述 |
|-----------|-------------|
| `custom-provider-anthropic/` | 自定义 Anthropic provider，支持 OAuth 和自定义流式实现 |
| `custom-provider-gitlab-duo/` | GitLab Duo provider，通过代理使用 pi-ai 内置的 Anthropic/OpenAI 流式实现 |
| `jev-router.ts` | 通过 `registerVirtualModel` 提供虚拟模型，在 Codex Sol 或 Terra 上规划（由 Jev 分类器挑选），第一次编辑后切换到 Luna |

### 外部依赖

| 扩展 | 描述 |
|-----------|-------------|
| `with-deps/` | 带有自己 package.json 和依赖的扩展（演示 jiti 模块解析） |
| `file-trigger.ts` | 监视触发文件并把内容注入对话 |

## 编写扩展

完整文档见 [docs/extensions.md](../../docs/extensions.md)。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

export default function (pi: ExtensionAPI) {
  // Subscribe to lifecycle events
  pi.on("tool_call", async (event, ctx) => {
    if (event.toolName === "bash" && event.input.command?.includes("rm -rf")) {
      const ok = await ctx.ui.confirm("Dangerous!", "Allow rm -rf?");
      if (!ok) return { block: true, reason: "Blocked by user" };
    }
  });

  // Register custom tools
  pi.registerTool({
    name: "greet",
    label: "Greeting",
    description: "Generate a greeting",
    parameters: Type.Object({
      name: Type.String({ description: "Name to greet" }),
    }),
    async execute(toolCallId, params, signal, onUpdate, ctx) {
      return {
        content: [{ type: "text", text: `Hello, ${params.name}!` }],
        details: {},
      };
    },
  });

  // Register commands
  pi.registerCommand("hello", {
    description: "Say hello",
    handler: async (args, ctx) => {
      ctx.ui.notify("Hello!", "info");
    },
  });
}
```

## 关键模式

**字符串参数使用 StringEnum**（Google API 兼容性要求）：
```typescript
import { StringEnum } from "@earendil-works/pi-ai";

// Good
action: StringEnum(["list", "add"] as const)

// Bad - doesn't work with Google
action: Type.Union([Type.Literal("list"), Type.Literal("add")])
```

**通过 details 持久化状态：**
```typescript
// Store state in tool result details for proper forking support
return {
  content: [{ type: "text", text: "Done" }],
  details: { todos: [...todos], nextId },  // Persisted in session
};

// Reconstruct on session events
pi.on("session_start", async (_event, ctx) => {
  for (const entry of ctx.sessionManager.getBranch()) {
    if (entry.type === "message" && entry.message.toolName === "my_tool") {
      const details = entry.message.details;
      // Reconstruct state from details
    }
  }
});
```
