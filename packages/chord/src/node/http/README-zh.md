# http

HTTP 组件（切片 10 §2，设计 §23；决策"HTTP 核心是一个 fetch 处理器"、"HTTP 服务器是一个原生
对象"、"HTTP 组件的安全基线"、"切片 10 修复轮：只通过贡献允许的宿主"、
"设置是参数，扩展是注册表"、"每个响应一个 CSP nonce"）：服务器的 HTTP 与 WebSocket 入口。
插件向注册表 `Http` 贡献路由、包装（wraps）、socket、允许的宿主、framers、中继和 CSP 源；路由
返回响应描述。核心是一个 Web 标准的处理器，`fetch(Request) → Response`；Chord 自己的 Node 服务器
（监听器）是简单路径，自有服务器的应用则挂载该处理器。仅限 Node；`ws` 是
`@earendil-works/chord` 的可选 peer 依赖，只在这里导入。以 `@earendil-works/chord/http` 导出。

## 面向应用（`index.ts`）

```ts
// the app's settings are arguments, fixed for the component's life (changing one is a restart)
const http = createHttp(server, {
	listen: { host: "127.0.0.1", port: 8788 },     // Chord's own listener; port 0 picks one; none: no listener
	links: { path: "/chord", options: (request, principal) => ({ limits, maxPayload }),     // or a value
		opened: (request, principal, close) => () => linkClosed() },   // per accepted link; `close()` ends it; its return at its close
	closeTimeout: 30_000,
	onError: (error) => log(error),                 // HttpError
}, ctx);
// the app's core facet: who someone is (a registry: plugins may add authenticators too)
const app = defineFacet((_host, self) => {
	self.contribute(Authenticators, (request, ctx) => principalFromCookie(readCookie(request, "session", secret)));
});
const core = [{ name: "chord.http", facet: http.facet }, { name: "@app/core", facet: app }];
await plugins.load(server, { kind: "server", core, modules }, ctx);
const { port } = await http.listening(ctx);
…
await http.close(ctx);     // first: drains running requests (host.close would seal their scopes at once)
await server.close(ctx);
```

```ts
// a plugin's server facet
self.contribute(Http, {
	routes: {
		"GET /notes/:id": async (request, ctx) => ({ kind: "json", value: … }),     // needs a principal (else 401)
		"GET /status": { public: true, handler: async () => ({ kind: "json", value: "ok" }) },
		"GET /": { page: true, handler: async (request) => ({ kind: "html", body: `<script nonce="${request.nonce}">…` }) },
		"POST /hooks/ci": { crossSite: true, handler: async (request) => … },        // always anonymous
	},
	wraps: [{ name: "audit", phase: "observe", scope: "all", wrap: async (request, next, ctx) => next(request) }],
	sockets: {
		"/terminal/:id": (socket, request, ctx) => attach(socket, ctx),            // needs a principal (else 401)
		"/lobby": { public: true, handler: (socket, request, ctx) => join(socket, ctx) },
	},
	maxPayload: 1024 * 1024,                     // its sockets' largest frame
	hosts: ["notes.example.com"],                // a writable (`self.writable`) to change it
	framers: ["https://shell.example.com"],      // who may frame the app's pages
	relays: [{ name: "radius", verify: (request) => verified(request) }],   // { origin, framer? } | undefined
	csp: { "img-src": ["https://cdn.example.com"] },
	scripts: ["/_chord/web/"],                   // script-src: these paths of the origin (and the nonce), not all of it
});
```

```ts
// an app's own server instead of the listener (no `listen`)
hono.all("/*", (c) => http.fetch(c.req.raw, { localAddress, localPort, remoteAddress }));
// plain Node: `nodeRequest` converts with the listener's checks, never throwing (refused as the listener answers:
// absolute-form 403, a target that does not parse 400, a `Host` with userinfo 403, TRACE/TRACK/CONNECT 501, any other
// failure 400), raw headers with their duplicates, the signal aborted when the client goes
nodeServer.on("request", async (message, res) => {
	// { kind: "request", request, connection } | { kind: "refused", status }
	const converted = nodeRequest(message, res);
	…
});
nodeServer.on("upgrade", http.upgrade);
await http.close(ctx);   // before host.close
```

- **顺序：** `http.facet`（插件 `chord.http`）提供 `Http`（`compose`：路由器）、`Authenticators`（按顺序的每个
  贡献），并在给出 `listen` 时提供监听器——一个宿主生命周期的对象，其原生是 Chord 的 Node 服务器：
  它在发布之后立即打开。该切面在每次重载时都是同一个对象，因此重载永远不会关闭它。
  `fetch` 只解析一次注册表；宿主 `load` 之前的请求立即回答 503（在此之前 `host.registry` 抛出
  `not_ready`；决策"等待中的错误立即报告"(a)）。
- **准入**（每个请求和升级，最先）：仅当连接的本地地址是回环地址、`Host`
  是带监听端口的回环名称（`127.0.0.1`、`localhost`、`[::1]`；在端口 80 上可省略端口）且没有
  `Forwarded`/`X-Forwarded-*` 头时才是本地请求；回环上转发的请求只有在某个贡献的中继验证它时才被接受
  （`provenance: { kind: "relayed", relay, origin }`，其 framer 被允许；`origin` 或 `framer` 不恰好是一个
  origin 时拒绝该请求，报告 `hook_failed`）；否则只接受允许的宿主（贡献的 `hosts`，按客户端发送的原样
  比较：`notes.example.com:443` 是另一个名称），且须为 https；否则 403。
  两个 `Host`、没有 `Host`、absolute-form 目标以及带 userinfo 的 `Host` 都是 403；`TRACE`、`TRACK` 和 `CONNECT`（Web
  `Request` 无法承载）是 501，不为任何资源提供服务，为它们贡献的路由在 compose 时被拒绝，
  报告为冲突。挂载的处理器传入它知道的连接信息：
  没有 `localAddress` 和 `localPort` 时任何请求都不是本地请求。`request.origin` 和 `request.provenance` 只来自
  这里。
- **外部请求**（Fetch Metadata：`Sec-Fetch-Site` 既非 `same-origin` 也非 `none`，或来自非本
  origin 的框架）永不通过身份验证，例外是到 `page: true` 路由的顶层导航（`GET`、`navigate`）。外部
  `Origin` 在每个请求和升级上都是 403，来自浏览器的不安全方法需要应用自己的 `Origin`；
  `crossSite: true` 的路由退出该检查，始终以匿名身份运行。没有这些头的请求（脚本、TUI）不是
  浏览器的请求。
- **谁：** 按贡献者顺序运行认证器（插件名：这个顺序没有意义，因此需要在凭据之间
  确定优先级的应用应贡献一个自行决定的认证器）；第一个主体胜出，抛异常的认证器
  被报告为 `hook_failed` 并跳过；都没有：匿名；一旦请求消失或封存，就不会再启动新的认证器。
- **默认拒绝**（切片 13 §2）：对未标记 `public: true` 的路由或 socket 的匿名请求，在任何插件代码运行之前
  （包括 wraps）就回答 401；`crossSite` 路由是公开的（它始终匿名）。links
  端点以 401 拒绝匿名升级。外部请求保持匿名，因此只能到达公开路由。
  `cookie(name, value, { secret, request, sameSite?, maxAge? })` 生成一个签名的 `HttpOnly`、`Path=/`、`SameSite=Strict`
  （或 `Lax`）cookie，在远程 origin 上为 `Secure`，其过期时间（`maxAge`）随它一起签名；`readCookie(request, name,
  secret)` 读回它，并检查其签名和过期时间；`readSignedCookie` 给出值及其签名的过期时间
  （用于在 cookie 到期前续期）。没有 `maxAge` 的 cookie 一直有效，直到 secret 改变。
  认证器与请求的 signal 竞速运行：客户端离开或 `close` 封存时，不等待它们就回答 503（或拒绝
  升级）。
- **请求的作用域：** 一个带其主体的 `host.root` 作用域（显式的 `undefined`：匿名）覆盖匹配、
  wraps、路由及其响应，直到响应体写入完成（Chord 的监听器：已刷新）或放弃；客户端断开时其 signal
  中止。匿名作用域在这里得不到任何远程对象服务（`forbidden`：从路由逃逸的 `forbidden` 回答 403，不报告），但它
  调用的本地对象按处理器的写法行事：调用远程类型的本地辅助函数会以宿主身份运行它们。socket
  处理器的作用域持续到其 socket 关闭。
- **`HttpRequest`：** `method`、`path`（点段已解析）、`params`、`query`、`headers`（Web `Headers`）、`origin`、
  `provenance`、`nonce`（每个响应全新）、`remoteAddress`（监听器所知的对端地址，中继请求取中继的地址，经 `fetch`
  且无连接时没有：用于按客户端限制，绝不是身份）、`json(limit?)`（1 MiB；格式错误 400，过大 413）、
  `body(limit?)`（分块，超过限制 413；因断开或流损坏而被截短的 body 是 400：前缀
  永远不会被解析为整体）。逃逸出路由的 `HttpFailure` 回答其状态。Chord 的监听器在响应后排空
  无人读取的 body，最多 64 KiB，否则关闭连接。
- **模式：** 精确段、`:name`（一个非空段，已解码）、末尾的 `/*`（其余部分，可以为空：
  `/files/*` 匹配 `/files`）；`:name` 或 rest 段解码后含 `/`、`\` 或 NUL，或为 `.` 或 `..`，则是
  400；从左到右逐段比较，最具体的匹配胜出（精确、`:name`、`*`）；每个路由用自己的模式
  命名其参数；两个贡献给出同一模式是报告的冲突（`registry_conflict`），按插件名第一个
  胜出；`HEAD` 回退到同一路径的 `GET` 路由；没有路由：404。
- **Wraps：** 阶段为 `observe`、`headers`、`transform`（最外层优先），同一阶段内按贡献者顺序；
  包裹贡献插件自己的路由（`scope: "own"`，默认）或每个路由（`"all"`）；`route` 缩小到一个（无人
  贡献该路由：报告的冲突）。抛出异常的路由或 wrap 是不带消息的 500（`route_failed`、
  `wrap_failed`，并指出插件）。
- **响应：** `json`、`html`、`redirect`、`error`（204、205 和 304 没有 body）、`bytes`（`read(offset, length,
  ctx)`，按消费者拉取以 256 KiB 为单位；一旦请求作用域被封存——因断开或 `close`——就不再开始读取，流会出错，
  即使其消费者不再读取也结束该请求；给出 `size` 时：
  `Content-Length`、`ranges`（单个范围 206，无法满足 416，多个范围 200）；未给出时：读到空读取为止）。抛出异常
  或返回过短的 `bytes` 读取被报告为 `response_failed` 并销毁连接。`bytes` 拒绝
  外部请求（403），除非 `inline` 否则作为附件（此时带 `sandbox` CSP），`download` 名称会去掉
  控制字符和双向格式字符。`fileResponse(path, { download?, inline?, ranges?, mime?, root? })`
  立即执行 stat（文件缺失为 404，给出 `root` 时其外的真实路径为 403），在第一次读取时打开句柄，
  并在请求作用域封存时关闭它；其类型来自一个小表（文本、图像、音频、视频），除非明确指定，
  绝不返回 HTML 或 SVG。
- **默认头**出现在每个回答上，包括组件自己的 403、404 和 503：`Cache-Control: no-store`、
  `X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`、`X-Frame-Options: DENY`（没有 framers 时）、一个 CSP
  （`default-src 'none'`，脚本为 `'self'` 和响应自己的 nonce，`connect-src` 为 self 及其 WebSocket，`base-uri
  'none'`，`form-action 'self'`，`frame-ancestors` 为 framers 或 `'none'`，加上贡献的源；有贡献的
  `scripts` 路径时，`script-src` 是请求 origin 的这些路径和 nonce，而不是 `'self'`）。响应自己的
  头会替换同名的头（列表每个值发送一行：多个 `Set-Cookie`）；头含 CR、LF 或
  NUL，或值不是 JSON，都是报告 `response_failed` 的 500。
- **Sockets：** 在准入、origin 检查和认证器之后（无主体且非公开：在
  插件代码之前 401），一个
  `ws` WebSocket（每次升级一个自己的服务器，不压缩）附带 `error` 监听器（过大的帧
  会关闭它，1009）；抛异常的处理器被报告 `socket_failed` 并关闭它（1011）。静默 15 s 后 ping，
  再过 15 s 无应答则终止。客户端在其升级进行认证时离开会中止该工作。
- **Links：** `links.path` 升级为 `host.accept(webSocketLink(socket), { principal, limits })`，其参数来自
  `links.options` 给该 socket 的值（`maxPayload`：默认 1 MiB）；停止读取的客户端
  在超出正在发送的帧 4 MiB 之后被切断。`links.opened(request, principal, close)` 获知每个被接受的链接；`close()`
  立即终止该链接，如同撤销（应用关闭其已撤销凭据的链接），钩子返回的内容
  在链接关闭时被调用。
- **撤销：** 当路由变化移除了某链接或 socket 所经过的宿主、中继或 socket 处理器时，
  它立即被终止且其作用域被封存（没有对端可以忽略的关闭握手）。身份属于处理器：只改变其
  hosts 的可写量保留自己的 socket。升级在其认证器回答后，会再对照当前
  路由器检查一次。
- **`close(ctx)`：** 拒绝新的请求和升级（503），关闭 socket 和链接（1001，在
  `closeTimeout` 时终止），等待运行中的请求和升级最多 `closeTimeout`（30 s；`ctx` 已中止时：完全不等待），
  然后封存。要在 `host.close` 之前运行它：宿主的 close 会先封存每个请求的作用域，因此监听器的原生
  close（它也会执行同样的关闭，然后关闭其连接）只能封存。
- **Node 自身的限制**在监听器上保持 Node 的默认值：`headersTimeout` 60 s、`requestTimeout` 300 s、16 KiB
  头（431）、keep-alive 5 s。

## 示例

`test/examples/`：`40-http`（监听器、带 nonce 的页面、一个 JSON 路由和带范围的下载）、
`44-http-wraps`（插件自己的 wrap 以及包裹每个路由的 wrap）、`45-plugin-socket`（插件的 WebSocket，没有主体时
被拒绝）、`46-allowed-hosts`（在运行时允许其宿主的隧道插件）、`47-http-own-server`（挂载在
应用自己的 Node 服务器中的处理器）、`48-http-baseline`（签名的 cookie、外部请求、页面链接、
webhook）。

## 目录内容

`http.ts`（`createHttp`：切面、`fetch`、升级适配器、`close`）、`node.ts`（Chord 的 Node 服务器：按组件读取的方式处理
Node 请求、写出回答；供挂载在 Node 上的应用使用的 `nodeRequest`）、`incoming.ts`（两者共用的一个
请求形状）、`router.ts`（注册表 `Http` 及其 `compose`）、`authenticate.ts`（`Authenticators`）、
`admission.ts`（provenance、中继、外部请求、`Origin`）、`headers.ts`（默认头和 CSP）、
`cookies.ts`（`cookie`、`readCookie`）、`request.ts`（`HttpRequest`、body、`HttpFailure`）、`response.ts`（把描述
变成回答：范围、附件、按需拉取的 body）、`file.ts`（`fileResponse`）、`upgrades.ts`（链接和插件 socket：
保持、撤销、心跳、关闭）。
