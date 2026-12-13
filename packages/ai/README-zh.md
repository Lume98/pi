# @earendil-works/pi-ai

统一的 LLM API，提供提供商集合、自动认证解析、token 与成本跟踪，以及简单的上下文持久化和在会话中途交接给其他模型的能力。

**注意**：聊天目录只包含支持工具调用（函数调用）的模型，因为这对 agent 工作流不可或缺。图像和分类器目录使用各自操作对应的能力。

## 目录

- [支持的提供商](#supported-providers)
- [安装](#installation)
- [快速开始](#quick-start)
- [提供商与模型](#providers-and-models)
  - [提供商工厂](#provider-factories)
  - [全部内置提供商](#all-built-in-providers)
  - [查询模型](#querying-models)
  - [静态目录读取](#static-catalog-reads)
  - [动态提供商](#dynamic-providers)
- [认证](#auth)
  - [认证如何解析](#how-auth-resolves)
  - [转换请求头](#transforming-request-headers)
  - [客户端标识](#client-identity)
  - [凭据存储](#credential-store)
  - [环境变量](#environment-variables)
- [工具](#tools)
  - [定义工具](#defining-tools)
  - [处理工具调用](#handling-tool-calls)
  - [用部分 JSON 流式传输工具调用](#streaming-tool-calls-with-partial-json)
  - [校验工具参数](#validating-tool-arguments)
  - [完整事件参考](#complete-event-reference)
- [图像输入](#image-input)
- [图像生成](#image-generation)
- [分类](#classification)
- [思考/推理](#thinkingreasoning)
  - [统一接口](#unified-interface-streamsimplecompletesimple)
  - [提供商特有选项](#provider-specific-options-streamcomplete)
  - [流式传输思考内容](#streaming-thinking-content)
- [停止原因](#stop-reasons)
- [遥测](#telemetry)
- [错误处理](#error-handling)
  - [中止请求](#aborting-requests)
  - [中止后继续](#continuing-after-abort)
  - [调试提供商负载](#debugging-provider-payloads)
  - [观察提供商流事件](#observing-provider-stream-events)
- [自定义提供商](#custom-providers)
  - [createProvider()](#createprovider)
  - [直接调用 API 实现](#calling-api-implementations-directly)
  - [OpenAI 兼容性设置](#openai-compatibility-settings)
- [测试用的 Faux 提供商](#faux-provider-for-tests)
- [跨提供商交接](#cross-provider-handoffs)
- [系统消息](#system-messages)
- [上下文序列化](#context-serialization)
- [浏览器用法](#browser-usage)
- [打包与 Tree Shaking](#bundling-and-tree-shaking)
- [OAuth 提供商](#oauth-providers)
  - [Vertex AI](#vertex-ai)
  - [CLI 登录](#cli-login)
  - [程序化 OAuth](#programmatic-oauth)
- [从旧的全局 API 迁移](#migrating-from-the-old-global-api)
- [开发](#development)
- [许可证](#license)

## 支持的提供商

- **OpenAI**（包括 Decisions 分类器 API）
- **Ant Ling**
- **Azure OpenAI (Responses)**
- **OpenAI Codex**（ChatGPT Plus/Pro 订阅，需要 OAuth，见下文）
- **Radius**（API key 或 OAuth，网关目录会动态刷新）
- **TypeSafe**（System One 分类器 API）
- **DeepSeek**
- **NVIDIA NIM**
- **Anthropic**
- **Google**
- **Vertex AI**（通过 Vertex AI 使用 Gemini）
- **Mistral**
- **Groq**
- **Cerebras**
- **Cloudflare AI Gateway**
- **Cloudflare Workers AI**
- **xAI**
- **OpenRouter**
- **Vercel AI Gateway**
- **ZAI Coding Plan (Global)**（另有独立的中国区提供商）
- **MiniMax**（另有独立的中国区提供商）
- **Together AI**
- **Baseten**
- **Hugging Face**
- **Moonshot AI**（另有独立的中国区提供商）
- **GitHub Copilot**（需要 OAuth，见下文）
- **Amazon Bedrock**
- **OpenCode Zen**
- **OpenCode Go**
- **Fireworks**（使用 OpenAI 与 Anthropic 兼容的 API）
- **Kimi For Coding**（Moonshot AI 订阅端点，使用 Anthropic 兼容 API）
- **Meta**（Model API，使用 OpenAI Responses 兼容 API）
- **Qwen Token Plan**（分 Team 与 Individual 提供商，各自另有中国区提供商）
- **Xiaomi MiMo**（默认使用 API 计费端点，`cn`/`ams`/`sgp` 区域另有独立的 Token Plan 提供商）
- **任意 OpenAI 兼容 API**：Ollama、vLLM、LM Studio 等。

## 安装

```bash
npm install @earendil-works/pi-ai
```

工具参数是 JSON Schema。示例用 `@earendil-works/pi-schema` 构建它们，这个库同时为参数提供类型（`npm install @earendil-works/pi-schema`）；TypeBox schema 和普通 JSON Schema 对象同样可用。

## 快速开始

你构建一个由提供商组成的 `Models` 集合，并通过它流式调用。最快的起步方式是注册所有内置提供商；在意产物体积的应用则改为注册单个提供商（见[提供商工厂](#provider-factories)和[打包与 Tree Shaking](#bundling-and-tree-shaking)）。

```typescript
import { type Context, type Tool } from '@earendil-works/pi-ai';
import { builtinModels } from '@earendil-works/pi-ai/providers/all';
import { obj, opt, str } from '@earendil-works/pi-schema';

// A Models collection with every built-in provider registered
const models = builtinModels();

// Sync lookup against the collection
const model = models.getModel('openai', 'gpt-4o-mini')!;

// Define tools with JSON Schema; pi-schema's builders also type the arguments
const tools: Tool[] = [{
  name: 'get_time',
  description: 'Get the current time',
  parameters: obj({
    timezone: opt(str({ description: 'Optional timezone (e.g., America/New_York)' }))
  })
}];

// Build a conversation context (easily serializable and transferable between models)
const context: Context = {
  systemPrompt: 'You are a helpful assistant.',
  messages: [{ role: 'user', content: 'What time is it?', timestamp: Date.now() }],
  tools
};

// Option 1: Streaming with all event types.
// Auth resolves through the provider (OPENAI_API_KEY from the environment here).
const s = models.stream(model, context);

for await (const event of s) {
  switch (event.type) {
    case 'start':
      console.log(`Starting with ${event.partial.model}`);
      break;
    case 'text_start':
      console.log('\n[Text started]');
      break;
    case 'text_delta':
      process.stdout.write(event.delta);
      break;
    case 'text_end':
      console.log('\n[Text ended]');
      break;
    case 'thinking_start':
      console.log('[Model is thinking...]');
      break;
    case 'thinking_delta':
      process.stdout.write(event.delta);
      break;
    case 'thinking_end':
      console.log('[Thinking complete]');
      break;
    case 'toolcall_start':
      console.log(`\n[Tool call started: index ${event.contentIndex}]`);
      break;
    case 'toolcall_delta':
      // Partial tool arguments are being streamed
      const partialCall = event.partial.content[event.contentIndex];
      if (partialCall.type === 'toolCall') {
        console.log(`[Streaming args for ${partialCall.name}]`);
      }
      break;
    case 'toolcall_end':
      console.log(`\nTool called: ${event.toolCall.name}`);
      console.log(`Arguments: ${JSON.stringify(event.toolCall.arguments)}`);
      break;
    case 'done':
      console.log(`\nFinished: ${event.reason}`);
      break;
    case 'error':
      console.error(`Error: ${event.error.errorMessage}`);
      break;
  }
}

// Get the final message after streaming, add it to the context
const finalMessage = await s.result();
context.messages.push(finalMessage);

// Handle tool calls if any
const toolCalls = finalMessage.content.filter(b => b.type === 'toolCall');
for (const call of toolCalls) {
  const result = call.name === 'get_time'
    ? new Date().toLocaleString('en-US', {
        timeZone: call.arguments.timezone || 'UTC',
        dateStyle: 'full',
        timeStyle: 'long'
      })
    : 'Unknown tool';

  // Add tool result to context (supports text and images)
  context.messages.push({
    role: 'toolResult',
    toolCallId: call.id,
    toolName: call.name,
    content: [{ type: 'text', text: result }],
    isError: false,
    timestamp: Date.now()
  });
}

// Continue if there were tool calls
if (toolCalls.length > 0) {
  const continuation = await models.complete(model, context);
  context.messages.push(continuation);
  console.log('After tool execution:', continuation.content);
}

console.log(`Total tokens: ${finalMessage.usage.input} in, ${finalMessage.usage.output} out`);
console.log(`Cost: $${finalMessage.usage.cost.total.toFixed(4)}`);

// Option 2: Get complete response without streaming
const response = await models.complete(model, context);

for (const block of response.content) {
  if (block.type === 'text') {
    console.log(block.text);
  } else if (block.type === 'toolCall') {
    console.log(`Tool: ${block.name}(${JSON.stringify(block.arguments)})`);
  }
}
```

`usage.cost.totalFromProvider` 为 `true` 时，`usage.cost.total` 是提供商报告的账单成本；为 `false` 时，它由模型目录费率估算得出。缺少该值（例如在该字段存在之前记录的会话）同样表示 `false`。

本 README 其余部分的代码片段都假设存在一个按上述方式配置的 `models` 集合（已注册相关提供商）。

`usage.cost.total` 是当前可得的最佳总成本。对于 OpenRouter 聊天响应，它使用 OpenRouter 报告的成本，既包含 OpenRouter 的收费，也包含 BYOK 请求的上游推理成本。当提供商的计费信息不可用或无效时，回退到模型目录费率。`input`、`output`、`cacheRead` 和 `cacheWrite` 成本分量仍是目录估算值，相加可能不等于提供商报告的总计。

## 提供商与模型

**提供商**是运行时单元：它拥有自己的模型目录、认证（API key 解析、OAuth 流程）和流式行为。`Models` 集合持有提供商，并把每个请求路由到拥有该模型的提供商。

提供商内部共享 **API 实现**（即线上协议）：Anthropic 模型使用 `anthropic-messages`，OpenAI 使用 `openai-responses`，而 xAI、Groq、Cerebras、OpenRouter 以及大多数其他提供商共享 `openai-completions`。混合 API 的提供商（GitHub Copilot、OpenCode Zen）按模型分派。

### 提供商工厂

对于只需要特定提供商的应用，每个内置提供商都有一个工厂，各自是一个子路径导入，只拉取该提供商的目录：

```typescript
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';
import { openaiProvider } from '@earendil-works/pi-ai/providers/openai';
import { openrouterProvider } from '@earendil-works/pi-ai/providers/openrouter';
import { amazonBedrockProvider } from '@earendil-works/pi-ai/providers/amazon-bedrock';
// ...one module per provider in the Supported Providers list

const models = createModels();
models.setProvider(anthropicProvider());
models.setProvider(openrouterProvider());
```

提供商工厂会导入自己的模型目录和一个惰性 API 包装器。它们不导入其他提供商。配合打包器的代码分割，SDK 实现（`@anthropic-ai/sdk`、`openai`、`@google/genai` 等）会留在惰性 chunk 中，在首次请求该 API 的模型时才加载。

### 全部内置提供商

对于想要全部内容的应用（如快速开始）：

```typescript
import { builtinModels } from '@earendil-works/pi-ai/providers/all';

const models = builtinModels(); // a Models collection with every built-in provider registered
```

这会导入所有目录和每个内置提供商工厂。它是重量级的显式入口。`builtinModels()` 接受与 `createModels()` 相同的选项（`credentials`、`authContext`）；`builtinProviders()` 返回提供商数组，如果你想把它们注册到自己的集合上。

### 查询模型

读取是同步的，返回最近已知的列表：

```typescript
const providers = models.getProviders();           // registered Provider objects
const provider = models.getProvider('anthropic');  // one provider

const all = models.getModels();                    // every chat model across providers
const anthropicModels = models.getModels('anthropic');
const model = models.getModel('anthropic', 'claude-sonnet-4-5');

for (const m of anthropicModels) {
  console.log(`${m.id}: ${m.name}`);
  console.log(`  API: ${m.api}`);
  console.log(`  Context: ${m.contextWindow} tokens`);
  console.log(`  Vision: ${m.input.includes('image')}`);
  console.log(`  Reasoning: ${m.reasoning}`);
}
```

不带限定词的读取 `getModels()`/`getModel()`/`getAvailable()` 返回可用于 `stream()` 的聊天模型（`Model<Api>`）。`*OfType` 系列读取返回单一模型类型，而 `getAllModels()`/`getAllAvailable()` 以 `AnyModel` 返回所有类型：

```typescript
const images = models.getModelsOfType('image', 'openrouter');           // ImageModel[]
const flux = models.getModelOfType('image', 'openrouter', 'black-forest-labs/flux.2-pro');
const jev = models.getModelOfType('classifier', 'typesafe', 'jev-latest');
const availableImages = await models.getAvailableOfType('image');
const everything = models.getAllModels();                               // AnyModel[]
```

模型的 `type` 决定哪种操作可以接受它：聊天模型用于流式调用，`type: "image"` 的模型生成图像，`type: "classifier"` 的模型对结构化状态分类。`type` 在聊天模型上可省略，因此没有 `type` 的模型就是聊天模型。不要直接比较 `type`；用 `isModelType()` 收窄混合列表，或用 `getModelType()` 读取有效类型：

```typescript
import { isModelType } from '@earendil-works/pi-ai';

for (const model of models.getAllModels()) {
  if (isModelType(model, 'image')) {
    // model: ImageModel<ImageApi>
  }
}
```

ID 在每个提供商和每种类型内唯一；同一个上游模型可能因不同操作而有独立条目。在提供商上，`getModels()` 返回聊天模型，可选的 `getAllModels()` 返回所有类型；只有聊天模型的提供商可以省略它。

动态列出的聊天模型类型为 `Model<Api>`。需要 API 特有的选项类型时，用 `hasApi()` 守卫收窄：

```typescript
import { hasApi } from '@earendil-works/pi-ai';

const m = models.getModel('anthropic', 'claude-sonnet-4-5');
if (m && hasApi(m, 'anthropic-messages')) {
  // m: Model<'anthropic-messages'> — stream options fully typed
  models.stream(m, context, { thinkingEnabled: true, thinkingBudgetTokens: 2048 });
}
```

### 静态目录读取

适合希望直接拿到生成的内置目录、并具有完整字面量类型（提供商和模型 ID 可自动补全）的工具，且不依赖任何集合：

```typescript
import {
  getAllBuiltinModels,
  getBuiltinClassifierModel,
  getBuiltinClassifierModels,
  getBuiltinImageModel,
  getBuiltinImageModels,
  getBuiltinModel,
  getBuiltinModels,
  getBuiltinProviders,
} from '@earendil-works/pi-ai/providers/all';

const model = getBuiltinModel('openai', 'gpt-4o-mini'); // typed Model<'openai-responses'>
const radius = getBuiltinModel('radius', 'deepseek-v4.1-flash');   // typed Model<'pi-messages'>
const flux = getBuiltinImageModel('openrouter', 'black-forest-labs/flux.2-pro');
const jev = getBuiltinClassifierModel('typesafe', 'jev-latest');
const providers = getBuiltinProviders();
const openrouterChat = getBuiltinModels('openrouter');        // Model[]
const openrouterImages = getBuiltinImageModels('openrouter'); // ImageModel[]
const typesafeClassifiers = getBuiltinClassifierModels('typesafe'); // ClassifierModel[]
const openrouterAll = getAllBuiltinModels('openrouter');      // AnyModel[]
```

### 动态提供商

提供商可以有动态模型列表（一个 llama.cpp 服务器、实时 OpenRouter 列表）。读取保持同步；抓取是显式的异步动作：

```typescript
// getModels() returns the last-known list (empty before the first refresh)
await models.refresh({ providers: ['llamacpp'] }); // refresh one provider
await models.refresh();                            // refresh all providers concurrently, best-effort
const fresh = models.getModel('llamacpp', 'qwen3-30b');
```

静态内置提供商对 `refresh()` 是空操作。Radius 既是静态也是动态：它内置 `radius.pi.dev` 公共目录用于同步 API 查找，然后在配置了认证的情况下刷新时，叠加缓存的和新抓取的 `/v1/config` 模型。构建动态提供商见 [createProvider()](#createprovider)。

## 认证

每个提供商拥有自己的认证：API key 如何解析（存储的凭据、环境变量、AWS profile 或 gcloud ADC 之类的环境来源），以及在支持的情况下，OAuth 登录/刷新流程。

### 认证如何解析

当你调用 `models.stream()` 时，集合通过拥有该模型的提供商解析认证并合并进请求。每次请求显式给出的值总是优先：

```typescript
// Resolved through the provider (env var, stored credential, OAuth token):
await models.complete(model, context);

// Explicit key wins over anything the provider would resolve:
await models.complete(model, context, { apiKey: 'sk-explicit' });
```

你可以不做请求就检查解析结果。传入提供商 ID 获得提供商范围的认证，或传入模型以包含其静态的 `model.headers`：

```typescript
const providerAuth = await models.getAuth(model.provider);
const modelAuth = await models.getAuth(model);

if (modelAuth) {
  console.log(`configured via ${modelAuth.source}`); // e.g. "ANTHROPIC_API_KEY", "OAuth", "stored credential"
  console.log(modelAuth.auth.headers);              // Provider auth headers + model.headers
} else {
  console.log('not configured');
}
```

两个重载都会解析凭据、在必要时刷新过期的 OAuth，并可能返回由认证派生的 `apiKey`、`headers` 或 `baseUrl`。对于未配置的提供商，`getAuth()` 解析为 `undefined`；当确实出现问题时以 `ModelsError` 拒绝（`"oauth"`：token 刷新失败，凭据保留以便重新登录；`"auth"`：key 解析或凭据存储失败）。请求路径会把这些失败作为流错误暴露出来。

`getAuth()`、`checkAuth()`、`getAvailable()`、登录和登出都通过各自已有的选项或交互对象接受可选的调用方取消，未提供 signal 时保持无限制。提供商的 `login`、`ApiKeyAuth.check`、`ApiKeyAuth.resolve` 和 `OAuthAuth.refresh` 实现总是收到具体的 signal，并且必须对阻塞性工作遵守它。

### 转换请求头

`Models.stream()`、`complete()`、`streamSimple()` 和 `completeSimple()` 接受一个仅属于 Models 的 `transformHeaders` 选项。它在提供商认证、`model.headers` 和显式的 `options.headers` 合并之后、提供商分派之前运行一次：

```typescript
const response = await models.completeSimple(model, context, {
  headers: { "X-Client": "my-app" },
  transformHeaders: async (headers) => ({
    ...headers,
    "X-Request-ID": crypto.randomUUID(),
  }),
});
```

顺序是：

```text
provider auth headers -> model.headers -> explicit options.headers -> transformHeaders -> Provider.stream*()
```

请求头名称以不区分大小写的方式合并。显式请求头覆盖认证/模型请求头，转换函数拥有最终控制权；为某个请求头返回 `null` 会压制支持删除的底层默认值。

`transformHeaders` 属于 `Models`，不属于 `Provider`。`Models` 实现必须消费它，并在调用 `Provider.stream*()` 之前移除它。提供商实现继续接收普通的 `ApiStreamOptions` 或 `SimpleStreamOptions`，永不自行处理该转换。请使用这个选项，而不是在 `stream*()` 之前调用 `getAuth(model)`，后者会解析两次请求认证。

### 客户端标识

`identity` 控制请求如何向提供商标识调用方应用。可以在 `createModels()` 上设为默认值，也可以按请求设置；请求的字段会逐字段覆盖 `Models` 的默认值：

```typescript
const models = createModels({
  identity: {
    userAgent: 'detailed',
    version: '2.1.0',
    attribution: { name: 'my-app', url: 'https://my-app.example', categories: ['cloud-agent'] },
  },
});

await models.completeSimple(model, context, { identity: { attribution: null } });
```

- `userAgent`：`"detailed"`（默认）发送 `pi/<version> (<platform>; <runtime>; <arch>)`，`"short"` 发送 `pi`，`{ custom: "..." }` 发送给定值。在 Bedrock 上该值会附加到 AWS SDK 的 user agent。
- `version`：详细 `User-Agent` 中的版本。默认：pi-ai 的版本。
- `attribution`：提供商归属请求头。缺省（默认）或 `null` 不发送任何内容；`null` 还会关闭来自合并 identity 的归属。`{ name, url, categories? }` 映射到各提供商的请求头：
  - OpenRouter：`HTTP-Referer: <url>`（应用在 OpenRouter 排名中的标识，按 origin 分组）、`X-OpenRouter-Title: <name>` 和 `X-OpenRouter-Categories`（逗号分隔）。
  - NVIDIA NIM：`X-BILLING-INVOKE-ORIGIN: <name>`，其首字母大写。
  - OpenCode：`x-opencode-client: <name>`。

  `PI_ATTRIBUTION` 是 pi 的：`{ name: "pi", url: "https://pi.dev", categories: ["cli-agent"] }`。

身份请求头是优先级低于提供商、模型和请求头的默认值，因此配置的请求头优先，请求头中的 `null` 会移除某一个。发送固定客户端标识的提供商（例如 GitHub Copilot 和 Anthropic OAuth）保持其固定值。`withClientIdentity(models, identity)` 返回一个 `Models`（或 `MutableModels`）包装器，其请求在创建该 `Models` 时所用的 identity 之上使用 `identity`，适用于从宿主接收 `Models` 的库。`identity` 是普通 JSON，因此可以和其他请求选项一起持久化。

### 凭据存储

存储的凭据（交互式输入的 API key、OAuth token）放在 `CredentialStore` 中——每个提供商一个带类型标记的凭据。pi-ai 自带内存默认实现；应用可注入持久化存储：

```typescript
import { createModels, type CredentialStore } from '@earendil-works/pi-ai';

const models = createModels({ credentials: myFileBackedStore });
// builtinModels() takes the same options:
// const models = builtinModels({ credentials: myFileBackedStore });
```

契约很小：`read(providerId)`、用于非机密 `{ providerId, type }` 元数据的 `list()`、`modify(providerId, fn)`（唯一的写入路径——一次序列化的读-改-写）以及 `delete(providerId)`。每个操作都接受可选的取消选项。枚举不得解析机密或执行已配置的 key 命令。OAuth token 刷新在 `modify` 内运行，因此并发的请求和进程无法重复刷新一个已轮换的 token。存储的凭据*拥有*其提供商：只有在未存储任何内容时才查询环境变量，刷新失败也绝不静默回退到环境变量 key。

API-key 凭据使用与 pi 的 `auth.json` 相同的判别字段，并可携带提供商范围的环境/配置值：

```typescript
const credential = {
  type: 'api_key',
  key: '...',
  env: {
    CLOUDFLARE_ACCOUNT_ID: 'account-id',
    CLOUDFLARE_GATEWAY_ID: 'gateway-id'
  }
} as const;
```

### 环境变量

内置提供商解析这些环境变量（Node.js；在浏览器中显式传入 `apiKey`）：

| 提供商 | 环境变量 |
|----------|------------------------|
| OpenAI | `OPENAI_API_KEY` |
| Ant Ling | `ANT_LING_API_KEY` |
| Azure OpenAI | `AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_BASE_URL`（例如 `https://{resource}.ai.azure.com`）或 `AZURE_OPENAI_RESOURCE_NAME`。支持 `*.openai.azure.com`、`*.cognitiveservices.azure.com` 和 `*.ai.azure.com`；根端点会自动规范化为 `/openai/v1`。可选：`AZURE_OPENAI_API_VERSION`（默认 `v1`）、`AZURE_OPENAI_DEPLOYMENT_NAME_MAP`。 |
| Anthropic | `ANTHROPIC_API_KEY` 或 `ANTHROPIC_OAUTH_TOKEN` |
| Radius | `RADIUS_API_KEY` |
| TypeSafe | `TYPESAFE_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| NVIDIA NIM | `NVIDIA_API_KEY` |
| Google | `GEMINI_API_KEY` |
| Vertex AI | `GOOGLE_CLOUD_API_KEY` 或 `GOOGLE_CLOUD_PROJECT`（或 `GCLOUD_PROJECT`）+ `GOOGLE_CLOUD_LOCATION` + ADC |
| Mistral | `MISTRAL_API_KEY` |
| Groq | `GROQ_API_KEY` |
| Cerebras | `CEREBRAS_API_KEY` |
| Cloudflare AI Gateway | `CLOUDFLARE_API_KEY` + `CLOUDFLARE_ACCOUNT_ID` + `CLOUDFLARE_GATEWAY_ID` |
| Cloudflare Workers AI | `CLOUDFLARE_API_KEY` + `CLOUDFLARE_ACCOUNT_ID` |
| xAI | `XAI_API_KEY` |
| Fireworks | `FIREWORKS_API_KEY` |
| Together AI | `TOGETHER_API_KEY` |
| Baseten | `BASETEN_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Vercel AI Gateway | `AI_GATEWAY_API_KEY` |
| ZAI Coding Plan (Global) | `ZAI_API_KEY` |
| ZAI Coding Plan (China) | `ZAI_CODING_CN_API_KEY` |
| MiniMax (Global) | `MINIMAX_API_KEY` |
| MiniMax (China) | `MINIMAX_CN_API_KEY` |
| Moonshot AI / Moonshot AI (China) | `MOONSHOT_API_KEY` |
| Hugging Face | `HF_TOKEN` |
| OpenCode Zen / OpenCode Go | `OPENCODE_API_KEY` |
| Kimi For Coding | `KIMI_API_KEY` |
| Meta | `META_API_KEY` |
| Qwen Token Plan (Team) | `QWEN_TOKEN_PLAN_TEAM_API_KEY` |
| Qwen Token Plan (Individual) | `QWEN_TOKEN_PLAN_INDIVIDUAL_API_KEY` |
| Qwen Token Plan (Team, China) | `QWEN_TOKEN_PLAN_TEAM_CN_API_KEY` |
| Qwen Token Plan (Individual, China) | `QWEN_TOKEN_PLAN_INDIVIDUAL_CN_API_KEY` |
| Xiaomi MiMo (API billing) | `XIAOMI_API_KEY` |
| Xiaomi MiMo Token Plan (China) | `XIAOMI_TOKEN_PLAN_CN_API_KEY` |
| Xiaomi MiMo Token Plan (Amsterdam) | `XIAOMI_TOKEN_PLAN_AMS_API_KEY` |
| Xiaomi MiMo Token Plan (Singapore) | `XIAOMI_TOKEN_PLAN_SGP_API_KEY` |
| GitHub Copilot | `COPILOT_GITHUB_TOKEN` |

Qwen Token Plan 在每个区域都有一个 Team 提供商和一个 Individual（Personal）提供商，每个提供商
只暴露其订阅文档中列出的模型。设置你所购套餐的 key 变量。
存储的凭据仍然限定于提供商，因此请把 key 保存在你所注册的提供商 ID 下。

Amazon Bedrock 解析环境中的 AWS 凭据（`AWS_PROFILE`、访问密钥对、`AWS_BEARER_TOKEN_BEDROCK`、ECS 任务角色、web identity token）；其提供商自有的登录流程支持 bearer token、AWS profile 以及现有的凭据链。Vertex AI 解析显式 key，或 gcloud Application Default Credentials 加上 project/location，并提供提供商自有的登录流程用于 API key、ADC 和服务账号文件。

## 工具

工具让 LLM 能与外部系统交互。工具的 `parameters` 是一个 JSON Schema 对象：用 `@earendil-works/pi-schema` 的构建器创建（它通过 `Static` 同时为参数提供类型）、用 TypeBox，或手写。`validateToolCall()` 和 `validateToolArguments()` 用 pi-schema 校验，先对宽松类型的参数做强制转换（数字字符串、`"true"`、数组的单个值、省略的可选属性为 `null`）。schema 是普通 JSON，因此可以和上下文的其余部分一起序列化。

### 定义工具

```typescript
import { type Tool, StringEnum } from '@earendil-works/pi-ai';
import { arr, obj, str } from '@earendil-works/pi-schema';

// Define tool parameters with pi-schema's builders
const weatherTool: Tool = {
  name: 'get_weather',
  description: 'Get current weather for a location',
  parameters: obj({
    location: str({ description: 'City name or coordinates' }),
    units: StringEnum(['celsius', 'fahrenheit'], { default: 'celsius' })
  })
};

// Note: StringEnum gives { type: "string", enum: [...] }, which every provider accepts,
// including Google's, which rejects anyOf/const patterns

const bookMeetingTool: Tool = {
  name: 'book_meeting',
  description: 'Schedule a meeting',
  parameters: obj({
    title: str({ minLength: 1 }),
    startTime: str({ format: 'date-time' }),
    endTime: str({ format: 'date-time' }),
    attendees: arr(str({ format: 'email' }), { minItems: 1 })
  })
};
```

### 工具的限制性采样

工具可以选择启用提供商侧的限制性采样。对于 JSON-schema 工具，`strict: 'prefer'` 在支持时使用提供商侧的严格 schema 强制，否则回退到普通工具调用。`strict: 'require'` 在当前提供商/模型无法满足时让请求失败。设置 `constrainedSampling: false` 可显式退出；其行为等同于省略该字段。

```typescript
const strictTool: Tool = {
  name: 'edit_file',
  description: 'Edit a file',
  parameters: obj({ path: str(), content: str() }), // obj() is closed: additionalProperties: false
  constrainedSampling: { type: 'json_schema', strict: 'prefer' }
};
```

严格 JSON-schema 限制性采样在 OpenAI、Anthropic、受支持的 Amazon Bedrock Converse 模型、Mistral，以及通过 Google Generative AI 和 Vertex 适配器进行的 Gemini 3 工具调用上受支持。Google 使用 `VALIDATED` 函数调用模式（或在显式请求时使用 `ANY`）；更早的 Gemini 版本对 `strict: 'prefer'` 回退，并拒绝 `strict: 'require'`，因为它们不强制必需参数。Gemini 3+ 通过模型 ID 中任意位置的 `gemini-3` 或更高版本来识别；以不带版本号的 ID 提供的自定义 Google 模型可以设置 `compat.supportsStrictMode`。Bedrock 的严格工具能力由模型的结构化输出元数据生成；自定义 Bedrock 模型可以覆盖 `compat.supportsStrictMode`。OpenAI Responses 和 Chat Completions 还可以通过 OpenAI Lark 或正则语法变体发出受语法约束的自定义工具。如果提供多个 OpenAI 变体，Lark 优先于正则。只有当活动模型支持语法工具时才会强制执行语法约束；否则该工具回退到普通的函数/JSON-schema 处理。语法工具能力属于模型元数据：生成的目录为能够透传 OpenAI 自定义工具的端点（OpenAI、OpenAI Codex、Azure OpenAI Responses、GitHub Copilot、opencode 和 Cloudflare AI Gateway）上的 GPT-5+ 模型设置 `compat.supportsOpenAIGrammarTools`。OpenAI 会拒绝 GPT-5 之前模型的 `type: "custom"` 工具，而会规范化工具 schema 的网关（例如 OpenRouter）会破坏它们，因此该标志在其他地方保持关闭。自定义模型定义可以通过 `compat` 选择启用。支持语法的模型会拒绝没有非空受支持变体的语法配置。原生语法工具必须具有一个对象参数 schema，且其中恰好有一个必需的字符串属性：

```typescript
const patchTool: Tool = {
  name: 'apply_patch',
  description: 'Apply a patch',
  parameters: obj({ input: str() }),
  constrainedSampling: {
    type: 'grammar',
    variants: {
      openai_lark: 'start: /.+/s'
    }
  }
};
```

### 处理工具调用

工具结果使用内容块，可以同时包含文本和图像：

```typescript
import { readFileSync } from 'fs';

const context: Context = {
  messages: [{ role: 'user', content: 'What is the weather in London?', timestamp: Date.now() }],
  tools: [weatherTool]
};

const response = await models.complete(model, context);

// Check for tool calls in the response
for (const block of response.content) {
  if (block.type === 'toolCall') {
    // Execute your tool with the arguments
    // See "Validating Tool Arguments" section for validation
    const result = await executeWeatherApi(block.arguments);

    // Add tool result with text content
    context.messages.push({
      role: 'toolResult',
      toolCallId: block.id,
      toolName: block.name,
      content: [{ type: 'text', text: JSON.stringify(result) }],
      isError: false,
      timestamp: Date.now()
    });
  }
}

// Tool results can also include images (for vision-capable models)
const imageBuffer = readFileSync('chart.png');
context.messages.push({
  role: 'toolResult',
  toolCallId: 'tool_xyz',
  toolName: 'generate_chart',
  content: [
    { type: 'text', text: 'Generated chart showing temperature trends' },
    { type: 'image', data: imageBuffer.toString('base64'), mimeType: 'image/png' }
  ],
  isError: false,
  timestamp: Date.now()
});
```

### 用部分 JSON 流式传输工具调用

在流式传输期间，工具调用参数会随到达而被逐步解析。这使得在完整参数就绪之前就能实时更新 UI：

```typescript
const s = models.stream(model, context);

for await (const event of s) {
  if (event.type === 'toolcall_delta') {
    const toolCall = event.partial.content[event.contentIndex];

    // toolCall.arguments contains partially parsed JSON during streaming
    // This allows for progressive UI updates
    if (toolCall.type === 'toolCall' && toolCall.arguments) {
      // BE DEFENSIVE: arguments may be incomplete
      // Example: Show file path being written even before content is complete
      if (toolCall.name === 'write_file' && toolCall.arguments.path) {
        console.log(`Writing to: ${toolCall.arguments.path}`);

        // Content might be partial or missing
        if (toolCall.arguments.content) {
          console.log(`Content preview: ${toolCall.arguments.content.substring(0, 100)}...`);
        }
      }
    }
  }

  if (event.type === 'toolcall_end') {
    // Here toolCall.arguments is complete (but not yet validated)
    const toolCall = event.toolCall;
    console.log(`Tool completed: ${toolCall.name}`, toolCall.arguments);
  }
}
```

**关于部分工具参数的重要说明：**
- 在 `toolcall_delta` 事件期间，`arguments` 包含对部分 JSON 的最佳努力解析
- 字段可能缺失或不完整——使用前始终检查是否存在
- 字符串值可能在词中间被截断
- 数组可能不完整
- 嵌套对象可能只填充了一部分
- 至少 `arguments` 会是空对象 `{}`，永远不会是 `undefined`
- Google 提供商不支持函数调用流式传输。你会收到一个带有完整参数的单个 `toolcall_delta` 事件。

### 校验工具参数

实现你自己的工具执行循环时，用 `validateToolCall` 在把参数传给工具之前校验它。它用 pi-schema 对宽松类型的参数做强制转换（`compile(schema, { coerce: true }).parse()`），返回转换后的参数，并在出错时抛出一个错误，其中列出 pi-schema 的错误（`path: message`）以及它收到的参数：

```typescript
import { validateToolCall, type Tool } from '@earendil-works/pi-ai';

const tools: Tool[] = [weatherTool, calculatorTool];
const s = models.stream(model, { messages, tools });

for await (const event of s) {
  if (event.type === 'toolcall_end') {
    const toolCall = event.toolCall;

    try {
      // Validate arguments against the tool's schema (throws on invalid args)
      const validatedArgs = validateToolCall(tools, toolCall);
      const result = await executeMyTool(toolCall.name, validatedArgs);
      // ... add tool result to context
    } catch (error) {
      // Validation failed - return error as tool result so model can retry
      context.messages.push({
        role: 'toolResult',
        toolCallId: toolCall.id,
        toolName: toolCall.name,
        content: [{ type: 'text', text: error.message }],
        isError: true,
        timestamp: Date.now()
      });
    }
  }
}
```

### 完整事件参考

成功的生成遵循 `start → updates* → done`。生成开始后的失败遵循 `start → updates* → error`。请求建立可能在生成开始前失败，此时流中只包含 `error`；在 `start` 之前的 `done` 和更新事件是无效的。直接调用 API 的 `streamSimple()` 在缺少请求认证时同步抛出异常。

每个非终止事件的 `partial` 都是共享的、随生成推进的实时响应辅助对象。它有意不是事件时刻的快照：随着生成推进，提供商可能修改同一个消息和内容块，包括在较早的事件仍在流队列中等待时。处理事件时应检查它，而不是把它保留为历史状态。文本块和普通思考块在其 `*_start` 事件发出时为空，并且只通过匹配的 `*_delta` 事件增长，直到权威的 `*_end`；被遮蔽的思考可能在开始时就已经完整，不发出任何 delta。`toolcall_start` 时的工具调用参数因提供商而异；`toolcall_delta` 携带后续的 JSON 更新。

助手消息生成期间发出的所有流事件：

| 事件类型 | 描述 | 关键属性 |
|------------|-------------|----------------|
| `start` | 流开始 | `partial`：初始的助手消息结构 |
| `text_start` | 文本块开始 | `contentIndex`：内容数组中的位置 |
| `text_delta` | 收到文本片段 | `delta`：新文本，`contentIndex`：位置 |
| `text_end` | 文本块完成 | `content`：完整文本，`contentIndex`：位置 |
| `thinking_start` | 思考块开始 | `contentIndex`：内容数组中的位置 |
| `thinking_delta` | 收到思考片段 | `delta`：新文本，`contentIndex`：位置 |
| `thinking_end` | 思考块完成 | `content`：完整思考，`contentIndex`：位置 |
| `toolcall_start` | 工具调用开始 | `contentIndex`：内容数组中的位置 |
| `toolcall_delta` | 工具参数流式传输 | `delta`：JSON 片段，`partial.content[contentIndex].arguments`：部分解析的参数 |
| `toolcall_end` | 工具调用完成 | `toolCall`：完整但未经 schema 校验的工具调用，含 `id`、`name`、`arguments` |
| `done` | 流完成 | `reason`：停止原因（"stop"、"length"、"toolUse"），`message`：最终的助手消息 |
| `error` | 发生错误 | `reason`：错误类型（"error" 或 "aborted"），`error`：带部分内容的 AssistantMessage |

不同内容块的流事件不保证连续。提供商可能在上游同一个 chunk 中发出文本、思考和工具调用的 delta，pi 可能交错暴露相应事件，例如 `text_start`、`text_delta`、`toolcall_start`、`text_delta`、`toolcall_delta`。消费者必须用 `contentIndex` 把每个 delta/end 事件关联到其所在块，并且不得假定某个块的 `*_start`/`*_delta`/`*_end` 序列不会被其他块的事件打断。

## 图像输入

具有视觉能力的模型可以处理图像。你可以通过 `input` 属性检查模型是否支持图像。如果把图像传给非视觉模型，它们会被静默忽略。

```typescript
import { readFileSync } from 'fs';

const model = models.getModel('openai', 'gpt-4o-mini')!;

// Check if model supports images
if (model.input.includes('image')) {
  console.log('Model supports vision');
}

const imageBuffer = readFileSync('image.png');
const base64Image = imageBuffer.toString('base64');

const response = await models.complete(model, {
  messages: [{
    role: 'user',
    content: [
      { type: 'text', text: 'What is in this image?' },
      { type: 'image', data: base64Image, mimeType: 'image/png' }
    ],
    timestamp: Date.now()
  }]
});

// Access the response
for (const block of response.content) {
  if (block.type === 'text') {
    console.log(block.text);
  }
}
```

## 图像生成

图像模型与聊天模型位于同一个 `Models` 集合和同一个 `Provider` 上，因此每个提供商的一份凭据同时覆盖两者。它们的类型是 `ImageModel`，带 `type: "image"`，通过 `generateImages()` 使用；这是一个一次性 API，等待提供商响应并返回最终的 `AssistantImages` 结果。不要对它们使用聊天/流式 API；`stream()` 会拒绝图像模型。

### 基本图像生成

```typescript
import { builtinModels } from '@earendil-works/pi-ai/providers/all';

const models = builtinModels();

const model = models.getModelOfType('image', 'openrouter', 'google/gemini-2.5-flash-image')!;

// Auth resolves through the provider (OPENROUTER_API_KEY here); explicit apiKey wins
const result = await models.generateImages(model, {
  input: [{ type: 'text', text: 'Generate a red circle on a plain white background.' }]
});

for (const block of result.output) {
  if (block.type === 'text') {
    console.log(block.text);
  } else if (block.type === 'image') {
    console.log(block.mimeType);
    console.log(block.data.substring(0, 32));
  }
}
```

第三个参数接受常规的请求选项，外加 `aspectRatio`（例如 `'16:9'`）和 `size`（例如 `'1K'`、`'2K'`、`'4K'`）。`openrouter-chat-images` 把它们放在 OpenRouter 的 `image_config` 中发送，而 `openrouter-images` 把它们作为顶层 `aspect_ratio` 和 `resolution` 发送。哪些值可用取决于模型，OpenRouter 可能拒绝模型不支持的值：

```typescript
const wide = await models.generateImages(
  model,
  { input: [{ type: 'text', text: 'A mountain lake at dawn.' }] },
  { aspectRatio: '16:9', size: '2K' }
);
```

`generateImages()` 只接受 `ImageModel` 值。如果某个上游模型同时支持聊天和图像生成，目录中会包含提供商和 ID 相同的两个独立条目：`getModel()` 返回其聊天操作，`getModelOfType('image', ...)` 返回其图像操作。失败从不拒绝；它们返回 `stopReason: "error"` 的 `AssistantImages`，包括未知提供商、未配置认证，以及没有图像实现的提供商。

提供商通过 [`createProvider()`](#createprovider) 的 `images` 选项声明图像支持：一个从 `model.api` 到带 `generateImages()` 的实现的映射。图像模型与聊天模型进入同一个 `models` 列表。存在 `images` 时 `api` 变为可选，因此仅支持图像的提供商就是一个没有聊天模型的提供商：

```typescript
import { createProvider, envApiKeyAuth } from '@earendil-works/pi-ai';

const pixels = createProvider({
  id: 'pixels',
  auth: { apiKey: envApiKeyAuth('Pixels API key', ['PIXELS_API_KEY']) },
  models: [{
    type: 'image',
    id: 'flux-pro',
    name: 'FLUX Pro',
    api: 'pixels-images',
    provider: 'pixels',
    baseUrl: 'https://api.pixels.test/v1',
    input: ['text'],
    output: ['image'],
    cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  }],
  images: {
    'pixels-images': { generateImages: async (model, context, options) => { /* ... */ } },
  },
});
models.setProvider(pixels);
```

旧的全局 API（`getImageModel()` / `getImageModels()` / `getImageProviders()` / `generateImages()`）在[兼容入口](#migrating-from-the-old-global-api)上仍然可用：

```typescript
import { getImageModel, generateImages } from '@earendil-works/pi-ai/compat';

const model = getImageModel('openrouter', 'google/gemini-2.5-flash-image');
const result = await generateImages(model, {
  input: [{ type: 'text', text: 'Generate a red circle on a plain white background.' }]
}, {
  apiKey: process.env.OPENROUTER_API_KEY
});
```

部分模型还支持图像输入：

```typescript
import { readFileSync } from 'fs';

const imageBuffer = readFileSync('input.png');
const result = await models.generateImages(model, {
  input: [
    { type: 'text', text: 'Create a variation of this image with a blue background.' },
    { type: 'image', data: imageBuffer.toString('base64'), mimeType: 'image/png' }
  ]
});
```

在模型元数据上检查能力：

```typescript
console.log(model.input);  // ['text'] or ['text', 'image']
console.log(model.output); // ['image'] or ['image', 'text']
```

### Pi Image

`pi-image` API 直接把 pi 的图像生成类型发送到后端，不做提供商转换，类似于 `pi-messages` 和 `pi-decision`。每次调用向 `<baseUrl>/image` 发送单个 `POST`，使用 bearer 认证（`Authorization: Bearer <apiKey>`），body 为 `{ model, context: { input }, options? }`（`PiImageRequest`），其中 `options` 可以携带 `aspectRatio`、`size`、`sessionId` 和 `metadata`。

`200 OK` 响应返回 `{ output, usage?, responseId? }`（`PiImageResponse`），其中 `output` 是由 `TextContent` 和 base64 `ImageContent` 块组成的数组。当 `usage.cost.total` 存在时（包括没有 token 计数的纯成本响应），pi 把它视为权威值；否则 pi 从模型目录计算成本。非 2xx 响应使用 `{ error: { message, code?, details? } }` 信封。如果 `model.input` 不包含 `"image"`，带输入图像的请求会在客户端被拒绝。

```typescript
import { createProvider, envApiKeyAuth } from '@earendil-works/pi-ai';
import { piImageApi } from '@earendil-works/pi-ai/api/pi-image.lazy';

const gateway = createProvider({
  id: 'my-gateway',
  name: 'My Gateway',
  auth: { apiKey: envApiKeyAuth('My Gateway API key', ['MY_GATEWAY_API_KEY']) },
  models: [
    {
      type: 'image',
      id: 'gemini-2.5-flash-image',
      name: 'Gemini 2.5 Flash Image',
      api: 'pi-image',
      provider: 'my-gateway',
      baseUrl: 'https://gateway.example/v1',
      input: ['text', 'image'],
      output: ['image', 'text'],
      cost: { input: 0.3, output: 2.5, cacheRead: 0.03, cacheWrite: 0.083333 },
    },
  ],
  images: { 'pi-image': piImageApi() },
});
```

### 说明与限制

- 图像模型和聊天模型共享 `Models` 和 `Provider`；用 `getModelsOfType('image')` 列出它们，用 `generateImages()` 运行它们，永远不要用聊天/流式 API。
- 图像生成模型不参与工具调用。
- 输出在 `AssistantImages.output` 中返回，可以同时包含 base64 编码的 `ImageContent` 块和 `TextContent` 块。
- 有些模型只返回图像，另一些返回图像加文本。检查 `model.output`。
- 有些模型接受图像输入，另一些只能文生图。检查 `model.input`。
- 与流式 API 一样，图像生成支持 `apiKey`、`signal`、`headers`、`onPayload` 和 `onResponse` 等选项，结果可能包含 `stopReason`、`responseId` 和 `usage`。
- 如果你想让模型在对话中分析图像或调用工具，请对支持图像输入的模型使用常规聊天 API。
- 内置图像生成可通过 OpenRouter 以及动态的 Radius（经由 `pi-image`）使用；自定义提供商也可以注册 `pi-image` 或自定义图像 API。

## 分类

决策模型（模型类型 `"classifier"`）消费结构化的 JSON 状态，并可选地消费图像，回答一个或多个带类型的问题。它们不使用聊天或图像生成 API。TypeSafe 的 Jev 模型、Cloudflare 的 Clef 模型、OpenAI 的 GPT-6 Luna、GPT-6 Luna Decisions、Microsoft-Decision-1、Gemini Decision 1、GPT-6 Luna Decision，以及 Baseten 的 bison-1、groundhog-1、elephant-1、mammoth-1 和 joey-1 可从这些内置提供商使用：

| 提供商 | 模型 ID | 认证 |
| --- | --- | --- |
| `typesafe` | `jev-latest` | `TYPESAFE_API_KEY` |
| `openrouter` | `typesafe/jev-1.13`, `typesafe/jev-1.14`, `~typesafe/jev-latest`, `cloudflare/clef`, `cloudflare/clef-flash`, `cloudflare/clef-omni` | `OPENROUTER_API_KEY` 或 OpenRouter OAuth |
| `cloudflare-workers-ai` | `typesafe/jev`, `typesafe/jev-1.14.0`, `@cf/cloudflare/clef`, `@cf/cloudflare/clef-flash`, `@cf/cloudflare/clef-omni` | `CLOUDFLARE_API_KEY` 和 `CLOUDFLARE_ACCOUNT_ID` |
| `vercel-ai-gateway` | `typesafe-ai/jev` | `AI_GATEWAY_API_KEY` |
| `opencode` | `jev-1.13`, `jev-1.13-free`, `jev-1.14`, `gemini-decision-1`, `gpt-6-luna-decision` | `OPENCODE_API_KEY` |
| `opencode-go` | `jev-1.14`, `gemini-decision-1`, `gpt-6-luna-decision` | `OPENCODE_API_KEY` |
| `openai` | `gpt-6-luna` | `OPENAI_API_KEY` |
| `baseten` | `decision-models/baseten-bison-latest`, `decision-models/baseten-groundhog-latest`, `decision-models/baseten-elephant-9b-latest`, `decision-models/baseten-mammoth-27b-latest`, `decision-models/baseten-joey-2b-latest` | `BASETEN_API_KEY` |
| `github-copilot` | `gpt-6-luna-decisions`, `microsoft-decision-1` | `COPILOT_GITHUB_TOKEN` 或 GitHub Copilot OAuth |

GitHub Copilot 的 OAuth 凭据会在账号的 Copilot 模型目录中记录决策模型，`getAvailableOfType('classifier')` 只列出这些。Microsoft-Decision-1 仅限于 Business 和 Enterprise 套餐。`gpt-6-luna-decisions` 在账号的 `/v1/decisions` 端点使用 `openai-decisions` API。`radius` 提供商也通过 `pi-decision` API 从 `/v1/config` 动态加载决策模型。

```typescript
import { builtinModels } from '@earendil-works/pi-ai/providers/all';

const models = builtinModels();
const model = models.getModelOfType('classifier', 'typesafe', 'jev-latest')!;
const result = await models.classify(model, {
  state: { message: 'The change works perfectly, thanks.' },
  questions: {
    category: {
      type: 'choice',
      instructions: 'Classify the message.',
      criteria: {
        approval: 'The user approves of the result',
        correction: 'The user requests a correction'
      }
    },
    satisfaction: {
      type: 'score',
      instructions: 'Score user satisfaction.',
      criteria: ['dissatisfied', 'neutral', 'satisfied']
    },
    approved: {
      type: 'bool',
      instructions: 'Does the user approve?',
      criteria: { true: 'Approval', false: 'No approval' }
    }
  }
});

console.log(result.answers);
```

公共契约使用 `bool` 问题和 `{ type: "bool", probability }` 答案。TypeSafe 适配器把它们与其 `noul` 线上表示相互转换。与图像生成类似，`classify()` 在出现提供商、认证或响应错误时解析为带 `stopReason: "error"` 的结果，而不是拒绝。

当服务报告 token 计数时，`result.usage` 会带上它们及按模型目录价格计算的成本，形状与聊天消息的 `Usage` 相同。所有 System One 服务都报告 token 计数；即使请求的答案格式有误，其用量仍会保留。`llama-cpp-classify` 之类的本地分类器不报告用量。

在 OpenRouter 上，System One 结果还会以 `result.responseId` 携带生成 ID。当 OpenRouter 报告其计费时，`result.usage.cost.total` 就是该金额，且 `cost.totalFromProvider` 为 `true`，与聊天消息相同。

`ClassifierOptions.temperature` 在答案 logits 归一化之前将其除以给定值；大于 1 的值会柔化分布。无法应用它的 API（例如 System One 和 OpenAI Decisions）会忽略它。

`ClassifierContext.images` 保存与状态一起判定的图像块（`{ type: "image", data, mimeType }`）。只有 `input` 包含 `"image"` 的模型接受它们；对其他模型，`classify()` 返回错误结果。

### System One 图像

System One 服务以三种形式接收图像。模型的 `compat.imageInput` 选择形式（`"assets"`、`"images"` 或 `"state-image-urls"`），`compat.sendImageOptInHeader` 控制 TypeSafe 的选择加入头：

- **TypeSafe**（`typesafe`，以及 Workers AI 上的 Jev）以 `assets` 接收 PNG 和 JPEG 图像，`{ "<image-1>": { type: "image", format: "png", data_base64 } }`。每个 asset 都必须被请求引用，因此状态以 `["<image-1>", ..., state]` 发送。图像在 TypeSafe 自己的 API 上是实验性的，需要 `TypeSafe-Danger-Zone-Images: true` 头，该 API 会对携带图像的请求发送它。
- **Workers AI 上的 Clef** 以数据 URL 组成的 `images` 列表接收最多四张 PNG、JPEG 或 WebP 图像，放在未改动的状态旁边。
- **OpenRouter** 以 `{ type: "image_url", image_url: { url } }` 部件接收图像，放在状态之前：`[part, ..., state]`。它对带 `assets` 的请求会作答，但会丢弃图像，且不报错。

内置目录条目显式设置 `compat`，因此当 `baseUrl` 指向代理时它们保持原有形式。对于没有该设置的模型，各 API 会自行检测形式：OpenRouter 依据提供商 `openrouter` 或包含 `openrouter.ai` 的 `baseUrl`，Clef 依据以 `@cf/cloudflare/clef` 开头的模型 ID，TypeSafe 的形式则依据选择加入头。通过代理访问 OpenRouter 的自定义提供商不匹配任何检查，必须设置 `compat.imageInput: "state-image-urls"` 和 `compat.sendImageOptInHeader: false`；否则 OpenRouter 会丢弃其图像。

Vercel AI Gateway 和 OpenCode 只以文本输入列出它们的 Jev 模型。

### OpenAI Decisions

`openai-decisions` API 调用 OpenAI 的 [Decisions API](https://developers.openai.com/api/docs/guides/decisions)（`POST /v1/decisions`）。GPT-6 Luna 是它唯一的模型。状态以 JSON 文本发送；带图像时，输入是一条用户消息，状态在前，随后是作为数据 URL 的图像（最多 128 张）。`choice` 和 `score` 问题映射到同名的 Decisions 类型。`bool` 问题变成 `predicate` 问题；predicate 没有 criteria 字段，因此 true 和 false 的含义被追加到指令中。如果 OpenAI 拒绝回答某个问题，整个结果是错误。用量只报告输入 token，按目录输入费率并乘以 OpenAI 的长上下文倍数来计价。

该端点需要 OpenAI API key；Sign in with ChatGPT 凭据会被拒绝，因此 `openai` 提供商在使用 OAuth 时会把 `gpt-6-luna` 从 `getAvailableOfType('classifier')` 中隐藏。该 API 拒绝超过 922K token 的输入，但运行超过约五秒的请求（目前大约是输入 token 超过 600K）会以网关超时（504）失败。

### Pi Decision

`pi-decision` API 直接把 pi 的决策类型发送到后端，不做提供商转换，类似于 `pi-messages`。每次调用向 `<baseUrl>/decision` 发送单个 `POST`，使用 bearer 认证（`Authorization: Bearer <apiKey>`），body 为 `{ model, context: { state, images?, questions }, options? }`（`PiDecisionRequest`），其中 `options` 可以携带 `sessionId`。

`200 OK` 响应返回 `{ answers, usage?, responseId? }`（`PiDecisionResponse`），其中 `answers` 把每个问题 ID 映射到一个带类型的 `ClassifierAnswer`（`choice`、`score` 或 `bool`），并针对所请求的 criteria 和概率边界校验。当 `usage.cost.total` 存在时，pi 把它视为权威值；否则 pi 从模型目录计算成本。非 2xx 响应使用 `{ error: { message, code?, details? } }` 信封。如果 `model.input` 不包含 `"image"`，带 `context.images` 的请求会在客户端被拒绝。

```typescript
import { createProvider, envApiKeyAuth } from '@earendil-works/pi-ai';
import { piDecisionApi } from '@earendil-works/pi-ai/api/pi-decision.lazy';

const gateway = createProvider({
  id: 'my-gateway',
  name: 'My Gateway',
  auth: { apiKey: envApiKeyAuth('My Gateway API key', ['MY_GATEWAY_API_KEY']) },
  models: [
    {
      type: 'classifier',
      id: 'jev',
      name: 'TypeSafe: Jev',
      api: 'pi-decision',
      provider: 'my-gateway',
      baseUrl: 'https://gateway.example/v1',
      input: ['text', 'image'],
      cost: { input: 0.042, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 262144,
    },
  ],
  classifiers: { 'pi-decision': piDecisionApi() },
});
```

### llama.cpp 上的聊天模型

llama.cpp 也通过 `/v1/systemone` 原生提供 Julia-1 或 Kev 之类的决策模型。从 llama.cpp 0.6.0 起，`GET /models` 会在这些模型的 `architecture.output_modalities` 中列出 `decisions`。它们使用 `typesafe-system-one` API，`baseUrl` 为服务器的 `/v1` URL（例如 `http://127.0.0.1:9931/v1`）；它需要一个 `apiKey`，除非服务器以 `--api-key` 启动，否则 llama.cpp 会忽略它。`llama-cpp-classify` API 是聊天模型的回退方案。

`llama-cpp-classify` API 把 llama.cpp 的 `llama-server` 提供的聊天模型变成分类器。每个问题变成一个聊天 prompt：状态、请求中的每个问题、再次状态，以及带单 token 标签（choice 用字母，bool 用 `Yes`/`No`，score 用数字）答案的问题。直到最后一个问题的 prompt 被请求中所有问题共享，因此服务器的 prompt 缓存每次请求只评估一次状态。服务器返回下一个 token 的对数概率，答案是对标签 token 做 softmax。Choice 最多支持 62 个选项，score 最多 10 个等级。模型的 `baseUrl` 是服务器 URL；结尾的 `/v1` 会被忽略。在 router 模式下，模型 ID 用于选择模型。

```typescript
import { createProvider } from '@earendil-works/pi-ai';
import { llamaCppClassifyApi } from '@earendil-works/pi-ai/api/llama-cpp-classify.lazy';

const provider = createProvider({
  id: 'local-llama',
  auth: { apiKey: { name: 'llama.cpp', resolve: async () => ({ auth: {} }) } },
  models: [{
    type: 'classifier',
    id: 'qwen3-4b',
    name: 'Qwen3 4B',
    api: 'llama-cpp-classify',
    provider: 'local-llama',
    baseUrl: 'http://127.0.0.1:9931',
    input: ['text'],
    cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
    contextWindow: 32768
  }],
  classifiers: { 'llama-cpp-classify': llamaCppClassifyApi() }
});
```

原始标签概率通常过于自信；传入大于 1 的 `temperature` 可以柔化它们。

自定义提供商按 API ID 注册分类器模型和实现：

```typescript
createProvider({
  id: 'classifier-service',
  auth,
  models: [model],
  classifiers: {
    'classifier-api': { classify: async (model, context, options) => result }
  }
});
```

## 思考/推理

许多模型支持思考/推理能力，可以展示其内部思考过程。你可以通过 `reasoning` 属性检查模型是否支持推理。如果把推理选项传给不支持推理的模型，它们会被静默忽略。

### 统一接口（streamSimple/completeSimple）

```typescript
// Many models across providers support thinking/reasoning
const model = models.getModel('anthropic', 'claude-sonnet-4-5')!;
// or models.getModel('openai', 'gpt-5-mini');
// or models.getModel('google', 'gemini-2.5-flash');
// or models.getModel('xai', 'grok-4.7');

// Check if model supports reasoning
if (model.reasoning) {
  console.log('Model supports reasoning/thinking');
}

// Use the simplified reasoning option
const response = await models.completeSimple(model, {
  messages: [{ role: 'user', content: 'Solve: 2x + 5 = 13', timestamp: Date.now() }]
}, {
  reasoning: 'medium'  // 'minimal' | 'low' | 'medium' | 'high' | 'xhigh' | 'max'
});

// Access thinking and text blocks
for (const block of response.content) {
  if (block.type === 'thinking') {
    console.log('Thinking:', block.thinking);
  } else if (block.type === 'text') {
    console.log('Response:', block.text);
  }
}
```

`xhigh` 和 `max` 是模型特有的、需显式启用的等级。用 `getSupportedThinkingLevels(model)` 判断某个具体模型是否暴露这两个等级；GPT-5.6 之类的模型可以同时暴露两者。

### 提供商特有选项（stream/complete）

`models.stream()`/`complete()` 接受拥有该模型的 API 的完整选项集。用 `hasApi()` 把动态查找到的模型收窄到其 API，以获得完整的选项类型：

```typescript
import { hasApi } from '@earendil-works/pi-ai';

// OpenAI Reasoning (o1, o3, gpt-5)
const openaiModel = models.getModel('openai', 'gpt-5-mini')!;
if (hasApi(openaiModel, 'openai-responses')) {
  await models.complete(openaiModel, context, {
    reasoningEffort: 'medium',
    reasoningSummary: 'detailed'  // OpenAI Responses API only
  });
}

// Anthropic Thinking
const anthropicModel = models.getModel('anthropic', 'claude-sonnet-4-5')!;
if (hasApi(anthropicModel, 'anthropic-messages')) {
  await models.complete(anthropicModel, context, {
    thinkingEnabled: true,
    thinkingBudgetTokens: 8192  // Optional token limit
  });
}

// Google Gemini Thinking
const googleModel = models.getModel('google', 'gemini-2.5-flash')!;
if (hasApi(googleModel, 'google-generative-ai')) {
  await models.complete(googleModel, context, {
    thinking: {
      enabled: true,
      budgetTokens: 8192  // -1 for dynamic, 0 to disable
    }
  });
}
```

### 流式传输思考内容

流式传输时，思考内容通过特定事件传递：

```typescript
const s = models.streamSimple(model, context, { reasoning: 'high' });

for await (const event of s) {
  switch (event.type) {
    case 'thinking_start':
      console.log('[Model started thinking]');
      break;
    case 'thinking_delta':
      process.stdout.write(event.delta);  // Stream thinking content
      break;
    case 'thinking_end':
      console.log('\n[Thinking complete]');
      break;
  }
}
```

## 停止原因

每个 `AssistantMessage` 都包含一个 `stopReason` 字段，表示生成如何结束：

- `"pending"` - 仅出现在我们还不知道停止原因的部分消息中
- `"stop"` - 这是模型本轮将产生的最终消息
- `"length"` - 输出达到最大 token 限制
- `"toolUse"` - 模型正在调用工具并期望工具结果
- `"error"` - 生成期间发生错误
- `"aborted"` - 请求通过 abort signal 被取消

`AssistantMessage` 还可能包含 `responseId`，当底层 API 暴露时，它是提供商特定的上游响应或消息标识符。不要假定它在所有提供商上始终存在。

## 遥测

通过 `telemetry` 传入显式的父 span（`TelemetrySpan`，不是适配器）；省略时使用 no-op span：

```typescript
import { InMemoryTelemetryContext } from '@earendil-works/pi-telemetry';

const telemetry = new InMemoryTelemetryContext();
await telemetry.startSpan({ name: 'application.turn' }, async (span) => {
  await models.completeSimple(model, context, { telemetry: span });
});
```

`Models.stream()` 和 `streamSimple()` 创建 `pi.ai.request`；`streamDeferred()` 为每次轮询创建一个 `pi.ai.poll`。它们的完成辅助方法使用相同的 span。这些 span 包含认证/建立阶段，在终止结果处结束，且不要求调用方消费事件。直接的提供商/API 调用不会被插桩。

从根入口和 `@earendil-works/pi-ai/models` 导出的 `AI_TELEMETRY_SCHEMA` 定义了带类型的 Pi 自有词汇：

- 起始属性：`provider`、`api`、`model`，以及仅在 `options.reasoning` 为字符串时的 `reasoning`。提供商原生的 reasoning 对象会被忽略。
- 结束属性：`stop`、`usage.input`、`usage.output`、`usage.cache_read`、`usage.cache_write`、`cost.total`，以及可选的 `response.id`。`stop: "error"` 会设置错误状态，固定类别为 `provider_error`，并把 `AssistantMessage.errorMessage` 截断到 500 个字符（缺失时为空）。取消会保持状态 `ok`，`stop: "aborted"`。
- `pi.ai.first_chunk` 标记第一个规范化事件，包括建立阶段的错误。每个完成的文本、思考或工具调用块都会发出带 `type`、`index` 和 `chars` 的 `pi.ai.block`；只有工具调用包含 `tool`。字符计数使用 JavaScript 字符串长度；工具计数累加参数 delta 的长度，而不序列化参数。

当 `options.telemetry.metrics` 可用时，相同的请求会记录指标：

| 指标 | 单位 | 属性 |
| --- | --- | --- |
| `pi.ai.request.duration` | `ms` | `provider`, `model`, `stop` |
| `pi.ai.first_chunk.duration` | `ms` | `provider`, `model` |
| `pi.ai.tokens` | `token` | `provider`, `model`, `kind` (`input`, `output`, `cache_read`, `cache_write`) |
| `pi.ai.cost` | `USD` | `provider`, `model` |

时长使用 `performance.now()`。pending/deferred 轮询不增加 token 或成本；最终的 completed/error 轮询会。没有指标能力的父 span 仍然有效，只是不记录任何指标。适配器创建的 span 携带与其根相同的可选指标和传播能力。

遥测不会在属性/事件中记录 prompt、生成的文本、推理内容或参数。错误状态包含最多 500 个字符的提供商错误文本，其中可能含有敏感数据；请相应应用你的导出策略。遥测观察现有的转发路径，不额外增加流消费者或逐 delta 事件。响应标识符和错误消息永远不会成为指标属性。

## 错误处理

流返回后的请求失败从不抛出：当请求以错误结束（包括中止和工具调用校验错误）时，流式 API 发出 error 事件，最终消息携带详细信息。建立阶段的失败可能发出不带 `start` 的 `error`；生成开始后的失败会发出 `start`、任何已观察到的更新，然后发出 `error`。直接调用 API 的 `streamSimple()` 在缺少请求认证时同步抛出异常：

```typescript
// In streaming
for await (const event of s) {
  if (event.type === 'error') {
    // event.reason is either "error" or "aborted"
    // event.error is the AssistantMessage with partial content
    console.error(`Error (${event.reason}):`, event.error.errorMessage);
    console.log('Partial content:', event.error.content);
  }
}

// The final message will have the error details
const message = await s.result();
if (message.stopReason === 'error' || message.stopReason === 'aborted') {
  console.error('Request failed:', message.errorMessage);
  // message.content contains any partial content received before the error
  // message.usage contains partial token counts and costs
}
```

使用提供商集合时，认证失败（OAuth 刷新失败、未知提供商）会作为带 `stopReason: "error"` 的流错误暴露。直接调用 API 的 `streamSimple()` 则在缺少所需认证时同步抛出。

### 中止请求

abort signal 让你取消正在进行的请求。被中止的请求 `stopReason === 'aborted'`：

```typescript
const controller = new AbortController();

// Abort after 2 seconds
setTimeout(() => controller.abort(), 2000);

const s = models.stream(model, {
  messages: [{ role: 'user', content: 'Write a long story', timestamp: Date.now() }]
}, {
  signal: controller.signal
});

for await (const event of s) {
  if (event.type === 'text_delta') {
    process.stdout.write(event.delta);
  } else if (event.type === 'error') {
    // event.reason tells you if it was "error" or "aborted"
    console.log(`${event.reason === 'aborted' ? 'Aborted' : 'Error'}:`, event.error.errorMessage);
  }
}

// Get results (may be partial if aborted)
const response = await s.result();
if (response.stopReason === 'aborted') {
  console.log('Request was aborted:', response.errorMessage);
  console.log('Partial content received:', response.content);
  console.log('Tokens used:', response.usage);
}
```

### 中止后继续

被中止的消息可以加入对话上下文，并在后续请求中继续：

```typescript
const context = {
  messages: [
    { role: 'user', content: 'Explain quantum computing in detail', timestamp: Date.now() }
  ]
};

// First request gets aborted after 2 seconds
const controller1 = new AbortController();
setTimeout(() => controller1.abort(), 2000);

const partial = await models.complete(model, context, { signal: controller1.signal });

// Add the partial response to context
context.messages.push(partial);
context.messages.push({ role: 'user', content: 'Please continue', timestamp: Date.now() });

// Continue the conversation
const continuation = await models.complete(model, context);
```

### 调试提供商负载

用 `onPayload` 回调检查发送给提供商的请求负载。这适合调试请求格式问题或提供商校验错误。

```typescript
const response = await models.complete(model, context, {
  onPayload: (payload) => {
    console.log('Provider payload:', JSON.stringify(payload, null, 2));
  }
});
```

该回调被 `stream`、`complete`、`streamSimple` 和 `completeSimple` 支持。

### 观察提供商流事件

用 `onProviderStreamEvent` 检查 Pi 不会包含在 `AssistantMessage` 中的提供商特有字段。回调收到适配器在 Pi 规范化之前可用的已解析事件。请把该事件视为只读，因为修改会影响规范化。它不保证是原始 HTTP 字节或 SSE 帧。

```typescript
const openRouterModel = models.getModel('openrouter', 'openrouter/auto')!;
const response = await models.complete(openRouterModel, context, {
  headers: { "X-OpenRouter-Metadata": "enabled" },
  onProviderStreamEvent: (data) => {
    const chunk = data as Record<string, unknown>;
    if (chunk.openrouter_metadata) {
      console.log(chunk.openrouter_metadata);
    }
  },
});
```

回调按流顺序等待，因此慢回调会延迟流消费，抛出的错误会让请求失败。基于 SDK 的适配器只能暴露其 SDK 保留的字段。

## 自定义提供商

### createProvider()

`createProvider()` 从部件构建提供商：标识、认证、模型列表和 API 实现（聊天模型用 `api`，图像生成用 `images`，分类用 `classifiers`；至少需要其一，见[图像生成](#image-generation)）。用它来接入本地推理服务器、代理或任何 OpenAI/Anthropic 兼容端点：

```typescript
import { createModels, createProvider, envApiKeyAuth, type Model } from '@earendil-works/pi-ai';
import { openAICompletionsApi } from '@earendil-works/pi-ai/api/openai-completions.lazy';

const ollamaModel: Model<'openai-completions'> = {
  id: 'llama-3.1-8b',
  name: 'Llama 3.1 8B (Ollama)',
  api: 'openai-completions',
  provider: 'ollama',
  baseUrl: 'http://localhost:11434/v1',
  reasoning: false,
  input: ['text'],
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  contextWindow: 128000,
  maxTokens: 32000
};

const ollama = createProvider({
  id: 'ollama',
  name: 'Ollama',
  baseUrl: 'http://localhost:11434/v1',
  // Every provider declares auth; keyless local servers resolve as configured with no key.
  auth: { apiKey: { name: 'Ollama', resolve: async () => ({ auth: {} }) } },
  models: [ollamaModel],
  api: openAICompletionsApi(),
});

const models = createModels();
models.setProvider(ollama);

await models.complete(models.getModel('ollama', 'llama-3.1-8b')!, context);
```

对于有真实 key 的提供商，`envApiKeyAuth(displayName, envVars)` 提供标准行为（优先存储的凭据，然后是第一个已设置的环境变量）：

```typescript
const proxy = createProvider({
  id: 'my-proxy',
  auth: { apiKey: envApiKeyAuth('My proxy API key', ['MY_PROXY_API_KEY']) },
  models: [/* ... */],
  api: openAICompletionsApi(),
});
```

混合 API 的提供商传入以 `model.api` 为键的映射；每个模型分派到其 API 的实现：

```typescript
import { anthropicMessagesApi } from '@earendil-works/pi-ai/api/anthropic-messages.lazy';
import { openAIResponsesApi } from '@earendil-works/pi-ai/api/openai-responses.lazy';

const gateway = createProvider({
  id: 'my-gateway',
  auth: { apiKey: envApiKeyAuth('Gateway key', ['GATEWAY_API_KEY']) },
  models: [/* models with api: 'anthropic-messages' or 'openai-responses' */],
  api: {
    'anthropic-messages': anthropicMessagesApi(),
    'openai-responses': openAIResponsesApi(),
  },
});
```

提供商范围的端点或请求转换应放在提供商的 API 实现中：包装你作为 `api` 传入的 `ProviderStreams`，让每个请求在分派前经过该转换。Cloudflare 提供商就这样从已解析的提供商环境变量中实例化账号/网关端点占位符：

```typescript
function tenantStreams(streams: ProviderStreams): ProviderStreams {
  const withTenant = (model: Model<Api>) => ({ ...model, baseUrl: model.baseUrl.replace('{tenant}', tenantId) });
  return {
    stream: (model, context, options) => streams.stream(withTenant(model), context, options),
    streamSimple: (model, context, options) => streams.streamSimple(withTenant(model), context, options),
  };
}

const tenantGateway = createProvider({
  id: 'tenant-gateway',
  auth: { apiKey: envApiKeyAuth('Gateway key', ['GATEWAY_API_KEY']) },
  models: [/* ... */],
  api: tenantStreams(openAICompletionsApi()),
});
```

动态模型列表使用 `fetchModels`，它可以返回所有类型的模型。`Models.refresh()` 会刷新每个已配置的动态提供商，并传入其有效的 API key 或刷新后的 OAuth 凭据。`ModelsStore` 持久化动态目录；两个存储都默认为内存实现。它的 `read`、`write` 和 `delete` 操作接受可选的取消，`Models` 会把这些等待绑定到提供商刷新时的 signal。

```typescript
const models = createModels({ credentials, modelsStore });
const llamacpp = createProvider({
  id: 'llamacpp',
  auth: { apiKey: { name: 'llama.cpp', resolve: async () => ({ auth: {} }) } },
  models: [],
  fetchModels: async ({ signal }) => fetchModelsFromServer('http://localhost:9931', signal),
  api: openAICompletionsApi(),
});

models.setProvider(llamacpp);
const result = await models.refresh({ signal });
if (result.aborted) console.log('refresh cancelled');
for (const [provider, error] of result.errors) console.error(provider, error);
```

`Models.refresh()` 在省略可选 signal 时无限制。提供商总是收到具体的 `RefreshModelsContext.signal`，并且必须对网络请求和其他阻塞性工作遵守它。当调用方提供 signal 时，即使自定义提供商不配合，`Models.refresh()` 也会在取消后立即返回 `aborted: true`；但提供商仍必须遵守该 signal 才能停止其底层工作。

用 `models.refresh({ providers: ['openrouter'] })` 把工作限制在选定的提供商，用 `models.refresh({ allowNetwork: false })` 在不访问网络的情况下恢复持久化的目录，或用 `models.refresh({ force: true })` 绕过提供商的鲜度检查。模型读取保持同步，返回最近恢复或刷新的列表。

`createProvider()` 自动处理动态发布和持久化。手写的 `Provider.refreshModels()` 实现会收到只读的 `context.stored` 快照，并通过 `context.publish({ persist?, update? })` 发布。省略 `persist` 表示不改动存储，传入 `ModelsStoreEntry` 则写入它，传入 `persist: null` 则删除它。`ModelsStoreEntry.models` 包含所有类型的模型。发布有代数检查；请把同步的内存目录变更放在 `update` 中，而不要在发布前直接修改状态。

自定义模型可以携带 `headers`（例如位于机器人检测之后的代理）和 `compat` 标志。`Models.getAuth(model)` 包含这些模型请求头，流方法会在显式请求头和 `transformHeaders` 之前合并它们。见 [OpenAI 兼容性设置](#openai-compatibility-settings)。

`developer` 角色是 OpenAI 在推理模型上对 `system` 的替代，而许多其他 OpenAI 兼容服务器会拒绝它。因此 `openai-completions` 会把系统消息（系统提示和对话中途的系统消息）作为 `system` 发送，除非端点是 `api.openai.com`。设置 `compat.supportsDeveloperRole` 可以覆盖这一点。如果服务器不支持 `reasoning_effort`，把 `compat.supportsReasoningEffort` 设为 `false`。这通常适用于 Ollama、vLLM、SGLang 以及类似的 OpenAI 兼容服务器。

用模型级的 `thinkingLevelMap` 描述模型特有的思考控制。键是 pi 的思考等级（`off`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`）。到 `high` 为止的标准等级缺失时使用提供商默认值；`xhigh` 和 `max` 是需显式启用的，要求有非 null 的映射项。字符串值会发送给提供商，`null` 表示该等级不受支持，映射可以跳过等级。

```typescript
const ollamaReasoningModel: Model<'openai-completions'> = {
  id: 'gpt-oss:20b',
  name: 'GPT-OSS 20B (Ollama)',
  api: 'openai-completions',
  provider: 'ollama',
  baseUrl: 'http://localhost:11434/v1',
  reasoning: true,
  input: ['text'],
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  contextWindow: 131072,
  maxTokens: 32000,
  thinkingLevelMap: {
    minimal: null,
    low: null,
    medium: null,
    high: 'high',
    xhigh: null,
  },
  compat: {
    supportsDeveloperRole: false,
    supportsReasoningEffort: false,
  }
};
```

### 直接调用 API 实现

这些 API 实现可以单独导入。每个模块恰好导出 `stream` 和 `streamSimple`，带该 API 的完整选项类型。直接调用会绕过提供商认证和上下文规范化——请显式传入 `apiKey`，并用 `normalizeContext()` 包装上下文：

```typescript
import { normalizeContext } from '@earendil-works/pi-ai';
import { stream } from '@earendil-works/pi-ai/api/anthropic-messages';

const s = stream(claudeModel, normalizeContext(context), {
  apiKey: process.env.ANTHROPIC_API_KEY,
  thinkingEnabled: true,
  thinkingBudgetTokens: 2048,
});
```

内置 API 实现位于 `./api/<api-id>` 下：

| API id | 选项类型 |
|--------|--------------|
| `anthropic-messages` | `AnthropicOptions` |
| `openai-completions` | `OpenAICompletionsOptions` |
| `openai-responses` | `OpenAIResponsesOptions` |
| `openai-codex-responses` | `OpenAICodexResponsesOptions` |
| `azure-openai-responses` | `AzureOpenAIResponsesOptions` |
| `google-generative-ai` | `GoogleOptions` |
| `google-vertex` | `GoogleVertexOptions` |
| `mistral-conversations` | `MistralOptions` |
| `bedrock-converse-stream` | `BedrockOptions` |

导入某个实现模块会加载其 SDK。`./api/<id>.lazy` 包装器（提供商工厂使用）在运行时或打包器支持动态导入分块时，会将该加载推迟到首次请求。旧版本中的旧式原始 API 子路径（`./anthropic`、`./google`、`./mistral`、`./openai-completions` 等）已移除；请使用 `@earendil-works/pi-ai/api/<api-id>`。

**Anthropic 消息线程：** 设置了 `sessionId` 且 `cacheRetention` 不为 `"none"` 时，Anthropic 请求会在服务器上从先前的回复继续（`message-threads-2026-08-12` beta），只发送新消息。当请求中更早的任何内容发生变化，或服务器无法继续时，则发送完整请求。token 计数和 prompt 缓存不变。默认仅在 `api.anthropic.com` 上的 `anthropic` 提供商启用；设置 `compat.supportsMessageThreads` 可以改变这一点，例如对转发 `thread` 字段的网关。对重复先前请求的请求（例如缓存预热）设置 `disableContinuation: true`。会话结束时调用 `cleanupSessionResources(sessionId)`。

### OpenAI 兼容性设置

`openai-completions` API 被许多提供商实现，差异很小。默认情况下，库会为一小组已知的 OpenAI 兼容提供商（Cerebras、xAI、Chutes、DeepSeek、NVIDIA NIM、Together AI、zAi、OpenCode、Cloudflare Workers AI 等）根据 `baseUrl` 自动检测兼容性设置。对于自定义代理或未知端点，你可以通过 `compat` 字段覆盖这些设置。对于 `openai-responses` 模型，compat 字段支持 Responses 特有的标志。

```typescript
interface OpenAICompletionsCompat {
  supportsStore?: boolean;           // Whether provider supports the `store` field (default: true)
  supportsDeveloperRole?: boolean;   // Send system messages of reasoning models as `developer` instead of `system` (default: true only for `api.openai.com`)
  supportsReasoningEffort?: boolean; // Whether provider supports `reasoning_effort` (default: true)
  supportsUsageInStreaming?: boolean; // Whether provider supports `stream_options: { include_usage: true }` (default: true)
  supportsStrictMode?: boolean;      // Whether provider supports `strict` in tool definitions (default: false; enabled in metadata for capable built-in models)
  supportsOpenAIGrammarTools?: boolean; // Whether to emit OpenAI custom Lark/regex grammar tools; false falls back to normal function tools (default: false; the generated catalog enables it for capable models)
  supportsMidConvoSystemMessages?: boolean; // Whether the model accepts system messages after the conversation started; false folds them into the leading prompt (default: false; the generated catalog enables it for verified models)
  supportsMidConvoToolAdditions?: boolean; // Whether system messages can add tools mid-conversation via Kimi-style `tools` system messages; requires supportsMidConvoSystemMessages (default: false)
  sendSessionAffinityHeaders?: boolean; // Send session-affinity data from `sessionId` (default: true for OpenRouter, false otherwise)
  sessionAffinityFormat?: 'openai' | 'openai-nosession' | 'openrouter'; // Format for session affinity: 'openai' uses `prompt_cache_key`, `session_id`, `x-client-request-id`, and `x-session-affinity`; 'openai-nosession' uses `prompt_cache_key`, `x-client-request-id`, and `x-session-affinity`; 'openrouter' uses `x-session-id` (default: auto-detected)
  maxTokensField?: 'max_completion_tokens' | 'max_tokens';  // Which field name to use (default: max_completion_tokens)
  requiresToolResultName?: boolean;  // Whether tool results require the `name` field (default: false)
  requiresAssistantAfterToolResult?: boolean; // Whether tool results must be followed by an assistant message (default: false)
  requiresNonNullAssistantContent?: boolean; // Whether replayed assistant messages with no text must send "" instead of null content (default: false)
  requiresThinkingAsText?: boolean;  // Whether thinking blocks must be converted to text (default: false)
  requiresReasoningContentOnAssistantMessages?: boolean; // Whether all replayed assistant messages must include empty reasoning_content when reasoning is enabled (default: auto-detected for DeepSeek)
  thinkingFormat?: 'openai' | 'openrouter' | 'deepseek' | 'together' | 'baseten' | 'zai' | 'qwen' | 'chat-template' | 'qwen-chat-template' | 'string-thinking'; // Format for reasoning param: 'openai' uses reasoning_effort, 'openrouter' uses reasoning: { effort }, 'deepseek' uses thinking: { type } plus reasoning_effort when supported, 'together' uses reasoning: { enabled } plus reasoning_effort when supported, 'baseten' uses configurable chat_template_args plus reasoning_effort when supported, 'zai' uses thinking: { type }, 'qwen' uses enable_thinking, 'chat-template' uses configurable chat_template_kwargs, 'qwen-chat-template' uses chat_template_kwargs.enable_thinking and preserve_thinking, 'string-thinking' uses top-level thinking (default: openai)
  chatTemplateKwargs?: Record<string, string | number | boolean | null | { '$var': 'thinking.enabled' | 'thinking.effort' | 'thinking.budget'; omitWhenOff?: boolean }>; // chat_template_kwargs values; use $var for pi-controlled thinking values
  chatTemplateArgs?: Record<string, string | number | boolean | null | { '$var': 'thinking.enabled' | 'thinking.effort' | 'thinking.budget'; omitWhenOff?: boolean }>; // chat_template_args values for thinkingFormat: 'baseten'; use $var for pi-controlled thinking values
  thinkingTokenBudgetField?: 'thinking_token_budget' | 'thinking_budget' | 'thinking_budget_tokens'; // Top-level field that caps reasoning tokens from thinkingBudgets (vLLM / Qwen / llama.cpp). Off by default.
  supportsThinkingTokenBudget?: boolean; // Alias for thinkingTokenBudgetField: 'thinking_token_budget' (vLLM). Prefer thinkingTokenBudgetField. Default: false.
  cacheControlFormat?: 'anthropic';  // Anthropic-style cache_control on system prompt, last tool, and last user/assistant text content
  openRouterRouting?: OpenRouterRouting; // OpenRouter routing preferences (default: {})
  vercelGatewayRouting?: VercelGatewayRouting; // Vercel AI Gateway routing preferences (default: {})
}

interface OpenAIResponsesCompat {
  supportsDeveloperRole?: boolean;   // Whether provider supports `developer` role vs `system` (default: true)
  sessionAffinityFormat?: 'openai' | 'openai-nosession' | 'openrouter'; // Session-affinity header format: 'openai' sends `session_id` and `x-client-request-id`; 'openai-nosession' sends `x-client-request-id`; 'openrouter' sends `x-session-id`. Does not affect the `prompt_cache_key` body param (default: auto-detected)
  supportsLongCacheRetention?: boolean; // Whether provider supports `prompt_cache_retention: "24h"` (default: true)
  supportsStrictMode?: boolean;      // Whether provider supports strict JSON-schema function tools (default: false; enabled in metadata for built-in OpenAI models)
  supportsOpenAIGrammarTools?: boolean; // Whether to emit OpenAI custom Lark/regex grammar tools; false falls back to normal function tools (default: false; the generated catalog enables it for capable models)
}
```

启用 prompt 缓存时，OpenRouter 请求会从 `sessionId` 发送 `x-session-id`。除非显式把 `sendSessionAffinityHeaders` 设为 false，Chat Completions 和 Anthropic Messages 都会自动检测 OpenRouter 端点。在 Anthropic 兼容模型上，`sessionAffinityFormat: "openrouter"` 选择 `x-session-id`；未设置时使用现有的 `x-session-affinity` 格式。显式请求头优先于生成的请求头。

如果未设置 `compat`，库回退到基于 URL 的检测。如果 `compat` 只设置了部分字段，未指定的字段使用检测到的默认值。这适用于：

- **LiteLLM 代理**：可能不支持 `store` 字段
- **自定义推理服务器**：可能使用非标准字段名
- **自托管端点**：功能支持可能不同

## 测试用的 Faux 提供商

`fauxProvider()` 构建一个带脚本化响应的内存提供商，用于测试和演示：

```typescript
import {
  createModels,
  fauxAssistantMessage,
  fauxProvider,
  fauxText,
  fauxThinking,
  fauxToolCall,
} from '@earendil-works/pi-ai';

const faux = fauxProvider({
  tokensPerSecond: 50 // optional
});

const models = createModels();
models.setProvider(faux.provider);

const model = faux.getModel();
const context = {
  messages: [{ role: 'user', content: 'Summarize package.json and then call echo', timestamp: Date.now() }]
};

faux.setResponses([
  fauxAssistantMessage([
    fauxThinking('Need to inspect package metadata first.'),
    fauxToolCall('echo', { text: 'package.json' })
  ], { stopReason: 'toolUse' })
]);

const first = await models.complete(model, context, {
  sessionId: 'session-1',
  cacheRetention: 'short'
});
context.messages.push(first);

context.messages.push({
  role: 'toolResult',
  toolCallId: first.content.find((block) => block.type === 'toolCall')!.id,
  toolName: 'echo',
  content: [{ type: 'text', text: 'package.json contents here' }],
  isError: false,
  timestamp: Date.now()
});

faux.setResponses([
  fauxAssistantMessage([
    fauxThinking('Now I can summarize the tool output.'),
    fauxText('Here is the summary.')
  ])
]);

const s = models.stream(model, context);
for await (const event of s) {
  console.log(event.type);
}

// Optional: multiple faux models for model-switching tests
const multiModel = fauxProvider({
  provider: 'faux-multi',
  models: [
    { id: 'faux-fast', reasoning: false },
    { id: 'faux-thinker', reasoning: true }
  ]
});
models.setProvider(multiModel.provider);
const thinker = multiModel.getModel('faux-thinker');

console.log(thinker?.reasoning);
console.log(faux.getPendingResponseCount());
console.log(faux.state.callCount);
```

说明：
- 响应按请求开始的顺序从队列中消费。
- 如果队列为空，faux 提供商返回一条助手错误消息，`errorMessage: "No more faux responses queued"`。
- 用 `faux.setResponses([...])` 替换剩余队列，用 `faux.appendResponses([...])` 追加更多响应。
- `faux.models` 暴露所有 faux 模型。`faux.getModel()` 返回第一个，`faux.getModel(id)` 返回指定的那一个。
- 用 `fauxAssistantMessage(...)` 生成脚本化的助手回复。用 `fauxText(...)`、`fauxThinking(...)` 和 `fauxToolCall(...)` 构建内容块，无需手工填写底层字段。
- 用量按大约每 4 个字符 1 个 token 估算。存在 `sessionId` 且 `cacheRetention` 不为 `"none"` 时，会自动模拟 prompt 缓存的读取和写入。
- 工具调用参数通过 `toolcall_delta` 片段逐步流式传输。
- 默认情况下，每个流式片段在各自的微任务上发出。设置 `tokensPerSecond` 可按真实时间节奏投递片段。
- 预期用法是每个句柄一个确定性的脚本化流程。如果需要独立的并发流程，请创建具有不同 `provider` ID 的独立 faux 提供商。

## 跨提供商交接

该库支持在同一对话内无缝地在不同 LLM 提供商之间交接。这让你能在对话中途切换模型并保留上下文，包括文本、工具调用和工具结果。

当一个提供商的消息被发送到另一个提供商时，库会自动转换它们以保持兼容：

- **用户消息和工具结果消息**原样传递
- **来自同一提供商、API 和模型的助手消息**原样保留，包括思考块
- **来自不同模型的助手消息**会丢弃其思考块。签名和加密推理只对产生它们的模型有效，而作为纯文本发送的可读思考会让新模型把它当作回复的一部分
- **工具调用和普通文本**原样保留

```typescript
import { createModels, type Context } from '@earendil-works/pi-ai';
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';
import { openaiProvider } from '@earendil-works/pi-ai/providers/openai';
import { googleProvider } from '@earendil-works/pi-ai/providers/google';

const models = createModels();
models.setProvider(anthropicProvider());
models.setProvider(openaiProvider());
models.setProvider(googleProvider());

const context: Context = { messages: [] };

// Start with Claude
const claude = models.getModel('anthropic', 'claude-sonnet-4-5')!;
context.messages.push({ role: 'user', content: 'What is 25 * 18?', timestamp: Date.now() });
context.messages.push(await models.completeSimple(claude, context, { reasoning: 'medium' }));

// Switch to GPT-5 - it sees Claude's answer, but not Claude's thinking
const gpt5 = models.getModel('openai', 'gpt-5-mini')!;
context.messages.push({ role: 'user', content: 'Is that calculation correct?', timestamp: Date.now() });
context.messages.push(await models.complete(gpt5, context));

// Switch to Gemini
const gemini = models.getModel('google', 'gemini-2.5-flash')!;
context.messages.push({ role: 'user', content: 'What was the original question?', timestamp: Date.now() });
const geminiResponse = await models.complete(gemini, context);
```

所有提供商都能处理来自其他提供商的消息——文本、工具调用与结果（包括图像）、思考块（模型变化时丢弃），以及带部分内容的中止消息。这带来了灵活的工作流：从快速模型开始，切换到能力更强的模型处理复杂推理，或在提供商故障期间保持连续性。

## 系统消息

`Context.systemPrompt` 和 `Context.tools` 是前置系统消息的简写。公开入口（`Models.stream()`、`streamSimple()`、`complete()`、`completeSimple()`）接受 `Context` 并调用一次 `normalizeContext()`；它们之下的一切，包括 `Provider.stream()`、`ProviderStreams` 和 API 实现模块，都收到结果 `TranscriptContext`，其中只有 `messages`。消息记录（transcript）也可以在对话更靠后的位置携带系统消息，从而在不重写历史的情况下改变提示或工具集：

```typescript
interface SystemMessage {
  role: "system";
  content: string | TextContent[];             // leading: base prompt; later: added instructions
  sections?: Record<string, string | null>;    // named prompt sections; later messages patch by name, null removes
  toolsAdded?: Tool[];                         // tools that become available here
  toolsRemoved?: ToolReference[];              // tools that stop being available here
  timestamp: number;
}
```

每个区块（section）是不透明文本，在 `content` 之后原样呈现，之间以空行连接。让每个区块自身可界定（一个标签、一个标题），以便模型能把更新与原文关联起来。按顺序重放每个系统消息即可得到当前的提示和工具；重放辅助函数接受消息列表：

```typescript
import { getCurrentSystemPrompt, getCurrentTools } from "@earendil-works/pi-ai";

const messages: Message[] = [
  { role: "system", content: "You are helpful.", sections: { rules: "<rules>Be brief.</rules>" }, toolsAdded: [readTool], timestamp: 1 },
  { role: "user", content: "hi", timestamp: 2 },
  { role: "system", content: "", sections: { rules: "<rules>Be thorough.</rules>" }, toolsRemoved: [{ name: "read" }], timestamp: 3 },
];
getCurrentSystemPrompt(messages); // "You are helpful.\n\n<rules>Be thorough.</rules>"
getCurrentTools(messages);        // []
```

自定义的 `Provider` 或 `ProviderStreams` 实现以同样的方式从 `context.messages` 读取提示和工具；在该层不存在 `context.systemPrompt` 和 `context.tools`。

接受对话中途系统消息的模型（模型 compat 设置中的 `supportsMidConvoSystemMessages`，由生成的目录为已验证的模型设置）会就地接收每个后续系统消息，因此缓存的前缀保持完整；区块变更会按名称向模型呈现。其他所有模型收到 `collapseSystemMessages(transcript)`：把重放得到的提示和当前工具作为前置系统消息，后续系统消息被丢弃。同时设置了 `supportsMidConvoToolChanges` 的 Anthropic 模型会把工具变更作为原生块发送（`inline-tools-2026-09-15` beta）：顶层工具列表保存初始工具加上一个稳定的延迟占位符，且永不改变；后续工具在 `tool_addition` 块中按值定义（以已存在名称给出的新定义会替换旧定义），移除则是 `tool_removal` 引用，因此工具变更不会使 prompt 缓存失效。这要求至少有一个初始工具；否则当前工具列表会连同系统文本一起在顶层发送。支持 `supportsAdditionalTools` 的 OpenAI Responses 模型在 `additional_tools` 项中声明每个工具，类似 Codex：初始工具放在输入开头的一项中，后续新增和重定义放在其消息处，没有顶层工具列表。后续项会替换更早项中同名的定义，但不能替换顶层工具或移除任何工具，因此移除以文本形式宣布，后续更新会重述仍然不可用的工具，对被移除工具的调用会在执行时失败。只支持 `supportsToolSearch` 的 OpenAI Responses 模型，以及支持 `supportsMidConvoToolAdditions` 的 Kimi 模型，会把新工具锚定在其消息处；一次移除或重新声明的名称会将该点之前的工具状态一次性移入顶层列表。其他所有情况都在顶层发送当前工具列表。

## 上下文序列化

`Context` 对象可以用标准 JSON 方法轻松序列化和反序列化，因此持久化对话、实现聊天历史或在服务之间传递上下文都很简单：

```typescript
const context: Context = {
  systemPrompt: 'You are a helpful assistant.',
  messages: [
    { role: 'user', content: 'What is TypeScript?', timestamp: Date.now() }
  ]
};

const model = models.getModel('openai', 'gpt-4o-mini')!;
const response = await models.complete(model, context);
context.messages.push(response);

// Serialize the entire context
const serialized = JSON.stringify(context);

// Save to database, localStorage, file, etc.
localStorage.setItem('conversation', serialized);

// Later: deserialize and continue the conversation
const restored: Context = JSON.parse(localStorage.getItem('conversation')!);
restored.messages.push({ role: 'user', content: 'Tell me more about its type system', timestamp: Date.now() });

// Continue with any model
const newModel = models.getModel('anthropic', 'claude-3-5-haiku-20241022')!;
const continuation = await models.complete(newModel, restored);
```

模型也是可序列化的普通数据——不附带函数或实现——因此持久化“这个对话用的是哪个模型”只需一次 `JSON.stringify`。

> **注意**：如果上下文包含图像（按图像输入一节所示编码为 base64），它们也会被序列化。

## 浏览器用法

该库支持浏览器环境。核心入口和提供商工厂无副作用，可以干净地打包。浏览器中没有环境变量，因此请显式传入 API key——或注入一个 `CredentialStore`（例如基于 localStorage 的实现），让提供商认证从存储的凭据解析：

```typescript
import { createModels } from '@earendil-works/pi-ai';
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';

const models = createModels();
models.setProvider(anthropicProvider());

const model = models.getModel('anthropic', 'claude-3-5-haiku-20241022')!;
const response = await models.complete(model, {
  messages: [{ role: 'user', content: 'Hello!', timestamp: Date.now() }]
}, {
  apiKey: 'your-api-key'
});
```

> **安全警告**：在前端代码中暴露 API key 很危险。任何人都能提取并滥用你的 key。仅将此方式用于内部工具或演示。生产应用请使用后端代理来保管 API key。

浏览器兼容性说明：

- 浏览器环境不支持 Amazon Bedrock（`bedrock-converse-stream`）。它仍可能出现在模型列表中；调用会在运行时失败。
- OAuth 登录流程仅支持 Node。它们通过打包器无法静态分析的导入惰性加载，因此注册支持 OAuth 的提供商不会把仅 Node 的代码拉进浏览器 bundle——只有真正登录时才会。
- 如果需要在 Web 应用中使用 Bedrock 或基于 OAuth 的认证，请使用服务端代理或后端服务。

## 打包与 Tree Shaking

为了更小的 bundle 和低开销的非打包脚本，只导入模型运行时和你需要的提供商：

```typescript
import { createModels } from '@earendil-works/pi-ai/models';
import { openaiProvider } from '@earendil-works/pi-ai/providers/openai';

const models = createModels();
models.setProvider(openaiProvider());
```

规则：

- `@earendil-works/pi-ai/models` 导出模型运行时（`createModels`、`createProvider`、模型辅助函数及其类型），不含 schema 校验、内置目录或 SDK 实现。其他类型仍可通过 `import type` 从根入口导入。
- `@earendil-works/pi-ai` 是核心入口，不导入内置目录、真实提供商工厂或 SDK 实现，但它会急切导入 schema 校验（pi-schema）。未打包的 Node 脚本不会 tree-shake 其未使用的导出；如果只需要这些，优先使用 `./models`、`./providers/faux` 和特定的 `./utils/*` 子路径。
- `@earendil-works/pi-ai/providers/<provider>` 只导入该提供商的目录和惰性 API 包装器。
- `@earendil-works/pi-ai/providers/all` 导入每个内置提供商工厂和所有目录。仅在你需要完整内置集合时使用它。
- 配合代码分割，提供商 SDK 留在惰性 chunk 中，在首次请求时加载。
- 不启用代码分割时，打包器会把可达的惰性 API 实现折叠进单个 bundle。单提供商 bundle 因此包含该提供商的 SDK；`providers/all` 包含所有静态可见的 SDK。Bedrock 是例外：其 AWS SDK 实现通过仅 Node 的、打包器无法静态分析的导入加载。
- 直接导入 `@earendil-works/pi-ai/api/<api-id>` 会立即加载该 API 实现及其 SDK。

在新的打包应用中避免使用 `@earendil-works/pi-ai/compat`；它保留旧的全局 API，并导入完整的内置目录面。

对于单文件 Node ESM bundle，某些 SDK 依赖内部仍可能使用动态 CommonJS `require()`。如果看到 `Dynamic require of "child_process" is not supported` 之类的错误，请在 bundle 中加入 Node `require` shim。使用 esbuild 时：

```bash
esbuild app.js --bundle --platform=node --format=esm \
  --banner:js='import { createRequire } from "module";const require = createRequire(import.meta.url);' \
  --outfile=app.bundle.js
```

这只适用于 Node bundle；它不是浏览器或 Cloudflare Workers 的变通方案。

Bedrock 仅支持 Node。像其他提供商一样添加它：

```typescript
import { createModels } from '@earendil-works/pi-ai';
import { amazonBedrockProvider } from '@earendil-works/pi-ai/providers/amazon-bedrock';

const models = createModels();
models.setProvider(amazonBedrockProvider());
```

在常规 Node 包用法和代码分割的 bundle 中，Bedrock 会惰性加载其 AWS SDK 实现。对于必须包含 Bedrock 支持的独立单文件 bundle，请显式注册实现模块：

```typescript
import { setBedrockProviderModule } from '@earendil-works/pi-ai/api/bedrock-converse-stream.lazy';
import { bedrockProviderModule } from '@earendil-works/pi-ai/bedrock-provider';

setBedrockProviderModule(bedrockProviderModule);
```

该显式覆盖会把 AWS SDK 打包进来。没有它，Bedrock 的不透明运行期导入会期望包的 Bedrock 实现文件在运行时可用。

在动态导入处分割的 Node bundle（esbuild `splitting: true`）可以把 Bedrock 和 OAuth 登录流程留在 bundle 内但保持惰性：用字面量动态导入注册加载器，打包器会把它们变成首次使用时加载的 chunk：

```typescript
import { registerLazyBedrockProvider } from '@earendil-works/pi-ai/lazy-bedrock-provider';
import { registerLazyOAuthFlows } from '@earendil-works/pi-ai/lazy-oauth';

registerLazyBedrockProvider();
registerLazyOAuthFlows();
```

这两个模块都仅支持 Node；永远不要把它们导入浏览器 bundle。

### 提供商范围的环境变量覆盖

在流选项里传入 `env`，把提供商配置限定到某个请求。`env` 中的值会先于进程环境变量用于提供商认证和配置，例如 Cloudflare 账号 ID、Azure OpenAI 设置、Vertex 的 project/location、Bedrock 设置、`PI_CACHE_RETENTION` 以及 `HTTP_PROXY`/`HTTPS_PROXY`。

```typescript
const models = builtinModels();
const model = models.getModel('cloudflare-ai-gateway', 'workers-ai/@cf/zai-org/glm-5.3')!;

const response = await models.complete(model, context, {
  env: {
    CLOUDFLARE_API_KEY: '...',
    CLOUDFLARE_ACCOUNT_ID: 'account-id',
    CLOUDFLARE_GATEWAY_ID: 'gateway-id'
  }
});
```

当一个进程需要针对每个请求使用不同的提供商设置，或环境中的变量不应泄漏到某次提供商调用时，使用它。

## OAuth 提供商

多个提供商支持 OAuth 认证而非静态 API key：

- **Anthropic**（Claude Pro/Max 订阅）
- **OpenAI**（Sign in with ChatGPT：使用 ChatGPT 订阅访问 OpenAI API）
- **OpenAI Codex**（ChatGPT Plus/Pro 订阅，可访问 GPT-5.x Codex 模型）
- **GitHub Copilot**（Copilot 订阅）
- **OpenRouter**（OAuth PKCE，签发由用户控制的 API key）
- **Google AI Ultra 套餐**（需要你自己应用的 Google 客户端，见下文）

上述每个提供商都在 `provider.auth.oauth` 上携带一个 `OAuthAuth`，包含三个操作：`login(interaction)` 使用提供商中立的 `AuthInteraction.prompt()`/`notify()` 协议并返回一个凭据；`refresh(credential, signal)` 在适用时刷新即将过期的凭据；`toAuth(credential)` 派生请求认证（GitHub Copilot 按账号的 base URL 就来自这里）。提供商的登录交互和刷新调用总是携带具体的 abort signal。刷新是自动的：`models.getAuth(providerId)` 和请求路径会在凭据存储的锁下刷新过期 token，因此并发的请求和进程无法重复刷新。OpenRouter 的 OAuth 流程则返回一个永久 API key，因此其刷新操作是空操作。

```typescript
import { createModels } from '@earendil-works/pi-ai';
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';

const models = createModels({ credentials: myStore }); // persistent CredentialStore
models.setProvider(anthropicProvider());

// Login: Models drives the flow and persists the credential
await models.login('anthropic', 'oauth', {
  prompt: async (p) => {
    // p.type: 'text' | 'secret' | 'select' | 'manual_code'
    // manual_code prompts race a local callback server; p.signal aborts them when the server wins
    return await askUser(p.message);
  },
  notify: (event) => {
    // event.type: 'info' | 'auth_url' | 'device_code' | 'progress'
    if (event.type === 'info') {
      console.log(event.message);
      for (const link of event.links ?? []) console.log(`${link.label ?? 'More information'}: ${link.url}`);
    }
    if (event.type === 'auth_url') console.log(`Open: ${event.url}`);
    if (event.type === 'device_code') console.log(`Code: ${event.userCode} at ${event.verificationUri}`);
    if (event.type === 'progress') console.log(event.message);
  },
});

// From here on, requests resolve and refresh the token automatically
const model = models.getModel('anthropic', 'claude-sonnet-4-5')!;
await models.complete(model, context);

// Logout
await models.logout('anthropic');
```

Google AI Ultra 套餐提供商不在 `builtinProviders()` 中。Google 逐个批准每个应用的 OAuth 客户端，不允许应用共用同一个，因此 pi-ai 不附带任何客户端。在你自己的 Google Cloud 项目里注册一个 `Desktop app` 客户端，让 Google 批准它，然后用它添加提供商。Google 还会通过 `User-Agent`（`<app>/<version>`）识别应用，因此请设置你应用的标识（见[客户端标识](#client-identity)）：

```typescript
import { googleAiUltraProvider } from '@earendil-works/pi-ai/providers/google-ai-ultra';

models.setProvider(googleAiUltraProvider({ clientId: '<your client id>', clientSecret: '<your client secret>' }));
```

### Vertex AI

Vertex AI 模型支持 Google Cloud API key 或 Application Default Credentials（ADC）。其提供商自有的 API-key 登录流程可以配置任一方式：

- **API key**：设置 `GOOGLE_CLOUD_API_KEY`，或在调用选项中传入 `apiKey`。
- **本地开发（ADC）**：运行 `gcloud auth application-default login`
- **CI/生产（ADC）**：设置 `GOOGLE_APPLICATION_CREDENTIALS` 指向服务账号 JSON key 文件

使用 ADC 时，还要设置 `GOOGLE_CLOUD_PROJECT`（或 `GCLOUD_PROJECT`）和 `GOOGLE_CLOUD_LOCATION`。你也可以在调用选项中传入 `project`/`location`。使用 `GOOGLE_CLOUD_API_KEY` 时不需要 `project` 和 `location`。

```bash
# Local (uses your user credentials)
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT="my-project"
export GOOGLE_CLOUD_LOCATION="us-central1"

# CI/Production (service account key file)
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
```

官方文档：[Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials)

### CLI 登录

最快的认证方式：

```bash
npx @earendil-works/pi-ai login              # interactive provider selection
npx @earendil-works/pi-ai login anthropic    # login to specific provider
npx @earendil-works/pi-ai list               # list available providers
```

凭据保存在当前目录的 `auth.json` 中。

### 程序化 OAuth

内置的登录和刷新流程是私有的提供商实现。请使用提供商自有的 `OAuthAuth`，它与 `CredentialStore` 组合，并通过 `Models` 获得加锁的自动刷新。`@earendil-works/pi-ai/oauth` 入口仅保留 coding-agent 扩展 OAuth 兼容性所需的类型声明。

提供商说明：

**OpenAI Codex**：已被 OpenAI 提供商上的 Sign in with ChatGPT 取代。需要 ChatGPT Plus 或 Pro 订阅。提供对 GPT-5.x Codex 模型的访问，具有扩展的上下文窗口和推理能力。当流选项中提供了 `sessionId` 且 `cacheRetention` 不为 `"none"` 时，库会自动处理基于会话的 prompt 缓存。你可以在流选项中把 `transport` 设为 `"sse"`、`"websocket"` 或 `"auto"`，以选择 Codex Responses 传输方式。在带 `sessionId` 且启用缓存保留时使用 WebSocket，连接会按会话复用，并在闲置 5 分钟后过期。结束时调用 `cleanupSessionResources(sessionId)`，以免池化连接让进程保持存活。

**Azure OpenAI (Responses)**：仅使用 Responses API。设置 `AZURE_OPENAI_API_KEY` 以及 `AZURE_OPENAI_BASE_URL` 或 `AZURE_OPENAI_RESOURCE_NAME`。`AZURE_OPENAI_BASE_URL` 同时支持 `https://<resource>.openai.azure.com` 和 `https://<resource>.cognitiveservices.azure.com`；根端点会自动规范化为 `.../openai/v1`。如需覆盖 API 版本，请使用 `AZURE_OPENAI_API_VERSION`（默认 `v1`）。部署名称默认被当作模型 ID，可用 `azureDeploymentName` 或 `AZURE_OPENAI_DEPLOYMENT_NAME_MAP` 覆盖，后者使用逗号分隔的 `model-id=deployment` 对（例如 `gpt-4o-mini=my-deployment,gpt-4o=prod`）。旧的基于部署的 URL 被有意设为不支持。

**GitHub Copilot**：如果遇到 "The requested model is not supported" 错误，请在 VS Code 中手动启用该模型：打开 Copilot Chat，点击模型选择器，选择该模型（警告图标），然后点击 "Enable"。

## 从旧的全局 API 迁移

更早的版本暴露了一个全局 API：`stream()`/`complete()` 通过全局注册表按 `model.api` 分派，同步的 `getModel()`/`getModels()`/`getProviders()` 目录读取，`registerApiProvider()`、`getEnvApiKey()`，以及按 API 的惰性流函数。这一接口原样保留在**兼容入口**上：

```typescript
// Before
import { getModel, complete } from '@earendil-works/pi-ai';

// After (verbatim behavior, one import-path change)
import { getModel, complete } from '@earendil-works/pi-ai/compat';
```

compat 是根入口的严格超集，因此文件可以整体切换导入路径。它将在未来的版本中移除；请迁移到 `createModels()` + 提供商工厂：

| 旧 | 新 |
|-----|-----|
| `getModel('openai', 'gpt-4o-mini')` | `models.getModel('openai', 'gpt-4o-mini')` 或 `providers/all` 中的 `getBuiltinModel()` |
| `getModels('anthropic')` / `getProviders()` | `models.getModels('anthropic')` / `models.getProviders()` 或 `getBuiltin*` |
| `stream(model, ctx, opts)`（注入环境变量 key） | `models.stream(model, ctx, opts)`（提供商认证解析） |
| `registerApiProvider({ api, stream, streamSimple })` | `createProvider({ id, auth, models, api })` + `models.setProvider()` |
| `getEnvApiKey('openai')` | `await models.getAuth(model.provider)` |
| `streamAnthropic(model, ctx, opts)` | 来自 `@earendil-works/pi-ai/api/anthropic-messages` 的 `stream`，或集合中的提供商 |
| `registerFauxProvider()` | `fauxProvider()` + `models.setProvider()` |
| `getImageModel('openrouter', id)` / `generateImages(model, ctx, { apiKey })` | `models.getModelOfType('image', 'openrouter', id)` / `models.generateImages(model, ctx)` |

短暂存在过的独立 `ImagesModels`/`ImagesProvider` 集合（`createImagesModels()`、`createImagesProvider()`、`openrouterImagesProvider()`、`builtinImagesModels()`）已移除：图像模型现在位于常规提供商上。把 `builtinImagesModels()` 换成 `builtinModels()`，`imagesModels.getModel()` 换成 `models.getModelOfType('image', ...)`，`createImagesProvider({ models, api })` 换成 `createProvider({ models, images })`。旧的复数图像类型名已移除；请使用 `ImageModel` 和 `ImageApi`，并在图像模型字面量中加上 `type: "image"`。

## 开发

### 新增提供商

新增一个 LLM 提供商需要改动多个文件。分层布局：API 实现位于 `src/api/`，提供商工厂位于 `src/providers/`，稳定的生成目录包装器位于 `src/providers/<id>.models.ts`，`src/models.generated.ts` 注册它们。本清单涵盖所有必要步骤：

#### 1. 核心类型（`src/types.ts`）

- 如果是新 API，把 API 标识符加入 `KnownApi`（例如 `"bedrock-converse-stream"`）
- 把提供商名称加入 `KnownProvider`（例如 `"amazon-bedrock"`）
- 把选项类型加入 `ApiOptionsMap`

#### 2. API 实现（`src/api/<api-id>.ts`，仅新 API 需要）

创建一个新的 API 实现文件（例如 `bedrock-converse-stream.ts`），它恰好导出 `stream` 和 `streamSimple`，另外还有：

- 一个扩展 `StreamOptions` 的选项接口（例如 `BedrockOptions`）
- 把 `TranscriptContext` 消息转换成提供商格式的消息转换函数；用 `getInitialSystemMessage()`、`getCurrentTools()` 和 `resolveTranscript()` 从消息记录读取提示和工具
- 如果提供商支持工具，则提供工具转换
- 发出标准化事件（`text`、`tool_call`、`thinking`、`usage`、`stop`）的响应解析

添加一个惰性包装器 `src/api/<api-id>.lazy.ts`（通过 `lazyApi()` 提供 `<name>Api()`），让提供商可以引用该实现而不导入其 SDK。把应继续从 `@earendil-works/pi-ai` 可用的根级 `export type` 再导出加入 `src/index.ts`。

#### 3. 模型目录（`catalog/providers/<id>.ts`）

- 添加提供商定义并在 `catalog/providers/index.ts` 中注册它；构建顺序和辅助函数见 `catalog/README.md`
- 把支持聊天/工具的提供商数据映射到 `Model`，图像生成数据映射到 `ImageModel`，models.dev 的 `type: "decision"` 条目映射到 `ClassifierModel`；水合（hydration）会按 API 对被忽略的 `src/providers/data/<id>.json` 值分组，而稳定的 `src/providers/<id>.models.ts` 包装器直接根据这些 JSON 键推导精确的模型/API 类型
- 保持模型 id 在每个提供商和每种模型类型内唯一；当上游模型支持多种操作时，发出独立条目
- 在提供商定义中处理提供商特有的差异（计价格式、能力标志、模型 ID 转换）

#### 4. 提供商工厂（`src/providers/<id>.ts`）

- 用 `createProvider()` 连接目录 + 认证 + 惰性 API 包装器
- 认证：标准 key 提供商使用 `envApiKeyAuth`，环境认证（AWS profile、ADC）使用自定义 `ApiKeyAuth`，存在 OAuth 流程时使用 `lazyOAuth`
- 在 `src/providers/all.ts` 中注册该工厂
- 如果是新 API：在 `src/compat.ts` 的内置列表中注册它；`package.json` 中的 `./api/*` 子路径导出已经覆盖新模块

#### 5. 测试（`test/`）

创建或更新测试文件以覆盖新提供商：

- `stream.test.ts` - 基本流式传输和工具使用
- `tokens.test.ts` - token 用量报告
- `abort.test.ts` - 请求取消
- `empty.test.ts` - 空消息处理
- `context-overflow.test.ts` - 上下文限制错误
- `unicode-surrogate.test.ts` - Unicode 处理
- `tool-call-without-result.test.ts` - 孤立的工具调用
- `image-tool-result.test.ts` - 工具结果中的图像
- `total-tokens.test.ts` - token 计数准确性
- `cross-provider-handoff.test.ts` - 跨提供商上下文重放
- `providers.test.ts` - 提供商列表与认证解析

对于 `cross-provider-handoff.test.ts`，至少添加一对提供商/模型。如果该提供商暴露多个模型家族（例如 GPT 和 Claude），每个家族至少添加一对。

对于认证非标准的提供商（AWS、Google Vertex），创建一个类似 `bedrock-utils.ts` 的工具，内含凭据检测辅助函数。

#### 6. Coding agent 集成（`../coding-agent/`）

更新 `src/core/model-resolver.ts`：

- 在 `defaultModelPerProvider` 中为该提供商添加默认模型 ID

更新 `src/cli/args.ts`：

- 在帮助文本中添加环境变量文档

更新 `docs/providers.md`：

- 添加安装说明、环境变量和 `auth.json` key

#### 7. 文档

更新 `packages/ai/README.md`：

- 加入支持的提供商表格
- 记录任何提供商特有选项或认证要求
- 把环境变量加入环境变量一节

#### 8. 变更日志

在 `## [Unreleased]` 下向 `packages/ai/CHANGELOG.md` 添加条目：

```markdown
### Added
- Added support for [Provider Name] provider ([#PR](link) by [@author](link))
```

## 许可证

MIT
