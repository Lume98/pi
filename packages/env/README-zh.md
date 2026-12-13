# @earendil-works/pi-env

[Pi Durable](../durable) 的远程执行环境：agent 的工具在另一台机器上运行，通常通过 SSH，而 Durable 的 worker、其存储和凭据留在本地。

- `pi-env`（`daemon/`）：一个运行在远程机器上的小型 Rust 程序。它在 stdin 和 stdout 上说一种带帧的协议（[docs/protocol.md](docs/protocol.md)），并在那里执行文件操作和命令。
- `RemoteExecutionEnv`：一个 Durable `ExecutionEnv`，通过 `Connection` 与 daemon 通信。它的结果与在远程机器上运行的 `NodeExecutionEnv` 一致；只有错误消息可能不同（[docs/semantics.md](docs/semantics.md)）。

```ts
import { acceptHostKey, connectSsh, RemoteExecutionEnv, scanHostKey, sshConnection } from "@earendil-works/pi-env";

const target = { host: "gpu-box", knownHostsFile: "/data/ssh/known_hosts", hostKeyAlias: "pi-env-gpu" };
// Once: show the host's key fingerprint to the owner, who compares it out of band and accepts it.
const { lines, fingerprints } = await scanHostKey(target);
await acceptHostKey(target, lines);

// Detects the remote system, deploys the daemon if missing (named by its SHA-256 and verified before every start),
// and returns a connection that starts it over ssh.
const { connection } = await connectSsh(target);
const env = new RemoteExecutionEnv({ connection, id: "pi-env:gpu", cwd: "/home/me/project" });

// Or lazily: nothing happens until the first operation, which detects, deploys and connects. A failure (no network,
// untrusted host key) is that operation's error, and the next operation tries again.
const lazy = sshConnection(target);
const lazyEnv = new RemoteExecutionEnv({ connection: lazy.connection, id: "pi-env:gpu", cwd: "/home/me/project" });
```

该包在 `bin/` 中为每个受支持的远程系统附带 daemon。`ssh` 以 `BatchMode` 运行，针对应用自己的 known-hosts 文件在固定别名下做严格的主机密钥检查，不做任何转发，不使用共享连接（但应用自己的 master、`controlPath` 可以）或已配置的命令，也不转发本地 locale。在 Windows 上，探测和部署通过 PowerShell 进行，daemon 通过服务器的默认 shell（cmd.exe 或 PowerShell）启动。

`env.listFiles(path, options, context)` 列出 daemon 中某个目录以下的树，如同 `fd --hidden --exclude .git` 在不跟随符号链接时的行为：文件、目录和链接作为相对的 `/` 路径，跳过工作树内被 git 忽略的内容，受 `maxEntries`、`maxBytes` 和 `timeoutMs` 约束并带 `truncated` 标志，通过中止 context 停止。它是 Durable 可选的 `ExecutionEnv.listFiles`。早于它的 daemon 报告 `not_supported`（`hello.features` 缺少 `listFiles`），调用方回退到自己的遍历。对于本地会话，`LocalExecutionEnv` 是 `NodeExecutionEnv` 加上通过同一台机器上的 daemon 提供的 `listFiles`：

```ts
const local = new Connection({ command: [localDaemon()] }); // owned by the caller; close() it at shutdown
const env = new LocalExecutionEnv({ cwd: "/home/me/project", connection: local });
const listing = await env.listFiles(".", { exclude: ["node_modules"] }, context);
// { ok: true, value: { entries: [{ path: "src", kind: "directory" }, { path: "src/a.ts", kind: "file" }], truncated } }
```

部署的 daemon 放到远程系统的 Tools 文件夹，即其系统存放此类文件的位置（[docs/paths.md](docs/paths.md)）：macOS 上是 `~/Library/Application Support/Pi/Tools`，Linux 和 Android 上是 `~/.local/share/pi/tools`（pi-env 不遵循任何 `XDG_*` 变量），Windows 上是 `%LOCALAPPDATA%\Pi\Tools`。`remoteToolsDir(remote)` 为探测到的系统命名它；`envPathsOn(platform, env, home)` 给出 pi-env 在任意平台上的文件夹（data、state、Tools），`pi-env paths` 在一台机器上打印它们。

`nodePlatform(await connection.info())` 以 Node 的名称（`win32`、`darwin`、`x64`、`arm64`）给出远程系统，正如 `process.platform` 和 `process.arch` 的拼写。

`openTerminal(connection, options)` 在 daemon 的伪终端中运行一个程序，默认是用户的登录 shell：原始输出、输入、缩放及其退出码，用于交互式终端。`localDaemon()` 是这台机器上的 daemon，用于没有 SSH 的终端（`new Connection({ command: [localDaemon()] })`）。Windows 上尚不支持终端。

带 `keep: { scope, tag? }` 时，程序比连接活得更久，如同 `dtach` 下：机器上的一个持有进程保留它及其输出的最后 4 MiB。`listTerminals(connection, scope)` 列出一个作用域中保留的终端，`attachTerminal(connection, { scope, id, from, onData })` 重新附加并从某个偏移重放输出（`onData` 得到每个块的偏移），`terminal.detach()` 结束一次附加，`closeTerminal`（或 `terminal.close()`）杀死该程序。早于它的 daemon，或在 Windows 上，报告 `not_supported`（`hello.features` 缺少 `keptPty`）。

```ts
const terminal = await openTerminal(connection, { cwd, cols: 80, rows: 24, keep: { scope: "p4" }, onData });
// Later, from another connection:
const [kept] = await listTerminals(connection, "p4");
const again = await attachTerminal(connection, { scope: "p4", id: kept.id, from: seen, onData });
```

`openProcess(connection, options)` 用普通管道运行程序，适用于在 stdin 和 stdout 上说协议的程序，例如 MCP 服务器：`write()` 和 `closeStdin()` 用于其输入，原始 stdout 和 stderr 字节通过 `onStdout` 和 `onStderr`，`close()` 杀死其进程组，`exited` 给出其退出码。程序退出时，它在进程组中启动的东西也会被杀掉，因此像 `npx` 这样的包装器不会留下任何运行中的东西。与终端不同，不回显、不转换、不合并；它在每个受支持的系统上都能工作。早于它的 daemon 以 `not_supported` 让打开失败。`argv` 的运行方式与 `exec` 的 argv 命令相同：在 Windows 上，像 `npx.cmd` 这样的批处理文件会被拒绝，正如 Node 在没有 shell 时拒绝它们，所以调用方通过 `cmd.exe` 启动它们。

```ts
const server = await openProcess(connection, {
	cwd: "/home/me/project",
	argv: ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."],
	onStdout: (bytes) => parser.push(bytes),
});
server.write(`${JSON.stringify(initialize)}\n`);
```

一个 `Connection` 用命令启动其 daemon（`command`，会追加 `serve --token <hex>`），或以其他方式打开到某个 daemon 的字节流（`transport`）：一个接收 token 并解析为 `{ write, close }` 的函数，通过传入的事件报告 daemon 的字节、诊断文本和流的结束。该流就是 daemon 的 stdout：它的同步行 `PI-ENV <token>\n`，然后是帧，以任意方式分块；关闭它会结束 daemon 为它启动的一切，正如 stdin EOF 一样；返回 promise 的 `close` 告知流何时消失。两者都得到一个在连接关闭时中止的信号，因此进行中的启动（一次探测、一次上传）会停止；而 `await connection.close()` 在连接启动的一切都不再残留后 resolve。分帧、keepalive 和断连处理对两者相同。p2 用它连接运行 `pi-env agent` 的机器，通过一个中继通道到达：

```ts
const connection = new Connection({
	transport: async (token, events) => {
		const socket = await openChannel(); // anything carrying bytes both ways
		socket.send(JSON.stringify({ type: "pi-env", token }));
		socket.on("message", (bytes) => events.data(bytes));
		socket.on("close", () => events.end("channel closed"));
		return { write: (bytes) => socket.send(bytes), close: () => socket.close() };
	},
});
```

支持的远程系统：Linux、macOS、Android（Termux）和 Windows，x86-64 和 arm64。在 Windows 上，字符串命令通过 Git Bash 运行，如同 `NodeExecutionEnv` 在那里运行它们；argv 命令直接运行。

## 开发

`npm run build:daemon` 用 Cargo 构建 daemon。在从源码检出运行应用之前先构建它：`bin/` 只在发布的包里存放已发布的 daemon，所以 `localDaemon()` 回退到 `daemon/target` 中最新的构建（p2 的 `@` 文件补全需要它）。测试通过管道与 `daemon/target/debug/pi-env` 通信，或与 `PI_ENV_DAEMON` 命名的二进制通信（CI 以这种方式测试发布构建）。它们针对 `RemoteExecutionEnv` 运行 Durable 的环境一致性套件，并在同一台机器上把随机操作序列和 Durable 的工具与 `NodeExecutionEnv` 比较。设置 `PI_ENV_SSH_HOST` 时，`test/ssh-external.test.ts` 通过真实的 SSH 服务器运行该套件。
