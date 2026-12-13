# react

React 绑定（切片 11 §3，决策 "Slice 11, P7"）：`@earendil-works/chord/react`；可选（React 是可选的对等依赖），非 React 应用永远不会加载它。不含组件，不含样式。

- `HostProvider({ host })`、`useHost()`。
- `useHold(Type, params)`：在组件挂载期间持有一个引用，卸载时释放，`params` 变化时重新持有（按值比较）；首次渲染时为 `undefined`。
- `useWatch(watchable)`：它的当前值（没有值时是 `undefined`），值变化时重新渲染（`useSyncExternalStore` 基于 `watchStore`）。
- `useRegistry(R)`：注册表组合后的值（加载期间为 `undefined`；`R` 为 `undefined` 时也是 `undefined`，因为没有注册表可读；`R` 变化后绝不会是另一个注册表的值）；`useRefState(ref)`：该引用的状态。
- `useLive(ref)`（切片 15 §1.5）：`ref` 处于 live 时返回它，在它上次以 live 状态稳定后再次加载期间（重新绑定、链路断开）也返回它，其余情况返回 `undefined`（没有引用、首次加载中、加载失败或被拒绝、已结束）；当这种情况变化、以及它的 `granted` 变化时重新渲染：它获得的成员（`ref.add`、`ref.history`）与授权在同一帧渲染中一起出现和消失。`useRefState(ref)` 可说明为何没有值。该值只对读取它的那次渲染为真，不跨 `await` 成立。`useWatch(undefined)` 和 `useEvents(undefined, …)` 什么都不做，因此组件无需为每一项权限写分支。
- `useEvents(member, listener)`：一个事件成员（属于某个引用，见决策 "Events: fire-and-forget members"）在组件挂载期间（且 `member` 保持同一对象）订阅：每个事件调用最新的 `listener`（每次渲染产生的新函数不会重复订阅）；没有成员时什么都不做；事件本身不会触发重新渲染。
- `useMessages(t)`：`{ t, locale }`，插件的消息文本绑定到宿主语言（跟随 `startPage`），语言或某条翻译变化时重新渲染；在跟随语言之前，使用第一个目录。
- `usePageState(key, initial)`：即 `useState` 的那一组返回值，值由页面（宿主的生命周期）按 `key` 保存（`surfaces/page-state.ts`，与 `TuiScope.pageState` 共享），因此因插件重载而重新挂载的组件仍能保留它。
- 乐观 UI 不需要 Chord 提供专门的 hook：直接在调用上使用 React 的 `useOptimistic` 和 `startTransition`。一次调用会在其应答宿主（以及转发其应答的宿主）于应答前提交的每一次变更之后，在页面中稳定下来，因此乐观值会被真实值替换，而不会被旧值替换（设计 §3，决策 "A call's answer follows its state"；在应答之后提交的变更，或来自不转发该应答的宿主的变更，不在覆盖范围内）。指南中的 "Optimistic UI"（`docs/guide-plugins-hosts/book.md`）演示了这一点。
- 因重载而卸载的组件并未离开（设计 §21）：它的释放就是普通的释放。重载后的插件中的组件是一个新函数并会重新挂载，其 `useState` 从头开始：必须存活的是页面状态。

测试：`test/node/react/`（Node 中的 `stores.test.ts`，真实浏览器中的 `hooks.test.ts`）；仅页面状态在 `test/surfaces/page-state.test.ts`，仅 live 读取在 `test/surfaces/live.test.ts`。
