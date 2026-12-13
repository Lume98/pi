# MCP 客户端一致性

对 pi 的 MCP 客户端运行官方 [MCP 一致性套件](https://github.com/modelcontextprotocol/conformance)，并与已提交的基线比较结果。

```bash
npm run test:mcp-conformance
```

CI 在 `.github/workflows/ci.yml` 的 `mcp-conformance` 作业中运行它。首次运行需要网络访问，以通过 `npx` 获取固定版本的套件（`@modelcontextprotocol/conformance@0.2.0-alpha.11`）。安装脚本已禁用。需要 POSIX shell。

## 工作原理

对 pi 支持的每个协议版本（`2025-03-26`、`2025-06-18`、`2025-11-25` 经 `initialize`，以及无状态的 `2026-07-28`），`run.ts` 列出套件的客户端场景并逐个运行。套件会启动场景服务器，并对它运行 `client.ts`。

`client.ts` 使用 pi 为 `mcp.json` 中 HTTP 服务器运行的代码：`McpServerConnection` 连接并调用工具，`signInMcpServer` 运行 `/mcp` 启动的 OAuth 登录。模拟浏览器会抓取授权 URL，并把重定向投递给 pi 的 loopback 回调服务器。当服务器再次要求登录（例如为了更多 scope）时，模拟用户会再次登录，最多三次。

套件报告的每项检查都会与 `baseline.json` 比较。额外的 `pi-client` 检查记录 `client.ts` 是否完成了该场景。有些场景预期客户端放弃（`auth/scope-retry-limit`），因此它与其他场景一样被纳入基线。

以下情况运行失败：

- 基线中通过的检查失败或缺失，
- 基线未列为失败的检查失败，
- 基线中的某个场景没有运行。

开始通过的检查会被报告；更新基线以将它们锁定。

## 选项

```bash
node packages/coding-agent/test/mcp-conformance/run.ts --mode 2025-11-25 --scenario auth/scope-step-up --verbose
node packages/coding-agent/test/mcp-conformance/run.ts --update-baseline
```

- `--mode`、`--scenario`：运行子集（可重复）。
- `--verbose`：打印套件输出，包括每项检查和客户端日志。
- `--keep-results`：保留套件的 `checks.json` 和客户端输出。
- `--update-baseline`：把完整运行的结果写入 `baseline.json`。请审查差异；不要为了掩盖回归而重新生成。

## 已知失败

- `elicitation-sep1034-client-defaults`：pi 不支持 elicitation。
- `auth/basic-cimd`：pi 在 pi.dev 上使用自己的 Client ID Metadata Document，而不是套件的 `https://conformance-test.local/client-metadata.json`。
- `auth/scope-retry-limit`：`pi-client` 按设计失败；服务器从不接受被授予的 scope。
- `request-metadata` 和 `http-standard-headers`（2026-07-28）：pi 先发送 `initialize`，并与应答它的服务器停留在较早的修订版上，因此这些同时支持两者的服务器收不到无状态请求（`request-metadata`），且 `initialize` 请求没有 `Mcp-Method` 头（`http-standard-headers`）。
- `sep-2322-client-request-state`（2026-07-28）：场景通过 `elicitation/create` 请求输入，pi 不支持该能力，因此重试请求的检查失败。pi-mcp 的测试用 `roots/list` 覆盖了重试。
- `auth/resource-mismatch`、`auth/iss-supported-missing`、`auth/iss-wrong-issuer`、`auth/iss-unexpected`、`auth/iss-normalized`、`auth/metadata-issuer-mismatch`（2026-07-28）：`pi-client` 按设计失败；pi 拒绝登录，而这些场景检查的正是这一点。
- `auth/authorization-server-migration`（2026-07-28）：当受保护资源指定新的授权服务器时，pi 不会重新注册（SEP-2352）。
