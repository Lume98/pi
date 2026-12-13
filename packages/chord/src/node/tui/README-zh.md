# tui（启动器）

终端客户端的可信侧（切片 11 §4，决策 "Slice 11, P8"；p2 的 `tui-client.ts`、`tui-sandbox.ts`、`tui-bootstrap.mjs`、`tui-filter.ts`）：`@earendil-works/chord/tui/launcher`。需要 Node 26.5.1 或更高版本（其沙箱就是在这个 Node 上验证的）；`requireSandboxNode` 会以清晰的错误拒绝更旧的版本。

```ts
const terminal = await startTerminal({
	url: "http://127.0.0.1:8788",
	credentials: { kind: "file", path: "~/.acme/owner-token" },   // or { kind: "token", token }, { kind: "pairing", label, save? }
	mode: "dark", colors: "truecolor",                              // the terminal's background and colours
	locales: ["de-DE"],                                             // the user's languages: the system locale by default
});
process.exitCode = await terminal.exited;
```

- **凭据**（`credentials.ts`）：启动器持有 token；配对会请求一个验证码，显示它，每 2 秒轮询一次直到所有者批准，并可保存 token（创建时权限 0600）。
- **沙箱**（`sandbox.ts`）：启动器二进制的一个 Node 子进程，分两层：
  - 操作系统层：到启动器的 stdin、stdout 和 stderr 管道（子进程没有任何描述符是终端）、空环境（但启动器有 `LD_LIBRARY_PATH` 时除外：它运行同一二进制需要它）、一个只放 bootstrap 的私有目录；`--permission` 只允许读取 bootstrap 的文件（没有其他文件、没有网络、子进程、worker、附加组件、inspector 或 WASI）、`--no-experimental-sqlite`（SQLite 会打开绕过权限模型的文件）、96 MiB 堆。bootstrap 是一个文件，而不是 `-e`，后者会把每个内建模块放到 `globalThis` 上；
  - JavaScript 层，第二层：只有 bootstrap 会求值下载的代码（base bundle，最多 8 MiB，一个 CommonJS 脚本；插件的已注册脚本通过桥的 `evaluate`），用 `vm.Script`（选项为无原型、无动态 import 回调：`import()` 会抛出）和一个 `require`（以及 `process.getBuiltinModule`），只回应一份在内存中计算的内建模块短名单（`SANDBOX_BUILTINS`，在一个无原型的对象中查找）；`process` 是一个只带 `SANDBOX_PROCESS` 的冻结普通对象；bootstrap 为自己用到的东西保留自己的引用，而 Node 的 `process` 把其监听器调用作为自有属性（修改共享的 `EventEmitter.prototype` 捕获不到任何东西：Opus E2）；Node 的 `process` 的每个原型，包括 `Object.prototype`，都不接受新属性并保有自己的属性（为 Node 在其 process 上读取的属性设置 getter，例如 `noDeprecation`，会拿到真正的那个：Opus E7）；
  - 双向消息以带长度前缀的二进制帧传输（`pipe.ts`：JSON 头部，正文是文本或字节），每条最多 17 MiB；启动器检查每条消息，并结束发送格式错误消息或不读取的沙箱；
  - 已知缺口，除非另有说明，每个都需要先攻破 JavaScript 层：子进程可以向用户的进程发信号（Node 对信号没有权限；启动器忽略 SIGUSR1，它会打开其 inspector：Opus E8）、读取机器详情（`os`），以及探知任意路径是否存在（`require.resolve` 对存在的文件以某种方式失败，对不存在的以另一种方式失败：Opus E13，一个 Node 缺口）；其堆之外的内存没有限制（只有子进程会死）。
- **启动器**（`launcher.ts`）：用 token 下载 `/_chord/tui/start`、base bundle 和合并后的文件（每个正文最多读取 8 MiB，不再多）；给沙箱输入（TTY 上的 raw 模式）并处理缩放；通过输出过滤器写它的帧；打开并把它的 link socket 中继到 `/chord`（token 在升级请求的头部；同时最多四个）；只回应它对终端文件的 fetch（`terminalFile`：先解析路径，然后取服务器来源的 `/_chord/tui/<file>` 或 `/_chord/tui/plugin/<file>`）；只在服务器的 base bundle 与正在运行的不同时才启动新沙箱；通过过滤器打印服务器的文本（配对码，必须是普通验证码）；结束时重置终端的模式（sync、鼠标、focus、paste、光标、备用屏幕、颜色、滚动区域、自动换行），即使其进程没有该结束而退出也如此；同时最多回应沙箱的八个请求（更多请求立即被拒绝）；运行期间忽略 SIGUSR1（信号不会打开 inspector）。沙箱发送的任何东西都不会结束启动器：在尚未打开的 socket 上发送会被丢弃，有 16 MiB 待发的 socket 会被关闭，它处理失败的消息会结束客户端。
- **输出过滤器**（`filter.ts`）：文本和绘图序列通过（光标移动、擦除、SGR 颜色、备用屏幕、括号粘贴、sync、鼠标上报）；OSC（其中包括剪贴板）、DCS 和其他控制字符串、其他模式和 ESC 序列被丢弃；未终止的序列随其帧结束；超过 64 KiB 的帧被丢弃（沙箱把大写入拆成序列之间的多个帧：`src/tui/frames.ts`）。
- **操作**（`actions.ts`），每一个都在启动器的提示上确认（底部几行，重置所有属性后黑底白字，无论沙箱留下了什么；`y`）：一次一个（第二个请求立即被拒绝）；从请求到操作结束，沙箱的帧被暂存（最多 1 MiB）；提示打开时，按键发给它，其前 300 ms 内的按键被忽略（那是打给沙箱的）；沙箱开始的同步更新被关闭，提示最后绘制（缩放后再次如此）；其行换行到终端宽度，从不截断（高于终端的提示会被拒绝）。之后写入暂存的帧，并要求沙箱重绘。`copy` 显示文本（五行，然后是还有多少字符），拒绝控制字符和双向字符（换行和制表符除外），然后启动器写 OSC 52。`open` 接受不带用户信息的 http 和 https URL，先给出主机名，并用 `open`、`xdg-open` 或 `rundll32 url.dll,FileProtocolHandler` 打开（与 coding agent 相同），绝不通过 shell。`attach` 拒绝带控制、格式或异常空白字符的路径（在 Windows 上还拒绝 UNC、设备和 `//host` 路径以及保留设备名），按其文本显示解析后的路径（先是名称，然后是所在目录），不查看机器；在确认之后解析其链接，若它们指向别处则再次询问，然后不阻塞地打开它（不对 FIFO 等待），并且只在它是所确认的文件（显示上次提示时的设备和 inode：期间没有父目录被换成链接）且是大小不超过 16 MiB 的普通文件时读取它，大小按其打开句柄的大小；其他情况一律拒绝。提示打开期间，Ctrl-C 结束客户端。
- **退路：** 一秒内三次 Ctrl-C 总是结束客户端（退出码 130，终端重置），无论沙箱做什么；每次仍会到达沙箱，因此自行处理 Ctrl-C 的应用行为不变。

测试：`test/node/tui/`（启动器和沙箱的测试在 `CHORD_TUI_NODE` 或 `node26` 下运行；没有则跳过）。
