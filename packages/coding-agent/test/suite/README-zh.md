# Coding agent 套件测试

使用 `test/suite/` 存放围绕 `AgentSession` 和 `AgentSessionRuntime` 的、基于新 harness 的测试套件。

规则：
- 使用 `test/suite/harness.ts`
- 使用 `packages/ai/src/providers/faux.ts` 中的 faux provider
- 不要使用真实提供商的 API、真实 API key、网络调用或付费 token
- 保持这些测试对 CI 安全且确定
- 除非缺少某项能力而不得不这样做，否则不要使用或扩展旧的 `test/test-harness.ts` 路径
