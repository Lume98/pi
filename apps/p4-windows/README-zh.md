# Pi for Windows (p4)

p4 的 Windows 应用：一个显示某个 Pi 页面的原生窗口，系统的标题栏按钮浮在页面之上，页面会被告知它们的位置（即页面的安全区域）。计划与决策见 ERNDL-1085（“Windows app: skeleton”）；它与 macOS 应用（`apps/p4-mac`，ERNDL-1084）平行。技术栈为 C# 搭配 WinUI 3（Windows App SDK 2.7）和 WebView2，非打包、自包含，面向 x64 和 ARM64 上的 Windows 11，Release 构建使用 Native AOT。面向用户的构建从已发布的应用打包为 MSIX（见下文“打包”；ERNDL-1387），并通过 Windows 自行更新（见下文“更新”；ERNDL-1388）。

**目前 Pi 还是替身。** 应用显示宿主桥（host bridge）共享的替身（stand-in）页面（`stand-in.html` 搭配 `stand-in.js`，以及无登录的页面 `stand-in-signed-out.html` 搭配 `stand-in-signed-out.js`，位于 `apps/p4/plugins/host-bridge/spec/fixture/`，ERNDL-1474 第 8 节，构建时复制到应用的 `StandIn` 文件夹），由 `Pi/StandInChannel.cs` 应答。该页面是 p4 真实页面桥的一个小页面版本（无登录的页面则用 p4 的登出脚本）：一条标记为可拖动的顶栏，其中有一个控件，以及它应用到的数值。远程 Pi 优先（负责人，2026-12-01）：通往远程 Pi 的通道取代替身，成为窗口的通道（ERNDL-1088，其 Windows 部分为 ERNDL-1227；`IPiChannel`：页面模型不认识其他通道）。本机上的 Pi 要等 p4 的命令通道在 Windows 上变得安全（ERNDL-1059）。

**登录**由 p4 自己实现（`Pi.Core/PageSignIn.cs`；窗口的状态在 `Pi.Core/WindowState.cs`，与 macOS 应用在 ERNDL-1474 上共享）：网页视图按来源的存储为每个 Pi 保留一份登录，如 p4 浏览器所为。窗口在遮盖层下打开 Pi 的 `/_p4/signed-in`，检查那里保留的登录，只在没有保留登录或 Pi 拒绝了它时才从通道兑换所有者链接，然后加载页面最后已知的路由（最初是 Pi 的根路径）。无登录的页面会说明这一点（宿主桥的 `signedOut`，能力 `signIn`，ERNDL-1474 第 6 节），其编号即它所应答的应用 `hello` 的编号，并以编号告知，与 `ready` 的做法相同（应答较旧 `hello` 的属于更早的文档）：p4 的基础代码会在每个头部读不到登录的页面中运行桥的登出脚本，并把服务器拒绝其登录的页面重新加载为这样的文档；窗口以登出状态用 Sign in 遮盖它，点击后按上述方式登录。只要它给出的登录都不在，替身就以无登录方式提供它的页面：一旦一次登出（p4 的 `POST /_p4/sign-out`，会结束它以 `Bearer` 命名的登录）结束了最后一个。

**恢复**沿用 ERNDL-1185 的机制，与 macOS 应用在同一张表中：应用不会因页面或 Pi 的故障而结束。页面的进程结束后，页面就地重新加载（绝不重新登录）；WebView2 的浏览器进程在窗口仍能恢复页面或进行中的登录时结束，会立刻新建一个网页视图，并从窗口表的断点继续（`WindowStart`）：它加载页面最后的路由，或重新登录；在其他任何情况下（回退、第二次结束、已登出、测量中），网页视图被记为已消失，下一次需要时才新建：用户的 Reload 或 Sign in、测量完成后的加载；Pi 丢失（加载无法到达它、文档被截断）时等待一秒，用保留的登录登录，然后加载该路由。两次页面显示之间只允许一次恢复：第二次失败、登录被拒绝两次，或遮盖中的页面在脚本失败后新的 `hello` 也失败，则显示回退页，它说明发生了什么（"The page stopped working."、"Pi isn't reachable."、"Couldn't sign in."、"The page isn't responding."），并提供 Reload（用保留的登录登录，然后加载路由），以及在 Pi 的文档尚在时提供 Show anyway。窗口开始加载后 8 秒页面仍未说 `ready`（或在其中新建网页视图后，除非它此前已经慢了），会在遮盖层上提供 Reload，并在 Pi 的文档尚在时提供 Show anyway。Show anyway 按页面当前状态显示，桥保持静默，直到页面的下一个 `hello` 或新文档出现（ERNDL-1474 第 5 节）。应用只有一个窗口，因此没有其他窗口共享它的登录（macOS 应用的多个窗口轮流兑换链接）。遮盖层下的页面对屏幕阅读器不可达：页面被遮盖时应用把文档设为 `inert`，每个新文档一开始就如此（`PageInert.cs`）；遮盖层升起时持有焦点的元素会在页面显示后重新获得焦点，网页视图只有在页面不再 inert 后才重新获得键盘（并重新进入 Tab 顺序），这样在窗口 `focus`（p4 的主区域）时取焦点的页面才能取到焦点；在中间的少数调用里单击页面，会在窗口把它放回 Tab 顺序之前把焦点交给网页视图。

## 在 Mac 上构建、运行和测试

WinUI 3 只能在 Windows 上构建，因此在 Mac 上编辑，应用在同一台 Mac 的 Windows 11 虚拟机中构建和运行（QEMU 或 Parallels），通过 SSH 操作（每台虚拟机必须提供什么：见 `tools/vm` 的文件头）。Windows 必须已登录：应用运行在其桌面上。

```sh
tools/vm setup             # once per VM: SSH, .NET 10 and the helpers in C:\Tools (--native-aot: and MSVC)
tools/vm dev               # copy the sources into the VM, build (Debug), start the app on Windows' desktop
tools/vm test              # Pi.Core's unit tests
tools/vm format            # dotnet format in the VM, the C# files it changed copied back (--check: only report)
tools/vm ui-test           # the UI tests (they take the VM's screen)
tools/vm publish           # Release with Native AOT (needs the MSVC Build Tools: tools/vm setup --native-aot)
tools/vm measure win-arm64 # publish, size; time to shown and settled memory, stand-in's page and a blank one
tools/vm package           # publish x64 and ARM64, a test-signed bundle of both, installed (identity features)
tools/vm package-test      # package, then the package's tests (they install and remove it)
tools/vm update-test       # N-1 and N packages with a feed on localhost, then the update tests (they install N-1)
tools/vm shot              # the VM's screen
tools/vm eval 'innerWidth' # JavaScript in the page, over WebView2's DevTools
tools/vm page-shot         # the page's pixels, over WebView2's DevTools
tools/vm input hittest 400,24 70,24   # by hand: what Windows answers there (caption, client, minimize, ...)
```

`tools/vm sync` 还会把项目所需的 fixture 文件（替身页面、`conformance.json`）复制到 `C:\dev\p4\plugins\host-bridge\spec\fixture`，与仓库一样放在应用的文件夹旁边。不带参数的 `tools/vm` 会列出全部内容；它使用正在运行的那台虚拟机（两者都在运行时用 `PI_WIN_TARGET=qemu` 或 `parallels` 指定）。SSH 命令运行在 Windows 的服务会话中，那里的窗口不可见，因此应用和 UI 测试通过一次性计划任务（`C:\Tools\desktop-run.ps1`）在已登录用户的会话中启动。页面的 DevTools 由 WebView2 自己的环境变量（`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`，由 `tools/vm run` 设置）打开，绝不由应用打开，并通过 SSH 隧道访问；虚拟机中的任何进程都能访问该端口，使用替身时这没有危害，但它会暴露所有者的页面，以及网页视图为 Pi 保留的登录（该登录跨多次运行持续），一旦窗口显示真实 Pi 就是如此（ERNDL-1227）。在 QEMU 下，WebView2 使用 CPU 渲染，因此要得到数值需要 Parallels（带 GPU）或一台 PC；不过闪烁测试在没有 GPU 时（QEMU）能捕获更多问题，那里的窗口首帧来得较晚。

在 Windows PC 上，在同一文件夹中执行同样的事：`dotnet build Pi\Pi.csproj -r win-x64 -p:Platform=x64`、`dotnet test Pi.Core.Tests`，并在桌面上执行 `dotnet test Pi.UITests --filter TestCategory!=Package`，其中 `PI_APP` 指向构建出的 `Pi.exe`（打包相关的测试会安装和移除包：`tools/vm package-test`；`tools/vm` 传 `-p:Platform` 只是为了隔开虚拟机中的构建）；Native AOT 构建用 `dotnet publish Pi\Pi.csproj -c Release -r win-x64 -p:Platform=x64`（需要 MSVC Build Tools）。`Pi.Core` 不依赖 Windows，因此其测试应能在任何 .NET 10 SDK 下运行（`dotnet test Pi.Core.Tests`）；到目前为止只有 Windows 跑过它们：构建它的 Mac 上没有 .NET SDK。

**格式化：** `dotnet format`（属于 .NET SDK，无需其他工具）按 `.editorconfig` 格式化 C#：Tab 宽三列、LF 行尾、每行最长 120 列，与仓库的 Biome 配置一致；它还会应用代码风格和警告级别的分析器修复。提交 C# 改动前运行 `tools/vm format`（在 Windows PC 上：`dotnet format Pi.slnx`）。它在虚拟机中格式化并复制回改动过的文件，但在它启动后于本地编辑过的文件除外，并会列出该文件。`tools/vm format --check` 在会做出改动时以退出码 2 结束，分析器警告也算。dotnet format 既不折行也不折注释：请手工在 120 列处折行（没有 C# 文件超长；页面、脚本和项目文件仍有一些超长行）。根目录的 `npm run check` 不覆盖 C#。

## 测试

测试的编写方式（负责人，2026-11-27 和 2026-11-28；macOS 应用遵循同样的规则）：

- 一种行为在能体现它的最低层测试：页面一侧在 p4 的浏览器测试中，应用逻辑在不需要屏幕的 `Pi.Core.Tests` 中，其余在 UI 测试中。
- 没有测试模式：测试只使用人或平台本身提供的东西（WebView2 自己的环境变量、Windows 设置，事后还原）。
- 测试通过页面的 DevTools（由 WebView2 自己的变量打开，绝不由应用打开）读取页面显示的内容，并通过 UI Automation 读取窗口、遮盖层及其按钮；输入是真实的（`SendInput`），窗口从哪里可拖动来自 Windows 自己的命中测试（`WM_NCHITTEST`）。
- 替身 Pi 从外部充当 Pi：它应答通道，并提供宿主桥共享的替身页面（`Pi/StandInChannel.cs`）。通往远程 Pi 的通道取代它（ERNDL-1088、ERNDL-1227）。
- 闪烁测试从窗口出现那一刻起持续从屏幕读取窗口，亮色和暗色，每 25 到 40 ms 一次；它在 QEMU 下比有 GPU 时能捕获更多问题。
- 数值只在有 GPU 时才有意义：Parallels 或一台 PC。
- 每条规则都做过变异检查：撤销它，测试必须失败（`apps/p4/docs/testing.md` 第 9 条规则）。自迁移评审第 7 轮起，每条新增或改动的规则都是手工做的；对两个状态机的系统性运行尚未进行（ERNDL-1085）。

- **`Pi.Core.Tests`**（MSTest）：宿主桥共享的一致性用例（`ConformanceTests.cs`：每条页面消息都按 `conformance.json` 的期望解读，且对任意宿主和两个应用，每条轨迹都经过页面模型、其状态机以及桥的编号和脚本运行），安全区域及其 JSON，宿主桥的消息和脚本以及消息来自哪个来源，它对网页视图的调用（`WebViewBridgeTests.cs`：脚本按顺序执行、某次失败不影响其后的内容、指针的最新值、编号），Pi 的来源，页面得知的指针位置以及窗口可以在哪里拖动，窗口的标题按钮以及尺寸变化会重建什么，页面何时显示（遮盖层：对最新 `hello` 的 `ready`），链接去哪里（只有用户操作才会打开另一个应用），窗口的状态表及其恢复行（`WindowStateTests.cs`，每一行都与共享轨迹一致），崩溃日志的那一行，登录脚本以及 DevTools 如何运行它们（`PageSignIn.cs`、`PageScript.cs`），以及用 WebView2 事件按顺序驱动的页面模型（登录：它的通道，保留的登录会被检查并复用，在没有保留登录或被拒绝时才兑换所有者链接，页面在 Pi 的文档在此时发出的 `signedOut` 按编号告知；页面的消息，被替换的导航留下的文档，Pi 丢失并只等待一次，脚本失败（发出新的 `hello`，绝不重新登录；只统计最新 `hello` 之后发送的脚本，且只有该 `hello` 送达才会结束其重试），加载被拒绝视同 Pi 丢失，页面的进程结束（就地重新加载，在登录文档仍在时加载路由），浏览器在失败之前或之后消失（表交给下一个网页视图，或网页视图被记为消失直到下一次需要），在页面显示之前每次恢复只发生一次，跨网页视图也一样，随后是回退；8 秒与 Show anyway，桥保持静默）。模型后续的工作在测试自己的线程上运行（`TestThread.cs`），其等待（1 秒、5 秒、8 秒）走测试的时钟（`TestClock.cs`），绝不用 sleep 去等。
- **`Pi.UITests`**（MSTest 搭配 FlaUI 和 Windows 的命中测试，运行在 `PI_APP` 指定的应用上）：
  - 页面加载并显示应用测量到的数值；其顶栏避开标题栏按钮；
  - 只有在页面回答该像素可拖动之后，Windows 才在页面拖动区域中指针停留的那个像素上应答 caption；页面控件上应答 client，顶栏其他位置和其下方也是 client；标题栏按钮上分别应答 minimize、maximize（Snap Layouts）和 close；遮盖层升起时，整个标题栏区域都应答 caption；单击控件会传到页面，在空顶栏上拖动会移动窗口，从控件上拖动则不会；
  - 数值和标题按钮跟随尺寸变化（仅高度变化也一样）、最大化、最小化和全屏（F11，页面聚焦时也如此），以及更大的文本大小（此时页面的 CSS 像素不等于 DIP）；这些变化都不是 `hello`；
  - 页面内的 iframe 拿不到应用的任何消息，它发出的内容也不改变任何东西；
  - 重新加载的文档保持被遮盖，直到它对自己的 `hello` 说了 ready（其应答被暂扣并通过 DevTools 送出，也用之前的编号和 0 试过）；在页面自己路由上的重新加载会再次显示页面（替身像 Pi 一样为任意路径提供其页面）；被遮盖的页面收不到按键，显示后重新获得键盘；启动时显示的页面只有在不再 inert 后才收到窗口的 `focus`（`FocusTests.cs`）；窗口及其遮盖层跟随页面的外观；页面的进程结束后，窗口就地按其路由重新加载页面（不重新登录，编号继续）；WebView2 的浏览器进程结束后，新的网页视图加载该路由（不重新登录）；页面在显示之前进程再次结束则进入回退页（"The page stopped working."，不提供 Show anyway），其 Reload 会登录并加载路由；8 秒内未说 ready 的页面会提供 Show anyway，点击后显示页面，桥保持静默直到它的下一个 `hello`；
  - 启动会兑换所有者链接并保留登录；从根路径返回到登录文档的 Back 会被取消；Pi 拒绝的登录会在用户下次登录时被遗忘并兑换新的登录；无登录的页面（替身的页面）在渲染之前和 `ready` 之后都以登出 Pi 的状态被遮盖，并提供 Sign in，点击后重新登录并再次显示页面；
  - 每个 Pi 都有自己的 WebView2 配置文件：两个分别位于 127.0.0.1 两个端口上的替身 Pi 无论怎样都拿不到对方的 cookie，而某个 key 在后续运行中仍能找到它的 cookie；key 是数据目录真实路径的大写形式（junction、大小写不同、稍后创建的目录、以拼写形式出现的 `..`）；应用打开替身的配置文件（在测试自己的 user data 文件夹中）；
  - 页面加载期间不会闪出其他颜色，亮色和暗色都是：从窗口出现在屏幕上那一刻起持续读取屏幕上窗口的像素点。
  每次启动都有自己的 WebView2 user data 文件夹，事后删除。测试会为其运行修改 Windows 设置（亮色或暗色、动画效果、文本大小）并还原，失败时也还原；在 `tools/vm` 的超时处被终止的运行会留下这些改动。
- **打包**（`PackageTests.cs`，类别 Package，`tools/vm package-test`，作用于 `PI_BUNDLE` 指定的 bundle，用 `PI_FEED` 指定的源打包；其他命令会跳过它们）：bundle 同时包含 x64 和 ARM64，并为当前 PC 安装对应架构，以桌面会话受限令牌的用户身份安装，显示为 Earendil Inc. 的 "Pi"（签名者的 CN 与清单中的发布者名称）；包携带其通道的 `Pi.appinstaller`，其中指明源和这个 bundle；在从未运行过 Pi 的 PC 上从其 AUMID 启动，它会显示页面并把数据写入 `%LocalAppData%\Earendil.PiDev`，不写入包的 `LocalCache`（已做变异检查：`packagedClassicApp` 会使它失败）。测试只触碰 bundle 家族内的包（同名称和签名者：发布签名的 `Earendil.PiDev` 会保留），结束时移除之前安装的包和该 bundle 的包。数据测试运行期间，用户的数据文件夹停在 `%LocalAppData%\Earendil.PiDev.package-test`；期间被终止的运行会把它留在那里，下次运行会放回；如果在该位置发现数据文件夹，则保留为 `Earendil.PiDev.package-test-<time>`（名称写在测试输出中），绝不删除。
- **更新**（`UpdateTests.cs`，类别 Update，`tools/vm update-test`，作用于 `PI_UPDATE` 指定的包，按虚拟机的架构构建，源为 `https://localhost:8765/Pi.appinstaller`；`FeedServer.cs` 用虚拟机信任的证书通过 HTTPS 提供它们，像 dl.earendil.com 那样应答范围请求，并统计发出的内容），在 Pi 没有数据的 PC 上（数据文件夹被移开并放回）：N-1 按用户安装的方式安装并从其 AUMID 启动，找到 N 并下载它，小于 3 MB（N 唯一改动的文件是 `Pi.exe`），下载被挂起期间页面仍显示并应答；用真实输入点击 Restart to Update 后停在 N，由 Windows 以 `--updated` 启动，数据保留（`crash.log` 的一行、其 WebView2 配置文件中的一个文件）；失败的 Restart to Update（源消失）会说明情况，N-1 继续运行并再次提供 Restart to Update；退出并在该包没有进程运行时启动会停在 N，而退出后立即启动通常会运行 N-1，它再次提供 Restart to Update；无网络、404 和另一签名者的 bundle 都让 N-1 保持不变，且不提供 Restart to Update；移除包会保留数据。已做变异检查：没有延迟注册（就没有 Restart to Update）、没有 `RegisterApplicationRestart`（应用不会重新启动）、没有对 bundle 身份的检查（另一签名者的 bundle 会被暂存）；把版本按文本比较会使 `Pi.Core.Tests` 失败。端到端未覆盖：更新暂存后忘记最后一次检查（全新安装没有可忘记的；单元测试覆盖了它）。
- **签署时手工验证**，需要 GPU：悬停时的 Snap Layouts；F11 进出；亮色和暗色，包括标题图标；加载期间无闪烁、无跳动；100%、150% 和 200% 缩放以及在不同屏幕间移动；应用运行中改变文本大小；复制粘贴、F5、Release 构建中的 DevTools（F12）；PC 上的 x64。
- 桥的**页面一侧**是 p4 自己的实现，位于共享替身中，由 UI 测试执行；p4 的测试（`apps/p4/plugins/host-bridge/test/`）覆盖它。
- **未测试：**哪些加载失败意味着 Pi 已消失（`PageHost.Unreachable`，基于 WebView2 自己的错误状态，Pi.Core 无法命名它）：替身永远不会不可达。真实通道随 ERNDL-1088 到来。

## 打包

面向用户的构建是 MSIX（ERNDL-1219、ERNDL-1387）：每个架构一个包，从各自的 `dotnet publish` 文件夹打包，合并为一个 `.msixbundle`，用户无需管理员权限即可安装，App Installer 显示为 Earendil Inc. 的 "Pi"。开发构建保持非打包，使用相同的数据文件夹。

- `Package/AppxManifest.xml`：清单。名称为 `Earendil.PiDev`；`uap10:RuntimeBehavior="win32App"` 搭配 `mediumIL` 和 `runFullTrust`，因此应用对 AppData 和 HKCU 的写入是真实的，其数据位于 `%LocalAppData%\Earendil.PiDev` 而不是包的私有文件夹（卸载会删除后者）；不使用 `uap17:UpdateWhileInUse`（否则 Windows 会忽略 Restart to Update 所需的强制关闭）。`pack.ps1` 设置 Publisher、Version 和架构。
- `Package/pack.ps1`：对每个发布文件夹（架构从其 `Pi.exe` 读取），把该文件夹去掉 `.pdb` 文件、清单、图标，以及一个把图标和 `Pi.pri` 一起索引的 `resources.pri` 放到 `Pi.pri` 的位置（只含图标的 `resources.pri` 与 `Pi.pri` 并列会让应用在启动时崩溃：WinUI 那时只读那一个）；然后调用 `makeappx pack` 和 `makeappx bundle`。不签名：只有 bundle 会签名（实测：其中的包不需要签名）。它会拒绝不是 UTC 整分钟的版本，并在任何工作之前清空输出文件夹，清不掉就失败（早先运行留下的文件绝不会再次被打包），只在 bundle 生成后才把通道的文件写在 bundle 旁边，并且输出的内容不含模板中的注释。
- `Package/sign.ps1`：为 bundle 签名，是在 Earendil Inc. 的证书存在时唯一会变化的一步（ERNDL-1327：Artifact Signing）。目前它用用户证书存储中的证书签名。
- 通道的 App Installer 文件（模板 `Package/Pi.appinstaller`）：给定通道的地址（`-FeedUri`，文件发布的位置；`-BundleUri`，此 bundle 的位置），`pack.ps1` 会把命名此 bundle 的文件写在 bundle 旁边，以便随后发布（dl.earendil.com，ERNDL-1608），并把同一文件放到每个包的根目录，应用在那里读取其通道的源地址（ERNDL-1388）：同一个包名同时服务 nightly 和 stable，因此通道随构建而来。没有这些地址时，包不指定源，也永不更新（开发包）。其中没有更新设置：更新由应用驱动。
- `Package/sdk.ps1`：makeappx、makepri 和 signtool 来自 `Pi.csproj` 固定版本的 `Microsoft.Windows.SDK.BuildTools` 包，位置由 Pi 上次还原决定（`project.assets.json`），因此每台机器都用同样的工具打包，无论是否安装了 Windows SDK；工具失败时会显示其输出，包括 stderr。
- `Package/logos.sh` 从 p4-mac 的 logo 生成 `Package/Assets`：每个 logo 在 100、200 和 400 缩放下各一份，应用列表用的在每个目标尺寸下各一份，带底板、不带底板和浅色不带底板，符合 Microsoft 应用图标指南（缺少不带底板的版本时，任务栏会把图标放在强调色底板上）。
- 版本为 `YYYY.MMDD.HHMM.0`，即提交时间对应的 UTC 分钟，各部分写成数字（2027 年 1 月 8 日 09:05 为 `2027.108.905.0`）。`tools/vm package` 取 HEAD 提交的分钟，若应用的文件与 HEAD 不同则取当前时间的分钟。
- `tools/vm package` 用虚拟机的测试证书（`CN=Earendil Inc., O=Earendil Inc. (test signing), C=US`）签名，该证书在首次运行时生成，且仅被该虚拟机信任（Trusted People）。其 CN 与真实证书相同，因为 App Installer 按签名者的 CN 显示发布者；其 O 让其包与真实包的身份不同。
- 大小（ARM64 虚拟机，2026-12-08）：ARM64 为 25.8 MB，x64 为 25.9 MB，两者的 bundle 为 51.7 MB。

## 更新

打包构建通过 Windows 自行更新（ERNDL-1219、ERNDL-1388）：它读取其通道的源，让 Windows 在后台下载变化的块，并在用户退出或点击 **Restart to Update** 时安装。开发构建（非打包）和没有源的包永不更新。

- **源**是包根目录下 `Pi.appinstaller` 中的地址（`AppInstaller/@Uri`；每个通道的构建携带自己的文件）。应用自己在 30 秒内读取该地址的文件（`Pi.Core/UpdateFeed.cs`，按不可信输入处理：UTF-8、无 DTD、最大 64 KB、App Installer 的架构、其 `MainBundle` 为本包的 `Name` 和 `Publisher`、其自身的 `Uri` 为通道地址、每个地址都是 HTTPS、其版本按四个数字比较更新、只有一个 `MainBundle` 且无其他内容）：Windows 的 `CheckUpdateAvailabilityAsync` 只对从 `.appinstaller` 安装的包作答，而用户安装的是 bundle。
- **bundle 自身的身份**（`Pi.Core/BundleManifest.cs`；负责人，2026-12-07）：下载之前，应用用三段或四段字节范围读取 bundle 的 `AppxMetadata/AppxBundleManifest.xml`（文件的最后 64 KB、范围未覆盖它时的中央目录、清单条目），并且只下载在源的版本上指明本包 `Name` 和 `Publisher` 的 bundle：Windows 会安装任何交给它的受信任 bundle，另一签名者的 bundle 会成为 Pi 旁边的第二个应用（已实测）。未覆盖：某个主机用一份 bundle 应答应用的范围请求、而 Windows 的下载得到另一份；以及在检查之后被修改的源，App Installer 会在 Restart to Update 时重新读取它（此时 Windows 仍要求 bundle 与该源的 `MainBundle` 匹配：已实测，0x8008020C）。应用会向主机表明身份（`User-Agent: Pi/<version>`）。
- **时机**（`Pi.Core/UpdateState.cs`）：启动时若上次检查已过去 4 小时或更久，则进行检查，之后每 4 小时一次，同一时间只做一件事（检查或下载期间发起的 Restart to Update 会等到它结束）。上次检查的时间是数据文件夹中的 `last-update-check`，在检查结束且无需下载时保留；更新已暂存时没有该时间，因此每次启动都会立即检查。
- **下载：** 调用 `PackageManager.AddPackageByUriAsync(bundle)` 并带上 `DeferRegistrationWhenPackagesAreInUse`：Windows 拉取变化的 64 KB 块，校验签名并暂存包，在包没有进程运行时于下次启动注册它（应用的 WebView2 进程携带其身份，并在其结束后 0.2 到 0.3 秒结束，已实测；在此之前启动会再次运行旧版本，它立即检查并再次提供 Restart to Update）。
- **Restart to Update**，更新已暂存时位于标题栏按钮左侧的按钮（`PiWindow` 的 `UpdateBar`；其宽度计入告知页面的尾部标题栏按钮宽度，因此页面和被遮盖的标题栏都会避开它）：先 `RegisterApplicationRestart("--updated")`，再 `AddPackageByAppInstallerFileAsync(feed, ForceTargetAppShutdown)`：Windows 结束应用，注册新版本并以 `--updated` 启动它（已实测：虚拟机中约 10 秒；参考文档中 60 秒的最小运行时间不适用于更新）。App Installer 会从其自身的 `Uri` 重新读取源，因此文件必须在该地址提供。
- **失败**时保留正在运行的版本，并在下次检查时重试；Restart to Update 失败后仍会提供 Restart to Update。失败的 Restart to Update 会用对话框说明；失败的检查或下载不会显示在窗口中（Settings 会显示，ERNDL-1233）。
- 参考资料（learn.microsoft.com）：`PackageManager.AddPackageByUriAsync(Uri, AddPackageOptions)`、`AddPackageOptions.DeferRegistrationWhenPackagesAreInUse`、`PackageManager.AddPackageByAppInstallerFileAsync`、`AddPackageByAppInstallerOptions`、`RegisterApplicationRestart`、`GetCurrentPackageFullName`。

## 已知限制

- 遮盖层会一直保留，直到页面用 `ready` 和该编号（或更新的编号）应答应用最新的 `hello`（在其提交之后发出，也作为对其自身 `hello` 的应答），因此当应答永不到来时窗口不显示页面（没有宿主桥或桥版本不同的页面、错误页、说了 `bye` 之后再也没有 `hello` 的桥）：8 秒后遮盖层提供 Reload，并在 Pi 的文档尚在时提供 Show anyway（ERNDL-1185）。
- 在 WebView2 持续绘制的同时，WinUI 3 没有办法让它对屏幕阅读器不可达：其页面的 UI Automation 树属于 Edge，由 WinUI 放在窗口的树之下，XAML 的手段触及不到那里（`AccessibilityView.Raw`、让自动化 peer 没有子元素的 panel、在其上放 `ContentDialog`、对 Chrome 的窗口调用 `EnableWindow(false)`、透明度 0 或移出屏幕：页面的元素仍能被找到），而折叠的网页视图（`CoreWebView2Controller.IsVisible` 为 false）或隐藏的 Chrome 窗口会停止绘制，页面就永远不会在遮盖层下说 `ready`（用 FlaUI 的 UIA3 实测；页面根节点或 body 上的 `aria-hidden` 会被忽略）。因此应用自己把那里的文档设为 `inert`（由 DevTools 对那里的文档调用一个函数，`Runtime.callFunctionOn`；新文档从其创建时开始）：脱离 UI Automation 的触达范围，但仍然绘制。模态对话框会逃出其根节点的 `inert`（顶层），因此应用也把已打开的模态对话框设为 inert，包括遮盖期间打开的；位于 shadow root 中的则检测不到。inert 文档无法获得焦点：遮盖层升起时持有焦点的元素在显示后会重新获得焦点，但页面在遮盖期间给予的焦点无处可去，因此加载时就聚焦某个字段的页面（p4 的 composer）显示时不带该焦点（用户需点击或按 Tab 进入）；macOS 应用的页面会保留它。在 iframe 内，恢复焦点的是 iframe，而不是其中的元素。未与遮盖层区分处理：页面自己在根节点上的 `inert`（被当作遮盖层的：其模态对话框在遮盖层下仍可达，显示后会被清除，而在遮盖期间清除它的页面会变得可达），或在遮盖层设为 inert 的模态对话框上的 `inert`。未覆盖：页面在遮盖期间替换为自身的根节点，以及全屏元素（`requestFullscreen`），后者会像模态对话框一样逃出其根节点的 `inert`（未实测）。
- 窗口通过询问 Windows 得知指针位置（光标位于已显示页面的标题栏区域时每帧一次，否则每 100 ms 一次）：WebView2 不会把页面上的鼠标消息交给它（已实测）。光标停在页面上时，这会让应用消耗单核的 0.26 %（在虚拟机中实测；整个窗口每帧一次时为 0.94 %）。只有页面回答该像素可拖动之后，窗口才从指针停留的那个像素开始拖动，因此指针移动过程中的按下会交给页面（ERNDL-1474 第 6 节），光标进入顶栏后 100 ms 内的按下也一样。
- 闪烁测试大约每 25 到 40 ms 读取一次屏幕，因此仅持续一帧的闪烁可能漏过；它能捕获 `FirstFrame.cs` 之前窗口出现的闪烁（在没有 GPU 的虚拟机中，大多数运行都能捕获），以及 Chromium 在页面刚绘制完就说 ready、WebView2 尚未呈现时露出的空画布（有 GPU 时 20 次启动中有 2 次；页面等待首次内容绘制后 40 次中 0 次）。
- Alt+Left 和鼠标后退键会在页面历史中后退（WebView2 的浏览器按键是开启的），但绝不会退回到 Pi 根路径之前的登录文档（窗口会取消它，`PageNavigation.Decide`）。滑动导航已关闭。
- WebView2 不设每次导航的时间限制：应用在 5 秒后停止登录文档的加载（macOS 应用的请求超时）；在没有 Pi 文档的情况下如此结束，即视为 Pi 不可达。登录脚本的请求在 5 秒后失败。
- 完全无法启动的网页视图（没有 WebView2 运行时、环境失败）会让应用结束，与启动时相同。若某网页视图的浏览器进程在每次启动时都结束，则只在窗口需要时才新建它（用户的 Reload 或 Sign in、测量完成后的加载），因此它会等待用户，而不是循环重试（ERNDL-1185）。
- WebView2 的浏览器会延迟把页面存储写入磁盘：它结束时，此前几秒内保留的登录可能随之丢失（已实测：启动后 2 次运行中有 1 次）。Pi 的页面若检查自己的登录，此时会发现自己没有登录并说明这一点（`signedOut`），用户的 Sign in 会兑换新的所有者链接（替身按它给出过的登录提供其页面，因此仍照常显示）。
- 页面进程结束时正在运行的脚本，会在 WebView2 说明该情况（`ProcessFailed`）之后以“已运行”（`null`）结束，绝不会以失败结束（2026-12-09 在 ARM64 虚拟机中实测：16 次结束时应用 `hello` 都留在页面中，脚本在 `ProcessFailed` 之后 9 到 75 ms 结束；`WindowTests`，页面持有应用的 hello）。因此该结束就是它本来的崩溃：页面就地重新加载，第二次结束时使用回退页。macOS 应用的 WebKit 会在说明进程已结束之前让这类脚本失败；其模型把它们当作崩溃（`PiWindowModel.swift`）。未实测：WebView2 是否会在说明页面进程已结束之前结束正在进行的导航。如果会，那么在导航期间保留了 `ready` 的页面会在该导航结束时显示（恢复机会被归还），于是进程的结束会再次重新加载它而不是进入回退页：导航结束并不能说明页面进程已消失。
- 使用 Show anyway 时桥是静默的，因此页面不会应答任何指针相关信息：在页面发出下一个 `hello` 之前，窗口无法从页面顶栏开始拖动（标题栏按钮可用）。页面也不会按无安全区域的方式布局（ERNDL-1474 第 5 节）：它保留上次 `hello` 的数值，期间的尺寸变化会在其下一个 `hello` 时生效（与 macOS 应用相同）。
- 窗口处于活动状态时 F11 是热键：WebView2 会把页面未处理的按键挡在 XAML 之外，因此一旦页面获得键盘，XAML 的键盘加速键就永远看不到 F11（`Pi/FullScreenKey.cs`）。
- 应用在页面中运行的脚本使用页面自己的 `dispatchEvent` 和 `CustomEvent`：替换了它们的页面可能让脚本抛出异常，而 WebView2 会把它报告为已运行的脚本（结果为 `null`，与另一来源的文档相同），应用无法分辨。这样的页面拿不到数值或 `hello`，会像没有桥的页面一样保持被遮盖。遮盖层的脚本（`PageInert.cs`）使用页面自己的 `MutationObserver`、`matches` 和 `inert`：替换了它们的页面在显示后可能仍保持 inert，或在遮盖层下仍可达。
- 下载、权限提示和脚本对话框（`alert`、`beforeunload`）都归 WebView2 自己处理，遮盖层升起时也是如此：下载见 ERNDL-1233，权限见 ERNDL-1225。
- 页面的 `requestFullscreen` 未作处理：WebView2 会用该元素填满窗口，但窗口保持原样（标题栏按钮仍在页面之上，不进入全屏）。在有视图提出需求之前不在范围内（ERNDL-1211）。

## 实现方式

- `Pi.Core/`：应用在不依赖 Windows 时所做的决定（不依赖 Windows）：安全区域（`SafeAreas.cs`），宿主桥的应用侧（`HostBridge.cs`；规范为 ERNDL-1474，其线格式为 `apps/p4/plugins/host-bridge/spec/schemas.ts`），它通过网页视图的脚本运行器对单个网页视图的调用（`WebViewBridge.cs`：编号、脚本顺序、指针的最新值），页面得知的指针（`PagePointer.cs`），两者按页面模型的需要接好（`PageLink.cs`，由应用的网页视图和一致性测试共享），测量出的窗口标题栏及其标题按钮（`TitlebarLayout.cs`），窗口显示的内容，作为一个状态机（`WindowState.cs`，配合 `NavigationIds.cs`；登录、页面的握手、失败脚本后新的 `hello` 以及恢复都在其表中），页面模型，它用网页视图的事件驱动该状态机并执行其效果、完成登录和网页视图调用失败的处理，并在浏览器结束后表需要新网页视图时把表交给下一个（`PageModel.cs`；模型从何处开始：`WindowStart.cs`），Pi 文档中的登录脚本（`PageSignIn.cs`）以及它们如何通过 DevTools 的 `Runtime.evaluate` 运行（`PageScript.cs`），登录对页面进程的调用，在其结束时失败（`RendererCalls.cs`），遮盖层下设为 inert 的文档及其保留的焦点（`PageInert.cs`），在无人接管时按住遮盖层上的按下（`PressHold.cs`），在后续轮次听到的脚本结束（`ScriptEnd.cs`），无人等待的工作（`Unawaited.cs`），崩溃日志的那一行（错误的类型、HRESULT 和位置，绝不含其消息；`CrashLine.cs`），链接去哪里（`PageNavigation.cs`），通往 Pi 的通道（`PiChannel.cs`），其来源（`PiOrigin.cs`），其 WebView2 配置文件的名称（`PiProfile.cs`），页面的背景色（`PageBackground.cs`），以及更新器的状态机（`UpdateState.cs`）、其源（`UpdateFeed.cs`）、bundle 自身的身份（`BundleManifest.cs`）和四段式版本（`PackageVersion.cs`）。
- `Pi/`：应用本身。`PiWindow.xaml.cs` 是窗口：其标题栏、测量、标题按钮区域、遮盖层及其升起时的键盘、它从页面跟随的主题、全屏；`CursorWatch.cs` 记录光标位置。`PageHost.cs` 是一个网页视图：它把 WebView2 的事件告诉页面模型，并执行模型的要求，用 WebView2 的 `ExecuteScriptAsync` 运行桥的脚本，用 `CallDevToolsProtocolMethodAsync` 运行登录脚本和遮盖层脚本（`PageInert`）；`PiWebView.cs` 是网页视图的选项（Pi 的配置文件），`WindowSubclass.cs` 是应用挂入窗口过程的钩子，`FirstFrame.cs` 让窗口在 XAML 画出首帧前保持隐藏，`FullScreenKey.cs` 是 F11，`PageCoverView.cs` 是 UI Automation 看到的遮盖层 UI，`App.xaml.cs` 用一行日志结束应用（`App.End`，也用于无人等待的工作：Pi.Core 中的 `Unawaited`，以及调度器上排队的工作：`Queued.cs`），`PiDataDirectory.cs` 按真实路径给出 Pi 的数据目录（本机 Pi 配置文件的 key，目前是替身的），`StandInChannel.cs` 是替身 Pi（其页面：共享替身页面、页面和无登录的页面，由 `Pi.csproj` 链接进 `StandIn/`），`AppPackage.cs` 是应用运行所在的包（非打包时没有）及其给出的数据文件夹名称，`Updater.cs` 是更新器通过 Windows 包管理器实现的效果，`Assets/Pi.ico` 是图标。崩溃会在应用数据文件夹的 `crash.log` 中留下一行。不符合桥的页面消息会报告到调试输出（`Trace`：调试器或 DebugView 可读取），是固定的一行，只说明其类型，绝不含页面的文本。
- 图标来自 p4-mac 的 logo：
  `magick -background none -density 300 ../p4-mac/App/AppIcon.icon/Assets/pi-logo-on-light.svg -resize 232x232
  -gravity center -extent 256x256 -define icon:auto-resize=256,64,48,40,32,24,20,16 Pi/Assets/Pi.ico`。
- `Pi.UITests/`：UI 测试、它们的驱动（`PiApp.cs`）、它们的 DevTools 客户端（`DevTools.cs`）、它们读取的替身页面（`StandIn.cs`）以及更新测试的通道主机（`FeedServer.cs`）。
- `tools/`：开发循环（`vm`），`setup` 在 Windows 中安装的内容（`guest/`），UI 测试在桌面会话中的运行（`ui-test.ps1`）和测试包的安装（`install-package.ps1`），它们运行时都持有虚拟机的锁（`lock.ps1`），手工的 Windows 输入（`input.ps1`；UI 测试用 C# 做同样的事），DevTools 客户端（`cdp.mjs`）和测量（`measure.ps1`：通过 UI Automation 测到页面显示的时间、稳定后的内存，与 macOS 应用相同；以及 `blank.html`，`measure` 在发布文件夹中替换替身页面用的空白页）。
- `Package/`：MSIX 包（见上文“打包”）。
- 应用的数据（其中包括 WebView2 的 user data 文件夹）位于 `%LocalAppData%\<name>\`，名称来自包的名称（`AppPackage.cs`），今天所有构建都是 `Earendil.PiDev`（本地构建不打包，CI 的 nightly 和 stable）；以后生产应用的包是 `Earendil.Pi`（ERNDL-1085、ERNDL-1219）。其中每个 Pi 都有自己的 WebView2 配置文件（负责人，2026-11-28），名称取自 `p4:<key>` 的 SHA-256，key 对远程 Pi 是其 id（ERNDL-1088），对本机的 Pi 是其数据目录真实路径的大写形式，直到能读到它的 id（目前是替身的文件夹，它位于已安装包的带版本文件夹中：每个打包版本都会为它打开新的配置文件），因此没有 Pi 会拿到另一个的 cookie 或读到另一个保留的登录（同一 `127.0.0.1` 端口上不同时间的两个 Pi 共享一个来源）；与 macOS 应用按 Pi 划分的网站数据存储相同。目录被移动，或首次是通过链接或短名称看到而当时尚不存在，都会得到新的配置文件（页面的本地存储从空白开始，旧配置文件留在磁盘上）；每个 Pi 在 key 变成其 id 时也会这样一次，替身则在构建早于 key 为大写或带 `p4` 前缀时这样一次。在区分大小写的目录中（如 WSL 所标记的）名称仅大小写不同的两个 Pi 共享一个配置文件。早于这一机制的构建把替身的浏览器数据保存在 WebView2 的默认配置文件中，该文件留在磁盘上不再使用。
- 构建需要 spike 中发现的两个项目设置：`EnableMsixTooling`（缺少它时发布的应用会缺少资源并在启动时崩溃）和 `WindowsSdkPackageVersion` 10.0.26100.87（默认值会产生裁剪警告）。
