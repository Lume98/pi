# `@earendil-works/pi-schema`（`packages/schema`）

JSON Schema 构建器与校验器，**不使用 `eval`**。schema 编译一次变成普通闭包，之后校验速度接近"生成代码"的校验器，同时能在严格 CSP 下运行，且零依赖。

## 解决什么问题

Agent 的工具参数、MCP 工具 schema、Chord 契约都需要运行时校验。常见方案要么用 `new Function`/`eval` 编译（CSP 不允许、有安全风险），要么解释执行（慢）。`pi-schema` 提供第三条路：

- 支持 draft 2020-12 与 draft 7，通过官方 JSON-Schema-Test-Suite 的 2,223 个核心用例中的 2,222 个。
- 构建器返回**普通 JSON Schema**，类型与它接受的值对应；`compile` 后 `check` 会把值收窄成该类型。
- 错误用 JSON Pointer 路径表示，缺失/未知字段报在字段本身。
- 从不修改传入的 schema，冻结的 schema 也能用。
- 压缩后约 8.5 KB（gzip），format 检查是可选导入。

## 核心概念

```ts
const Read = obj({ path: str({ minLength: 1 }), offset: opt(int({ minimum: 1 })) });
type Read = Static<typeof Read>;
const read = compile(Read);
if (read.check(value)) value.path;
read.errors(value); // [{ path: "/path", keyword: "required", message: "missing" }]
```

- **构建器**：`str`、`num`、`int`、`bool`、`nul`、`unknown`、`lit`、`oneOf`、`obj`（默认封闭）、`arr`、`tuple`、`map`、`union`、`nullable`、`bytes`、`bigint`、`recursive`、`unsafe<T>`。
- **`compile(schema)`** 返回 `Validator`：
  - `check(value)`：快速路径，返回布尔，多数 schema 无分配；
  - `errors(value)`：解释失败，合法时返回 `[]`；首次失败时才构建并缓存；
  - `validate(value)`：`{ ok: true, value }` 或 `{ ok: false, errors }`，不改变值；
  - `CoercingValidator`：带类型转换的变体。
- **类型**：`Schema`、`Static`、`StaticObject`、`Check`、`ValidationError`、`JsonSchema`。
- **formats**（可选）：`@earendil-works/pi-schema/formats`，format 检查不在核心包里。

## 依赖与位置

- 无运行时依赖（零依赖）。
- 被依赖：`ai`（工具参数）、`chord`（契约）、`agent`、`mcp`、`durable`、`coding-agent`。
- 基准：`npm --prefix packages/schema run bench`。

## 什么时候用它

任何需要在浏览器、Cloudflare Workers 或其他 CSP 严格环境里校验 JSON Schema 的地方；或者想要一个体积小、带 TypeScript 类型推导的 schema 库。

## 相关文档

- `packages/schema/README.md`（完整构建器表、错误格式、性能与兼容性说明）
