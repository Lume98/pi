<p align="center">
  <a href="https://pi.dev">
    <img alt="pi logo" src="https://pi.dev/logo-auto.svg" width="128">
  </a>
</p>
<p align="center">
  <a href="https://discord.com/invite/3cU7Bz4UPx"><img alt="Discord" src="https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white" /></a>
  <a href="https://www.npmjs.com/package/@earendil-works/pi-coding-agent"><img alt="npm" src="https://img.shields.io/npm/v/@earendil-works/pi-coding-agent?style=flat-square" /></a>
</p>

> 默认情况下，新贡献者提交的 issue 和 PR 会被自动关闭。维护者每天会审查被自动关闭的 issue。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

# Pi

Pi 是一个极简、可扩展的 agent harness，你可以把它改造成你自己的形态。

让 Pi 适配你的工作流，而不是反过来。你可以用[扩展](packages/coding-agent/docs/extensions.md)、[技能](packages/coding-agent/docs/skills.md)、[提示模板](packages/coding-agent/docs/prompt-templates.md)和[主题](packages/coding-agent/docs/themes.md)定制 Pi。把它们打包成 [Pi 包](packages/coding-agent/docs/packages.md)，即可通过 npm 或 git 分享。

Pi 自带强大的默认配置，但不包含子代理（sub-agents）和计划模式（plan mode）这类功能。你可以直接让 Pi 构建你想要的功能，或者安装一个按你的方式实现它的包。

你可以[交互式](packages/coding-agent/docs/usage.md)使用 Pi，在[打印模式或 JSON 模式](packages/coding-agent/docs/cli.md)中自动化运行，通过 [RPC](packages/coding-agent/docs/rpc.md) 控制它，或者用 [Pi TypeScript SDK](packages/coding-agent/docs/sdk.md) 构建应用。真实案例见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

## 快速开始

安装命令行界面：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

在 Windows 上：

```shell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装器会锁定所有依赖，并通过 `pi update` 更新 Pi。也可以直接用 npm 安装，但这种方式不会锁定传递依赖：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Pi 需要 Node.js 22.19 或更高版本。如有需要，macOS、Linux 和 Windows 安装器会自动安装它。通过 npm 正常安装 Pi 时不需要依赖的生命周期脚本。

在你想让 Pi 工作的目录中启动它：

```bash
cd /path/to/project
pi
```

要使用内置的 AI 提供商，在 Pi 中运行 `/login` 以连接订阅或 API key。然后给 Pi 分配任务。

完整的安装和使用说明见[文档](https://pi.dev/docs/latest)，演示见 [pi.dev](https://pi.dev)。

## 使用 Nix 运行

```bash
nix run github:earendil-works/pi/stable
```

`stable` 指向最新版本。用 `nix profile add github:earendil-works/pi/stable` 安装，用 `nix profile upgrade pi` 更新。想固定版本可使用发布标签，例如 `github:earendil-works/pi/v1.0.0`；想使用 `main` 上未发布的改动则用 `github:earendil-works/pi`。Nix 会从源码构建 Pi。

支持 Linux 和 macOS 上的 ARM64 与 x86-64。使用 `nix build .` 或 `nix run .` 构建或运行你的检出目录。

Nix 构建是离线的，因此内置的模型数据来自 `nix/model-catalog.json` 中固定的 pi.dev 模型目录修订版本。运行时，Pi 仍会像往常一样用 pi.dev 中更新的目录数据覆盖。当固定的版本与检出不再匹配时（例如新增了提供商或新的模型类型），`main` 上的 Nix 工作流会替换这个固定值。手动刷新：

```bash
npm run update:model-catalog-pin
```

## 包

本 monorepo 包含 Pi CLI 及其配套库。

| 包 | 描述 |
|---------|-------------|
| **[@earendil-works/chord](packages/chord)** | 跨进程的应用对象运行时：契约、文档、存储、链接、可热重载的插件、HTTP、workers、Web 与终端客户端 |
| **[@earendil-works/pi-telemetry](packages/telemetry)** | 与厂商无关的遥测契约、参考适配器、一致性测试和类型化 schema |
| **[@earendil-works/pi-ai](packages/ai)** | 统一的多提供商 LLM API（OpenAI、Anthropic、Google 等） |
| **[@earendil-works/pi-durable](packages/durable)** | 持久化的会话、任务和文档运行时 |
| **[@earendil-works/pi-agent-core](packages/agent)** | 支持工具调用和状态管理的 agent 运行时 |
| **[@earendil-works/pi-coding-agent](packages/coding-agent)** | 交互式编码 agent CLI |
| **[@earendil-works/pi-tui](packages/tui)** | 支持差异渲染的终端 UI 库 |

Slack/聊天自动化与工作流见 [earendil-works/pi-chat](https://github.com/earendil-works/pi-chat)。

## 权限与容器化

Pi 不包含用于限制文件系统、进程、网络或凭据访问的内置权限系统。默认情况下，它以启动它的用户和进程的权限运行。

如果需要更强的隔离边界，请将 Pi 容器化或沙箱化。[packages/coding-agent/docs/containerization.md](packages/coding-agent/docs/containerization.md) 介绍了三种模式：

- **Gondolin 扩展**：把 `pi` 和提供商认证保留在宿主机上，同时把内置工具和 `!` 命令路由到本地 Linux 微型虚拟机中运行。
- **纯 Docker**：在本地容器中运行整个 `pi` 进程，实现简单的隔离。
- **OpenShell**：在受策略控制的沙箱中运行整个 `pi` 进程。

## 参与贡献

贡献指南见 [CONTRIBUTING.md](CONTRIBUTING.md)，项目专属规则（人与 agent 都适用）见 [AGENTS.md](AGENTS.md)。Pi 的长期计划也可在 [RFCs](https://rfc.earendil.com/keyword/pi) 中找到。

## 开发

```bash
npm install --ignore-scripts  # Install all dependencies without running lifecycle scripts
npm run build         # Refresh model data, then build all packages
npm run build:offline # Rebuild using existing model data without network access
npm run check         # Lint, format, and type check
./test.sh            # Run tests (skips LLM-dependent tests without API keys)
./pi-test.sh         # Run pi from sources (can be run from any directory)
```

### 在 monorepo 之外使用本地包

把所有公开包构建成一套一致的本地产物：

```bash
npm run pack:packages -- --out .artifacts/pi-packages
```

这会在构建 `pi-ai` 前刷新模型数据。如果模型数据已就绪、想避免访问网络，请传入 `--offline-model-data`。

然后配置一个外部项目来使用某个包，并从同一套产物中解析它的所有 Pi 依赖。默认使用 npm：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-durable \
  --package @earendil-works/pi-agent-core
cd ../my-project
npm install --ignore-scripts
```

对于 pnpm 项目，把 `--consumer` 指向 workspace 根目录：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-agent-core \
  --package-manager pnpm
cd ../my-project
pnpm install --ignore-scripts
```

每个直接依赖重复一次 `--package`。该命令会用内容寻址的本地 `file:` 引用更新使用方的 `package.json`。对 npm，它把传递依赖的覆盖写入 `package.json`；对 pnpm，写入 `pnpm-workspace.yaml`。在安装或更新使用方期间，产物目录需保持可用。修改 Pi 源码后，重新执行这两条命令。

## 从发布源码构建独立二进制

GitHub 发布中包含一个带版本号的源码归档，由发布的 `SHA256SUMS` 文件覆盖校验。解压它，并运行官方独立二进制所用的同一构建脚本：

```bash
VERSION="<release-version>"
tar -xzf "pi-${VERSION}-source.tar.gz"
cd "pi-${VERSION}"
./scripts/build-binaries.sh --offline-model-data --platform linux-x64 --out "$PWD/out"
```

该归档包含发布时的模型数据和原生预构建产物。`--offline-model-data` 直接使用这些模型数据，不刷新提供商目录。脚本会安装依赖，并构建带有运行时资源的可执行文件；如果依赖已就绪，传入 `--skip-install`。

## 供应链加固

我们把 npm 依赖变更当作需要审查的代码变更。

- 直接外部依赖固定为精确版本。内部 workspace 包保持版本范围。
- `.npmrc` 设置 `save-exact=true` 和 `min-release-age=2`，避免在 npm 解析依赖时使用当天发布的版本。
- `package-lock.json` 是依赖的唯一事实来源。除非设置了 `PI_ALLOW_LOCKFILE_CHANGE=1`，否则 pre-commit 会阻止误提交 lockfile。
- `npm run check` 会校验直接依赖的版本固定、原生 TypeScript 导入兼容性，以及生成的 coding-agent 安装锁。
- pi.dev 安装器从 `packages/coding-agent/install-lock/` 安装（由根 lockfile 生成），以固定传递依赖。npm 包不固定传递依赖。
- 本地发布的冒烟测试和 npm 发布使用同一个 tarball 打包器；npm 发布的是已验证的 tarball，而不是重新打包 workspace 目录。
- 本地发布安装、文档中的 npm 安装以及 `pi update --self` 在支持时都使用 `--ignore-scripts`。
- CI 使用 `npm ci --ignore-scripts` 安装，并有一个定时 GitHub 工作流运行 `npm audit --omit=dev` 和 `npm audit signatures --omit=dev`。
- 安装锁的生成对依赖的生命周期脚本有显式白名单；新增带生命周期脚本的依赖在审查通过前会导致检查失败。

## 分享你的开源编码 agent 会话

如果你用 Pi 或其他编码 agent 参与开源工作，请分享你的会话。

公开的开源会话数据能帮助改进编码 agent，基于真实任务、工具使用、失败与修复，而不是玩具基准。

完整说明见[这条 X 帖子](https://x.com/badlogicgames/status/2037811643774652911)。

要发布会话，请使用 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)。安装说明见其 README.md。你只需要一个 Hugging Face 账号、Hugging Face CLI 和 `pi-share-hf`。

你也可以观看[这个视频](https://x.com/badlogicgames/status/2041151967695634619)，我在其中演示了如何发布自己的 `pi-mono` 会话。

我会定期在这里发布自己的 `pi-mono` 工作会话：

- [Hugging Face 上的 badlogicgames/pi-mono](https://huggingface.co/datasets/badlogicgames/pi-mono)

## 许可证

MIT

### Fork 与 Google AI Ultra 套餐登录

pi 的 Google AI Ultra 套餐登录使用一个 Google 仅为 pi 批准的 Google OAuth 客户端（即 [`packages/coding-agent/src/core/client-identity.ts`](packages/coding-agent/src/core/client-identity.ts) 中的 `PI_GOOGLE_AI_ULTRA_CLIENT`）。基于 pi 包构建的 fork 和其他应用必须注册自己的 Google OAuth 客户端，并替换 pi 的客户端。`@earendil-works/pi-ai` 不附带该客户端；参见 [`packages/ai/README.md`](packages/ai/README.md#oauth-providers) 中的 "OAuth Providers"。

<p align="center">
  <a href="https://pi.dev">pi.dev</a> domain graciously donated by
  <br /><br />
  <a href="https://exe.dev"><img src="packages/coding-agent/docs/images/exy.png" alt="Exy mascot" width="48" /><br />exe.dev</a>
</p>
