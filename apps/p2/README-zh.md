# p2

> [!WARNING]
> # 实验性
> **p2 是一个原型，很快就会消失。** 它不受支持，其数据格式和 API 会随时变更，
> 并且它会被替换。不要基于它构建，也不要把它用于任何你依赖的功能。

一个自托管的 Pi Durable UI，由独立的 [Chord](../../packages/chord) 插件构建。所有者（owner）在该服务器及其 worker 上拥有完整的 agent 和 shell 控制权；这不是服务端文件系统隔离。下载的 TUI 分面（facet）在访问者机器上受限的 worker 中运行。

## 运行

需要 Node 22.19+，以及 monorepo 已安装的依赖和模型数据。在仓库根目录执行：

```sh
npm install --ignore-scripts
npm run hydrate:model-data
npm --prefix packages/env run build:daemon
cd apps/p2
npm start
```

pi-env 守护进程（Rust，需要 Cargo）为本地会话做 `@` 文件补全，并运行远程会话。发布版把它放在 `packages/env/bin/`；源码检出中没有它，会使用 `packages/env/daemon/target` 中最新的构建（`build:daemon` 产生的 `debug`，或 `release`）。没有它时，本地会话里的 `@` 补全不出任何内容。拉取守护进程的改动后要重新构建；运行中的会话会一直使用它们启动时的守护进程，直到服务器重启。

打开 http://127.0.0.1:8788，粘贴服务器启动时打印的登录令牌（`p2: sign-in token (…): <token>`）。`PORT` 改变端口；`P2_DATA_DIR` 改变默认数据目录 `~/.pi/p2`。`P2_FAKE=1 npm start` 使用假提供商做演示，但工具仍然操作真实文件。开发模式、架构和测试见[开发说明](docs/p2-notes.md)。代码模式脚本可以编排一次性 agent（`tools.agent`）；[docs/workflows.md](docs/workflows.md) 有带示例脚本的工作流模式（带对抗性验证的扇出、草稿加评审、修到检查通过、搜到没有新内容）。

## 在本机登录

仅靠回环地址证明不了什么：在有多个用户的机器上，任何用户都能访问 `127.0.0.1:8788`。所有者就是能读取服务器私有数据目录的人（目录 0700；其 `owner-key` 为 0600）：

- **浏览器：**每个浏览器配置文件登录一次：把服务器启动时打印的一次性令牌（有效期十分钟）粘贴到登录页，或打开 `npm run owner-link -- http://127.0.0.1:$PORT` 生成的新链接。在回环地址上兑换后，该令牌给出一个本地所有者会话（`access: "local"`）：它可以签发所有者链接，并使用回环上的提供商登录。会话 cookie 有效期 30 天，每次加载应用都会续期，因此正在使用的浏览器保持登录。没有它的浏览器会看到登录页（`/health` 保持开放）。
- **TUI、`npm run owner-link`、`scripts/verify-sessions.ts`：**它们用数据目录（`P2_DATA_DIR`，默认 `~/.pi/p2`）的所有者密钥自行登录，该目录必须是正在运行的服务器所用的：以服务器用户的身份、带上它的 `P2_DATA_DIR` 运行它们。否则它们会说明哪个目录不匹配（此时 TUI 会请求所有者链接）。密钥从不离开客户端：服务器发送一次性挑战，客户端用该挑战和服务器端口的 HMAC 作答，因此监听该端口的任何程序（p2 停止时其他用户的进程）都无法重放这个应答。
- **Radius** 自行认证其转发的请求，不需要这些。

**剩余风险：**浏览器 cookie 不按端口隔离，因此持有会话 cookie 的浏览器会把它发送给它打开的任何 `127.0.0.1:<port>` 页面，包括其他本地用户的服务器。该 cookie 是会话，不是密钥：**Sign out all devices** 会结束它（以及其他所有会话）。访问不受信任的本地服务器时请使用单独的浏览器配置文件。

## 从另一台设备使用所有者 UI

服务器只监听回环地址。请使用保留公开 Host 头的 HTTPS 隧道或反向代理，并在 `P2_ALLOWED_HOSTS` 中列出它的主机名（多个主机名用逗号分隔）。

1. 在主机上，`PORT` 与其运行中的服务器一致：

   ```sh
   npm run owner-link -- https://your-domain
   ```

   基地址默认为 `P2_PUBLIC_URL`，或 `http://127.0.0.1:$PORT`（未设置时为 8788）。该命令用数据目录的 `owner-key` 以本地所有者身份登录（见上文），因此只有服务器用户才能运行它。
2. 在另一台设备上打开打印出的 `https://your-domain/owner#<token>` 链接。该页面会移除片段，在同一源上 POST 其令牌，然后重定向到 `/`。片段永远不会进入 HTTP/代理日志。

链接只能使用一次，十分钟后过期。把它们的输出当作私有凭据：不要发布它，也不要把令牌放进查询串或路径。你也可以在本地所有者的 UI 中使用 **Devices → Copy token**，或使用私有的 `<P2_DATA_DIR>/owner-token.txt` 启动令牌，然后在 `/owner` 粘贴。

所有者会得到各自不同的已签名、HttpOnly、SameSite=Lax cookie，在远程 HTTPS 源上为 Secure。Cookie 有效期 30 天（服务端也会过期），按端口隔离，并通过私有的 `owner-key` 跨重启保留。在远程源上登录的设备是远程所有者（`access: "device"`），因此提供商登录和 SSH 密钥上传可用，但签发所有者令牌不可用；只有本地所有者能签发邀请。访客共享是独立的，且受会话限制。Radius 仍是独立的已认证所有者传输通道；代理标记永远不是认证。

**Devices → Sign out on this device** 会撤销该 cookie，包括它的活动连接（本地会话的链接保留：本地会话共享同一个主体（principal））；其他设备保持登录。**Sign out all devices** 会轮换签名密钥，结束所有远程和本地所有者会话及其活动连接与未使用的链接；本地客户端用新密钥重新登录。单个撤销记录保存在私有的 `owner-revoked.json` 中。已被允许的 agent 工作会继续进行。

首次部署已签名 cookie 时会一次性轮换原先的原始密钥 cookie secret（`owner-cookie-version`）：旧的原始密钥 cookie 会有意停止工作。部署后请重新生成所有者链接。未使用的邀请不会在服务器重启后保留；新的无头令牌会替换 `owner-token.txt`。兼容的插件重载会保留它们。

## 提供商与 SSH 密钥

**Providers** 对每个所有者（本地、已关联设备或 Radius）可用，对访客永远不可用。提供商拥有的 pi-ai 流程支持 API key 和 OAuth；凭据保存在服务器私有的 `auth.json` 中。远程连接在提供时优先使用设备码方式。对于浏览器回调流程，请在提供商标签页完成登录，并把它的码或最终重定向 URL 粘贴到 Providers。如果 OpenAI ChatGPT 落到无法访问的 localhost 页面，从地址栏复制完整地址并粘贴即可；页面不需要加载。提供商注册的回调 URL 保持不变。

**Envs → Upload private key** 同样对每个所有者可用，无论本地还是远程，对访客永远不可用。密钥必须无口令且不超过 16 KiB；它们私有存储在 `<data>/ssh/keys/` 下，从不返回给浏览器。生成密钥和获取已有的公钥也对每个所有者可用，对访客永远不可用。见[远程环境](docs/remote-envs.md)。

**Discord**（侧边栏 → More）用于设置机器人；会话面板 → Discord 把它链接到一个频道：频道中的人提及该机器人即可唤醒已沙箱化并锁定的会话，它的回答会以回复形式返回。见 [Pi on Discord](docs/discord.md)。

API key、粘贴的登录码和上传的 SSH 密钥会经过你的隧道或中继。请使用可信的传输通道。保持数据目录、owner-key/令牌/撤销记录、提供商凭据和 SSH 密钥私有；永远不要提交它们。

## 部署在代理之后（不使用 HTTP basic auth）

让 p2 只监听回环地址。保留公开 Host 头并转发 WebSocket 升级。配置 `P2_ALLOWED_HOSTS=your-domain` 和 `P2_PUBLIC_URL=https://your-domain`。对**每一个**请求都用固定标记覆盖 `X-P2-Proxy-Secret`，例如 `1`。历史头名保留，但它的值不再有权威性，`P2_PROXY_SECRET` 也不再使用。任何带标记或被转发的 localhost 请求都会被拒绝，而不会获得设备权限，即使 Unix socket 桥接使它的网络对端为 `127.0.0.1`。允许的公开主机一律视为远程，与标记无关；没有所有者/访客 cookie 的访问者只会得到一个最小的登录页，无法获得应用资源、会话、WebSocket 或文件/上传访问。共享链接在没有所有者登录时仍然有效。

位于现有 HTTPS 前端之后的 Caddyfile 示例（Unix 到回环的桥接不变）：

```caddyfile
:80 {
    reverse_proxy unix//p2/p2.sock {
        header_up X-P2-Proxy-Secret 1
        flush_interval -1
    }
}
```

移除 `basic_auth` 和旧的 secret 注入。不要把公开 Host 改写为 localhost。确保公开前端确实使用 HTTPS；p2 把允许的公开主机当作 HTTPS 源。重启 p2 以应用运行时/认证改动，然后重载代理并重新签发所有者链接。不要针对同一数据目录运行相互竞争的服务器。

## TUI 登录

TUI 启动器需要 **Node >=26.5.1**；服务器仍支持 Node 22.19+。在 slayer 上使用 Node 26.11.1：`PATH="$HOME/node-v26.11.1-linux-x64/bin:$PATH" LD_LIBRARY_PATH="$HOME/node26-lib" npm run tui`（或调用 `~/.local/bin/node26 --import ./src/source.ts src/hosts/tui.ts`）。

```sh
npm run tui                          # local owner on http://127.0.0.1:$PORT (8788 when unset)
npm run tui -- https://your-domain    # prompts for an owner link if no valid cookie is saved
npm run tui -- https://your-domain --owner-link 'https://your-domain/owner#<token>'
npm run tui -- --radius               # through Radius: your only online server, or --radius <server-id>
```

使用 `--radius` 时，TUI 访问的是用 `npm run radius:login` 登录过的服务器，可在任何位置使用，不需要隧道或所有者链接。首次运行会用设备码把 TUI 登录到 Radius（保存在 `~/.pi/p2-tui/radius.json`）；Radius 只接纳服务器的所有者。目前每个请求都是自己的 Radius 连接，因此新的服务器 bundle 会在 10 秒内出现，而不是立刻出现（见 [p2 说明](docs/p2-notes.md#tui-through-radius)）。

在回环地址上，TUI 用数据目录的所有者密钥以本地所有者身份登录（见[在本机登录](#signing-in-on-this-machine)），不弹出链接提示，也不保存任何内容。没有可读的密钥，或面对使用另一个数据目录的服务器时，它会说明原因并请求所有者链接；代理标记无法使用本地登录。对于远程 URL（要求 HTTPS），先在主机上获取所有者链接，然后传入 `--owner-link` 或在提示处粘贴。TUI 只按源在 `~/.pi/p2-tui/config.json` 中保存自己的 cookie（0600，目录 0700；可用 `P2_TUI_CONFIG_DIR` 覆盖）。它从不保存已使用的邀请。`P2_TUI_OWNER_LINK` 是参数的可选替代。链接必须与所选源匹配，并且只把令牌放在片段中。过期/已撤销的凭据会在下次启动时再次提示。不再使用 basic-auth 标志、环境变量和保存的密码。如果活动的远程 TUI 被撤销，请重启它并用新链接登录。

### TUI 隔离

服务器用 esbuild 打包一个自包含的 ESM，包含 pi-tui、Chord 客户端、运行时及其选中的 `plugins/*/tui.ts` 分面，仅当它们的 TUI 依赖已被选中时才会包含（它们永远不会扩展后端选择）。启动器获取经过认证的 `/__p2_tui` manifest 和按哈希寻址的 bundle；它从不发现或导入访问者检出中的 TUI 分面。成功的插件重载会重建 bundle。哈希变化会启动新的 worker；只有在就绪之后，启动器才切换、恢复 UI 状态并终止旧的 worker。`/reload` 也会请求新的 worker。网络断开后会重连到同一服务器。

只有不受限制的启动器负责终端输入/尺寸变化、WebSocket、登录和本地 cookie 存储。普通 Worker 以 `execArgv: ["--permission"]`、`env: {}` 和 V8 资源限制运行。它受信任的 bootstrap 在从内存 data URL 导入 bundle **之前**丢弃 `fs.read`、`fs.write`、`worker`、`net`、`child`、`addon`、`wasi` 和 `inspector`。Worker 的 stdout/stderr 被捕获并丢弃。堆快照/对象查询、worker 的 environment-data/BroadcastChannel 访问、parentPort 暴露以及进程信号/报告控制也被禁用。整个 worker 的 fs/fs-promises 函数门面被封闭：继承的数字描述符不得读取 stdin 或绕过 stdout/stderr 捕获。权限丢弃仍然保护 JSON/require/文件模块加载。键绑定、主题和显示设置归访问者自己：启动器读取 pi 的 `~/.pi/agent/keybindings.json`、`settings.json` 和 `themes/*.json` 以及 `~/.pi/p2-tui/prefs.json`，校验白名单中的子集并作为数据发送给 worker（不含路径、环境变量或命令）；服务器的 `TuiPreferences`（`<P2_DATA_DIR>/tui.json`）只提供低于它们的默认值，绝不提供特权绑定。Worker 从不读取文件。剪贴板写入、打开 URL、下载、外部编辑器和 Ctrl+Z 都是在授权下由启动器执行的动作（访问者自己的按键，或启动器绘制的、显示确切数据的确认屏）；服务器代码无法自行选择访问者路径、读取剪贴板或打开浏览器。

所有 worker 输出都经过严格的 64 KiB/帧终端过滤器：可打印文本、CR/LF/tab、SGR、光标/擦除、光标可见性、同步输出、括号粘贴、pi-tui 的备用屏幕和滚动区域。OSC（包括剪贴板/标题/超链接）、DCS、APC/PM/SOS、kitty 图形、C1 控制符、未知模式和未完成的转义序列都会被剥离。Chord 帧通过启动器固定源的连接原样转发。

**已接受的风险：拒绝服务。** 恶意服务器代码可能使其 TUI 进程崩溃或耗尽资源。V8 限制约束的是堆，而不是每一个原生/ArrayBuffer 分配；启动器的看门狗每 100 ms 采样进程 RSS 和 ArrayBuffer，在 RSS 超过 512 MiB 或主线程 ArrayBuffer 超过 128 MiB 时终止 worker。RSS 覆盖所有线程；ArrayBuffer 统计是线程本地的。采样不是硬性的 OS 配额：快速分配/原生工作可能抢在它之前完成，内存耗尽可能影响宿主机。Node/运行时漏洞不在范围内；请保持 Node 已修补。没有 OS 沙箱。预期的权限边界拒绝机器读写、网络、子进程、继承的环境和终端转义；已连接的服务器对其自己的 worker 保留完整权限。

### 在 slayer 上的所有者测试

在 `/home/badlogic/pi/apps/p2` 中（不需要重启服务器）：

```sh
~/.local/bin/node26 --import ./src/source.ts src/hosts/tui.ts
# Loopback http://127.0.0.1:8788: local owner by the data directory's owner key, no prompt.

npm run owner-link -- https://p2.mariozechner.at
~/.local/bin/node26 --import ./src/source.ts src/hosts/tui.ts https://p2.mariozechner.at
# Paste the private printed link at the prompt. Ctrl+D exits.
```

不要发布所有者链接，也不要把它粘贴到日志中。有效的已保存远程 cookie 会在后续启动时跳过提示。

## 配置

可直接编辑 `<P2_DATA_DIR>/settings.json` 文件，也可在 Settings 窗口中编辑（侧边栏主题切换旁的齿轮，仅所有者可见），窗口会把每次改动立即写入文件。该窗口还包含 Providers、MCP servers、Environments、Ports、Devices、Discord、Voice 和 Logs。有效的改动能热重载而无需重启，进行中的请求保持其配置。在模型选择器中用 **Make default for new sessions** 设置默认模型和思考级别。`ownerName`（1 到 40 个字符，不含控制字符、`<` 或 `>`；默认 "Owner"）是你的消息此后携带的名字；已经写好的消息保留原名。`detail`（1 到 4，默认 2）决定 Web 聊天显示一轮对话的多少内容：1 只显示答案，思考、agent 的文本和它的工具调用每轮各占一个滚轮；2 文本也显示，思考与调用在它们之间的滚轮上；3 思考也显示（折叠），只有工具调用的连续段在滚轮上；4 完整显示思考，每个工具调用各占一行，没有滚轮。`telemetry`（布尔值，默认 `false`）记录 trace 和指标：服务器自身的、每个会话 worker 的以及所有者页面的，写入 `<P2_DATA_DIR>/telemetry.sqlite`（保留 7 天），可在 Traces 面板（Settings，或命令 "Show traces"）以及 agent 的 `telemetry__*` 代码模式工具中读取。它会在每个请求上消耗 CPU 和存储，因此除非设为 `true` 否则关闭；关闭时，Traces 面板和这些工具会提示 "telemetry is off (settings.json telemetry)"。与其他键不同，它在服务器启动时只读取一次：改动需要重启服务器。

**服务器名称。** 服务器默认使用设备名称（macOS 上为电脑名称，否则为主机名），每次启动时重新读取。Settings、General、**Server name** 可以给它一个自己的名称（单行，最多 63 个字符），保存在 `<P2_DATA_DIR>/identity.json`（`{ "name": "Studio" }`）；清空该字段会删除文件，重新使用设备名称。Radius 以此名称显示服务器：服务器在每次连接时发送一份，改名时立即发送。Radius 从不修改它。

### 位置

会话在某个位置工作：一台机器（本设备、SSH 环境或沙箱）及其上的一个文件夹。在 Web UI 中用一个选择器来选择它，入口包括新会话屏幕的文件夹、会话顶栏中的位置（会移动会话）以及项目的文件夹：顶部是机器，接着是所选机器最近使用的五个文件夹（会话的文件夹，含已归档的；点一个使用它，点它的箭头浏览它），然后是文件夹浏览器（点路径中的父级向上，点铅笔输入路径），底部是 **Use**。Back 在文件夹之间后退。把会话移出沙箱会先询问。

### 项目

项目是你定义的一组会话，带一个默认位置（机器和文件夹），其新会话在那里启动。项目仅限所有者，并存在于服务器上（在其 store 中；较旧的 `<P2_DATA_DIR>/projects.json` 会被导入一次，之后不再读取）。Web 侧边栏管理它们：

- **New project：**Projects 标题上的 **+**（也可用其 **⋯** 中的 **New project…**）：选择文件夹（本设备或某个环境上的），命名。
- **项目的命令：**其行的 **⋯**（悬停时显示），或在触摸屏上不移动长按：**Rename project…**、**Change default location…**、**Move project up/down**、**Archive project**（项目及其会话进入 Archive；在那里 **Restore project** 会同时恢复两者）、**Delete project…**（其会话保留，但不属于任何项目）。
- **顺序：**把项目的行拖到另一行之上或之下（或使用 Move project up/down）。在触摸屏上，长按会拾起一行，然后移动它；不移动长按会打开其命令。
- **归属：**会话属于你把它放入的项目，绝不按文件夹决定。新会话屏幕在位置上方显示项目：普通 New session 显示 **No project**，从某个组的 **+** 进入则显示该组的项目；点它可选择另一个项目（其默认位置会成为会话的位置）。之后可以用会话命令菜单中的 **Move to project…**，或把它的行拖到某个项目的组上（或拖到无项目的会话区）。副本（`/clone`、`/fork`）保留其来源的项目；`/cd` 和 `/move` 也保留。

项目为每台机器保留一个供 `/move` 使用的位置（见下文）：其默认位置是第一个；在某台机器上修改它会替换该机器的位置。TUI 的会话选择器按项目对会话分组：

- 搜索为空时，会话选择器是分组的：每个项目一行，其下是它的会话（最新的在前，子代理对话嵌套在线程排序中），然后是 **Other**，带 **+ New session** 和无项目的会话。已归档项目的会话显示在 Other 下，变暗，项目名放在括号中；项目恢复后会重新分组。分组列表始终显示每个会话（Tab 在那里不起作用）。搜索是平铺的：在分组列表中输入会搜索所有会话，Tab 可将其收窄到当前文件夹；归档会话和无项目的列表仍是平铺的，Tab 的作用域（当前文件夹或全部）与之前相同。
- 选择器打开时，项目的行会在后台检查每个位置（`pi   mac ✓   david-pi …`；本设备显示为服务器的主机名）：`…` 检查中，`✓` 可达，`?` 机器有应答但没有该文件夹，`✗` 机器不可达或没有配置该环境。在所选项目下，一行会为每个不可用的位置说明原因（`mac: no folder ~/projects/x · gpu: no such environment`）。Enter 在该项目的第一个可达位置启动会话；左/右可先选另一个位置。
- `/move <env>` 把当前查看的会话移动到其项目在另一个环境（`local` 或本设备的主机名）上的位置，需经过与 `/cd` 相同的确认。单独运行 `/move` 会打开项目所有位置的选择器，会话自己所在的位置标为 `•` 当前，其他位置在打开时检查（标记和原因与项目行相同）；光标从第一个其他可达位置开始。Enter 移动到 `✓` 位置（其他位置无法选择；当前位置只会关闭选择器），Escape 取消。当会话位于其项目位置在当台机器上的子文件夹中时，如果目标处有该子文件夹则保留（`.../pi/apps/p2` 到 `.../pi/apps/p2`），否则会进入目标位置本身并给出提示；这仅从路径判断，因此会话所在机器不可达时 `/move` 仍可用。

**Web 侧边栏**（所有者）由汇总（rollup）组成：每个汇总是一条把会话收集到一个分区的规则。首先是无标题的无项目会话；然后是 **Projects**，每个项目一组（其文件夹图标，沙箱带锁），按你的顺序排列；然后是 **Archive**，带其名称和计数（其列表中已归档的项目在前）。一个会话会出现在所有包含它的汇总和分组中，并且在你打开它的位置被选中。侧边栏显示当下重要的会话：置顶的、打开的、正在工作的、有未读回答或失败的，以及在汇总时间窗内活跃的（某个标题的 **⋯**：**Show sessions active within** 24 hours、默认 3 days、1 week 或 Forever；同一菜单可把汇总上移或下移；无项目的会话保持 3 days 并留在最前）。被它排除在第一分区之外的会话在其最后一行 **N older** 后面，点击可打开它们的列表。项目的组总会显示，因此新项目的 **+** 在那里；没有任何会话的汇总显示 **No activity**。

每个会话和子代理都是同一种条目：状态、名称、详情。运行时状态是 pi 的工作圆点（终端加载器，放慢速度），未读回答显示蓝点（名称也加粗），失败显示红点（其 worker、某个操作，或其主对话的最后一次运行；圆点的 tooltip 说明失败原因），空闲时没有圆点。会话的状态是其主对话的状态，需要你处理的内容优先：回答未读的会话即使其子代理仍在工作也显示蓝点；子代理的工作显示为年龄之前的 pi 圆点（多个同时运行时带计数）。名称在详情之前用 "…" 截断，详情是其最后一条消息距今多久。用鼠标时，悬停条目（或用键盘聚焦）会把它的唯一操作放在年龄之上：运行时是 **Cancel**（圆圈中的叉号），停止其运行（会话的 Cancel 也会停止其子代理，但不会停止代码模式的一次性 agent，那些由它们的脚本负责；被停止的运行之后排队的输入会作为草稿回到其作者的输入框）；空闲时是 **Archive**。在触摸屏上长按条目会打开其命令菜单，其中有 **Stop run** 和 **Archive subagent**（会话原本就有 **Archive session**）。读写访客可以取消运行并归档子代理。点击会话会打开其主对话；其子代理和一次性 agent 在下方，由名称后的箭头显示或隐藏（打开子代理会显示它们），已归档的子代理在它们自己的 **N archived** 行之后。它的 `/tree` 分支在树面板中，不在侧边栏。点击组的行会显示或隐藏其会话；折叠的组或汇总会统计它隐藏的正在工作、失败和未读的会话。顶栏的菜单按钮统计其他有失败或未读回答的会话。汇总的名称会在主区域打开其列表（`/list/<key>`），其后的箭头显示或隐藏它的会话；在汇总的列表中，组的名称会打开该组自己的列表。列表包含每个会话，时间窗之外的会话以次要颜色排在后面但仍可打开；对分组的汇总按组显示（每个项目，无论有无会话），并可在列表的会话内搜索；Archive 的列表搜索归档，并在你打开会话时恢复它。组的 **+**（在侧边栏行或列表中）会在其中启动一个会话，位于项目的默认位置，创建后加入该项目。命令菜单中的 **Open folder…** 列出会话工作的文件夹。会话行是链接，因此 Cmd/Ctrl 点击和鼠标中键会在另一个标签页打开会话。汇总的顺序、时间窗以及折叠的汇总和分组都存储在服务器上，在每台设备上一致。

**用代码创建的汇总。** 向 Familiar 要一个分区（"a section for sessions with answers I have not read"、"group my sessions by package"）：它会写一个遍历每个会话的短脚本，预览其返回值，并用它的 `sidebar_rollups` 工具保存。脚本能看到每个会话的标题、文件夹、时间、状态、项目和未读回答，并可以向搜索索引询问哪些会话的消息提到了某内容（"sessions where P2 came up in the last day"）。该分区显示在 Archive 之前，具有与内置汇总相同的时间窗、置顶会话、列表页和搜索。当脚本读取的内容变化时，汇总会自动刷新（按文件夹分组的汇总在会话改名时不会重跑），或在内容变化后按固定分钟间隔刷新，或只手动刷新；它的 **⋯** 会说明是哪种、上次检查时间以及上次运行失败的原因，不会自动刷新的那些还有 **Refresh now**。

`cacheWarming`（默认 `"idle"`，也可为 `"streaming"` 或 `"off"`）像 pi 那样保持提示缓存温暖：在对话最后一次请求的缓存条目过期之前（Anthropic 和 Radius 上的 Claude 为 5 分钟），p2 用只需一个 token 的回答重发该请求，只要这比重新写入缓存更便宜。`"streaming"` 在运行流式输出期间保温（最长一小时，例如长时间工具调用期间）；`"idle"` 还会在运行给出回答后为主对话保温最多 30 分钟。这些刷新计入对话的成本。`stream.cacheRetention: "long"` 改为写入 1 小时的缓存条目（输入价格为两倍）。

### 语音模式

语音模式让你免手操作地与 agent 对话：输入框中的麦克风按钮（仅所有者）把你的语音流式发送到语音服务，每个结束的话语成为一条消息，agent 的回答逐句朗读。在回答期间说话会打断它；说 "stop" 也会停止 agent。开启时，对话的提示要求简短的口头回答。只有当 `<P2_DATA_DIR>/voice.json` 指定了语音服务时才会出现该按钮：

```json
{ "url": "https://voice.mariozechner.at", "token": "<the service's VOICE_TOKEN>" }
```

p2 会监视该文件：写入、替换或删除它会让已打开的页面立即显示或隐藏按钮，每次变化都会重新获取服务的引擎和语音（令牌留在服务器上）。

语音服务是 `voice-server/`（Python，仅 CPU）。语音转文字：Silero VAD 和 Parakeet TDT 0.6B v3，会保留检测到的语音开始之前的 750 ms 音频（`VOICE_VAD_PREROLL_MS`），以免轻声的首个词丢失。语音合成：可选引擎，`GET /voices` 会连同其语音一起列出：Supertonic 3（默认；语音 F1-F5、M1-M5）、Kokoro 和 Kyutai Pocket TTS。语音 id 为 `<engine>-<voice>`，例如 `supertonic-F1` 或 `pocket-alba`。`/speak/stream` WebSocket 在生成 16 位 PCM 分块时即发送：Pocket TTS 流式发送约 80 ms 的分块（在 slayer 上首个音频约 50-80 ms 后出现），Supertonic 和 Kokoro 每句发送一个分块（约 0.2 s）。`POST /speak` 返回 WAV。`server.py` 的 docstring 规定了协议。在 slayer 上该服务从 `~/voice.mariozechner.at` 运行（`docker compose up -d`，令牌在 `.env` 中）；用 `docker build -t p2-voice apps/p2/voice-server` 重新构建。浏览器从不直接访问它：p2 为已登录的所有者代理 `/voice/listen`（WebSocket）和 `/voice/speak`。

## 测试

```sh
npm run check
npm test
```

文件补全测试需要先构建守护进程（`npm --prefix ../../packages/env run build:daemon`）。测试使用假提供商、临时数据/工作区和端口 0。浏览器测试使用 `CHROMIUM_BIN`；守护进程/SSH 测试在前置条件不可用时跳过。在 Android（Termux）上，浏览器测试会被跳过，除非设置 `P2_BROWSER_TESTS=1`：Chromium 的进程加上测试的 p2 服务器和 worker 会超过 Android 32 个子进程的上限，然后它的 phantom 进程杀手会杀掉进程，包括正在运行的 p2。`P2_BROWSER_TESTS=0` 也会在其他地方跳过它们。不需要真实的提供商登录或付费请求。
