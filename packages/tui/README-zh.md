# @earendil-works/pi-tui

极简的终端 UI 框架，提供差异渲染和同步输出，用于构建无闪烁的交互式 CLI 应用。

## 特性

- **可互换的渲染器**：共享的 `TUI` 接口，提供主屏与备用屏两种实现
- **差异渲染**：只更新发生变化的行或视口行
- **应用自管滚动**：备用屏视口支持鼠标、触控板和键盘导航
- **同步输出**：使用 CSI 2026 实现原子屏幕更新（无闪烁）
- **括号粘贴模式**：正确处理大段粘贴，超过 10 行的粘贴会附带标记
- **基于组件**：简单的 Component 接口，带 render() 方法
- **主题支持**：组件接受主题接口，可自定义样式
- **内置组件**：Text、TruncatedText、Input、Editor、Markdown、Loader、SelectList、SettingsList、MouseRegion、Spacer、Image、Box、Container、VStack、HStack、ScrollView
- **内联图片**：在支持 Kitty 或 iTerm2 图形协议的终端中渲染图片
- **自动补全支持**：文件路径和斜杠命令

## 快速开始

```typescript
import { type TUI, Text, Editor, ProcessTerminal, TuiMainScreen, matchesKey } from "@earendil-works/pi-tui";

// Create terminal
const terminal = new ProcessTerminal();

// Create the default main-screen renderer through the shared TUI interface
const tui: TUI = new TuiMainScreen(terminal);

// Add components
tui.addChild(new Text("Welcome to my app!"));

import { defaultEditorTheme as editorTheme } from './test/test-themes.ts';
const editor = new Editor(tui, editorTheme);
editor.onSubmit = (text) => {
  console.log("Submitted:", text);
  tui.addChild(new Text(`You said: ${text}`));
};
tui.addChild(editor);

// Focus the editor so it receives keyboard input
tui.setFocus(editor);

// In raw mode Ctrl+C doesn't send SIGINT — intercept it here to allow exit
tui.addInputListener((data) => {
  if (matchesKey(data, 'ctrl+c')) {
    tui.stop();
    process.exit(0);
  }
});

// Start
tui.start();
```

## 核心 API

### TUI 接口与渲染器

`TUI` 是共享接口，涵盖组件管理、焦点、浮层、输入、生命周期、终端查询和渲染。只在构造应用时选择具体的渲染器：

- `TuiMainScreen` 渲染到终端主缓冲区，并保留终端回滚内容。
- `TuiAltScreen` 在终端备用缓冲区中渲染固定高度的视口，滚动由应用自管。停止时它恢复主缓冲区并输出完整的最终文档。

```typescript
import { type TUI, TuiAltScreen, TuiMainScreen } from "@earendil-works/pi-tui";

const tui: TUI = new TuiMainScreen(terminal);
// To use an application-owned viewport in the alternate terminal buffer instead:
// const tui: TUI = new TuiAltScreen(terminal);

tui.addChild(component);
tui.removeChild(component);
tui.start();
tui.stop();
tui.requestRender(); // Request a re-render

// Global debug key handler (Shift+Ctrl+D)
tui.onDebug = () => console.log("Debug triggered");
```

### 颜色与终端样式

颜色是可在终端渲染前转换或混合的值：

```typescript
import {
  colorToRgb,
  foregroundAnsi,
  getTerminalColorMode,
  mixColors,
  parseColor,
  rgbColor,
  styleText,
} from "@earendil-works/pi-tui";

const accent = parseColor("oklch(70% 0.12 220)");
const background = parseColor("#20242a");
const foreground = mixColors(accent, background, 0.2);

const text = styleText(
  "Ready",
  { fg: foreground, bg: background, bold: true },
  getTerminalColorMode(),
);
```

`Color` 是索引 ANSI 颜色、sRGB 颜色或 OKLCH 颜色。所有颜色都能转换为 sRGB，因此 `mixColors()` 之类的颜色运算始终有效。索引 0-15 遵循用户终端的调色板，因此其 sRGB 值是近似值。`styleText()` 按请求的终端模式把颜色转换为 truecolor 或 256 色输出。

`parseColor()` 也接受 OKHSL，例如 `okhsl(250 60% 55%)`；`okhslColor()` 在代码中构造它，`colorToOkhsl()` 读取任意颜色的 OKHSL 通道。OKHSL 的饱和度相对于该色相和亮度下 sRGB 色域允许的最大值，因此每个值都在色域内，相同饱和度在不同色相下看起来同样鲜艳。OKHSL 颜色在创建时即转换为 sRGB。

转换不会缓存。OKLCH 颜色的转换开销大于 sRGB 或索引颜色，尤其是超出 sRGB 色域的颜色。对于每次渲染都会用到的颜色，转换一次并复用结果：

```typescript
const { r, g, b } = colorToRgb(mixColors(accent, background, 0.2));
const foreground = rgbColor(r, g, b); // cheap to render repeatedly
const foregroundCode = foregroundAnsi(foreground, getTerminalColorMode());
```

### 备用屏视口布局

`TuiAltScreen` 可以渲染显式的终端高度布局。`VStack` 和 `HStack` 划分受限区域，`ScrollView` 负责单个区域的滚动。这些语义有意不在 `TuiMainScreen` 上提供，因为在那里回滚内容由终端掌管。

```typescript
import {
  Container,
  isViewportTUI,
  ScrollView,
  Text,
  VStack,
} from "@earendil-works/pi-tui";

const transcript = new Container();
transcript.addChild(new Text("History"));

const editorAndFooter = new VStack([
  editor,
  new Text("status"),
]);

if (isViewportTUI(tui)) {
  tui.setLayoutRoot(new VStack([
    {
      component: new ScrollView(transcript, {
        follow: "end",
        primary: true,
        overscroll: "chain",
      }),
      basis: 0,
      grow: 1,
      minSize: 1,
    },
    {
      component: editorAndFooter,
      basis: "auto",
      shrink: 1,
      minSize: 1,
    },
  ]));
}
```

栈条目支持 `basis`、`grow`、`shrink`、`minSize`、`maxSize` 以及响应式的 `visible` 回调。鼠标滚轮输入作用于指针下的滚动视图，未用掉的增量默认链式传给外层滚动视图。主滚动视图接收备用屏的键盘导航操作，也接收落在不可滚动区域上的滚轮输入。它还可在 OSC 133 语义提示标记之间跳转，与常见的终端提示符导航快捷键一致。按 `Ctrl+Shift+F` 打开或关闭它带边框的搜索面板。面板显示配置的上一个/下一个快捷键，并提供可点击的箭头控件；默认情况下，`Enter`/`Ctrl+G` 与 `Shift+Enter`/`Ctrl+Shift+G` 在匹配项间移动，`Escape` 也会关闭搜索。`TuiAltScreenOptions.searchMatchStyle` 和 `searchCurrentMatchStyle` 自定义匹配项高亮，`searchNavigationButtonStyle` 为每个箭头按钮设置样式并接收其悬停状态。`TuiAltScreenOptions.scrollToEndIndicator` 会在 `follow: "end"` 的主滚动视图滚离末尾时，在最后一行居中渲染一个可点击标签；点击它即恢复跟随末尾。

布局几何在每一请求帧重建。有状态的组件会被保留，其已有的渲染行缓存仍然生效。直接在这些布局组件上调用 `render(width)` 会产出不限高度的文档，备用屏模式恢复主屏时用的也是它。

### 浮层

浮层在现有内容之上渲染组件，而不替换内容。适用于对话框、菜单和模态 UI。

```typescript
// Show overlay with default options (centered, max 80 cols)
const handle = tui.showOverlay(component);

// Show overlay with custom positioning and sizing
// Values can be numbers (absolute) or percentage strings (e.g., "50%")
const handle = tui.showOverlay(component, {
  // Sizing
  width: 60,              // Fixed width in columns
  width: "80%",           // Width as percentage of terminal
  minWidth: 40,           // Minimum width floor
  maxHeight: 20,          // Maximum height in rows
  maxHeight: "50%",       // Maximum height as percentage of terminal

  // Anchor-based positioning (default: 'center')
  anchor: 'bottom-right', // Position relative to anchor point
  offsetX: 2,             // Horizontal offset from anchor
  offsetY: -1,            // Vertical offset from anchor

  // Percentage-based positioning (alternative to anchor)
  row: "25%",             // Vertical position (0%=top, 100%=bottom)
  col: "50%",             // Horizontal position (0%=left, 100%=right)

  // Absolute positioning (overrides anchor/percent)
  row: 5,                 // Exact row position
  col: 10,                // Exact column position

  // Margin from terminal edges
  margin: 2,              // All sides
  margin: { top: 1, right: 2, bottom: 1, left: 2 },

  // Responsive visibility
  visible: (termWidth, termHeight) => termWidth >= 100  // Hide on narrow terminals

  // Focus behavior
  nonCapturing: true       // Don't auto-focus when shown
});

// OverlayHandle methods
handle.hide();              // Permanently remove the overlay
handle.setHidden(true);     // Temporarily hide (can show again)
handle.setHidden(false);    // Show again after hiding
handle.isHidden();          // Check if temporarily hidden
handle.focus();             // Focus and bring to visual front
handle.unfocus();           // Release focus to normal fallback
handle.unfocus({ target: baseComponent }); // Release this overlay to a specific component
handle.unfocus({ target: null });   // Release this overlay and leave focus empty
handle.isFocused();         // Check if overlay has focus
handle.getBounds();         // Get last rendered terminal-relative bounds

handle.unfocus();
// Overlay loses focus; TUI falls back to another visible capturing overlay or the previous focus target.

handle.unfocus({ target: null });
// Overlay loses focus; no component receives input until focus is set again.

// A focused visible overlay reclaims keyboard input after temporary replacement UI
// releases focus. If you want a specific component to receive input while overlays remain
// visible, call handle.unfocus({ target: component }).

// Hide topmost overlay
tui.hideOverlay();

// Check if any visible overlay is active
tui.hasOverlay();
```

**锚点值**：`'center'`、`'top-left'`、`'top-right'`、`'bottom-left'`、`'bottom-right'`、`'top-center'`、`'bottom-center'`、`'left-center'`、`'right-center'`

**解析顺序**：
1. `minWidth` 在宽度计算之后作为下限应用
2. 位置：绝对 `row`/`col` > 百分比 `row`/`col` > `anchor`
3. `margin` 把最终位置钳制在终端边界内
4. `visible` 回调控制浮层是否渲染（每帧调用）

### 组件接口

所有组件都实现：

```typescript
interface Component {
  render(width: number): readonly string[];
  handleInput?(data: string): void;
  handleMouse?(event: TuiMouseEvent): TuiMouseEventResult | undefined;
  capturesViewportInput?: boolean;
  invalidate(): void;
}
```

| 方法 | 描述 |
|--------|-------------|
| `render(width)` | 返回一个字符串数组，每行一个字符串。每行**不得超过 `width`**，否则 TUI 会报错。可用 `truncateToWidth()` 或手工换行来保证这一点。结果是只读的：包括 `Container`、`Box`、`Text` 和 `Markdown` 在内的组件在内容未变时返回同一个缓存数组。修改前先复制，例如 `[...super.render(width)]`。 |
| `handleInput?(data)` | 组件获得焦点并收到键盘输入时调用。`data` 字符串包含原始终端输入（可能带 ANSI 转义序列）。 |
| `handleMouse?(event)` | 由 `TuiAltScreen` 为指向该组件的归一化指针输入调用。 |
| `capturesViewportInput?` | 若组件获得焦点时该值为 true，`TuiAltScreen` 会把视口滚动键和提示符跳转键（`tui.altScreen.*`，搜索除外）交给该组件，而不是滚动视口，行为与聚焦的浮层相同。`SelectList`、`SettingsList` 和自动补全打开时的 `Editor` 会设置它，使 PageUp/PageDown 移动选中项。只检查获得焦点的组件：把输入转发给列表的包装组件必须自行暴露列表的该值。用 `getSelectPageIndex(keybindings, data, selectedIndex, itemCount, pageSize)` 计算新的选中项。 |
| `invalidate()` | 必需。清除所有缓存的渲染状态，使下一次 `render()` 从头开始。没有缓存渲染状态的组件可用空实现。 |

TUI 在每条渲染行的末尾追加完整的 SGR 重置和 OSC 8 重置。样式不会跨行延续。如果输出带样式的多行文本，请按行重新应用样式，或使用 `wrapTextWithAnsi()`，让每个换行后的片段都保留样式。

### 鼠标输入

`TuiAltScreen` 归一化 SGR 鼠标输入，并对组件和浮层做命中测试。事件包含组件内的 `x`/`y`、绝对的 `screenX`/`screenY`、边界、按钮、修饰键、点击次数和滚轮增量。`TuiMainScreen` 不捕获鼠标输入，因为回滚内容由终端掌管。

```typescript
import type { TuiMouseEvent, TuiMouseEventResult } from "@earendil-works/pi-tui";

handleMouse(event: TuiMouseEvent): TuiMouseEventResult | undefined {
  if (event.type === "click" && event.button === "left") {
    this.expanded = !this.expanded;
    return { handled: true };
  }
  if (event.type === "press" && event.button === "left") {
    return { handled: true, capture: true, focus: true };
  }
  if (event.type === "drag") {
    this.updateFromPointer(event.x, event.y);
    return { handled: true, render: true };
  }
  return undefined;
}
```

返回 `handled` 会屏蔽渲染器层面的回退行为。`capture` 让后续的拖动和释放事件继续路由到同一组件。`focus` 请求键盘焦点。可选的 `render` 标志控制重绘：按下、单击、拖动和滚轮默认会渲染，移动和释放不会。若悬停状态有明显变化，设置 `render: true`；若是已处理但无变化的操作，设置 `render: false`。渲染请求会合并，终端输出仍是差异式的。

未被处理的手势保留备用屏默认行为：滚轮输入滚动最近的 `ScrollView` 并链式传递未用掉的增量，主键拖动选择文本，OSC 8 链接在父级单击处理器之前打开，未处理的右键保留配置的粘贴行为。只有按下/释放完整完成且未发生拖动时才会发出单击事件。

用 `MouseRegion` 添加鼠标行为而不改变组件的渲染：

```typescript
const collapsible = new MouseRegion(content, (event) => {
  if (event.type !== "click" || event.button !== "left") return undefined;
  expanded = !expanded;
  return { handled: true };
});
```

`Container` 和 `Box` 依据上一次渲染帧记录的几何信息，把事件路由到嵌套子组件，因此指针移动不会仅为命中测试而重渲染子组件。显式的 `VStack`、`HStack` 和 `ScrollView` 布局直接使用备用屏的布局帧。

### 可聚焦接口（IME 支持）

显示文本光标并需要 IME（输入法编辑器）支持的组件应实现 `Focusable` 接口：

```typescript
import { CURSOR_MARKER, type Component, type Focusable, renderFakeCursor } from "@earendil-works/pi-tui";

class MyInput implements Component, Focusable {
  focused: boolean = false;  // Set by TUI when focus changes
  
  render(width: number): string[] {
    const marker = this.focused ? CURSOR_MARKER : "";
    // Emit marker right before the fake cursor
    return [`> ${beforeCursor}${marker}${renderFakeCursor(atCursor)}${afterCursor}`];
  }

  invalidate(): void {}
}
```

当 `Focusable` 组件获得焦点时，TUI：
1. 在组件上设置 `focused = true`
2. 扫描渲染输出中的 `CURSOR_MARKER`（一个零宽的 APC 转义序列）
3. 把硬件终端光标定位到该位置
4. 仅在启用 `showHardwareCursor` 时显示硬件光标

`renderFakeCursor()` 用零宽标记包裹光标单元。TUI 以反显方式渲染它们。启用 `showHardwareCursor` 时，TUI 会移除紧跟在 `CURSOR_MARKER` 之后的假光标，因此获得焦点的组件只显示终端光标。前面没有 `CURSOR_MARKER` 的假光标仍然可见。

硬件光标默认保持隐藏。这样假光标仍会渲染，同时仍为那些靠隐藏光标跟踪 IME 候选窗口的终端定位硬件光标。有些终端需要可见的硬件光标才能定位 IME；用渲染器构造函数的 `showHardwareCursor` 参数或 `setShowHardwareCursor(true)` 启用它。内置组件 `Editor` 和 `Input` 已实现该接口。

**含内嵌输入框的容器组件：** 当容器组件（对话框、选择器等）包含 `Input` 或 `Editor` 子组件时，容器必须实现 `Focusable` 并把焦点状态传递给子组件：

```typescript
import { Container, type Focusable, Input } from "@earendil-works/pi-tui";

class SearchDialog extends Container implements Focusable {
  private searchInput: Input;

  // Propagate focus to child input for IME cursor positioning
  private _focused = false;
  get focused(): boolean { return this._focused; }
  set focused(value: boolean) {
    this._focused = value;
    this.searchInput.focused = value;
  }

  constructor() {
    super();
    this.searchInput = new Input();
    this.addChild(this.searchInput);
  }
}
```

没有这种传递，用 IME（中文、日文、韩文等）输入时候选窗口会显示在错误的位置。

## 内置组件

### Container

组合子组件。

```typescript
const container = new Container();
container.addChild(component);
container.removeChild(component);
```

### Box

为所有子组件应用内边距和背景色的容器。

```typescript
const box = new Box(
  1,                              // paddingX (default: 1)
  1,                              // paddingY (default: 1)
  (text) => chalk.bgGray(text)   // optional background function
);
box.addChild(new Text("Content"));
box.setBgFn((text) => chalk.bgBlue(text));  // Change background dynamically
```

### Text

显示多行文本，支持自动换行和内边距。

```typescript
const text = new Text(
  "Hello World",                  // text content
  1,                              // paddingX (default: 1)
  1,                              // paddingY (default: 1)
  (text) => chalk.bgGray(text)   // optional background function
);
text.setText("Updated text");
text.setCustomBgFn((text) => chalk.bgBlue(text));
```

### TruncatedText

单行文本，截断以适应视口宽度。适用于状态行和标题。

```typescript
const truncated = new TruncatedText(
  "This is a very long line that will be truncated...",
  0,  // paddingX (default: 0)
  0   // paddingY (default: 0)
);
```

### Input

单行文本输入，支持水平滚动。

```typescript
const input = new Input();
input.onSubmit = (value) => console.log(value);
input.setValue("initial");
input.getValue();
```

在备用屏模式下，单击会定位光标并让输入框获得键盘焦点。

**按键绑定：**
- `Enter` - 提交
- `Ctrl+A` / `Ctrl+E` - 行首/行尾
- `Ctrl+W` 或 `Alt+Backspace` - 向后删除单词
- `Ctrl+U` - 删除到行首
- `Ctrl+K` - 删除到行尾
- `Ctrl+Left` / `Ctrl+Right` - 单词导航
- `Alt+Left` / `Alt+Right` - 单词导航
- 方向键、Backspace、Delete 正常工作

### Editor

多行文本编辑器，支持自动补全、文件补全、粘贴处理，以及内容超出终端高度时的垂直滚动。

```typescript
interface EditorTheme {
  borderColor: (str: string) => string;
  selectList: SelectListTheme;
}

interface EditorOptions {
  paddingX?: number;  // Horizontal padding (default: 0)
}

const editor = new Editor(tui, theme, options?);  // tui is required for height-aware scrolling
editor.onSubmit = (text) => console.log(text);
editor.onChange = (text) => console.log("Changed:", text);
editor.disableSubmit = true; // Disable submit temporarily
editor.setAutocompleteProvider(provider);
editor.borderColor = (s) => chalk.blue(s); // Change border dynamically
editor.setPaddingX(1); // Update horizontal padding dynamically
editor.getPaddingX();  // Get current padding
```

**特性：**
- 备用屏模式下的单击定位光标和可点击的自动补全行
- 支持自动换行的多行编辑
- 斜杠命令自动补全（输入 `/`）
- 文件路径自动补全（按 `Tab`）
- 大段粘贴处理（超过 10 行会生成 `[paste #1 +50 lines]` 标记）
- 编辑区上下方的水平线
- 假光标渲染（隐藏真实光标）

**按键绑定：**
- `Enter` - 提交
- `Shift+Enter`、`Ctrl+Enter` 或 `Alt+Enter` - 换行（取决于终端，Alt+Enter 最可靠）
- `Tab` - 自动补全
- `Ctrl+K` - 删除到行尾
- `Ctrl+U` - 删除到行首
- `Ctrl+W` 或 `Alt+Backspace` - 向后删除单词
- `Alt+D` 或 `Alt+Delete` - 向前删除单词
- `Ctrl+A` / `Ctrl+E` - 行首/行尾
- `Ctrl+]` - 向前跳到指定字符（等待下一次按键，再把光标移到该字符首次出现处）
- `Ctrl+Alt+]` - 向后跳到指定字符
- 方向键、Backspace、Delete 正常工作

### Markdown

渲染 markdown，支持语法高亮和主题定制。

```typescript
interface MarkdownTheme {
  heading: (text: string) => string;
  link: (text: string) => string;
  linkUrl: (text: string) => string;
  code: (text: string) => string;
  codeBlock: (text: string) => string;
  codeBlockBorder: (text: string) => string;
  quote: (text: string) => string;
  quoteBorder: (text: string) => string;
  hr: (text: string) => string;
  listBullet: (text: string) => string;
  bold: (text: string) => string;
  italic: (text: string) => string;
  strikethrough: (text: string) => string;
  underline: (text: string) => string;
  highlightCode?: (code: string, lang?: string) => string[];
}

interface DefaultTextStyle {
  color?: (text: string) => string;
  bgColor?: (text: string) => string;
  bold?: boolean;
  italic?: boolean;
  strikethrough?: boolean;
  underline?: boolean;
}

const md = new Markdown(
  "# Hello\n\nSome **bold** text",
  1,              // paddingX
  1,              // paddingY
  theme,          // MarkdownTheme
  defaultStyle    // optional DefaultTextStyle
);
md.setText("Updated markdown");
```

**特性：**
- 标题、粗体、斜体、代码块、列表、链接、引用块
- HTML 标签按纯文本渲染
- 可通过 `highlightCode` 选用语法高亮
- 支持内边距
- 渲染缓存以提升性能

### Loader

动态加载转圈指示器。

```typescript
const loader = new Loader(
  tui,                              // TUI instance for render updates
  (s) => chalk.cyan(s),            // spinner color function
  (s) => chalk.gray(s),            // message color function
  "Loading..."                      // message (default: "Loading...")
);
loader.start();
loader.setMessage("Still loading...");
loader.stop();
```

### CancellableLoader

在 Loader 基础上增加 Escape 键处理和用于取消异步操作的 AbortSignal。

```typescript
const loader = new CancellableLoader(
  tui,                              // TUI instance for render updates
  (s) => chalk.cyan(s),            // spinner color function
  (s) => chalk.gray(s),            // message color function
  "Working..."                      // message
);
loader.onAbort = () => done(null); // Called when user presses Escape
doAsyncWork(loader.signal).then(done);
```

**属性：**
- `signal: AbortSignal` - 用户按 Escape 时中止
- `aborted: boolean` - loader 是否已被中止
- `onAbort?: () => void` - 用户按 Escape 时的回调

### SelectList

支持键盘导航的交互式选择列表。

```typescript
interface SelectItem {
  value: string;
  label: string;
  description?: string;
}

interface SelectListTheme {
  selectedPrefix: (text: string) => string;
  selectedText: (text: string) => string;
  description: (text: string) => string;
  scrollInfo: (text: string) => string;
  noMatch: (text: string) => string;
}

const list = new SelectList(
  [
    { value: "opt1", label: "Option 1", description: "First option" },
    { value: "opt2", label: "Option 2", description: "Second option" },
  ],
  5,      // maxVisible
  theme   // SelectListTheme
);

list.onSelect = (item) => console.log("Selected:", item);
list.onCancel = () => console.log("Cancelled");
list.onSelectionChange = (item) => console.log("Highlighted:", item);
list.setFilter("opt"); // Filter items
```

**操作：**
- 鼠标移动/滚轮：在备用屏模式下高亮行
- 单击：选择一行
- 方向键：导航
- Enter：选择
- Escape：取消

### SettingsList

带值循环和子菜单的设置面板。

```typescript
interface SettingItem {
  id: string;
  label: string;
  description?: string;
  currentValue: string;
  values?: string[];  // If provided, Enter/Space cycles through these
  submenu?: (currentValue: string, done: (selectedValue?: string) => void) => Component;
}

interface SettingsListTheme {
  label: (text: string, selected: boolean) => string;
  value: (text: string, selected: boolean) => string;
  description: (text: string) => string;
  cursor: string;
  hint: (text: string) => string;
}

const settings = new SettingsList(
  [
    { id: "theme", label: "Theme", currentValue: "dark", values: ["dark", "light"] },
    { id: "model", label: "Model", currentValue: "gpt-4", submenu: (val, done) => modelSelector },
  ],
  10,      // maxVisible
  theme,   // SettingsListTheme
  (id, newValue) => console.log(`${id} changed to ${newValue}`),
  () => console.log("Cancelled")
);
settings.updateValue("theme", "light");
```

**操作：**
- 鼠标移动/滚轮：在备用屏模式下高亮行
- 单击：激活一行
- 方向键：导航
- Enter/Space：激活（循环取值或打开子菜单）
- Escape：取消

### Spacer

用于垂直间距的空行。

```typescript
const spacer = new Spacer(2); // 2 empty lines (default: 1)
```

### Image

为支持 Kitty 图形协议（Kitty、Ghostty、WezTerm）或 iTerm2 内联图片的终端内联渲染图片。在不支持的终端上回退为文本占位符。

```typescript
interface ImageTheme {
  fallbackColor: (str: string) => string;
}

interface ImageOptions {
  maxWidthCells?: number;
  maxHeightCells?: number;
  filename?: string;
}

const image = new Image(
  base64Data,       // base64-encoded image data
  "image/png",      // MIME type
  theme,            // ImageTheme
  options           // optional ImageOptions
);
tui.addChild(image);
```

支持的格式：PNG、JPEG、GIF、WebP。尺寸会从图片头中自动解析。

#### 备用屏图片兼容性

`TuiAltScreen` 在实现 Kitty 图形协议的终端（包括 Kitty 和 Ghostty）中支持内联图片和部分视口裁剪。iTerm2 的内联图片协议不提供在滚动时删除已有放置或裁剪其源图的操作。为避免重绘内容上残留旧图片，`TuiAltScreen` 在 iTerm2 中把图片组件渲染为文本占位符。`TuiMainScreen` 仍正常渲染 iTerm2 的内联图片。

## 自动补全

### CombinedAutocompleteProvider

同时支持斜杠命令和文件路径。

```typescript
import { CombinedAutocompleteProvider } from "@earendil-works/pi-tui";

const provider = new CombinedAutocompleteProvider(
  [
    { name: "help", description: "Show help" },
    { name: "clear", description: "Clear screen" },
    { name: "delete", description: "Delete last message" },
  ],
  process.cwd() // base path for file completion
);

editor.setAutocompleteProvider(provider);
```

**特性：**
- 输入 `/` 查看斜杠命令
- 按 `Tab` 补全文件路径
- 支持 `~/`、`./`、`../` 和 `@` 前缀
- `@` 前缀下过滤为可附加的文件

## 按键检测

用 `matchesKey()` 配合 `Key` 辅助对象检测键盘输入（支持 Kitty 键盘协议）：

```typescript
import { matchesKey, Key } from "@earendil-works/pi-tui";

if (matchesKey(data, Key.ctrl("c"))) {
  process.exit(0);
}

if (matchesKey(data, Key.enter)) {
  submit();
} else if (matchesKey(data, Key.escape)) {
  cancel();
} else if (matchesKey(data, Key.up)) {
  moveUp();
}
```

**按键标识符**（自动补全时用 `Key.*`，也可用字符串字面量）：
- 基本按键：`Key.enter`、`Key.escape`、`Key.tab`、`Key.space`、`Key.backspace`、`Key.delete`、`Key.home`、`Key.end`
- 方向键：`Key.up`、`Key.down`、`Key.left`、`Key.right`
- 带修饰键：`Key.ctrl("c")`、`Key.shift("tab")`、`Key.alt("left")`、`Key.ctrlShift("p")`
- 字符串格式同样可用：`"enter"`、`"ctrl+c"`、`"shift+tab"`、`"ctrl+shift+p"`

## 渲染模式

`TuiMainScreen` 使用三种渲染策略：

1. **首次渲染**：输出所有行，不清除回滚内容
2. **宽度变化或视口上方变化**：清屏并完全重渲染
3. **普通更新**：把光标移到第一个变化的行，清除到末尾，再渲染变化的行

`TuiAltScreen` 拥有一个终端高度视口。没有显式布局根时，它保留旧有的单文档滚动行为。使用 `setLayoutRoot()` 时，`VStack`、`HStack` 和嵌套的 `ScrollView` 组件可以保留固定区域，并各自滚动受限区域。它原地更新变化的视口行，在底部时跟随流式输出，内容增长时保留手动选择的滚动位置。鼠标滚轮和可配置的键盘导航在不修改终端回滚内容的情况下滚动，包括在 OSC 133 语义提示标记之间跳转。滚动条支持悬停扩展、拖动滑块和点击轨道跳转。单击 OSC 8 超链接会用配置的 URL 处理器打开它。用鼠标主键拖动可选择文本，除非 `TuiAltScreenOptions.copyOnSelect` 为 `false`，否则还会通过 OSC 52 复制到剪贴板；把拖动保持在滚动视图的上边缘或下边缘会自动滚动，并把选择扩展到屏幕外内容。Kitty 图片支持垂直视口裁剪；iTerm2 内联图片回退为文本，因为 iTerm2 协议在视口重绘时无法删除或裁剪放置。

两种渲染器都用**同步输出**（`\x1b[?2026h` ... `\x1b[?2026l`）包裹更新，以实现原子的无闪烁渲染。

## 终端接口

TUI 可与任何实现 `Terminal` 接口的对象配合工作：

```typescript
interface Terminal {
  start(onInput: (data: string) => void, onResize: () => void): void;
  stop(): void;
  write(data: string): void;
  get columns(): number;
  get rows(): number;
  moveBy(lines: number): void;
  hideCursor(): void;
  showCursor(): void;
  clearLine(): void;
  clearFromCursor(): void;
  clearScreen(): void;
}
```

**内置实现：**
- `ProcessTerminal` - 使用 `process.stdin/stdout`
- `VirtualTerminal` - 用于测试（使用 `@xterm/headless`）

## 工具函数

```typescript
import { visibleWidth, truncateToWidth, wrapTextWithAnsi } from "@earendil-works/pi-tui";

// Get visible width of string (ignoring ANSI codes)
const width = visibleWidth("\x1b[31mHello\x1b[0m"); // 5

// Truncate string to width (preserving ANSI codes, adds ellipsis)
const truncated = truncateToWidth("Hello World", 8); // "Hello..."

// Truncate without ellipsis
const truncatedNoEllipsis = truncateToWidth("Hello World", 8, ""); // "Hello Wo"

// Wrap text to width (preserving ANSI codes across line breaks)
const lines = wrapTextWithAnsi("This is a long line that needs wrapping", 20);
// ["This is a long line", "that needs wrapping"]
```

## 编写自定义组件

编写自定义组件时，**`render()` 返回的每一行都不得超过 `width` 参数**。任何行宽于终端时 TUI 都会报错。

### 处理输入

用 `matchesKey()` 配合 `Key` 辅助对象处理键盘输入：

```typescript
import { matchesKey, Key, truncateToWidth } from "@earendil-works/pi-tui";
import type { Component } from "@earendil-works/pi-tui";

class MyInteractiveComponent implements Component {
  private selectedIndex = 0;
  private items = ["Option 1", "Option 2", "Option 3"];
  
  public onSelect?: (index: number) => void;
  public onCancel?: () => void;

  handleInput(data: string): void {
    if (matchesKey(data, Key.up)) {
      this.selectedIndex = Math.max(0, this.selectedIndex - 1);
    } else if (matchesKey(data, Key.down)) {
      this.selectedIndex = Math.min(this.items.length - 1, this.selectedIndex + 1);
    } else if (matchesKey(data, Key.enter)) {
      this.onSelect?.(this.selectedIndex);
    } else if (matchesKey(data, Key.escape) || matchesKey(data, Key.ctrl("c"))) {
      this.onCancel?.();
    }
  }

  render(width: number): string[] {
    return this.items.map((item, i) => {
      const prefix = i === this.selectedIndex ? "> " : "  ";
      return truncateToWidth(prefix + item, width);
    });
  }

  invalidate(): void {}
}
```

### 处理行宽

用提供的工具函数确保行能放下：

```typescript
import { visibleWidth, truncateToWidth } from "@earendil-works/pi-tui";
import type { Component } from "@earendil-works/pi-tui";

class MyComponent implements Component {
  private text: string;

  constructor(text: string) {
    this.text = text;
  }

  render(width: number): string[] {
    // Option 1: Truncate long lines
    return [truncateToWidth(this.text, width)];

    // Option 2: Check and pad to exact width
    const line = this.text;
    const visible = visibleWidth(line);
    if (visible > width) {
      return [truncateToWidth(line, width)];
    }
    // Pad to exact width (optional, for backgrounds)
    return [line + " ".repeat(width - visible)];
  }

  invalidate(): void {}
}
```

### ANSI 转义码注意事项

`visibleWidth()` 和 `truncateToWidth()` 都能正确处理 ANSI 转义码：

- `visibleWidth()` 计算宽度时忽略 ANSI 转义码
- `truncateToWidth()` 保留 ANSI 转义码，并在截断时正确闭合它们

```typescript
import chalk from "chalk";

const styled = chalk.red("Hello") + " " + chalk.blue("World");
const width = visibleWidth(styled); // 11 (not counting ANSI codes)
const truncated = truncateToWidth(styled, 8); // Red "Hello" + " W..." with proper reset
```

### 缓存

为提升性能，组件应缓存渲染输出，只在必要时重新渲染：

```typescript
class CachedComponent implements Component {
  private text: string;
  private cachedWidth?: number;
  private cachedLines?: string[];

  render(width: number): string[] {
    if (this.cachedLines && this.cachedWidth === width) {
      return this.cachedLines;
    }

    const lines = [truncateToWidth(this.text, width)];

    this.cachedWidth = width;
    this.cachedLines = lines;
    return lines;
  }

  invalidate(): void {
    this.cachedWidth = undefined;
    this.cachedLines = undefined;
  }
}
```

## 示例

完整聊天界面示例见 `test/chat-simple.ts`，包含：
- 带自定义背景色的 Markdown 消息
- 响应期间的加载转圈
- 带自动补全和斜杠命令的 Editor
- 消息之间的 Spacer

运行它：
```bash
node test/chat-simple.ts
```

## 开发

```bash
# Install dependencies (from monorepo root)
npm install

# Run type checking
npm run check

# Run the demo
node test/chat-simple.ts
```

### 调试日志

设置 `PI_TUI_WRITE_LOG` 可捕获写入 stdout 的原始 ANSI 流。

```bash
PI_TUI_WRITE_LOG=/tmp/tui-ansi.log node test/chat-simple.ts
```
