# 宿主桥（host bridge）

宿主（macOS 应用、Windows 应用、Radius 外壳）显示 Pi 的页面，并用自己的控件覆盖它的部分区域。桥是它们之间的对话：宿主说明其控件在哪里，页面围绕它们布局并说明自己何时在屏幕上，以便宿主揭开它。每个宿主都实现本规范；`schemas.ts` 存放其 schema，`conformance.ts` 存放其用例，`fixture/` 存放宿主用于测试的页面。

## 消息

| 方向 | 类型 | 字段 | 含义 |
| --- | --- | --- | --- |
| 页面 → 宿主 | `hello` | `appearance` | 本文档的桥已启动 |
| 宿主 → 页面 | `hello` | `sequence`、`values`、`capabilities` | 这些值及其编号，以及宿主支持的内容；请求 `ready` |
| 页面 → 宿主 | `ready` | `sequence` | 这些值或更新的值已在屏幕上 |
| 宿主 → 页面 | `values` | `sequence`、`values` | 值已变化；不回应 |
| 页面 → 宿主 | `appearance` | `preference` | 页面的浅色或深色偏好已变化 |
| 页面 → 宿主 | `bye` | | 本文档的桥结束 |
| 宿主 → 页面 | `pointer` | `ask`、`at` | 能力 `pointer`：标题栏区域内应用的指针，或 `null`：它离开了 |
| 页面 → 宿主 | `pointer` | `sequence`、`ask`、`control` | 能力 `pointer`：该点处的控件，或 `null`：窗口在该处拖动 |
| 页面 → 宿主 | `route` | `key`、`title`、`entry` | 能力 `route`：页面所在位置；其移动是否新增了历史条目（`push`）或没有（`replace`） |
| 宿主 → 页面 | `navigate` | `key`、`entry` | 能力 `route`：要显示的路由，放在新的历史条目中或替换当前条目 |
| 页面 → 宿主 | `signedOut` | `sequence` | 能力 `signIn`：页面没有登录 |

- 每条消息都带 `version`（1）。其他版本的消息被静默忽略，读取方不认识的类型也一样（某个能力的消息到达不支持它的一侧）。已知但对不上的类型被忽略并报告。宿主把其他版本的页面 `hello` 视为 `foreign`：不是它支持的任何桥。
- 对象是封闭的。长度和位置是布局视口的 CSS 像素，0 到 100,000。文本长度是码点，单独的代理项算一个。
- 宿主的数字（`sequence`、`ask`）从 1 递增，不再重新开始；最大 2^53 - 1。
- 版本 1 在被冻结之前原地演进。

## 值

- `insets`：全宽内容与各边保持的距离。
- `titlebarArea`：顶栏在宿主控件旁可用的一段（Window Controls Overlay 的那部分）；高度为 0：没有。
- `regions`：每个宿主控件按 id 给出的矩形（只表示在哪里，绝不表示是什么），最多 16 个，id 在一条消息内唯一。
- `linkBase`（仅 Radius）：指向 Pi 自身页面的链接在页面之外去往的位置。页面只接受它是宿主消息来源域上的绝对 http(s) URL，且不带查询或片段。其链接的 `href` 位于该前缀之下，因此"复制链接"和 Ctrl 或中键点击会打开宿主的页面；直接点击则原地移动页面，到该前缀之后的路由，而 frame 从不加载宿主的页面。

页面把它们设为 `:root` 上的 CSS 自定义属性：`--safe-area-inset-{top,right,bottom,left}` 和 `--titlebar-area-{x,y,width,height}`。

## 握手

- **访问（visit）。** 文档从开始，或从往返缓存恢复，到被隐藏为止，都在屏幕上。它在每次访问开始时说 `hello`。从宿主的 `hello` 起，这次访问被应答。
- **页面。** 每次收到宿主 `hello` 时，它接受能力，在值比自己的更新时应用这些值，并欠一个 `ready`。本次访问的 `hello` 之前的 `values` 不作数；之后的在更新时应用，且不回应。某个能力的消息只在被应答的访问期间算数。
- **绘制规则。** 页面在文档的首个内容曾经出现在屏幕上，且自最近一次宿主 `hello` 或值应用以来已开始两帧之后，发送 `ready`：第一帧绘制它们，第二帧在那次绘制之后开始。`ready` 报告宿主给出的最高编号。间隔很近的宿主 `hello` 只得到一个 `ready`。
- **隐藏。** 隐藏的文档说 `bye`，在恢复之前不接受任何东西。本次访问的路由、关于指针的回答和欠下的 `ready` 随之结束；值、它们的编号以及被 frame 的宿主的来源保留。
- **宿主。** 它覆盖页面，并在每次页面 `hello` 时（应用还会在每次新文档提交时）用下一个编号发送 `hello`，并在编号等于或高于其最新 `hello` 的 `ready` 时揭开页面。在 `bye` 或 `foreign` 的页面 `hello` 之后，页面保持被覆盖，也不再请求任何东西。

## 已登出

没有登录的页面不运行任何插件；p4 的 base 改为运行已登出页面的脚本。它说握手协议，只读取 `hello` 的编号和能力以及 `values` 的编号，且不应用任何值。对声明 `signIn` 的宿主，它在自己的 `ready` 之前说 `signedOut`，编号与其应答的 `hello` 相同。宿主在编号等于或高于其最新 `hello` 时接受它，如同一个 `ready`，并保持页面被覆盖，直到让该人登录。

## 能力

- **`pointer`**（各应用）：WebKit 没有 CSS `app-region`，所以页面说明应用的指针在标题栏区域下指着什么。窗口只在页面标记的地方拖动（`--app-region: drag`，可继承；`no-drag` 再把某部分排除）；那里的控件（链接、按钮、输入框、人会点击的 role、可编辑区域）或最外层标记为 `no-drag` 的元素属于页面。当控件框包含该点时，回答是控件框，否则是被命中元素的框，裁剪到视口并向外取整；窗口拖动处为 `null`。页面立即回答，并在指针静止期间每帧在回答变化时再回答。宿主在每次 `hello` 之后重新给出指针。
- **`route`**（Radius）：页面在每次宿主 `hello` 时以及其历史条目每次变化之后告知路由。其 key 是页面的路径和查询：一个普通的绝对路径，最多 2,048 个码点，开头没有 `//`，不含反斜杠、控制字符或片段，不含 `.` 或 `..` 段（编码形式也算）。其 title 是文档的标题，截到 256 个码点。宿主从不为 Pi 内部的移动压入条目：它发送 `navigate`，页面无重载地跟随；对页面当前所在位置的 `navigate` 会再次报告该路由。
- **`signIn`**：见"已登出"。

## 传输

- **应用**：WebKit 的消息处理器 `piHost`（macOS 应用）或 WebView2 的 `chrome.webview`（Windows 应用），后者在页面被 frame 时也优先。应用的消息作为 `window` 上的事件 `pi-host` 到达，在 `detail` 中。
- **被 frame**：与另一来源的父级（Radius 外壳）使用 `postMessage`，每条消息放在信封 `{ channel: "pi-host", message }` 中，没有其他内容。页面的 `hello` 发往任意来源；它接受的第一个宿主 `hello` 锁定该外壳的来源，此后消息只发给它、也只来自它。在此之前只发送 `hello`。每个被接受的、转移了一个端口的宿主 `hello` 都给页面它的离开端口，且只保留最新的：隐藏文档的窗口已消失，所以它的 `bye` 发往那里。
- 标签页，或页面自身来源的父级，没有宿主。

## fixture

`fixture/` 是宿主在 Pi 的来源上提供并加载的内容：`stand-in.html`（已登录页面的真实桥，按值自行布局并在 `[data-stand-in-values]` 中显示这些值）、`stand-in-signed-out.html`，以及 `conformance.json`（`conformance.ts` 的用例：每一侧如何处理每条消息、路由 key，以及宿主窗口和应用的窗口规则的轨迹，`reference-host.ts` 和 `reference-window.ts` 遵循这些规则）。`fixture/build.ts` 从页面侧的代码构建它们以及插件的 `signed-out.generated.ts`；全部已提交。
