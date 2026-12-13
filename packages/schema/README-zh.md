# @earendil-works/pi-schema

无需 `eval` 的 JSON Schema 构建器与校验。一个 schema 会一次性编译为普通闭包，因此校验值的速度接近生成代码的校验器，在严格的 Content Security Policy 下同样如此，并且不依赖任何第三方。

- 支持草案 2020-12 和 7。在官方 [JSON-Schema-Test-Suite](https://github.com/json-schema-org/JSON-Schema-Test-Suite) 的 2,223 个核心测试中通过 2,222 个。
- 构建器返回普通 JSON Schema，并按它接受的值给出类型；编译后的检查会把值收窄到该类型。
- 错误以 JSON Pointer 路径表示。缺失或未知字段会在该字段处报告。
- 从不修改 schema；冻结的 schema 也能工作。
- 压缩并 gzip 后为 8.5 KB。格式检查是可选导入。

## 安装

```bash
npm install @earendil-works/pi-schema
```

## 用法

```typescript
import { compile, int, obj, oneOf, opt, type Static, str } from "@earendil-works/pi-schema";

const Read = obj({
	path: str({ description: "Path to the file", minLength: 1 }),
	offset: opt(int({ minimum: 1 })),
	mode: oneOf(["text", "binary"]),
});
type Read = Static<typeof Read>; // { path: string; mode: "text" | "binary"; offset?: number }

const read = compile(Read);
if (read.check(value)) value.path; // value: Read

read.errors({ offset: 0, extra: true });
// [
//   { path: "/path", keyword: "required", message: "missing" },
//   { path: "/mode", keyword: "required", message: "missing" },
//   { path: "/offset", keyword: "minimum", message: "expected >= 1" },
//   { path: "/extra", keyword: "additionalProperties", message: "unknown field" },
// ]
```

`Read` 是普通 JSON Schema（`{ type: "object", properties: {...}, required: ["path", "mode"], additionalProperties: false }`），可直接用于工具定义或 `JSON.stringify`。`compile` 接受任意 JSON Schema，无论是否由构建器构造。

`check(value)` 是快路径：返回布尔值，对大多数 schema 不产生分配，且是一个可以随处传递的普通函数。`errors(value)` 解释失败原因，对合法值返回 `[]`。它在首次失败时才构建并保留，因此值始终合法的 schema 不为其付出代价。`validate(value)` 组合两者且不改变值：`{ ok: true, value }` 或 `{ ok: false, errors }`。

### 构建器

| 构建器 | schema | 类型 |
|---|---|---|
| `str({ minLength, maxLength, pattern, format })` | `{ type: "string", ... }` | `string` |
| `num({ minimum, maximum, exclusiveMinimum, exclusiveMaximum, multipleOf })`, `int(...)` | `{ type: "number" }`, `{ type: "integer" }` | `number` |
| `bool()`, `nul()`, `unknown()` | `{ type: "boolean" }`, `{ type: "null" }`, `{}` | `boolean`, `null`, `unknown` |
| `lit(value)` | `{ const: value }` | 字面量 |
| `oneOf(["a", "b"])` | `{ enum: [...] }` | `"a" \| "b"` |
| `obj({ a: str(), b: opt(num()) }, { open })` | 闭合对象；`open: true` 允许其他属性 | `{ a: string; b?: number }` |
| `arr(items, { minItems, maxItems, uniqueItems })` | `{ type: "array", items }` | `T[]` |
| `tuple([str(), num()])` | `prefixItems`，不允许更多项 | `[string, number]` |
| `map(value)` | `{ type: "object", additionalProperties: value }` | `Record<string, T>` |
| `union([...])` | `{ anyOf: [...] }` | 联合类型 |
| `nullable(schema)` | `{ anyOf: [schema, { type: "null" }] }` | `T \| null` |
| `bytes({ minLength, maxLength })` | `{ type: "bytes", ... }` | `Uint8Array` |
| `bigint({ minimum, maximum, exclusiveMinimum, exclusiveMaximum, multipleOf })` | `{ type: "bigint", ... }`，bigint 边界 | `bigint` |
| `unsafe<T>(schema)` | 按原样给出的 `schema`（默认 `{}`） | `T`，不做检查 |
| `recursive<T>(id, (self) => schema)` | 带 `$id: id` 的 `schema`；`self` 是 `{ $ref: id }` | `T` |

每个构建器还接受 `title`、`description`、`examples`、`deprecated` 和 `default`。`default` 只是注解；校验从不插入它。

由 `lit()` 属性标记的对象联合类型会按该标签检查和报告：只运行标签选中的分支。

```typescript
const Block = union([obj({ kind: lit("text"), text: str() }), obj({ kind: lit("image"), width: int({ minimum: 0 }) })]);
compile(Block).errors({ kind: "video" });
// [{ path: "/kind", keyword: "anyOf", message: 'expected one of ["text","image"]' }]
```

递归 schema 需要显式写出类型，因为 TypeScript 无法从构建器推断。它的 `id` 在同一个 schema 内的递归 schema 中必须唯一：

```typescript
type Tree = { name: string; children: Tree[] };
const Tree = recursive<Tree>("Tree", (self) => obj({ name: str(), children: arr(self) }));
```

`Static` 也能为用 TypeBox 1.x 构建的 schema 给出类型，读取的是 TypeBox 的类型形状（pi-schema 不导入 TypeBox）：`String`、`Number`、`Integer`、`Boolean`、`Null`、`Literal`、`Array`、`Object`（含 `Type.Optional` 和 `Type.Readonly` 属性）、`Union`、`Record`、`Enum`、`Tuple`、`BigInt`、`Undefined`、`Unsafe`、`Unknown` 和 `Any` 都给出 TypeBox 自身的静态类型，因此 `Static<typeof Type.Object({ path: Type.String() })>` 是 `{ path: string }`。其他 TypeBox 种类（`Intersect`、`Cyclic`、`Ref` 等）在其位置给出 `unknown`。其他 JSON Schema 对象给出 `unknown`。

### 选项

```typescript
import { formats } from "@earendil-works/pi-schema/formats";

const validator = compile(schema, {
	draft: "7", // "2020-12" (default) or "7"
	formats, // check `format`; without it `format` is an annotation, as 2020-12 specifies
	schemas: { "https://example.com/point.json": point }, // documents for $refs to other documents, by URI
	unresolvedRefs: "reject", // a $ref that names nothing rejects values at its place; default "throw"
	coerce: true, // adds coerce() and parse(), see Coercion
});
```

`formats` 包含 2020-12 定义的所有格式（`date-time`、`email`、`uri`、`uuid`、`ipv6` 等），外加 `url` 和 `json-pointer-uri-fragment`，TypeBox 和 ajv-formats 也会检查这两个。也可以传入自己的映射以检查更少的格式，或检查自定义格式。

未指向任何内容的 `$ref`（缺少定义，或文档不在 `schemas` 中）会在 schema 编译时抛出异常。使用 `unresolvedRefs: "reject"` 时它改为编译为 `false`：只有该位置的值失败，错误为 `unresolved reference <ref>`，schema 的其余部分照常工作。对于来自其他系统（例如 MCP 服务器）的 schema，其引用可能悬空，这时可以使用它。

### TypeBox schema

TypeBox 1.x 的 schema 就是 JSON Schema，因此可以直接编译：

```typescript
import Type from "typebox";

const user = compile(Type.Object({ name: Type.String(), tags: Type.Array(Type.String()) }));
```

支持 TypeBox 的 `BigInt` 和 `Undefined`（参见值）。它的其他 JavaScript 专有类型（`Function`、`Symbol` 等）、refinement 和 codec 不是 JSON Schema，因此不受支持。

### 强制转换

`compile(schema, { coerce: true })` 会增加 `coerce()` 和 `parse()`，用于类型宽松的输入，例如模型的工具调用参数。不传该选项时校验器没有这两个方法，其 `check` 也不为其付出任何代价：转换规则在首次 `coerce()` 或 `parse()` 时构建。

```typescript
const read = compile(Read, { coerce: true });

read.coerce({ path: "a.txt", offset: "10", mode: "text" }); // { path: "a.txt", offset: 10, mode: "text" }

const result = read.parse({ path: "a.txt", offset: "ten", mode: "text" });
if (result.ok) result.value.offset; // number
else result.errors; // [{ path: "/offset", keyword: "type", message: "expected integer, got string" }]
```

`coerce(value)` 返回转换后的值。它只复制发生变化的路径，没有变化时返回 `value` 本身，且从不修改 `value`。没有规则适用的值保持原样。`parse(value)` 先转换再检查：成功时返回带转换后值的 `{ ok: true, value }`，失败时返回 `{ ok: false, errors }`，其中的错误针对转换后的值。

依次运行三个步骤：

1. **可选 null。** 可选属性中其 schema 拒绝 `null` 的 `null` 会被丢弃，视同省略。
2. **转换**，移植自 TypeBox 1.3.27 的 `Value.Convert`，按 JSON Schema 关键字匹配（第一个适用于该 schema 的关键字）：`$ref` 跟随引用；`const` 和 `enum` 取值可转换到的成员；`anyOf`/`oneOf` 保留某个分支接受的值，否则取第一个分支中整个 schema 接受的转换结果；`allOf` 依次用每个成员转换；然后按 `type`：
   - `string`：数字和布尔值转为文本，`null` 转为 `"null"`。
   - `number`：数字字符串（`""` 为 0）、`"true"`/`"false"`，布尔值转为 1/0，`null` 转为 0。
   - `integer`：同 `number`，然后截断（`"3.5"` 和 `3.5` 变为 3）。
   - `boolean`：`"true"`/`"false"`（任意大小写）、`"1"`/`"0"`、1/0，`null` 转为 `false`。
   - `null`：`"null"`、`"undefined"`、`""`、`"0"`、0 和 `false`。
   - `bigint`：整数字符串（`"12"`、`"12n"`；`"12.9"` 截断）、数字截断，`"true"`/`"false"` 和布尔值转为 1n/0n，`null` 转为 0n。
   - `undefined`：`"undefined"`、`"null"`、`""`、`"0"`、0、0n、`false` 和 `null`。
   - `array`：单个值变成只含一项的数组，然后每项各自转换；元组（`prefixItems` 或 `items` 数组）只转换其各项，从不包裹。
   - `object`：每个属性按 `properties`、`patternProperties` 或 `additionalProperties` 转换。
3. **按类型做原始值强制转换**，同 Ajv 的 `coerceTypes`，用于步骤 2 未处理的情况（例如 `["integer", "null"]` 这样的类型数组）：数字来自数字字符串和布尔值，布尔值来自 `"true"`/`"false"` 和 1/0，字符串来自数字和布尔值，`null` 来自 `""`、0 和 `false`，以及 `null` 转为 `""`、0 或 `false`。已经是类型数组中某种类型的值保持不变。

步骤 2 和 3 冲突时以步骤 2 为准：必填字符串上的 `null` 会变成 `"null"`，而不是 `""`。联合类型的分支按顺序转换，且只转换到某个分支接受为止；同时声明了属性的联合节点，会先把这些属性转换进各分支的候选值再检查。递归 schema（通过 `$ref` 构成的树）遇到无法转换的值时会保持该值不变，因此 `check` 会报告它；通过 `$ref` 得到的结果会在一次调用内复用，所以递归联合类型不会为每个分支重复转换（或解释）同一个子值。

步骤 1 会丢弃 `properties`、`patternProperties` 和 `additionalProperties` 值内部的可选 null；但模式键或额外键本身从不会被丢弃。超出草案 7 `items` 数组的项（`additionalItems`）不会被任何步骤转换。

### 值

- 值为 `undefined` 的可选属性视为不存在，与 TypeBox 一致。被设为 `undefined` 的必填属性视为存在：当其 schema 接受 `undefined`（其中含 `Type.Undefined()`、`Type.Unknown()`、`Type.Any()`）时合法，否则视为缺失。
- `{ type: "bytes", minLength, maxLength }` 匹配该长度的 `Uint8Array`，这是针对从不经过 JSON 的值的扩展。
- `{ type: "bigint" }`（TypeBox 的 `Type.BigInt`）匹配 `bigint`。数字类关键字（`minimum`、`maximum`、`exclusiveMinimum`、`exclusiveMaximum`、`multipleOf`）同样适用于数字和 bigint，边界可为任一类型，与 TypeBox 一致。
- `{ type: "undefined" }`（TypeBox 的 `Type.Undefined`）匹配 `undefined`。
- `equal(a, b)` 就是 `const`、`enum` 和 `uniqueItems` 比较时所用的 JSON 相等性（TypeBox 的 `Value.Equal`）。

## 支持的关键字

- 草案 2020-12 和 7 的所有校验关键字，包括草案 7 的 `dependencies` 以及带 `additionalItems` 的 `items` 数组。
- `$id`、`$anchor`、`$ref`（本地、按锚点、相对和远程）、`$dynamicRef` 和 `$dynamicAnchor`。
- `unevaluatedProperties` 和 `unevaluatedItems`。
- `pattern` 和 `patternProperties` 是带 `u` 标志的 ECMAScript 正则表达式。
- 不支持：开关词汇表的元 schema（`$vocabulary`）、`contentMediaType` 和 `contentEncoding` 断言（规范中为可选），以及草案 2019-09 的 `$recursiveRef`。

## 基准测试

Node 24.4.1，运行于 i9-13900 的一个核心上。对照的其他库：

- ata-validator 1.61.3：其生成的代码，以及用 `engine: "interpreter"` 选择的免 eval 解释器；
- Ajv 8.20.0，格式测试使用 ajv-formats 3.0.1；
- Zod 4.6.7：速度、搭建和内存测试使用原生 Zod schema，测试套件使用 `z.fromJSONSchema`；
- TypeBox 1.3.27；
- @cfworker/json-schema 4.1.1；
- @oh-my-pi/omptype 18.13.3，通过 `fromJsonSchema`。

| 测试套件（通过数） | pi-schema | ata | ata interpreter | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 草案 2020-12 核心（1,298） | 1,297 | 1,298 | 1,298 | 1,236 | 693 | 1,276 | 1,249 | 863 |
| 草案 7 核心（925） | 925 | 925 | 925 | 917 | 632 | 924 | 918 | 659 |
| 草案 2020-12 格式（895），启用格式检查 | 895 | 814 | 814 | 750 | 412 | 895 | 740 | 412 |

| 检查，合法值 | pi-schema | ata | ata interpreter | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 带标记联合的嵌套对象 | 410 ns | 180 ns | 836 ns | 627 ns | 1.3 µs | 475 ns | 43 µs | 730 ns |
| 5 条消息的联合 | 86 ns | 37 ns | 212 ns | 70 ns | 297 ns | 95 ns | 11 µs | 96 ns |
| 工具 schema（read） | 31 ns | 10 ns | 41 ns | 13 ns | 41 ns | 9 ns | 2.0 µs | 9 ns |
| 带 `$ref` 的 MCP 工具 schema | 161 ns | 64 ns | 314 ns | 136 ns | 927 ns | 87 ns | 15 µs | 1.9 µs |
| 递归 `$ref` schema | 755 ns | 307 ns | 1.9 µs | 378 ns | 2.7 µs | 1.2 µs | 41 µs | 7.5 µs |

| 同上，无 eval（严格 CSP） | pi-schema | ata | ata interpreter | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 带标记联合的嵌套对象 | 411 ns | 1.6 µs | 844 ns | fails | 3.4 µs | 44 µs | 44 µs | 2.7 µs |
| 5 条消息的联合 | 87 ns | 396 ns | 209 ns | fails | 652 ns | 10 µs | 11 µs | 501 ns |
| 带 `$ref` 的 MCP 工具 schema | 164 ns | 484 ns | 326 ns | fails | 2.0 µs | 39 µs | 13 µs | 2.2 µs |
| 递归 `$ref` schema | 746 ns | 2.8 µs | 1.9 µs | fails | 7.3 µs | 130 µs | 42 µs | 9.0 µs |

| 开销 | pi-schema | ata | ata interpreter | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 编译一个新 schema | 20 µs | 4.9 µs | 1.3 µs | 1.4 ms | 151 µs | 210 µs | 22 µs | 28 µs |
| 它的首次检查 | 0.8 µs | 335 µs | 87 µs | 195 µs | 466 µs | 41 µs | 7.1 µs | 109 µs |
| 内存，3,200 个不同 schema | 7.1 MB | 36.0 MB | 51.3 MB | 59.7 MB | 170.8 MB | 54.7 MB | 7.6 MB | 19.9 MB |
| 打包体积，压缩 + gzip | 8.5 KB | 134.0 KB | 134.0 KB | 39.7 KB | 24.4 KB | 35.2 KB | 5.8 KB | 38.8 KB |

在无法使用代码生成时：

- **ata** 会在未被告知时通过其解释引擎作答。这一自动回退实测比用 `engine: "interpreter"` 选择的引擎更慢。
- **Ajv** 完全无法编译：`compile()` 抛出 `EvalError`。
- **Zod** 会察觉并解析对象，不使用其生成的代码。
- **TypeBox** 回退到其解释器。
- **omptype** 对每个 schema 抛出一次 `EvalError`，然后通过其解释器校验。

ata、Zod 和 omptype 在 schema 的首次检查时编译，因此它们的编译开销体现在那里。ata 的打包体积是面向浏览器且不做代码分割的；做分割后，其首次加载约为 53 KB，另有一个 76 KB 的生成器分块稍后加载。

Zod 不是 JSON Schema 校验器：

- **速度、搭建和内存：** Zod 得到的是用原生 Zod schema 写成的相同 schema（`z.strictObject`、`z.discriminatedUnion`、`z.lazy`），语料的描述用 `.describe()`，检查用 `safeParse`。其内存包含构建 schema 的开销，其他库则以 JSON 形式接收 schema。不含描述时为 131 MB。
- **测试套件：** 通过 `z.fromJSONSchema`，该功能属于半实验性。它会拒绝 `unevaluatedProperties`、`unevaluatedItems`、`dependentSchemas`、`dependentRequired`、`if`/`then`/`else`、`not`，以及所有非本地 `$ref`。被拒绝的 schema 其所有测试都失败：1,298 个草案 2020-12 核心测试中的 405 个，以及 925 个草案 7 核心测试中的 107 个。
- **打包体积：** 使用 Zod 文档中的 `import * as z from "zod"` 测量。具名 `import { z }` 会保留所有语言环境（gzip 后约 90 KB），加上 `z.fromJSONSchema` 后为 40.0 KB；`zod/mini` 约为 6 KB。

简单类型的扁平对象检查耗时 13–80 ns，TypeBox 为 7–15 ns。在无代码生成时，读取名称来自列表的属性需要几纳秒。

### 复现

在 `packages/schema` 中运行 `npm run bench` 约需 12 分钟。它让每个库走其最快的布尔路径（ata 的 `isValidObject()`），并保留各自返回的对象。ata 以 `ATA_NO_NATIVE=1` 运行：其可选的原生插件只服务于 buffer API。脚本位于 `test/bench/`。

- **一致性：** 每个库跑随仓库附带的测试套件，并包含测试引用的远程文档和元 schema（Zod 通过 `z.fromJSONSchema`，它不接受远程文档）。ata 只从 `$schema` 读取草案，因此没有 `$schema` 的草案 7 schema 会被补充声明。ata 的默认值（`useDefaults`、`assertFormat`）被关闭以与其他库一致；格式只在格式测试中由各库自身的检查处理。
- **速度：** 真实风格的 schema，预热后每次检查的纳秒数。每个结果是 15 轮的中间值，每轮轮换各库的顺序。
- **无 eval 的速度：** 同上，但以 `--disallow-code-generation-from-strings` 运行。
- **搭建：** 编译 1,000 个该库未曾见过的 schema，以及它们的首次检查。
- **内存：** 3,200 个不同的类工具 schema，每个都编译并检查 3 次，每个库在独立进程中运行。
- **体积：** 用 esbuild 打包校验器所需的浏览器产物，压缩并 gzip。

### 构建期生成代码

Ajv（`ajv/dist/standalone`）和 ata（`ata build`、`ata compile`、`toStandaloneModule()`）也可以在构建应用时生成校验代码。这样应用导入的是普通模块，运行时不做任何求值，因此在严格 CSP 下这些检查以代码生成的速度运行。这不计入基准测试，因为它是另一种取舍：

- **每个 schema 一次构建步骤。** 所有 schema 必须在构建应用时已知。运行时才出现的 schema（MCP 服务器、扩展、用户输入）无法用这种方式校验。
- **每个 schema 一份代码。** 对同样的 3,200 个 schema 另做的一次测量：
  - Ajv：每个 schema 构建耗时 1.8 ms，产出 8.9 KB JavaScript；
  - ata：每个 schema 1.1 ms 和 13 KB，若只打包其 `isValid` 导出则 gzip 后为 0.3–0.8 KB；
  - 导入全部 3,200 个生成的校验器占用 40 MB 堆（Ajv，单个模块）和 68 MB（ata，每个 schema 一个模块）。

pi-schema 在运行时编译，每个 schema 耗时 25 µs，不生成代码，既覆盖构建时已知的 schema，也覆盖之后才到来的 schema。

## 开发

`npm test` 运行官方测试套件（草案 2020-12 和 7，包括可选项和格式测试，随仓库附在 `test/fixtures/` 中）以及该包自身的测试。

格式检查改编自 TypeBox 1.3.27（MIT）；其许可证位于 `THIRD_PARTY_NOTICES/`。
