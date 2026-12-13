# surfaces（服务端）

Web 与终端 surface 的服务端（slice 11 §1、§4；决定 "Slice 11, P3" 与 "P5"）：
`@earendil-works/chord/surfaces`。应用套件（app kit，`startServer({ web, tui })`）会创建它们；也可手动创建：

```ts
const web = webSurface({ plugins, entry: "./src/web/main.ts", page: (request, assets) => shell(request.nonce, assets), paths: ["/"], public: false }, ctx);
const tui = tuiSurface({ plugins, entry: "./src/tui/main.ts" }, ctx);
// web.facet, tui.facet among the server's core facets; web.step("web"), tui.step("tui") after the server's in a rollout
// after the server's load (and its listen): the base bundle and the kind's first set; never rejects
const built = await web.build();      // { kind: "built", base, inputs } | { kind: "failed", error }; web.built after
if (built.kind === "built") await plugins.watchBase(built.inputs);   // an edit of what it read asks for a restart
web.close(); tui.close();             // at the server's close, before HTTP drains: a build under way ends, its child killed
```

- **基础 bundle**（`bundle.ts`、`surface-build.ts`）：由 `build` 构建一次（套件中：服务器开始监听之后，
  每次启动都按当时的文件构建；直到重启之前不再构建：它读取过的文件发生改变时，一旦应用记录了 `inputs`，就会在
  plugins 组件的 `base` 中被列出，见决定 "A base change answers restart needed"），由 esbuild 从入口构建（其
  导入只内联一次：该 kind 的应用 API、Chord、React），以其所有输出的 hash 命名。页面：一个 ES 模块
  `base.<hash>.js`（它自己的模块导入入口，因此把该入口导入回来的 chunk 导入的是它的一个 chunk，且入口的代码在
  `"sideEffects": false` 下也会运行）、其 CSS `base.<hash>.css`、`assets/` 下的资源，以及 `lazy/` 下的 chunk
  （见下方决定 "Lazy page modules"）。终端：一个 CommonJS 脚本，沙箱从内存中用其自己的 `require` 求值（只允许
  内置模块）。输出路径以构建的输出根为基准（`base.js`、`lazy/…`），因此原生 Windows 路径也以同样方式提供。
  surface 的每条路由（其文件、其 `base` hash、页面、启动器的启动）都等待构建，并在无人构建时启动它；无法构建的
  base 让这些路由返回 503（surface 的 `build` 以 esbuild 的错误解析为 `failed`，由应用上报）并让 surface 的
  rollout 步骤失败；服务器继续运行。构建在 base 子进程中进行（`base-process.ts`、`base-child.ts`：每次构建或
  扫描一个子进程，它通过 IPC 应答后退出，一并带走 esbuild 的内存；"无应答"在其 IPC 通道关闭后判定），使用创建
  surface 时的 context：它的 abort 或 surface 的 `close()` 会杀掉该子进程。被给予 `memo`（`BuildMemo`、
  `build-memo.ts`：测试 harness 的，见决定 "A build memo for test harnesses"）的 surface 会采用同进程另一个
  surface 为相同请求（入口、平台、前缀、conditions、tsconfig）构建的 base bundle，不 fork 子进程。memo 在进程
  的整个生命周期内保留它，不做任何检查：harness 的契约是期间 memo 的目录不变，而 `changedInputs()` 会列出保留的
  输入中确实改变了的那些，供 harness 在退出时大声失败。surface 只解析一次其 conditions，key 和构建共用；它对
  另一个 surface 构建的等待在其自身 close 时结束。包按 `conditions`（surface 的选项）解析，默认取服务器进程的
  （`processConditions(process.execArgv, NODE_OPTIONS)`：两者的 `--conditions`/`-C` 标志，`NODE_OPTIONS` 按
  Node 的拆分方式拆分，包括带引号的值）；页面的构建会加上 `module`，esbuild 的默认值有它，而自定义 conditions
  会丢掉它。`inputs` 是构建读取的每个文件，以其字节的 hash 为键，即其加载器交给 esbuild 的那些字节
  （`BaseInputs`）：套件的 `base` 标记与它们比较。
  - **惰性 chunk：** 页面 base 代码中的每个字面量 `import("…")` 都是按内容命名的 chunk，在首次调用时获取
    （浏览器的模块映射会保留它：一次获取，一个实例）；它与脚本（React）共享的模块位于两者都导入的共享 chunk 中，
    由页面预加载（`BaseBundle.preload`、`<link rel="modulepreload">`）；chunk 的 CSS 在 base 的样式表中；其输入
    与其他输入一同记录。
  - **被拒绝：** base 打包的任何位置上的完全动态 `import(x)`，包括它导入的包中，以及文件无法解析的字面量导入
    （即使调用捕获了其失败）：构建失败，并指名文件和行号。模板（`` import(`./langs/${name}.ts`) ``）或条件
    （`import(ts ? "./ts.ts" : "./js.ts")`）目标交给 esbuild 展开：它能匹配的每个文件都是一个 chunk 和一个输入，
    之后加入该文件夹的文件只有重启才会被采纳。
  - **副作用顺序：** esbuild 会把脚本与 chunk 共享的模块移入共享 chunk，它在脚本自身代码之前运行。需要另一个
    模块副作用的模块应自己导入它，绝不依赖入口的导入顺序：若 `main.ts` 先导入 `./polyfill.ts`（它设置
    `globalThis.readTheme`）再导入 `./theme.ts`（`export const theme = globalThis.readTheme()`），而一个惰性
    模块导入 `theme.ts` 时，它会被移到 polyfill 之前，页面启动失败；`theme.ts` 自己导入
    `./polyfill.ts` 则保持顺序。
  - **失败的加载保持失败：** 获取失败的 chunk（离线、503）会让该页面中之后每次对它的 `import()` 都 reject，
    直到重新加载（浏览器把失败保留在其模块映射中）。引擎会显示错误，不提供就地重试。
  - **插件与终端：** 插件不保留 `import()`；终端的 base 会内联它。
- **已发布的脚本**（`published.ts`、`current.ts`）：该 kind 的当前集合（构建时的 `plugins.scripts(kind)`，
  每个 rollout 步骤的 `plugins.current(kind)`），作为已注册脚本 `<prefix>plugin/<name, / as ~>.<digest>.js`，
  其 CSS 在其旁为 `<name>.<digest>.<hash of the CSS>.css`（只有 CSS 改变时保留脚本的 digest；每个脚本带内联
  source map），插件资源在 `<prefix>assets/` 下（套件的 `publicPath`），以及合并文件 `<prefix>plugins.<hash>.js`
  （不带 source map：浏览器每个文件读一个）；新构建失败的插件保留其上一个脚本、CSS 和资源（已上报，保持
  dirty）；最近四个集合的文件继续提供；插件的文件在首次发布时编码一次，被展示它的每个集合共享。终端插件没有
  资源（Node 构建会拒绝它们）。脚本对象（`WebScripts`、`TuiScripts`，version 2）显示脚本的状态：在第一个集合
  之前是 `{ kind: "building" }`，之后是 `{ kind: "built", set }`。它们派生自一个本地对象
  （`chord.web.current`、`chord.tui.current`），该对象用 `self.follow` 跟随 surface 构建的状态：不推送任何
  东西，因此在构建期间持有它的客户端（比如重连到已重启服务器的客户端）会在第一个集合落地时拿到它；rollout 步骤
  发布时不等待客户端，并报告相对前一个集合新增、改变和移除的插件。
- **文件**（`served.ts`）：`Cache-Control: private, max-age=31536000, immutable`（仅在这些路由上覆盖基线的
  `no-store`）。
- **页面的加载：** 页面、两个脚本（合并的插件文件，deferred，然后是 base bundle，一个模块脚本：页面解析完成后
  两者按文档顺序运行）、base 的共享 chunk（若有，已预加载），以及每个有 CSS 的插件一个样式表（与 base bundle
  自己的样式表并列）；bootstrap（写在样式表之前）命名每个插件的样式表，因此页面知道哪个 `<link>` 对应哪个插件
  的代码，并记录每个加载如何结束（加载失败，包括 HTTP 错误，会在下一次更新时重新加载）。
- **Web 路由**（`web.ts`）：`GET /_chord/web/:file`、`plugin/:file`、`assets/:file`、`lazy/:file`（除非
  `public`，需登录）、`GET /_chord/web/base`（公开，`no-store`：过期的页面会请求它）、位于 `paths` 的页面
  （`page: true`，除非 `public`，需登录）。CSP 追加：`style-src 'self'`、`img-src 'self' data:`、
  `font-src 'self'`。脚本只能来自 `/_chord/web/`（HTTP 组件的 `scripts`：`script-src` 是请求来源的该路径加上
  nonce，因此没有其他同源响应能作为脚本运行）。`PageAssets`（`bootstrap`、`script`、`preload`、`plugins`、
  `styles`）和 `pageScripts(assets, nonce)` 供应用的模板使用。
- **无路由**（`routes: false`，见决定 "Surfaces for an app with its own HTTP stack and styling"）：surface 的
  facet 只提供脚本对象；应用自己以其访问规则和 CSP 提供 `file(path)`（一个 `HttpResponse`：该文件永久有效、
  404、构建失败时 503）、页面（通过 `pageAssets()` 和 `pageScripts`）以及 `base()`（过期页面请求的 hash）。
  `buildBase` 和 `pageBootstrap` 离线构建页面（静态页面，`startPage({ follow: false })`）。
- **Node 入口的扫描**（`node-base.ts`）：`nodeBaseInputs(entry, conditions, context)` 在 base 子进程中记录
  Node 代码的静态导入图及其字节 hash（应用套件对服务器自身代码的记录）；无法解析的文件的静态导入会被记为 gone，
  动态导入或无法解析的包会被略去。`editedSince(inputs, since)` 把在 `since` 之后被编辑的每个文件（在其代码被
  加载时）标记为已改变，用于代码加载之后进行的扫描。
- **解析**（`BaseResolution`）：base 的包以服务器进程的 conditions 或给定的 conditions 解析；若服务器的加载器
  通过 tsconfig 的 `paths` 解析 workspace 包（p2 的源码解析器，没有 `dist/` 的检出），则传入 `tsconfig`，base
  通过相同的 `paths` 解析。否则不读取任何 tsconfig.json。
- **终端路由**（`tui.ts`）：`GET /_chord/tui/start`（`TuiStart`：base hash、脚本、合并文件；需登录）、
  `GET /_chord/tui/base`（公开）、文件（需登录）。

示例：`56-web`（一个页面、两个 web 插件、就地应用一次编辑）、`57-tui`（一个沙箱化终端客户端）、`58-themes`
（一个主题插件实时改变页面和终端样式）、`59-chat`（一个聊天：每个频道一个 worker，通过套件的 `Files` 上传，
页面与终端同一房间在线，选名登录）。

测试：`test/node/surfaces/`。
