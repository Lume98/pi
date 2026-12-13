# tui（沙箱侧）

沙箱内的终端客户端代码（切片 11 §4，决策 "Slice 11, P8" 与 "P9"）：`@earendil-works/chord/tui`。启动器是 `@earendil-works/chord/tui/launcher`（`src/node/tui`），服务端是 `@earendil-works/chord/surfaces`（`tuiSurface`）。

```ts
// the app's terminal entry (its base bundle)
startTerminalRuntime<P>({
	modules: { "@acme/app/v3": api, "@acme/app/v3/tui": apiTui },
	core: [{ name: "@acme/tui", facet: tuiCore }],
	render: ({ host, terminal, theme, copy, open, attach, exit }) => {
		const scope = new TuiScope(host, () => redraw());          // hold, watch, registry; dispose
		terminal.onInput((data) => …); terminal.write(frame);
		theme.fg("accent", "Notes");                             // colours by role
		const t = scope.messages(messages);                      // a plugin's texts in the host's language
	},
});
```

- `bridge.ts`：沙箱与启动器之间的消息（输入、尺寸调整、转发的链路 socket，以及带应答的请求：插件脚本、服务端 base、`copy`、`open`；还有 `outdated`、`exit`、`failed`）。bootstrap 会把 bridge 留在 `globalThis.chordBridge` 上；运行时会在任何插件运行前把它取走。
- `channel.ts`：沙箱侧：请求、`RelayLink`（一条由启动器转发其字节的 Chord 链路）、输入和尺寸调整。`terminal.ts`：经 bridge 桥接的终端（尺寸、写入、输入、尺寸变化）。`theme.ts`：主题查询（`fg`、`bg`、`onChange`）。`runtime.ts`：客户端（`startClient` 配合 `TuiScripts`；脚本通过 `vm` 运行；没有 wake），kit 的主题与翻译，以及跟随用户选择与启动器 `locales`（bridge 的起点）确定的语言。
- `scope.ts`：`TuiScope(host, changed)`：`hold`、`watch`（一个读取器，没有值时是 `undefined`）、`registry`、`live(ref)`（`ref` 处于 live 时以及上次以 live 状态稳定后再次加载时的读取器，即使没有重绘读取过它，也如此，其余情况为 `undefined`；它跟随状态，因此为另一份授权重新绑定时会调用 `changed`；对应 React 的 `useLive`）、`on(member, listener)`（事件成员，订阅直到 `dispose`；事件只调用 listener，绝不调用 `changed`）、`pageState(key, initial)`（宿主在 `key` 处的值，与 React 的 `usePageState` 共享：插件重载后重新打开的 scope 仍能找到它）、`messages(t)`（每次调用时按宿主语言返回插件消息；语言或某条翻译变化时调用 `changed`）、`optimistic(read, reduce?)`（对应 React 的 `useOptimistic`：读取器，`add(action, call)` 在每次添加的调用稳定之前，对所有进行中的 action 显示 `reduce(current, action)`（没有 reducer 时取最后一个 action），以及 `pending`）、`dispose`（之后不再调用 `changed`）。引用会自行等待并重新绑定；不依赖终端库。

测试：`test/tui/`，以及与启动器和沙箱一起运行的 `test/node/tui/`。
