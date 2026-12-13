# `@earendil-works/pi-env`（`packages/env`）

为 `pi-durable` 提供**远程执行环境**：agent 的工具跑在另一台机器上（通常通过 SSH），而 Durable 的 worker、存储和凭据留在本地。

## 解决什么问题

Durable 的工具需要读写文件、执行命令，但机器可能不是本机：可能是 GPU 机器、容器或另一台开发机。直接把 SSH 细节写进工具层会让本地/远程语义分叉。`pi-env` 用一个远程守护进程统一两者：

- `daemon/`：一个小的 Rust 程序，部署到远端，通过 stdin/stdout 上的分帧协议通信（见 `docs/protocol.md`），在远端做文件操作和命令执行。
- `RemoteExecutionEnv`：实现 Durable 的 `ExecutionEnv`，通过 `Connection` 和 daemon 通信。结果与在远端本机跑 `NodeExecutionEnv` 一致，只有错误信息可能不同（见 `docs/semantics.md`）。

## 核心概念

- **连接即传输**：`Connection` 负责启动和对话 daemon；SSH、本地进程或测试替身都可以提供连接。
- **部署与校验**：`connectSsh(target)` 检测远端系统（Windows 上走 PowerShell），缺 daemon 时部署；daemon 以 SHA-256 命名，每次启动前校验。`sshConnection(target)` 是惰性版本：首次操作才检测/部署/连接，失败是那次操作的错误。
- **主机密钥**：`scanHostKey` + `acceptHostKey`，一次性的指纹确认。ssh 使用 `BatchMode`、严格 host key 校验、独立 known_hosts 与固定 alias，不做任何转发。
- **文件与命令**：读、写、列目录、执行命令；`env.listFiles(path, options, context)` 按 `fd --hidden --exclude .git` 的语义列树，支持 `maxEntries`/`maxBytes`/`timeoutMs` 和 `truncated`。
- **终端（PTY）**：`openTerminal(connection, options)` 在 daemon 里跑程序（默认登录 shell），支持输入、调整大小、退出码；`keep: { scope, tag }` 让程序在连接断开后继续运行（类似 `dtach`），可用 `listTerminals` / `attachTerminal` 重连并回放。
- **路径**：`remoteToolsDir`、`envPathsOn`、`pi-env paths` 给出各平台的 Tools/data/state 目录；`nodePlatform(info)` 把远端系统映射成 `process.platform`/`process.arch` 的写法。

## 主要入口

包只有一个入口 `@earendil-works/pi-env`：

```ts
const { connection } = await connectSsh(target);
const env = new RemoteExecutionEnv({ connection, id: "pi-env:gpu", cwd: "/home/me/project" });
```

- `LocalExecutionEnv`：本机版，`NodeExecutionEnv` 加上通过本机 daemon 的 `listFiles`。
- `localDaemon()`：本机 daemon 的命令，用于没有 SSH 的终端场景。

## 依赖与位置

- 依赖：`chord`（Context/遥测）、`durable`（`ExecutionEnv` 与工具语义）。
- 使用方：`apps/p2`、`apps/p4`（远程/本地终端、SSH、文件浏览等场景）；`packages/` 内没有包依赖它。
- 注意：源码 checkout 里没有预编译的 daemon，跑 p2 或文件补全测试前需要 `npm --prefix packages/env run build:daemon`（Cargo），改 `daemon/` 后要重建。
- 终端功能目前不支持 Windows。

## 什么时候用它

需要把 agent 的工具执行放到另一台机器，同时保持本地存储、凭据和恢复语义不变。

## 相关文档

- `packages/env/README.md`
- `packages/env/docs/protocol.md`、`semantics.md`、`paths.md`
