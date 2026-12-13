# `@earendil-works/pi-tui`（`packages/tui`）

终端 UI 框架。给交互式 CLI 提供组件模型、差量渲染和输入处理，不依赖任何其他 Pi 包。

## 解决什么问题

全屏重绘会闪烁、丢滚动位置、破坏复制。`pi-tui` 的做法：

- **差量渲染**：只更新变化的行（主屏）或视口行（备用屏）。
- **同步输出**：用 CSI 2026 把一次更新作为一个原子帧发送，避免撕裂。
- **两种渲染器**：`TuiMainScreen` 保留终端 scrollback；`TuiAltScreen` 使用备用缓冲区、固定视口、由应用自己滚动（鼠标/触控板/键盘）。
- **组件化**：组件实现 `render()` 返回行数组；TUI 负责布局、焦点、覆盖层（overlay）、输入分发和生命周期。

## 核心概念与功能

- **`TUI` 接口**：`addChild`、`setFocus`、`addInputListener`、overlay、`start`/`stop`、终端查询。
- **内置组件**：`Text`、`TruncatedText`、`Input`、`Editor`（多行编辑、撤销、kill-ring、word navigation）、`Markdown`、`Loader`/`CancellableLoader`、`SelectList`、`SettingsList`、`Box`、`Container`、`VStack`/`HStack`、`ScrollView`、`Spacer`、`Image`、`MouseRegion`。
- **主题**：组件接受主题接口；颜色工具在 `colors.ts`、`oklab.ts`、`terminal-colors.ts`。
- **键盘**：`keys.ts` + `matchesKey`，默认键位在 `keybindings.ts` 的 `TUI_KEYBINDINGS`，应用可覆盖自己的键位表。
- **输入增强**：括号粘贴、autocomplete（文件路径与 slash 命令）、fuzzy 匹配、CJK 宽度处理。
- **图片**：支持 Kitty 与 iTerm2 图形协议的终端内联图片。
- **原生模块**：`native/` 下有 macOS/Linux/Windows 的剪贴板等 N-API 扩展（`build:native:*` 脚本构建，带 prebuilds）。

## 目录速览

- `src/components/`：内置组件，一个组件一个文件。
- `src/tui-main-screen.ts` / `tui-alt-screen.ts`：两个渲染器。
- `src/terminal.ts`、`stdin-buffer.ts`：终端抽象与输入缓冲。
- `src/editor-component.ts`、`kill-ring.ts`、`undo-stack.ts`、`word-navigation.ts`：编辑器相关。
- `src/layout.ts`、`layout-node.ts`：布局。

## 依赖与位置

- 依赖：`marked`、`marked-cjk-friendly`（Markdown）、`get-east-asian-width`（宽度计算）。没有 Pi 依赖。
- 被依赖：`coding-agent`（交互模式）。`chord` 的 `/tui` 子路径是它自己的终端 surface 实现，不依赖这个包。
- 测试用 `node:test`（不是 vitest），见 `packages/tui/test/`。

## 什么时候用它

写任何需要稳定、无闪烁、支持中文宽度和图片的终端界面时。Pi 的交互模式是它的主要消费者。

## 相关文档

- `packages/tui/README.md`（组件 API、渲染模式、自定义组件、调试日志）
