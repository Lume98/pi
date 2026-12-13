# p4

每人一个 Pi：你机器上的一个服务器，每个会话一个 worker，以及运行它的 `p4` 命令，基于 Chord 和 Durable 构建，
实现目标 API（`docs/target-api.md`）。这里是它的 base（服务器、会话 worker、命令、插件导入的 API）及其内置
插件（`plugins/`，见下文）。更多的 kind 和应用也是插件。需要 Node 26.3.1 或更高版本；页面需要支持 Navigation
API 的浏览器（Chrome 102、Safari 26.2、Firefox 147 或更高），在不支持它的浏览器中会说明这一点。

## 命令

```text
p4                 start the Pi's server in the background unless it runs; print its port (and, with a sign-in plugin,
                   an owner link)
p4 server          run the server in the foreground
p4 status          whether it runs: its port, pid, data directory, version, start time and session workers
p4 stop            stop it; returns once it is gone (after --wait seconds, at least 1, it kills it and the workers it names)
p4 restart         stop, then start in the background
p4 apply           build the plugins changed since the start or the last apply, roll them out, and name the
                   base files changed since the start ("restart needed": `p4 restart` applies them)
p4 list            the Pis on this machine and their state
p4 paths           where the Pi keeps its files (--json: as one JSON object)
```

`--pi <name>` 指定一个 Pi；不加该选项时是默认 Pi，名为 `default`，端口 8799。一个 Pi 把每类文件放在其系统规定
的位置（所有 Pi 工具共享的布局：[pi-env 的 docs/paths.md](../../packages/env/docs/paths.md)）；
`p4 paths [--pi <name>] [--json]` 会说明位置：

| 内容 | macOS | Linux |
| --- | --- | --- |
| config：`pi.json`、`plugins/`（你编写的内容） | `~/.config/pi/pis/<name>` | `$XDG_CONFIG_HOME/pi/pis/<name>` |
| data：其存储、登录态和 socket（即数据目录） | `~/Library/Application Support/Pi/Pis/<name>` | `$XDG_DATA_HOME/pi/pis/<name>` |
| state：`logs/server.log` | `~/Library/Logs/Pi/Pis/<name>` | `$XDG_STATE_HOME/pi/pis/<name>` |
| cache：Node 的编译缓存 | `~/Library/Caches/Pi/Pis/<name>` | `$XDG_CACHE_HOME/pi/pis/<name>` |

在 Linux（以及除 macOS 之外的每个 POSIX 系统）上，一个绝对路径的 `XDG_*` 变量会移动对应类别；未设置时，其默认
值为 `~/.config`、`~/.local/share`、`~/.local/state` 或 `~/.cache`。在 macOS 上不读取任何变量（从 Finder
启动的应用看不到 shell 的变量，而命令和 Mac 应用必须在同一处找到 Pi）。`--dir <path>` 把 Pi 的所有内容放在一个
目录中（其日志在 `logs/`，缓存在 `cache/`）。此设备上 agent 的工具被告知不要动 data 和 state 目录；config
不隐藏，因此 agent 可以处理你的插件（使用 `--dir` 时它在数据目录中，因而也被隐藏）。

Pi 的每个目录在每次启动时都被设为私有；若其父目录不属于属主或 root，或被所有用户可写且没有 sticky 位，则被
拒绝（只检查该父目录，不检查其上的祖先：ERNDL-1059）。配置目录或插件根目录若其他用户可写（不只是其组），则被
拒绝：它持有服务器运行的代码，因此先检查其中内容，然后 `chmod o-w` 它。socket 路径在 macOS 上最多 103 字节，
在 Linux 和 Android 上 108 字节；当数据目录中的 socket（`<data directory>/supervisor.sock`，最长的那个）更长
时，p4 通过到数据目录的短链接来绑定和连接它们，位置在 macOS 上是用户的临时文件夹，其他系统上是
`$XDG_RUNTIME_DIR`（没有它则这类数据目录被拒绝）。除默认 Pi 之外，每个 Pi 在首次启动时取一个空闲端口并保留它
（`pi.json`）。`--port <n>` 指定一次启动使用的端口。

未指定文件夹的会话在 This device 的主文件夹中工作：服务器用户的主目录（`os.homedir()`，因此在 POSIX 系统上是
`$HOME`）。

较早布局的 Pi（`~/.pi/p4/<name>`）不会替你迁移：先停止它，然后把 `pi.json` 和 `plugins/` 移到其配置目录，
`logs/` 移到其 state 目录，vault 的 key 文件夹（`~/.pi/p4/.<name>.secrets-key-*`）移到其数据目录旁边，其余移到
其数据目录本身，位置即 `p4 paths --pi <name>` 所给出的；其缓存可以删除。Mac 应用随后需重新登录一次（它按数据
目录保存网站数据）。

命令通过数据目录中的 socket（`server.sock`；该目录是私有的）与其 Pi 的服务器通信，而不是通过 HTTP，也不发送
token：信任边界是 OS 用户。属主用户的每个进程都可以 stop 或 apply（属主的程序、插件、agent 的工具）；其他用户
不能。这只在 POSIX 系统（Linux、macOS、Android）上成立：p4 尚不在 Windows 上运行，那里的 socket 会是每个本地
用户都能访问的命名管道（ERNDL-1059）。

必须杀掉不停止的服务器的 stop 会杀掉其 status 指出的会话 worker。完全不应答的服务器则不指出任何 worker：它消失
后其 worker 会结束，除非它们也卡住了。

后台服务器运行在一个 supervisor 之下，它在崩溃后重新启动服务器（store 失败的服务器会为此以错误退出），并在
服务器请求重启时立即重启（属主在 Plugins 页面上的 Restart）；它打印的内容在 state 目录的 `logs/server.log` 中
（`p4 paths` 会指出；使用 `--dir` 时是 `<dir>/logs/server.log`）。

## 会话 worker

会话的 worker 在某人在其对象上持有引用、且路由允许他们时启动：服务器自身的代码总是可以，其他任何人都只能在
会话的 agent thing 允许时（`SessionAccess`，由 base 声明，由 sessions 插件提供；`docs/sessions.md`）。一个
worker 永远不会到达另一个会话的 worker。runner 插件为每个会话 fork 一个进程，在其空闲时间后停止它，并把 worker
崩溃（或失去链接）的会话标记为失败，直到重试或一次 apply；已停止的会话保持停止，直到重试，apply 也不例外。

## 插件

插件只通过其 API 导入 p4：base 的入口 `@earendil-works/p4/v1`（所有 host kind）、`/v1/server`、`/v1/worker`、
`/v1/web`，以及内置插件的契约 `@earendil-works/p4/v1/<plugin>` 和 `/v1/<facet>/<plugin>`（`package.json` 的
`exports` 模式指向 `plugins/<plugin>/contract*.ts`），每个都以副本形式打包进其导入者，因此编辑其中之一就是一
次 reload；web facet 还使用页面的 host 包，版本为 p4 的版本（`docs/plugins.md`）；它自己的测试还使用
`/v1/testing`（`testPlugin`：按生产构建方式构建的一个 facet，在自己的 host 上；`testServer`：真实的服务器，
带内置插件和被测插件，worker 作为进程，客户端以测试指定的任意 principal 登录；`workerScripts`：一个 root 的
worker 脚本，按 Pi 构建它们的方式，供 runner 或 wrap 的测试使用；`openPage`：页面测试的服务器和无头浏览器，
以某个人的身份登录）。该包提供 API 的类型和源码，以及 host 包的类型，因此本仓库之外的插件可以针对已安装的 p4
做类型检查，并针对它运行测试。`p4 apply` 加载已改变的插件。base（`src/`，包括 API 的模块）的编辑绝不会被实时
加载：apply 会指名其文件为需要重启（checkout 的 base 在首次 apply 时被记录；发布版本不记录任何东西，其代码
通过升级改变）。

## 仓库内

- `docs/`：从 `docs/README.md` 开始；我们的工作方式见 `docs/process.md`；从运行你 checkout 并修改它的 Pi 开发
  p4，见 `docs/developing.md`。
- `src/`：base 代码（重启才会改变它），只包含插件加载之前必须存在的东西：进程入口（`bin.ts`、`server.ts`、
  `worker.ts`、`supervisor.ts`）、Pi 及其数据目录（`files.ts`）、既是锁又是命令通道的 socket（`local-socket.ts`）、
  p4 是什么（`app.ts`：其 API、kind 与 principal）、API（`src/api/v1/`），以及 things 层（`src/things/`：kind、
  workspace、人与组、tick、World、列表，以及页面的 registry、view host 与 view order，由核心 facet `pi.things`
  提供；`docs/things.md`）。
- `plugins/`：其他一切，每个插件一个目录：`runner`（每个会话一个进程）；`control`（命令的 `apply` 和属主的
  `ControlPlugins`）；`things`（things 层的页面和组件：Settings、Share，add、invite、manage 与 move 对话框，
  person 与 group 页面）；`sign-in`（通过 token 登录，绝不用 cookie，属主链接和邀请页面）；`harness`（会话
  worker 上 agent 的运行时：带各 kind 的 parts 与 tools 的 Durable，`thingHarness` 和 `thingTools`，以及 agent 的
  things 工具）；`sessions`（会话 workspace kind 及其 agent thing）；`transcript`（一个对话，以及页面上的
  transcript 和 composer，带其各部分：按钮、补全与文件如何附加；对话的文件拖放区）；`mentions`（mention 类型：
  composer 中的 `@`、存储在输入中并在发送时为 agent 展开的 mention，人和 agent 作为第一个类型）；`notes`
  （model kind）；`tools`（编码工具：read、write、edit、bash，以及文件工具的卡片）；`files`（从会话访问一台机器
  的文件：服务器上的 `Files`、下载、页面和上传路由、Files 面板和 File 面板、`FileLink`、`FilePreview` 和任何
  插件添加的查看器、`FileViewers`；composer 的附件，上传到会话的 uploads 文件夹）；`terminals`（会话的终端，由
  机器的 pi-env daemon 保存，使程序能超过页面、一次 apply 和一次重启存活：服务器上的 `Terminals` 和 attach
  socket、agent 的 `terminal__*` 工具、聊天下方的 Terminals 面板、机器 Settings 中运行中的终端）；`prompt`
  （指令：人们编写并到达 agent 提示的文本；AGENTS.md 文件：来自服务器的和会话机器上的 `AGENTS.md` 文件进入
  agent 的提示，由三个开关控制，其中一个在 Pi 中预设；技能：会话机器上的技能列在 agent 的提示中并由 `@` 提供，
  由两个开关控制，其中一个在 Pi 中预设；Settings 列出该位置的 agent 得到的文件和技能）；`environments`（机器
  接口、This device、机器规则、机器连接的 keeper）；`ssh`（SSH 主机机器 kind：其连接、key、属主的 ssh alias）；
  `mcp`（MCP 服务器 kind：Pi 服务器通过 HTTP 或作为 This device 上的程序连接的 Model Context Protocol 服务器、
  其状态和工具、保存在 Secrets 中的 HTTP 服务器 OAuth 登录、agent 的 code mode 中的工具；MCP 文件 kind
  （Settings 中的 "mcp.json"）：`mcp.json` 文件的 stdio 服务器、会话机器的 `~/.pi/p4/mcp.json` 和项目的
  `.pi/mcp.json`，在 agent 工作的地方作为程序运行，由两个开关控制，其中一个在 Pi 中预设；会话的 Settings 列出
  它们及其状态，以及未加载的条目及原因；对两者而言，工具仍在到来的服务器显示为 connecting，脚本对它的调用会等待
  它）；`radius`（Pi 上 Radius thing 中唯一的 Radius 登录，`RadiusAccess`；Radius 机器，在 Radius 上从属主的
  机器同步；Radius 模型提供商和 Radius 的 MCP 服务器，登录期间各自保存在 Pi 中，除非被关闭；此 Pi 注册到
  Radius，并由其属主通过它打开，一旦开启）；`providers`（模型提供商接口及其 kind）；`login-import`（在服务器
  机器上找到的属主模型登录，被接管为登录态）；`secrets`（加密值、启动恢复和固定的文件 key 保管者）；`backup`
  （备份目标、上传、恢复）；`layout`（面板网格）；`preferences`（带版本的个人值和贡献的编辑器）；`chrome`
  （页面的框架、应用切换器和应用磁贴、`/me`、个人外观与语言）；`home`（home 应用：全新 Pi 的首页、应用磁贴和
  首次启动卡片）；`host-bridge`（页面一侧通往桌面应用和 Radius shell 的通道、无登录页面运行以告知其 host 的
  脚本 `signed-out.ts`，以及每个 host 的测试加载的 fixture `spec/fixture/`）；`coding`（coding 应用及其
  workspace kind）；`translations-de`（内置插件的德语目录）。
- `test/`：base 和整体的测试（一个进程中多个 host 的拓扑、针对真实进程的端到端、命令、发布、编辑副本 base 之后
  的 apply），其 harness（`topology.ts`、`support.ts`、`until.ts`、`copied.ts`、`mutate.ts`：变更检查的运行
  器）以及测试用插件（`test/plugins/`）；插件自己的测试在其 `test/` 文件夹中。
- `bench/`：各 bench（`skeleton.ts`、`runner.ts`、`route.ts`、`apply.ts`、`things.ts`、`lists.ts`、
  `archive.ts`、`environments.ts`、`providers.ts`、`harness.ts`、`codemode.ts`、`sessions.ts`、
  `session-lists.ts`、`transcript.ts`、`backup.ts`）、其结果格式与读数（`bench/support/`）、其插件
  （`bench/plugins/`）以及 `npm run bench:compare`，即一个 base ref 针对此 checkout 的 A/B 对比
  （`bench/compare/`）；它们的测试在 `bench/test/`（`npm run test:bench`）。

内置的 `translations-de` 插件会自动在语言偏好中提供德语。其 web facet 向 `Translations` 为其他插件贡献目录，
不改动它们的英文目录。`npm run check:translations` 列出内置目录中未翻译的德语 key。

在此目录下，使用 Node 26.3.1 或更高版本：`npm run check`、`npm test`、`npm run bench:compare`
（`docs/testing.md`）；`node --conditions=source --disable-warning=ExperimentalWarning src/bin.ts start --pi
<name>` 在其 supervisor 下从源码运行一个 Pi（`server` 在前台），即 `docs/developing.md` 中的循环。本地发布
（p4 按发布方式在仓库之外构建、打包并安装，然后测试）：在仓库根目录，
`npm run release:p4:local -- --out /tmp/p4-release --force [--bench]`；之后命令是 `/tmp/p4-release/p4`。
