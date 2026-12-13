# 面向 macOS 的 Pi（p4）

p4 的 macOS 应用：原生窗口显示运行在本机上的 p4 页面，每个窗口以其所有者身份登录，窗口按钮浮在页面上方，并把按钮的位置（页面的安全区域）告知页面；File > New Pi Window 可以再开一个窗口。方案与决策见 ERNDL-1084（“macOS app: skeleton”）。使用 SwiftUI 与 SwiftUI 的 `WebView`，要求 macOS 26.2 或更高版本（第一个带 WebKit 26.2 的版本，p4 的页面需要其 Navigation API），仅支持 Apple Silicon。

## 构建与运行

从本检出目录启动一个 Pi（在 `apps/p4` 下，需要 Node 26.3.1 或更高版本：`node --conditions=source --disable-warning=ExperimentalWarning src/bin.ts`），然后：

```sh
cd apps/p4-mac
xcodebuild -scheme Pi -derivedDataPath build/dd build      # build/dd/Build/Products/Debug/Pi.app
open build/dd/Build/Products/Debug/Pi.app
```

或者 `open Pi.xcodeproj` 后运行。应用显示默认的 Pi（其数据目录为 `~/Library/Application Support/Pi/Pis/default`，macOS 上的 `p4` 就把它放在这里：`packages/env/docs/paths.md`；没有变量能改变它）；要显示另一个 Pi，可用启动参数 `-PiDataDirectory <path>`（即 `p4 --dir` 指定的数据目录），或执行 `defaults write com.earendil.pi.dev PiDataDirectory <path>`。Debug 构建不带运行时，也不会启动 Pi：在没有 Pi 应答期间它会等待，窗口会提示用 `p4` 启动一个。打包后的应用会启动自己的 Pi（见下文“Starting the Pi”）。

## 测试

```sh
scripts/ui-tests                                         # UI tests and the package's tests (or ⌘U in Xcode)
scripts/ui-tests -only-testing:PiUITests/PiUITests/<test>
scripts/test-pikit.sh                                    # the package's tests alone, no Xcode project (windows open briefly, no pointer)
scripts/test-scripts.sh                                  # the release scripts' tests (scripts/test/)
```

`scripts/ui-tests` 以给定参数运行 `xcodebuild test -scheme Pi -derivedDataPath build/dd`，因此一次运行绝不会比它的调用者活得更久：XCUITest 的 runner 和应用由 launchd 启动，而不是由 xcodebuild 启动，所以调用者一旦消失（agent 被中止的命令、关闭的终端），它们、xcodebuild 以及 UI 测试的 p4 就会继续运行，Mac 的自动化模式也保持占用。一个独立会话中的 supervisor 会在调用者消失、被中断或 30 分钟后（退出码 124）结束运行：先向 xcodebuild 发 SIGINT（它随后取消测试会话），一分钟后发 SIGKILL。每次运行之后，仍在从 `build/dd` 运行的 runner、被测应用和包测试的 xctest 都会被停止；若 scheme 的 post-action 没有运行，p4 也会被停止。跨检出目录串行，一次只跑一个：supervisor 持有 `/tmp/p4-mac-ui.lock`（flock，随其结束而释放）；supervisor 已被杀掉的运行会由下一次运行停止。因 testmanagerd 不再应答而失败的运行，会在没有其他测试进程运行时杀掉 testmanagerd（launchd 会启动新的），否则会说明该怎么做。Xcode 的 ⌘U 和不带参数的 `xcodebuild test` 不取锁，也没有 supervisor。`scripts/test-ui-tests-interrupts.sh` 用替身检查这套机制（本包的测试会运行它）。

每次改动运行本包的测试，以及该改动涉及的 UI 测试（`-only-testing:PiUITests/PiUITests/<test>`）；完整审查时运行整个 UI 套件（owner，2026-12-04）。scheme 的 Test action 会为 UI 测试从本检出目录启动一个 p4，并在测试结束后停止它（`scripts/ui-test-pi.sh`，使用 `PATH` 上的 Node，即 nvm 或 Homebrew 的）：测试的 runner 处于沙箱中，无法自行启动 p4。测试运行时会占用屏幕，并且需要处于自动化模式的已解锁 Mac：只需执行一次 `sudo automationmodetool enable-automationmode-without-authentication`。测试在启动时设置全屏栏的模式（`-fullScreenBar`，位于 arguments 域），因此开发版应用的用户默认值仍保留人做出的选择。桥接的页面一侧在 p4 的浏览器测试中测试（`apps/p4/plugins/host-bridge/test/`）。

`scripts/test-pikit.sh` 运行 `swift test`（参数透传，可用 `--filter` 只跑一个套件），除非 Swift Testing 报告了一次通过的运行，否则失败：单独的 `swift test` 可能在测试未运行的情况下以 0 退出，例如某个测试让测试进程的主运行循环停住。`scripts/test-scripts.sh` 运行发布脚本的测试，即 `scripts/test/` 下的 Bash 文件（每个脚本一个），每个测试都在 `scripts/bounded 300` 下运行，使用由 Sparkle 的包产物制作的 fixture。

UI 测试还需要会话处于唤醒状态（Mac 锁屏时 WebKit 不绘制任何内容），并且没有其他窗口抢占焦点；它们不需要屏幕录制权限。macOS 会向哪个进程请求辅助功能权限，目前尚不清楚。

测试的编写方式（owner，2026-11-27 与 2026-11-28；Windows 应用遵循相同规则）：

- 在能体现某个行为的最低层测试它：页面一侧放在 p4 的浏览器测试中，应用逻辑放在不带指针的 `PiKit` 中（其窗口会短暂打开），其余放在 UI 测试中。
- 没有测试模式：测试只使用人或平台已有的东西（用户默认值、系统设置，用完后还原）。
- 测试通过辅助功能读取页面显示的内容，并使用真实输入。
- 替身 Pi（stand-in Pi，`TestPi.swift`、`scripts/stand-in-pi.mjs`）从外部扮演一个 Pi：它应答命令通道，并提供 host bridge 共享的替身页面。
- 测量值从不硬编码：栏的高度从窗口读取。
- 等待没有自己的超时（`until`、`Until.swift`）：在会等待的套件上，Swift Testing 的 `.timeLimit(.minutes(1))` 限定每个测试的时间并在超时后取消它，同时记录它还在等什么（owner，2026-12-09）。
- 每条规则都做过变异检查：撤销它，必须有测试失败（`apps/p4/docs/testing.md`，规则 12）。

## 测量

```sh
scripts/measure.sh        # memory and time to the page on screen, 5 launches per page (takes the screen a few minutes)
```

它构建 Release 版应用，并在来自替身 Pi 的替身页面（`scripts/stand-in-pi.mjs`，它提供 host bridge 共享的替身页面、一个顶栏及其数值：这是应用自己的预算；ERNDL-1474 之前的测量使用只有桥接握手的空白页面，不能直接比较）以及本检出目录的 p4 页面上测量（按 ERNDL-1084 的“How it is measured”）：应用及其启动的 WebKit 进程稳定后的 phys_footprint；页面进程按类别划分的内存；以及从进程启动到窗口日志行 “window: shown” 的时间。每个页面的首次启动单独打印，不计入中位数：如果运行紧跟一次重启，替身页面那次就是冷启动（p4 的页面在其后，是热启动）。Mac 应处于空闲状态。成功的运行会删除它的两个 Pi 及其在应用 WebKit 数据中的数据存储；失败的运行会为了日志而保留它们，并说明位置。被中断时（Ctrl-C），它会退出自己启动的实例（包括正在启动的那个），并还原窗口保存的 frame；`scripts/test-measure-interrupts.sh` 在没有屏幕的情况下检查这一点（本包的测试会运行它）。

## 打包

```sh
scripts/package-app.sh       # build/Pi.app as it ships: payload, unsigned build, signature, smoke test
scripts/dmg.sh build/Pi.app  # build/dist/Pi.dmg from the signed app, at most 100 MB
```

它要求检出目录已安装依赖（在根目录执行：`npm ci --ignore-scripts`，然后 `npm run hydrate:model-data`）、Xcode、perl、npm registry 和 nodejs.org（Node 的归档，保存在 `build/cache/`），并在 `packages/env/bin/` 中放置 `scripts/pi-env-daemons.txt` 所固定的 pi-env 发布版守护进程（每个文件按 sha256 校验），`release:p4:local` 需要并会打包它们：`npm pack @earendil-works/pi-env@<version>`，然后把 tarball 中的 `package/bin/` 放入 `packages/env/bin/`，每个文件权限为 0755。`payload.sh` 和 `sign-app.sh` 会拒绝任何其他守护进程。固定的发布版不必等于检出目录的 pi-env 版本：每个发布版都会在其守护进程上传到 npm 之前提升该版本，而守护进程使用带版本的协议。这些固定值需要手工更新，时机是应用应当获得更新的守护进程时（列表头部说明了方法）。

默认使用 ad hoc 签名。发布签名（ERNDL-1326）来自两个沿用 Xcode 名称的设置，即 Team ID 和证书种类，CI 的签名环境会设置它们（ERNDL-1089），开发者则把它们写入 `apps/p4-mac/.env`（git 忽略该文件；环境变量优先于它，两者都为空时使用 ad hoc 签名），格式严格如下：

```sh
DEVELOPMENT_TEAM=ZRL6J4P42H
CODE_SIGN_IDENTITY="Developer ID Application"
```

脚本使用该种类中唯一有效、且证书属于该团队的签名身份（`scripts/release-env.sh`），并启用强化运行时（hardened runtime）和安全时间戳。设置了 `DEVELOPMENT_TEAM` 时，冒烟测试要求该团队的 Developer ID Application 证书，以及应用对应提交的干净检出：其他种类（例如用于本地试跑强化运行时的 “Apple Development” 身份）可以签名，但无法通过冒烟测试。只有这些脚本会签发布版；Xcode 自身的构建保持 ad hoc，且不启用强化运行时（ERNDL-1326，决策 1）。应用的授权项（entitlements，`App/Pi.entitlements`）是相机和麦克风，缺少它们强化运行时会拒绝；Node 的授权项（`scripts/node.entitlements`）是 V8 的 JIT。公证（notarize）与装订（staple）由 CI 负责（ERNDL-1089）。发布还需要环境中提供更新通道 `PI_FEED_URL` 和 `PI_SPARKLE_PUBLIC_KEY`：构建时它们会被写入应用，签名时会校验它们（“Updates”）。

应用在 `Contents/Resources/runtime/` 中自带 Node 和本次提交的 p4（ERNDL-1375）。`package-app.sh` 运行四个脚本，每个对应 CI 各任务中的一个步骤（ERNDL-1089），然后运行 `scripts/start-test.sh`（见下文“Starting the Pi”）：

- `scripts/payload.sh` 构建 payload：Node v26.13.1（官方构建，按固定 sha256 校验，见 `scripts/node.env`）；`npm run release:p4:local` 隔离安装产生的 `node_modules`，由该 Node 构建（p4、其依赖、esbuild、包含各系统守护进程的 pi-env）；以及标明这是哪次构建的 `build.json`。
- `scripts/build-app.sh` 生成未签名的 Release 应用并放入 payload。环境中的 `PI_FEED_URL` 和 `PI_SPARKLE_PUBLIC_KEY`（更新通道的 appcast 与 EdDSA 公钥）会写入其 `Info.plist`：两者都给，或都不给（没有更新器的应用）；只给一个会导致构建失败。其版本来自该提交（`scripts/build-version.sh`）：`CFBundleVersion` 是提交者时间（UTC，精确到分钟，如 `202612100214`），Sparkle 按它排序构建；短版本号是当天日期（如 `2026.12.10`）。
- `scripts/sign-app.sh <app>` 先按检出目录检查产物：没有特殊文件；除 Sparkle framework 的链接外没有其他链接，且每个链接都指向其目标（`scripts/bundle-links.txt`）；直到 Sparkle.framework 的各层目录对所有账户可读；Sparkle.framework 的文件、权限模式和链接与 `scripts/sparkle-files.txt` 固定的内容完全一致（`scripts/pinned-files.sh`）；对发布版还要检查更新策略（feed 与 key 已给出且为字符串，feed 为带主机的 https，key 为 32 字节，Sparkle 的其他键与 `App/Info.plist` 设置完全一致且包含类型，没有多余键）；检查 `Config/App.xcconfig` 的 bundle id；以及固定的 Node 和 pi-env 守护进程。然后它按名称签 payload 中的代码（`scripts/payload-code.txt`：Node 带 `node.entitlements`，esbuild 和 pi-env 的两个 darwin 守护进程不带），并拒绝任何其他 Mach-O 文件（`scripts/payload-code.sh`）。接着它写入 payload 的 `MANIFEST`（每个文件的 sha256 和大小），按真实路径由内向外签 Sparkle（`scripts/sparkle-code.txt`），并用 `App/Pi.entitlements` 签应用本身。
- `scripts/smoke-app.sh <app>` 检查每个签名及其授权项、payload 的代码以及 Sparkle 的每个架构（`scripts/sparkle-signatures.sh`；设置了 `DEVELOPMENT_TEAM`，即 CI 的团队时，还检查应用及其代码是该团队的 Developer ID，并带强化运行时和安全时间戳），用应用自己的代码复制 payload（`scripts/copy-runtime.swift`），校验每个哈希，在干净环境中启动那个 p4 并用其所有者链接登录，让某个会话的 worker 处理一张图片并运行 code-mode 脚本，再用那个 Node 对它运行 p4 的发布测试。它运行的是检出目录的探针和发布测试，因此检出目录必须是应用对应的提交（已有检查）。

Pi 从不直接在 bundle 中运行：`copyRuntime`（`Runtime.swift`）把 payload 克隆到以 manifest 中 sha256 命名的文件夹，并在那里校验它。因此 payload 的 Mach-O 文件留在 `Contents/Resources/runtime/` 中，这与 Apple 的放置规则相悖（代码应放在 `Contents/MacOS` 或 `Contents/Helpers`），它们逐个签名，绝不使用 `--deep`（owner，ERNDL-1326 决策 5）：CI 的首次公证就是检验，若失败则回退为把它们移到 `Contents/Helpers/`。Debug 构建不带 payload，仍像以前一样显示检出目录的 p4。

## 启动 Pi

打包后的应用在没有 Pi 运行时启动它要显示的那个 Pi（ERNDL-1198，A 部分），使用的是自己一张显式状态表（`LocalPiState.swift`，由 `LocalPi.swift` 运行），与窗口的状态表并列，后者保持不变：那张表与 Windows 应用共享，而一次启动属于 Pi，由它的所有窗口共享。

- **应用从哪里运行** 是应用在启动时、真正启动 Pi 之前自己的一步（`AppMove.swift`、`AppLocation.swift`）。如果它位于只读卷（挂载的磁盘映像，或 macOS 把它转移到的路径），它会先提议把自己移到“应用程序”（`/Applications`，否则 `~/Applications`）并从那里重新启动（owner，2026-12-05）：从 DMG 移动时，runtime 会跨卷复制，逐文件并校验每个哈希；从“应用程序”移动时，则只是一次 APFS 克隆（数据见 `AppLocation.swift`）。移动时用 `ditto` 复制应用，移除每个文件的 quarantine 属性（否则 macOS 会再次转移它），把它重命名到目标位置（若那里已有自身副本且 bundle id 相同，除非它正在运行否则移入废纸篓；若那里是其他应用，例如 p2 的 `Pi.app`，则保持原样并中止移动；两者都会在副本准备好后再问一次），等当前实例退出后启动它，并推出磁盘映像。选择“稍后”，或移动失败、中止，则继续从应用当前所在位置启动。
- **何时启动。** 在启动时，以及人主动要求时（封面上的 Start Pi 或 Try Again）；之后绝不自行启动（owner，2026-12-09：通过 socket 来看，停止与崩溃无从区分，而停止必须保持是停止）。一次只启动一个。
- **如何启动。** 已有 Pi 在运行就直接用它。否则应用复制自己的 payload（`copyRuntime` 到 `~/Library/Application Support/Pi/Runtime/<key>/`，构建相同时复用；`Current`、备份与清理归更新器负责，ERNDL-1385），先运行一次副本的 Node（macOS 会在可执行文件首次运行时检查它），再运行副本的 `p4 start`：默认 Pi 不带 `--dir`，与人手动运行 `p4` 时一样；指定 `PiDataDirectory` 时带 `--dir`。它在登录 shell 的环境中运行（`LoginEnvironment.swift`：让 agent 的工具能找到人的终端能找到的东西），该环境在复制 runtime 时从主目录读取；它的输出携带所有者链接，因此从不被读取。`p4 start` 会等待正在启动的 Pi，并留下一个负责运行的 supervisor。supervisor 拥有独立会话，因此 Pi 的生命周期长于应用退出。它运行的每个程序都受时限约束，位于自己的进程组中，由截止时间整体结束（`ChildProcess.swift`）。
- **窗口显示什么。** 在等待 Pi 期间，封面会说明当前步骤（移动、准备、启动）；启动失败会说明原因（应用自己的原因用自己的说法，细节在其日志中；p4 的最后一行按 p4 的原话显示），并提供 Try Again，以及用于打开 p4 那行所指日志的 Show Log（应用不硬编码 Pi 文件的任何路径）；Pi 不应答时显示 Start Pi。启动一结束，各窗口对 Pi 的等待立即结束（该等待的“秒”不再计入）。

`scripts/start-test.sh <Pi.app>` 在打包后的应用上端到端检查这套流程（`package-app.sh` 会运行它；它和 UI 测试一样占用屏幕）：通过 Launch Services 启动（如同人手动启动），使用新的数据目录，应用复制自己的 runtime、从中启动 p4 并显示页面；Pi 的生命周期长于这次退出；下次启动会复用它（其日志说明已附加）。它会打印每个步骤的耗时。无论以何种方式退出，其 `clean` 都会退出它启动的实例、停止 Pi，并在 Pi 停止后删除它创建的 runtime 副本（`StartTestScriptTests`）。屏幕外的窗口（另一个应用处于全屏）不会显示页面：WebKit 在那里不绘制任何内容，因此该运行会等到它回到屏幕上。

## CI

`.github/workflows/p4-mac.yml`（ERNDL-1089）在各自的任务中运行这些脚本。它的自动运行（拉取请求、推送、每夜构建）在 Mac 应用 CI 完全可用且稳定之前暂时停用；手动 dispatch 仍会运行它。触及应用、p4 或各包的拉取请求与推送到 main，会运行 PiKit 的测试和发布脚本的测试、未签名构建（`payload.sh` 配固定 pi-env 发布版的守护进程，`build-app.sh`），以及把该应用 ad hoc 签名、冒烟测试并打包（`dmg.sh`），全程不需要任何密钥。每夜以及在 main 上手工启动时，会以同样方式构建 main 上 CI 已通过的最新提交（或 dispatch 的 `sha` 指定的提交，若其 CI 已通过），带上其更新通道的 feed 与 key（`PI_FEED_URL`、`PI_SPARKLE_PUBLIC_KEY`；`nightly`，或 dispatch 的 `channel`），然后由它的 release 任务（唯一持有密钥——证书与公证密钥——的任务）签名（`sign-app.sh`）、公证并装订（`notarize.sh`），再打包成 DMG，依次签名（`dmg.sh`）、公证并装订。它不运行应用的任何内容。最后一个不带密钥的任务按 Gatekeeper 的视角检查这两者（`verify-release.sh`），并用预期的团队运行冒烟测试。应用以 `scripts/app-zip.sh` 产生的 zip 在任务之间传递，在解包到新文件夹之前先按 sha256 和名称（全部位于 `Pi.app/` 内）检查；签名钥匙串由 `scripts/keychain.sh` 提供。签过名的运行会产出 `Pi.dmg` 和 `Pi.zip`（已装订的应用）作为该次运行的产物。随后 publish 任务把 DMG 放到它的通道上（见下文“Publishing an update”）。只有比通道当前版本更新的提交才会被签名：某夜没有更新就什么都不构建，dispatch 一个不是更新的提交会立即失败，因此不会把公证额度花在不会被发布的构建上。

### 内容报告

签名检查只说明应用是我们的、未损坏且被 Gatekeeper 接受，不说明它包含什么。内容报告逐个文件地说明这一点，以及自上次每夜构建以来的变化（`scripts/contents.sh`，ERNDL-1089）。build 任务在上传任何东西之前为未签名应用写出它（`Pi-contents-build`），verify 任务为已签名应用写出它（`Pi-contents`）；两者都保留 90 天，并显示在任务摘要中。每份都会与最近一次已签名每夜构建中同类报告比较：仅签名本身就会增加应用的代码封条（code seal）和 payload 的 `MANIFEST`。

- `files.tsv`：每个文件和链接及其种类、组件、包、大小、模式和 sha256；`packages.tsv`：payload 的 `node_modules` 中每个包及其版本，以及 lock 是否固定了它；`native.tsv`：每个原生文件及其每个架构，含签名之外代码的 sha256，以及签名本身；`report.json` 与 `summary.md`。
- **会使任务失败的规则：** 没有列表固定的原生代码（按首字节判断的 Mach-O、ELF、PE；固定它的列表有应用可执行文件、`payload-code.txt`、`pi-env-daemons.txt`、`sparkle-files.txt`），或 `lipo` 无法读取的原生代码；某组件超出 `scripts/payload-budget.txt` 中的预算。若某改动的含义就是体积增长，则在同一提交中提高预算。
- **仅提示：** 第三方包的版本不在检出目录的 `package-lock.json` 中。`release:p4:local` 安装 p4 的 tarball 时不使用 lock，因此 npm 会在构建当天解析它们。
- **差异**（`diff.md`，其基线由 `scripts/previous-contents.sh` 找到）：组件、包、含新代码或仅有新签名的原生代码、按包新增和删除的文件。它只警告、绝不失败，列出人应当关注的内容，原生代码优先：团队变化；原生代码或 wasm 的新增、删除、以其他方式签名，或同一版本的第三方包中被改动；包的新增、删除、主版本变化或新近脱离 lock；某组件变化超过 1 MB 且 10 %，或超过 500 个文件；文件数变化超过 5 %。

应用不做密钥扫描（owner，2026-12-10）：它包含的内容来自仓库（已由 GitHub 的密钥扫描覆盖）和公开的 npm；build 任务没有任何密钥。

手工比较两个发布版：对每个分别执行 `gh run download <run> -n Pi-contents -D <folder>`，然后执行 `node scripts/contents.ts diff <older> <newer>`；为本地构建生成报告：`scripts/contents.sh build/Pi.app <folder> Pi-contents-build`（差异比较需要 `gh` 已登录）。两者都需要 Node 26（CI 所用的，见 `scripts/node.env`），脚本的测试也一样（`scripts/test-scripts.sh`）。

## 更新

带 feed 的打包构建通过 Sparkle 2.10.1 自我更新（ERNDL-1383；更新器的 macOS 部分见 ERNDL-1218）。它每 4 小时检查通道的已签名 appcast（`https://dl.earendil.com/pi-mac-dev/<channel>/appcast.xml`，ERNDL-1608），并在启动时若上次检查已经过久也会检查，更新在后台下载。更新器要等应用位置稳定后才启动：即在提议移到“应用程序”之后（不从只读磁盘映像启动，在那里 Sparkle 无法替换应用，但失败的检查仍计入上次检查时间）。

- **Check for Updates…** 位于应用菜单中 **About Pi** 之后。当已下载的更新在等待时，那里的 **Restart to Update** 会安装它并重新打开 Pi（在菜单栏项提供该操作之前，见 ERNDL-1220）；在此之前 Sparkle 不再检查。
- **Quit** 也会安装等待中的更新，但不会重新打开 Pi：Pi 服务器会在应用下次启动时切换到新版本（ERNDL-1218）。
- **提醒：** 已等待一周的更新（Sparkle 的 impatient 间隔，从它变为就绪时算起）会弹出提醒 “An update is ready. Restart Pi to update?”，带 **Restart to Update**（Return）和 **Later**（Escape），且只在 Pi 是活动应用时出现，绝不覆盖其他应用的窗口，也不弹跳 Dock；每次回答后一周会再次提醒，从回答时算起（owner，2026-12-08）。该提醒不阻塞任何东西：它是位于 Pi 窗口之上的独立窗口，不是模态会话，其他应用激活时隐藏；更新消失时它也随之消失或不再显示。另一个更新会替换等待中的更新及其询问，并获得自己的那一周。这一周只在应用运行期间累计：Sparkle 的安装器会在应用退出时安装更新，因此没有更新会跨一次启动继续等待。
- **设置：** Sparkle 的键位于 `App/Info.plist`。feed 和 key 来自构建（`PI_FEED_URL` 和 `PI_SPARKLE_PUBLIC_KEY`，Xcode 构建设置），因此 Debug 构建或未带它们的打包构建没有更新器，也没有这些菜单项；feed 不是带主机的 http(s) URL，或 key 被 Sparkle 拒绝时，更新器处于 `unavailable` 状态。feed 始终来自构建，绝不来自用户默认值。发布版只使用通道的 feed 和 key 签名，且这些键必须原样（`scripts/sign-app.sh`）。
- **一处有意的例外：** `SUSignedFeedFailureExpirationInterval` 保持 Sparkle 的默认值 20 天（owner，2026-12-08）。丢失 key 的通道在 feed 签名失败 20 天后仍可更新，途径是带新 key、由 Developer ID 签名的 DMG。控制 feed 主机那么久的人可以展示未签名的 feed 元数据，但无法安装任何无法通过归档自身签名检查的东西。有测试固定该键为未设置，因此设置它是一次决策。
- Sparkle 的 XPC 服务以已签名且关闭的状态随包发布：应用没有沙箱化。

### 发布一次更新

CI 的 publish 任务（ERNDL-1384）把经过验证的 DMG 放到 dl.earendil.com 上应用 `pi-mac-dev` 的某个通道（ERNDL-1608）：`nightly` 是已安装的每夜版本所跟随的通道，`test` 用于先试探发布流程的改动，或端到端试探一次更新。通道保存其 feed（`<channel>/appcast.xml`）和文件（`<channel>/files/`），并以 JSON 应答其当前构建（`<channel>`）。该任务只持有通道的 Sparkle key 和用于 dl 的 OIDC token，不持有其他东西，它运行：

- `scripts/sparkle-tools.sh`：应用所嵌入版本的 Sparkle 命令行工具，取自 Sparkle 的 Swift 包产物，并按 `scripts/sparkle.env` 中的 sha256 校验（`scripts/test/sparkle-tools.sh` 维护它，`PiKit/Package.swift` 与 `scripts/sparkle-files.txt` 保持同一版本）；
- `scripts/appcast.sh`：读取通道的 feed（它必须处于该任务发现该通道时的状态），检查其签名及所列的每个构建，下载最新的 7 个 DMG 并逐个与其条目核对，并拒绝不比它们更新的构建、跟随另一个 feed 的构建，或面向另一个最低 macOS 版本的构建（否则 Sparkle 会把旧 macOS 的构建保留为自己的一个分支并重新生成它们的 delta：提高部署目标需要在那里单独做一次改动）；随后 Sparkle 的 `generate_appcast` 写入新条目（其最低 macOS 与 Apple silicon 从 bundle 读取）、由最新 7 个较旧构建各生成一个 delta（`Pi<new>-<old>.delta`），以及已签名的 feed（保留最新 7 个版本）（owner，2026-12-08）。它会自行检查上述产物：签名、其他条目与所列完全一致、每个 delta 应用到其旧应用后逐文件得到新应用、每个被下载的构建恰好一个 delta。体积数据写入任务摘要；
- `scripts/publish.sh`：上传 DMG 和各个 delta，然后上传 feed（feed 会推进通道；每个请求携带自己的、用于 dl 的 GitHub OIDC token；5xx 响应会重试），并检查通道是否已在提供它。

一次运行是否发布由 `scripts/channel.sh` 回答：只有在 git 历史中位于通道版本之后、且版本号也更高的提交才会发布。pick 任务在构建任何东西之前询问（只有更新的提交才会被构建和签名），publish 任务在取得通道锁之后再次询问（同一通道一次只发布一个），并把通道版本交给 `appcast.sh`，其 feed 必须处于该状态：被另一次运行的发布抢先的运行不发布任何东西，而发布之后再重跑该运行会失败，留给人查看。

只有当构建不去改动不必改动的文件时，delta 才会小：Sparkle 逐文件比较，而带有一个保存代码签名的扩展属性的文件完全不会产生 delta（只有 Mach-O 文件和 bundle 会被签名，由 `sign-app.sh` 完成）。`scripts/test/appcast.sh` 用 PiKit 已解析包的 Sparkle 工具，对回环上 dl 的替身（`scripts/test/stand-in-dl.py`）运行 `appcast.sh`；`scripts/test/publish.sh` 和 `scripts/test/channel.sh` 对 dl 和 GitHub 的替身运行另外两个脚本。

## 已知限制

- 应用能连到的 Pi，其 socket 路径（`<data directory>/server.sock`）最多 252 字节，这是 macOS 上 socket 地址能容纳的最长长度（`CommandChannel.swift`）；p4 会通过短链接绑定更长的路径，但应用不使用该机制（`packages/env/docs/paths.md`，“Short links for long socket paths”），会把那个 Pi 当作不存在地等待。位于 `/Users/<user>/Library/Application Support/Pi/Pis/<name>` 的 Pi 在 `<user>` 与 `<name>` 合计不超过 197 字节时不会超限。
- 封面会一直保留，直到页面对应用最近一次发送的 `hello` 返回 `ready`（ERNDL-1474，host bridge 的规范），并以调试行显示窗口状态（`WindowState.swift`；在到达页面之前还带加载指示器），因此当 `ready` 永不到来时，窗口绝不会自行显示页面：例如 p4 没有 host bridge 插件、或插件版本不同，服务器错误页面，页面的桥接插件被移除。8 秒后封面提供 Reload 和 Show anyway（ERNDL-1185，“Recovery”）。崩溃的页面会重载一次，丢失的 Pi 会等待一次；若在显示页面之前再次失败，封面会保留兜底界面，说明发生了什么，并提供 Reload（以及覆盖在 Pi 文档之上的 Show anyway）。在 ERNDL-1213 之前，其外观和文案都是提议。
- 窗口只能从页面标记为可拖拽的顶栏部分拖动（`--app-region: drag`，即 Chromium 中的 CSS `app-region`；p4 的顶栏会标记自己的部分），并且只有在页面回答了那里没有控件之后才能拖动（指针移动时会询问，页面在一帧内回答）：指针刚到达时的按下会交给页面，窗口不移动。这个回答有一帧延迟，且传到应用的方式陈旧：页面在那段时间内于静止指针下绘制的控件，可能被拖拽抢走一次按下。页面被封面遮挡时，整个栏都可拖动窗口。
- 工具栏的弹性空间（它使栏高为 52 点）会吞掉栏中部的右键点击：页面在那里收不到上下文菜单。
- 使用透明栏的全屏模式下，栏的窗口覆盖在页面的顶栏之上：应用会把其中的按下和滚动转发给页面，但不会转发指针的移动（当指针下有另一个窗口时，WebKit 会丢弃针对自己窗口的移动），因此页面的顶栏在那里不显示自己的悬停、工具提示或光标，也没有手势（捏合、旋转、轻扫），因为 AppKit 不会为应用所选的窗口生成这些事件。

## 实现方式

- `PiKit/`：包含全部代码、其字符串和单元测试的 Swift 包：窗口（`PiWindow.swift`、`PiWindowModel.swift`，其状态在 `WindowState.swift`：ERNDL-1474 的“The window's states”加上 ERNDL-1185 的恢复流程，与 Windows 应用共享，并按 `reference-window.ts` 的 trace 校验）、Pi 的命令通道（`CommandChannel.swift`）、应用自己的登录（Pi 的各窗口像浏览器的标签页一样共享它，复用已保留的登录，只在没有保留或它被拒绝时才兑现所有者链接；每一步都是 Pi 的 `/_p4/signed-in` 中的一段脚本，见 `PageSignIn.swift`）、每个 Pi 自己的网站数据存储（`PiDataStore.swift`）、安全区域以及窗口的 frame 如何变成它们（`SafeAreas.swift`、`ChromeTracker.swift`；窗口按钮的绘制见 `WindowButtons.swift`）、host bridge 的应用侧（`HostBridge.swift`；规范是 ERNDL-1474，线格式是 `apps/p4/plugins/host-bridge/spec/schemas.ts`，单元测试从 `apps/p4/plugins/host-bridge/spec/fixture/` 加载其共享替身页面和一致性用例；来源按浏览器序列化的方式在 `Origin.swift` 中比较）、窗口拖拽（`TitlebarDrag.swift`，基于 `EventMonitor.swift`；页面感知到的指针见 `PagePointer.swift`）、全屏栏的两种模式和 Debug 菜单（`FullScreenBar.swift`、`FullScreenClickForwarder.swift`）、链接（`PageNavigation.swift`）、对话框（`PageDialogs.swift`）、页被遮挡时被拦下的键盘输入（`PageKeyboard.swift`）、Pi 所运行 payload 的副本（`Runtime.swift`）、Pi 的启动（`LocalPiState.swift`、`LocalPi.swift`、`LoginEnvironment.swift`、`AppMove.swift`、`AppLocation.swift`、`ChildProcess.swift`、`PiAppDelegate.swift`），以及应用的更新（`Updater.swift`，基于 Sparkle；其提醒在 `UpdateReminder.swift`）。
- `Pi.xcodeproj`：一个精简项目，包含应用 target（`App/`：入口点、图标和资源目录）和 UI 测试（`UITests/`）。单靠 Swift Package Manager 无法构建 app bundle，也无法运行 UI 测试。它的构建设置全在 `Config/*.xcconfig` 中，其文件夹与磁盘同步，因此新增文件永远不会改动项目文件。
- bundle 标识符是 `com.earendil.pi.dev`，因此绝不会与已安装的应用（`com.earendil.pi`）冲突。
- **Debug › Full-Screen Bar** 切换带窗口按钮的栏在全屏窗口上的行为，保存为用户默认值 `fullScreenBar`：`transparent`（默认值；页面把顶栏保留在栏所在的那一行，应用把那里的点击和滚动转发给页面；隐藏栏背景是唯一一处使用 macOS 内部机制——某个视图的类名——的地方）或 `opaque`（macOS 自己的栏，只用公开 API；页面把它的高度作为顶部内边距）。
