# p2-mac（spike）

p2 的原生 macOS 应用。它有两个部分：

- **一个菜单栏项**，用于查找或运行本地 p2 服务器。
- **窗口**，在 WKWebView 中显示 p2 的 web UI，以本地所有者身份登录，无需粘贴 token。

它使用 AppKit 和 WKWebView，要求 macOS 14 或更高版本，且没有依赖。计划见会话产物 `pi-desktop-plan`。

## 构建与运行

```sh
cd apps/p2-mac
./scripts/build-app.sh            # build/Pi.app (debug, ad-hoc signed); CONFIG=release for an optimized build
open build/Pi.app
```

或者使用 Makefile，它构建应用并在前台针对本仓库的 `apps/p2` 运行：

```sh
make run          # its own server, local only: port 8798, data in ~/.pi/p2-mac/local (FAKE=1: faux provider)
make run-radius   # its own server connected to Radius: port 8799, data in ~/.pi/p2-mac/radius (signs in on first use)
make attach       # the p2 already running on 127.0.0.1:8788 with ~/.pi/p2
```

开发构建不包含 p2。首次启动时，在菜单栏项中选择一个检出（**Choose p2 Checkout…**）。它可以是 pi-mono 根目录或其 `apps/p2`，需已安装依赖。应用随后在那里运行 `node --import ./src/source.ts src/hosts/server.ts`。

如果端口上已有 p2 在应答，应用会改为接管它：它打开该服务器，并在其以 dev 模式运行时可以重启它。

菜单栏项中的 **Server** 会列出本机上运行的 p2 服务器，通过它们的回环监听器、`/health` 以及进程的 `P2_DATA_DIR` 和工作目录找到。选择其中一个（例如你开发检出在 8788 上的那个）会让应用使用它：它绝不启动或停止该服务器，并会在其以 dev 模式运行时通过 `dev.sock` 重启它。**Run Pi from …** 切换回应用自己的服务器。

### 每夜构建

`.github/workflows/p2-mac-nightly.yml` 每晚从 main 上通过 CI 的最新提交构建应用，并发布到 pkg.earendil.com，应用为 `pi-mac`，channel 为 `nightly`。任何人都可以下载，无需登录：

```
https://pkg.earendil.com/-/apps/pi-mac/nightly/download
```

打开 DMG 并把 Pi 拖到 Applications。该构建不需要安装任何东西：

- **内置 p2 和 Node：** `scripts/package-app.sh` 把该提交的 p2 放入 `Contents/Resources/p2`。该副本包含根 tsconfig、p2 链接的 workspace 包（`src`、`package.json`、各自的 `node_modules`）、`apps/p2` 和生产 `node_modules`，并已水合模型数据。官方 Node 构建会按其固定的哈希校验后放入 `Contents/Resources/node`。除非选择了某个检出，应用会用该 Node 运行该副本（`ServerConfig.bundled`）。**Use This App's Pi Instead of the Checkout** 可切回它。服务器绝不写入 bundle。
- **更新：** Sparkle（`Updater.swift`）每天检查该 channel 的 appcast，并在 Pi 退出时安装新构建。**Check for Updates…** 立即检查。DMG 用 Sparkle 的 EdDSA 密钥签名，其公钥的一半在 Info.plist 中。appcast 来自 pkg.earendil.com（其 `src/apps.ts`）。
- **数据备份：** 在新构建首次于某个数据目录启动其 p2 之前，应用会把该目录克隆到 `<data>.backups/<previous build>`，因为 p2 的数据格式会在不通知的情况下变化。它保留三份（`DataBackup.swift`）。
- **签名：** 设置 `SIGN_IDENTITY` 时，bundle 中的每个 Mach-O 文件（Node、esbuild、Sparkle 的辅助程序、应用本身）都用 hardened runtime 签名。Node 得到 JIT 授权（`scripts/node.entitlements`），应用得到麦克风授权（`scripts/app.entitlements`）。DMG 会公证并 staple。未设置 `SIGN_IDENTITY` 时，构建是 ad-hoc 签名，不带 hardened runtime。
- **版本：** `CFBundleVersion` 是该提交的 UTC 分钟（`202611180023`），Sparkle 按它排序。短版本号是其日期（`2026.11.18`），`PiCommit` 保存 SHA。
- **冒烟测试：** `scripts/smoke-app.sh` 在干净的环境中启动已签名 bundle 的服务器，并等待 `/health`。

工作流的签名凭据存放在 GitHub 环境 `p2-mac-release` 中。`scripts/release-secrets.sh` 会设置它们：它生成 Developer ID 密钥及其 CSR，把 Apple 的证书转成 .p12，用 notarytool 校验 App Store Connect API 密钥，并在登录钥匙串中生成 Sparkle 的密钥（账户 `pi-mac`）。每一项都直接写入 `gh secret set`，绝不输出到终端。请自己运行它，不要通过 agent 运行。

要在本地构建一个（ad-hoc 签名，无更新器）：`./scripts/package-app.sh`，它写出 `build/dist/Pi-<day>-<version>.dmg`。设置 `SPARKLE_PUBLIC_KEY` 时应用会得到 feed，设置 `SPARKLE_KEY_FILE` 时 DMG 会为其签名。脚本头部列出了每个变量。

### 设置

每个设置都是一个用户默认值（`defaults write com.earendil.pi <key> <value>`）。环境变量会在测试运行时覆盖其中大部分：

| 设置 | 变量 | 默认值 |
|---|---|---|
| `checkout` | `P2MAC_CHECKOUT` | 应用自带的 p2 副本（打包构建），否则无 |
| `node` | `P2MAC_NODE` | 应用自带的 Node 及其自带 p2，否则是登录 shell 的 PATH 上的 `node` |
| `port` | `P2MAC_PORT` | 8788 |
| `dataDir` | `P2MAC_DATA_DIR` | `~/.pi/p2` |
| `mode` | `P2MAC_MODE` | `start`（`dev`：dev 监督进程） |
| `fake` | `P2MAC_FAKE` | 关闭（`1`：faux provider） |
| `source`、`attachedPort`、`attachedDataDir` | `P2MAC_ATTACH`（一个端口；此时 `P2MAC_DATA_DIR` 是它的数据目录） | 应用自己的服务器 |
| `appearance` | 无 | `system`（`light`、`dark`） |

`P2MAC_DIAG_DIR` 会让每次完成的页面加载把 `page-N.json`（页面看到的内容，包括其主题）以及页面和窗口的快照（`page-N.png`、`window-N.png`）写入该目录。同时设置 `P2MAC_DIAG_BRIDGE=<preference>` 时，第一个页面会驱动 host 桥接一次（`bridge-N.json`）：它读取并设置该 preference，检查事件，让一个无效值、页面内的一个 frame 以及另一 origin 的页面被拒绝，在 View > Appearance 中选择 System，点击 p2 的主题按钮两次然后双击它，再改变主题四次（p2 的按钮和桥接，各两个方向），同时在每次变更后 0、80、160 和 300 ms 用 `screencapture` 抓取窗口（`fade-N-*.png`，页面中会打上毫秒时钟，页面的 view transition 时间记录在 `bridge-N.json` 中），并在一个陈旧的已存主题之上重载，重载的记录会再次把它移除。抓取会把窗口带到其他应用窗口之前，需要终端的 Screen Recording 权限。

服务器的输出写入 `~/Library/Logs/Pi/server-<port>.log`，菜单栏项用 **Show Server Log** 打开它。

### 在与运行中的 p2 并行的试运行

本次运行不会动你的真实数据和端口：

```sh
mkdir -m 700 /tmp/p2mac-data
P2MAC_CHECKOUT=~/Development/pi-mono/apps/p2 P2MAC_PORT=8798 P2MAC_DATA_DIR=/tmp/p2mac-data P2MAC_FAKE=1 \
  build/Pi.app/Contents/MacOS/Pi
```

Ctrl-C 像 Quit 命令一样退出它，Quit 也会停止其服务器。仅用于运行 p2 的检出需要在其根目录执行 `npm install --ignore-scripts` 和 `npm run hydrate:model-data`。

## 工作原理

- **窗口与 brain 标签页**（`PiWindowController.swift`、`BrainTabBar.swift`、`BrainDirectory.swift`）：
  - 应用登录 Radius 期间，每个窗口的标题栏行中都有原生标签栏。它显示 Radius shell 的 brain 标签页：相同的集合、顺序、标签、组织前缀、“Shared · …” 以及对离开的 brain 的变暗，样式类似 Elanor 的标签页。
  - 标签栏属于窗口，且绝不重载；其下每个 brain 有自己的页面（`BrainPage.swift`），窗口会保持其最近的几个页面存活。
  - 点击会在原地切换，⌘1–9（Window 菜单）也是如此。Cmd-click、中键或把标签页拖出标签栏会在新窗口中打开该 brain。
  - 本机的 brain（通过其数据目录 `radius.json` 中的服务器 ID 匹配）直接加载，并标记为笔记本电脑。其他 brain 加载 Radius 为它们提供的页面。
  - 未登录：没有标签栏；窗口在窗口按钮下方显示本机的 brain。
- **Radius**（`RadiusAccount.swift`、`OAuthLoopback.swift`）：Radius 提供 Pi 列表以及打开远程 Pi 的授权；应用不加载任何 Radius 页面。
  - **一份凭据，与本机的 Pi 1:1 共享：** 磁盘上的 `<P2_DATA_DIR>/radius.json`，不使用 Keychain。Pi 用它连接 Radius；应用用它列出标签页。
  - 菜单栏项中的 **Sign In to Radius…** 按 Pi 自身 `radius:login` 的方式登录（client `pi-gateway`，scope `gateway offline_access`），但通过系统浏览器（PKCE S256，在空闲端口上的回环重定向；绝不在 webview 中）。凭据写入 radius.json，并保留 Pi 对同一 gateway 的服务器 ID，Pi 会在 30 秒内连接。
  - **刷新：** Radius 不轮换 refresh token，因此应用和 Pi 各自独立刷新。应用在每次调用前读取该文件，并写回刷新后的 token。
  - **标签页：** 应用每 5 秒轮询 `GET /v1/pi/servers`（任何 gateway bearer；仅限 token 的组织）。`404 pi_shell_not_enabled` 表示没有标签栏。Cloud Pi 暂不获得标签页。
  - **其他 Pi** 从它们的转发 origin（`https://<label>.rdtun.com`）作为标签页的页面加载。来自 `POST /v1/pi/servers/{org}/{server}/open?path=` 的一分钟授权（向 Radius 请求，尚未在那里实现）会变成 view cookie，有效 12 小时。页面打开期间，应用每 6 小时用新的授权续期（失败后 5 分钟重试），交换时不带其 path（此时 origin 以 204 和 cookie 应答，而不是重定向到页面），并把新 cookie 放入页面的存储（`ViewCookie.swift`）。否则，打开更久的页面会保持其活动连接，但每张图片、文件和 artifact 都会得到 origin 的 401 页面。cookie 过期后仍发生的导航会转到 Radius 的 `/pi/forward`，应用改为获取新的授权，而不是加载那个页面。
  - **Sign Out of Radius** 会删除 radius.json，这也会断开本机的 Pi。
  - gateway 由凭据决定（新登录：`PI_RADIUS_GATEWAY`，默认 `https://radius.pi.dev`）。`/v1/pi/servers` 是 Radius 中的新接口，尚未部署。
- **不使用 Radius 的开发：**
  - `P2MAC_BRAINS=<file>` 指定一个形如 `/v1/pi/servers`（`{ "servers": [...] }`）的 JSON 文件，并视为已登录。
  - `P2MAC_SIGN_IN=headless` 用于假 gateway，在启动时登录而不打开浏览器。

- **登录**（`LocalSignIn.swift`）：应用读取 `<data>/owner-key` 并应答 p2 的本地所有者挑战（`/owner/local/challenge`，然后 `/owner/local/claim`），与 TUI 的做法相同。它把 `p2_owner_<port>` cookie 放入该 brain 自己的 `WKWebsiteDataStore(forIdentifier:)`，然后加载 `http://127.0.0.1:<port>`。结果是完整的本地所有者，无需粘贴任何内容。
- **服务器**（`ServerController.swift`）：
  - 它每 1.5 秒探测 `/health`。
  - 它用登录 shell 的环境（`LoginEnvironment.swift`）以子进程方式运行服务器，因此 Homebrew 和 nvm 的工具在 PATH 上。
  - 它用 SIGTERM 停止服务器，15 秒后用 SIGKILL。
  - 它在自己的服务器以 dev 模式运行时直接重启它，其他位置运行的服务器则通过 `<data>/dev.sock`（`DevControl.swift`）重启。
  - 退出应用会停止它自己的服务器，并让其他位置运行的服务器继续运行。
- **Chrome**（`WindowChrome.swift`）：webview 在透明标题栏下填满窗口，因此 p2 自己的栏就是标题栏，其背景一直延伸到上边缘。
  - 一个空的统一工具栏让窗口得到系统的工具栏窗口按钮，距顶部 26 点居中：即 p2 的 52 像素栏的中间。构建脚本把真实的 SDK 记录进二进制（`vtool`）。SwiftPM 记录的是部署目标，于是 AppKit 会绘制更旧、更小的窗口按钮。
  - 页面得到 `data-shell="macos"` 和 `--shell-inset-start`（窗口按钮的宽度）。脚本把窗口左上角的栏标记为 `data-shell-corner`，这通过几何来找到，因为布局决定那里有哪些栏：侧边栏头部、顶栏、全窗口查看器、views 面板。p2 的 CSS 让被标记栏的内容从按钮之后开始（`apps/p2/src/web/style.css`，末尾；在 main 上）。全屏时不做任何标记。
  - 标记在 animation-frame 回调中设置，因此栏在绘制前就已缩进。WebKit 在隐藏窗口中会暂停这些回调，那里改由一个定时器做标记。拖动只覆盖 p2 的栏高（52 点），而不是更高的整个标题栏。
  - WebKit 没有 `app-region`，因此其自身 content world 中的脚本会采样标题栏条带中的交互元素并报告它们的矩形。条带中其他任何位置的 mouse-down 都会拖动窗口，双击则执行标题栏双击的动作。
  - 原生 macOS 窗口标签页被关闭：brain 标签页取代它们。
- **页面**（`BrainPage.swift`）：
  - **链接：** 对 brain 自身 origin 的 Cmd-click、中键点击和 `target=_blank` 会打开新窗口。其他所有 origin 都在默认浏览器中打开。
  - **原生处理：** 下载进入 ~/Downloads；`<input type=file>` 得到文件面板；`alert`、`confirm` 和 `prompt` 是 sheet；只允许 brain origin 使用麦克风；web 进程崩溃时页面重载。
  - **占位：** 没有页面时，原生视图显示服务器状态以及 Start Pi 或 Try Again。
- **外观**（`Appearance.swift`、`HostBridge.swift`）：应用为每个 brain 页面拥有明/暗 preference，正如 Radius shell 为它框住的页面所做的那样。
  - 该 preference（System、Light、Dark）是用户默认值 `appearance`。应用在第一个窗口之前据此设置 `NSApp.appearance`，因此标签栏、占位视图以及“system”模式下的每个页面都会跟着变化且没有闪烁：WKWebView 的 `prefers-color-scheme` 跟随应用外观。
  - **View > Appearance** 会改变它，当前项带勾选标记。
  - **淡入淡出：** 应用发起的变更（菜单、桥接）会在约 250 ms 内交叉淡化。每个文档和应用各自淡化自己的像素：页面在其配色方案变化时运行 view transition，应用只为自己绘制的视图（标签栏、占位视图）添加 Core Animation 淡化，绝不添加到 content view 或 webview 的 layer，否则会在页面的淡化之上再叠一层。启动时不淡化，启用 Reduce Motion 时不淡化，系统自身的切换也不淡化（macOS 会淡化屏幕）。
  - **页面桥接：** 每个 brain 页面，无论直接还是远程，都在其自己的 world 中有 `window.webkit.messageHandlers.piHost`，因此 p2（`apps/p2/src/web/theme.ts`）在启动时就知道应用拥有该 preference，并忽略其 origin 中存储的那个。`postMessage({ type: "theme" })` 解析为 `{ preference }`；`postMessage({ type: "set-theme", preference })` 存储并应用它，解析为 `{ preference }`。每次变更后，无论来自哪一方，所有窗口的所有页面都会收到事件 `pi-host-theme`，`detail: { preference }`。解析出的配色方案绝不发送：页面从 `matchMedia` 读取它。
  - WebKit 会把该 handler 暴露给页面的每个 frame，而不只是主 frame。只有 brain 自身 origin 上页面的主 frame 会得到应答；页面内的 frame、其他 origin 和无效值都会得到错误。页面最多只能改变应用的外观。
- **菜单**（`MainMenu.swift`）：Edit（没有它，复制和粘贴不起作用）、Reload、缩放、Appearance、全屏、窗口。
- **图标**（`PiGlyph.swift`、`scripts/make-icon.swift`）：Pi logo 的形状作为菜单栏中的模板图像，以及白底黑图作为应用图标。

## spike 展现了什么

以下内容通过脚本化运行验证：

- 注入 webview 存储的 HttpOnly cookie 能让本地所有者获得授权。p2 的 Host、Origin 和 Fetch Metadata 检查接受 WKWebView 的请求。web UI 启动，其 WebSocket 连接：会话列表和一个新的“Ask Pi”会话得以加载。
- 用登录 shell 环境启动的子服务器能够起来。退出应用会停止它。
- 在其他位置运行的 dev 模式服务器会被接管。通过 `dev.sock` 重启约 0.7 s 返回，退出应用会让该服务器继续运行。
- 应用中的 WebKit 暴露了 `Notification`（权限为 `default`）、service worker、`navigator.clipboard` 和 `getUserMedia`。通知权限请求能否在应用的 WKWebView 中成功仍待确认（M3），桥接是后备方案。

- 标题栏条带中的点击能到达 webview，只有窗口按钮在其上方（在三个点上做命中测试）。页面报告那里的控件，p2 的侧边栏头部从窗口按钮之后开始（85 px）。
- 服务器列表能找到 8788 上运行中的 p2 及其数据目录和检出，以及一个使用其临时目录的试运行服务器。

- 针对假 gateway 的 Radius（登录、刷新、轮询）：请求带有预期的 client、scope 和 PKCE；应用写出了 radius.json（0600），Pi 用同一凭据连接并刷新；标签页与 shell 的顺序一致。

以下仍需有人在键盘前验证：通过栏拖动窗口、Cmd-click 窗口、把文件拖到输入框、文件选择器、下载、麦克风，以及 p2 终端中的键盘处理。

## 不在 spike 范围内

- LaunchAgent（`SMAppService`）。
- Radius brain。
- 通过桥接的通知。
- `pi://` 深链接。
- 本地登录中的服务器证明。
- Intel Mac：每夜构建仅支持 Apple Silicon。
