# data

每次调用的数据检查、principal 和错误。纯函数与弱缓存；不做 I/O。

## 供应用使用（`index.ts`）

```ts
import { broken, isChordError } from "./index.ts";

async function open(config: { path?: string }) {
	if (config.path === undefined) throw broken(new Error("notes: no path configured")); // retrying will not help
	// ...
}

try {
	await notes.add({ text: "hi" });
} catch (error) {
	if (isChordError(error, "invalid")) console.log(error.reason, error.message); // e.g. "args", "args/text: missing"
}
```

- `ChordError`，含 `code`、`reason`、`message`、`details?`；按 `code` 收窄也会收窄 `reason`。`isChordError(error, code?)`，以及 `ChordErrorCode`/`ChordErrorReason` 类型。
- `Principal`（带 `kind` 的普通 JSON）和 `PrincipalKeyFunction`。应用用 type alias 而非 interface 声明 principal（interface 不符合 `Principal` 的索引签名）。自定义的 principal key 函数在每个宿主上必须相同；不同会静默地拆分身份。
- `broken(cause)`：由打开操作抛出，用于标记错误配置；`FailureCause` 是 Chord 报告的内容。
- `MessageData`（`{ namespace, key, params }`）、`MessageParam` 和 `MessageSchema`：作为数据的消息，由每个客户端用其语言渲染（`surfaces` 负责构建和渲染）；拒绝会给当事人携带一条消息（`deny(reason, message)`，切片 15 §2）。在 `contracts/message.ts` 中声明（tick 的标签就是一个），并在此重新导出。
- `new PluginError(code, message, details?)`：方法抛出它，以便给调用方一个自己的 code。在同一宿主上，调用方拿到抛出的值本身；经过链路时只有 `code`、`message` 和 JSON `details` 会跨越，消费方会重新抛出 PluginError。其他任何抛出的值都以 code 为 `internal` 的 PluginError 跨越，并带上其消息。

## 供 Chord 的各层使用（`internal.ts`）

- `checkParams(contract, raw, context)`：对 get 的 params 及其 key 做一次编译后的封闭对象检查；`identityKey(contract, key, principalKey)`（`local` 没有 principal key）；`checkAddress(kind, params, raw, context)`：对地址的 params 按其宿主 kind 的 params 做同样的检查（`invalid/host_address`），以及它的 key。
- 每次注册调用一次 `bindProvider(contract, accepts)`，然后每次调用 `checkArgs(provider, method, raw, boundVersion, context)`。它返回 `{ kind: "method", args, result? }`（当前形状的参数，以及映射回调用方版本的 result），或 `{ kind: "call", args, call }`（供提供商替换使用的旧参数，其调用方以 `call(args, context, current)` 调用，并传入对象的当前成员）。提供商记录某个映射是否替换了方法（`replaces`），因此只有在这种情况下，其对象才保留那些成员。`Value` 是 JSON 加 bytes。
- `validatorFor(owner, context)`：Chord 拥有的 schema 的已编译校验器，按 owner 弱缓存；`check(validator, value, reason, context)` 运行它（计入统计）并抛出 `invalid/<reason>`，同时指出路径（job 的 args，即 `jobs/`）。
- `principalKey(principal, context, customKey?)`、`canonicalJson(value, context)`。
- `sameJson(kept, value, skip?)`：一个普通 JSON 值是否与之前读取过的值相同（如同比较 canonical JSON 文本），不生成文本，可任意深度嵌套。
- `invalid`、`asChordError`、`chordErrorFromJson`、`PROTOCOL_VERSION`、`CHORD_ERROR_REASONS`；`openFailure(thrown, label)`。

规则：

- params 和 args 是调用方自己的对象：绝不复制、冻结或填默认值。提供商不得修改它们。result 和 state 从不检查。L1 中没有任何东西被冻结。
- 没有参数的方法（参数 schema 为 `null`）在引用和实现中省略参数；`null` 是它的内部形式和线上形式，由 `checkArgs` 检查。未知字段会失败。
- 失败的检查为 `invalid/args`、`invalid/params` 或 `invalid/host_address`，带 `details.path`，即 pi-schema 解释的第一个错误的 JSON Pointer（key 中的 `~` 和 `/` 分别转义为 `~0` 和 `~1`）；缺失字段在其自身路径报告（"missing"），未知字段也是（"unknown field"），值本身在 `/` 报告。
- `checkArgs` 以 `invalid/member` 拒绝未知方法，以 `contract_mismatch` 拒绝不接受的版本或被拒绝的方法。它从不调用 `call` 替换。
- 错误 code、reason 及其配对属于链路协议：改动它们会升级 `PROTOCOL_VERSION`。
- 每个执行工作的函数都接收必需的 `context`（在必需参数之后、可选参数之前）。工作通过其遥测计入 `chord.data.walks`、`chord.data.validations` 和 `chord.data.compilations`。
