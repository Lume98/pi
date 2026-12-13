# web（浏览器侧）

应用的 web 入口使用 `startPage`（切片 11 §2），它是服务端构建的 base bundle：`@earendil-works/chord/web`。服务端侧是 `@earendil-works/chord/surfaces`（`webSurface`）。

```ts
startPage<P>({
	connect: () => new WebSocket(`${location.origin.replace(/^http/, "ws")}/chord`),
	modules: { "@acme/app/v3": api, "@acme/app/v3/web": apiWeb, react: React, "react/jsx-runtime": jsx },
	core: [{ name: "@acme/web", facet: webCore }],
	canRetry: async () => true,                    // false: stop reconnecting (a guest's ended share)
	onConnection: (state) => setBanner(state),     // connecting | connected | waiting
	render: (host) => createRoot(root).render(<HostProvider host={host}><App /></HostProvider>),
	telemetry: true,                               // record: spans sent to the server's PageTelemetry
});
```

- 页面的内联 bootstrap（`PageAssets.bootstrap`，即响应的 nonce）在合并文件运行前定义 `chordFacet`；它的脚本会排队，`startPage` 接收它们（`scripts.ts`）。之后的脚本通过 `<script src>` 加载，每个一个，并解析请求它们的 fetch；不使用 `eval`（页面的 CSP：`'self'` 和 nonce）。
- kit 的 `Themes` provider 是核心 facet 之一；活动主题（注册表、用户的 `ThemeChoice`、`prefers-color-scheme`）以 CSS 自定义属性和 `:root` 上的 `color-scheme` 写入（`themes.ts`），无需重载。
- kit 的 `Translations` provider 也在其中；活动语言（注册表、用户的 `LocaleChoice`、`navigator.languages`，在 `languagechange` 时跟随）是 `useMessages` 所用的宿主语言，也是根元素上的 `lang` 和 `dir`（`language.ts`、`followLanguage`）；报告以 `{ kind: "messages", report }` 形式到达 `onError`。
- 插件样式表跟随每个插件运行的代码（`PageStyles`、`styles.ts`、客户端的 `styles`；bootstrap 为每个插件的 `<link>` 命名，并记录其加载如何结束：页面首次加载即失败的样式表——包括 HTTP 错误——会像后来失败的那样重新加载）。一次更新会在旧样式表之后紧接着以非活动方式（`media="not all"`：已加载，未应用）获取插件的新样式表（对页面新出现的插件则放在 set 顺序中的位置：插件之间的层叠顺序保持不变），并在重载前等待它（`load` 或 `error`，最多 10 s）。然后它为每个采用新代码的插件应用新样式表，并在页面于重载后绘制一帧之后弃用旧样式表；新脚本失败的插件（保留了旧代码）绝不显示其新样式表，该表被丢弃且不应用。未加载、或 10 s 内未加载的样式表会被报告（`stylesheet_failed`），新代码仍然生效；10 s 后仍在加载的样式表在加载时应用，失败的样式表会在下次更新时以同一 URL 重新获取。客户端的 stop 会结束等待并移除它准备的样式表；其请求稍后完成也不改变任何东西。
- **限制：对象贡献的 UI。** 旧样式表在重载一帧后被弃用，这对插件 facet 贡献的 UI 是正确的（它的新组件在该次重载中替换旧组件）。一个贡献 UI 的对象会保留其旧贡献，直到其后继处于 live 状态（设计 §21：排空例程、缓慢的原生实现、依赖）：在这段重启期间，它的旧 UI 可能显示为无样式（其 class 的规则已消失）。浏览器测试 `styles.test.ts` 让这一点保持可见。要避免它，请从 facet 贡献 UI。
- 过期的页面会重载。
- `limits`：页面从服务端接收内容的各部分限制（`PartLimits`；默认按不受信任的链路，线上 16 MiB、解码后 64 MiB），与 `startClient` 的接收方式相同。
- `themes: false`：没有 `Themes` provider，不在 `:root` 上写入任何内容（应用自行给页面上样式）。`follow: false`：静态页面（用 `buildBase` 和 `pageBootstrap` 离线构建、在别处提供）：只有合并后的插件，没有更新，永不判定过期。
- 使用 `telemetry: true` 时，页面的宿主在内存中记录（`TelemetryRecorder`，span id 为 `browser:<incarnation>:<n>`），并每 3 s 以及页面隐藏时把已完成的 span 发送给服务端的 `PageTelemetry`；一次点击是它自己的 trace，使用 `host.root(fn, ctx, { trace: { name } })`。kit 的服务端在有 store 时提供该对象。
- Wake（`environment.ts`）：再次可见、`online`、来自前进/后退缓存的 `pageshow`、Chromium 的网络变化。

在真实浏览器中的测试：`test/node/web/`（Chromium：`CHROMIUM_BIN`，否则 `chromium-docker`；没有则跳过）。
