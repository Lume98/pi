<p align="center">
  <a href="https://pi.dev">
    <img alt="Pi logo" src="https://pi.dev/logo-auto.svg" width="128">
  </a>
</p>
<p align="center">
  <a href="https://discord.com/invite/3cU7Bz4UPx"><img alt="Discord" src="https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white" /></a>
  <a href="https://www.npmjs.com/package/@earendil-works/pi-coding-agent"><img alt="npm" src="https://img.shields.io/npm/v/@earendil-works/pi-coding-agent?style=flat-square&logo=npm&logoColor=white" /></a>
</p>

> 新贡献者提交的 issue 和 PR 会被自动关闭。维护者每天会审查被关闭的提交。详见 [CONTRIBUTING.md](https://github.com/earendil-works/pi/blob/main/CONTRIBUTING.md)。

# Pi

Pi 是一个极简、可扩展的 agent harness，你可以把它改造成你自己的形态。

让 Pi 适配你的工作流，而不是反过来。你可以用[扩展](docs/extensions.md)、[技能](docs/skills.md)、[提示模板](docs/prompt-templates.md)和[主题](docs/themes.md)定制 Pi。把它们打包成 [Pi 包](docs/packages.md)，即可通过 npm 或 git 分享。

Pi 自带强大的默认配置，但不包含子代理（sub-agents）和计划模式（plan mode）这类功能。你可以直接让 Pi 构建你想要的功能，或者安装一个按你的方式实现它的包。

你可以[交互式](docs/usage.md)使用 Pi，在[打印模式或 JSON 模式](docs/cli.md)中自动化运行，通过 [RPC](docs/rpc.md) 控制它，或者用 [Pi TypeScript SDK](docs/sdk.md) 构建应用。真实案例见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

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

在 macOS 和 Linux 上，Nix 用户可用 `nix profile add github:earendil-works/pi/stable` 安装最新版本。更新与固定版本见[快速上手](docs/quickstart.md#1-install-pi)。

在你想让 Pi 工作的目录中启动它：

```bash
cd /path/to/project
pi
```

要使用内置的 AI 提供商，在 Pi 中运行 `/login` 以连接订阅或 API key。然后给 Pi 分配任务。

完整的安装和使用说明见[文档](docs/index.md)。

## 分享你的开源编码 agent 会话

如果你用 Pi 参与开源工作，请分享你的编码 agent 会话。

公开的开源会话数据能借助真实开发工作流帮助改进模型、提示、工具和评测。

完整说明见[这条 X 帖子](https://x.com/badlogicgames/status/2037811643774652911)。

要发布会话，请使用 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)，需要一个 Hugging Face 账号和 Hugging Face CLI。

- [演示视频](https://x.com/badlogicgames/status/2041151967695634619)：如何发布 Pi 会话
- 已发布的 Pi 开发会话：[Hugging Face 上的 `badlogicgames/pi-mono`](https://huggingface.co/datasets/badlogicgames/pi-mono)。

## 开发

克隆仓库、安装依赖，并从源码运行 Pi：

```bash
git clone https://github.com/earendil-works/pi
cd pi
npm install --ignore-scripts
./pi-test.sh
```

`pi-test.sh` 可从任意目录调用，并保留调用者的工作目录。

提交改动前，运行：

```bash
npm run check
./test.sh
```

在提交 issue 或 pull request 之前，请阅读 [CONTRIBUTING.md](https://github.com/earendil-works/pi/blob/main/CONTRIBUTING.md)。它定义了贡献门槛、issue 质量标准和必需的检查。仓库专属的实现、测试、依赖和发布规则见 [AGENTS.md](https://github.com/earendil-works/pi/blob/main/AGENTS.md)。

## 许可证

MIT

### Fork 与 Google AI Ultra 套餐登录

pi 的 Google AI Ultra 套餐登录使用一个 Google 仅为 pi 批准的 Google OAuth 客户端（即 [`packages/coding-agent/src/core/client-identity.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/client-identity.ts) 中的 `PI_GOOGLE_AI_ULTRA_CLIENT`）。基于 pi 包构建的 fork 和其他应用必须注册自己的 Google OAuth 客户端，并替换 pi 的客户端。`@earendil-works/pi-ai` 不附带该客户端；参见其 README 中的 [OAuth Providers](https://github.com/earendil-works/pi/blob/main/packages/ai/README.md#oauth-providers)。
