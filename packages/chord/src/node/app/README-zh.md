# app

应用套件（app kit，slice 13，设计文档 §23 "The app kit"，决策 "The app kit, point 1" 至 "point 5"）：在 `http`、`workers` 和 `plugins` 之上的一层带明确取向的实现，使一个应用就是它的 API、它的内置插件和一个启动脚本。服务器上用 `startServer`，worker 入口里用 `startWorker`；套件会创建数据目录、存储、宿主，提供默认拒绝的 HTTP、登录与所有者登录、设备配对、每个宿主的文件、按地址的导出与导入，以及带 "apply changes" 的插件根。仅限 Node。导出为 `@earendil-works/chord/app`。示例 53（`53-app/`，一个完整的小应用）、54（登录与配对）和 55（导出与导入）运行同一个应用；65（`65-files.ts`）在独立宿主上展示 `Files`。

## 面向应用（`index.ts`）

```ts
// start.ts (the app's start script)
const app = await startServer<P>({
	name: "acme",                                   // the default data directory: ~/.acme
	dataDir: process.argv[2],                       // optional; no environment variables
	root: "./plugins",                              // the app's built-in plugins (required root); this is the default
	listen: { host: "127.0.0.1", port: 8788 },      // 127.0.0.1 and a free port by default
	api: { name: "@acme/app", versions: ["v3"], modules: { "@acme/app/v3": v3, "@acme/app/v3/server": v3server } },
	kinds: { server: { platform: "node" }, worker: { platform: "node" } },
	principal: {
		server: { kind: "server" },
		worker: (address) => ({ kind: "worker", key: address.key }),   // only with worker kinds
		owner: { kind: "user", id: "ada" },        // whom the owner's sign-in and pairing sign in
	},
	workers: [{
		kind: Project,                              // a host kind of the app, any params
		entry: "./worker.ts", execArgv: [...], env: {...},
		facet: "worker",                            // the facet kind its workers load (default)
		start: (address, ctx) => ({ id: address.params.id }),   // WorkerInfo.start
		authorize: (principal, address) => mayReach(principal, address),
		idleMs: () => 5 * 60_000,
	}],
	files: { maxFile: 256 * 2 ** 20, maxTotal: 4 * 2 ** 30 },  // every host's caps (these are the defaults)
	install: { npmCommand: ["npm"] },               // how installs run npm
	limits: { ephemeralSignIns: 1000, pendingPairings: 100, pairingsPerAddress: 10,   // the defaults
		uploads: 64, importBytes: 4 * 2 ** 30, importEntries: 100_000 },
	web: { entry: "./src/web/main.tsx", page: (request, assets) => shell(request.nonce, assets) },   // slice 11
	tui: { entry: "./src/tui/main.ts" },
	base: ["./src/app/", "./start.ts"],             // base code besides worker entries and the base bundles' inputs
	timeouts: { closeTimeout: 30_000, readyTimeout: 60_000 },   // every host's (server and workers; the defaults)
	onError: (error) => log(error),                 // AppError: { kind: "host" | "http" | "workers" | "plugins" | "base_build" | "server_scan", error }
}, ctx);
console.log(`Open ${app.ownerLink()}`);
app.host; app.http; app.workers.get("project"); app.plugins.state; app.dataDir; app.ownerTokenFile;
await app.basesBuilt;                                       // the bases built after the listen (failures reported)
await app.baseWatched;                                      // base code recorded and watched (after the start)
await app.plugins.install({ kind: "git", git: url, ref: "v1" }, ctx);   // into <dataDir>/plugins/
const { restartNeeded } = await app.applyChanges(ctx);      // build the dirty plugins, roll out; base files changed
await app.exportData(Project({ id }), "p.tar", ctx);
await app.importData("p.tar", Project({ id: "copy" }), ctx);
await app.close(ctx);                                       // http, workers, host, store, plugins, the lock

// worker.ts
startWorker<P>({ api, kinds, busy, onError });
```

- **主体类型** `P` 由应用定义。套件需要 `principal.server`、`principal.owner`（`P` 的任意值：应用的用户之一或它自己的某个类型）以及在有 worker 类型时的 `principal.worker(address)`（有 worker 类型却缺它是 `AppOptions` 上的类型错误，`workers` 列表被标注为数组而非元组且为空时也一样）。所有者必须是严格 JSON（登录以 JSON 保存它），且不能是服务器的主体：两者任一 `startServer` 都拒绝。所有者链接、所有者令牌文件和设备配对都以 `principal.owner` 登录；配对的确认与批准、其上限豁免和邀请按规范 JSON 识别它（`samePrincipal`：默认的主体键，每个主体对象只计算一次）。在两次启动之间改变 `principal.owner` 会替换所有者令牌文件并吊销其登录；为先前所有者签发的其他登录仍属于先前所有者自己（应用若需要，可通过 `SignIns` 吊销它们）。
- **API 的模块**按约定命名：每种类型用 `<api>/<version>`，某个类型自己的用 `<api>/<version>/<kind>`；某个类型的 `packages`（web 类型的 React）是另外的宿主包。这些模块是本进程的实例；worker 的入口传入同一个 `api` 和 `kinds`。
- **`startServer`** 按顺序：数据目录，按其真实路径（当它是主目录、文件系统根目录或属于其他用户时拒绝：套件会把它设为私有）、其锁（每个数据目录一个服务器，经符号链接也算：第二个在等待一秒后被拒绝）、被设为私有的目录布局（见下）、cookie 密钥、服务器的存储、宿主（地址 `Server()`，`principal.server`）、`createHttp`（`/chord` 上的 links 端点）、带两个根的 plugins 组件、每个 worker 类型一个 workers 组件（没有 worker 类型时没有）、用套件的核心 facet（`chord.http`、`chord.app.info`、`chord.app.sign-ins`、`chord.app.owner`、`chord.app.pairing`、`chord.app.files`、`chord.themes`、`chord.themes.choice`、`chord.translations`、`chord.locale.choice`）加载的服务器插件、所有者令牌文件、监听端口、所有者链接。然后，在启动路径之外：基础被构建（web 与终端的基础包、每种 worker 类型的 worker 基础；`app.basesBuilt`；见 "启动开销"），以及基础代码被记录并监视（`app.baseWatched`）：每个基础在构建完成后记录一次，然后扫描服务器自己的代码。必需根中的插件失败会以该 plugins 组件的 `PluginError` 拒绝，此时一切都已关闭。`close` 是幂等的。
- **`startWorker`** 是 `workerMain` 加上：worker 的目录 `workers/<kind>/<key>/` 及其中的存储、位于该地址并作为 `principal.worker(address)` 行事的宿主、先连接到服务器（受信任，作为服务器的主体）、用 worker 的核心 facet（`chord.app.worker-info`、`chord.app.files`、`chord.translations`）加载的插件、来自应用的 `busy`。worker 的错误以固定的 "worker failed" 到达服务器（错误留在 worker 的 `onError` 中）。

## 启动数据

套件的启动数据对象向插件提供进程值：`AppInfo`（`chord.app.info`，在服务器上：`dataDir`、`name`、`version`、最新的 API 版本、`owner`，即应用的 `principal.owner`）和 `WorkerInfo`（`chord.app.worker-info`，在 worker 上：`address`、`start`，即应用的 `start(address)` 产生的启动数据）。插件通过应用的 API 执行 `self.get(AppInfo, {})`，该 API 重新导出它们；进程的其他任何东西都不会到达插件。提供它们的 facet `appInfoFacet(info)` 和 `workerInfoFacet(info)` 被导出，供自行运行宿主（服务器和 worker 在同一进程中的应用测试）的应用使用。

## 基础代码

应用的基础代码是它的 API、启动脚本和 worker 的入口；其他一切都是插件。该模式（决策 "The plugin model"，第 8 点）：应用核心注册表的提供者和它的 harness 对象是应用必需根的插件，而不是启动脚本传入的 facet，因此它们像任何插件一样重载，而 API 只声明注册表；进程值（路径、启动数据、版本）通过启动数据对象到达它们，而不是通过对启动脚本的闭包。示例 53：API 声明 `Sections`，home 插件提供它并读取 `AppInfo`。

## 登录

- **默认拒绝**（`http`）：没有主体的路由或 socket 在插件代码运行之前返回 401，除非其 contribution 声明 `public: true`；`/chord` links 端点需要主体。
- **登录**（`SignIns`、`chord.app.sign-ins`，本地，每个服务器一个；决策 "Sign-ins, not sessions"）：一次登录就是一个以某个主体登录的浏览器或设备：它的 cookie 或令牌、它的过期、它的吊销。`issue({ principal, label, kind: "browser" | "device" | "ephemeral", secure? })` 返回 `{ id, token, cookie }`，`verify(token)` 返回主体或 `null`，`revoke(id)`，`list`（浏览器和设备登录：`id`、`label`、`kind`、`principal`、`created`、`lastUsed`；绝不是令牌或哈希）。令牌是 `<id>.<secret>`（32 个随机字节，base64url）；只保留 secret 的 SHA-256，以常量时间比较。套件的认证器读取 `Authorization: Bearer <token>` 或登录 cookie `chord-sign-in`（用 `server/cookie-secret` 签名，`HttpOnly`、`SameSite=Strict`、远程浏览器为 `Secure`，400 天，超过一天后由响应续期，因此在每个 400 天内使用过的浏览器保持登录；临时登录只在浏览器运行期间有效）；格式错误的令牌或并非登录的 id（包括原型键）就是普通的 401。浏览器和设备登录持久化在服务器的存储中；`lastUsed` 最多每分钟写一次，400 天未使用的登录结束（在使用时检查，随即删除）。临时登录（一次公开登录）只存在于内存中（`ephemeral-sign-ins.ts`），从不列出：最多 `limits.ephemeralSignIns` 个，且没有一个比服务器的运行更长寿，因此一次登录的开销与之前发生过什么无关。超过上限时最旧的结束：大量登录会把最早的临时用户登出（为有界内存付出的代价）。临时登录随其客户端的连接结束（slice 11）：一旦用它打开的最后一条 Chord 链接关闭且一分钟内没有新的打开（一次重载、一次重连），或者登录后一分钟内没有打开；links 端点的 `opened` 钩子对它们计数。
- **所有者链接：** 每次启动生成一个一次性令牌（单次使用，10 分钟，上次启动的失效），`app.ownerLink()` 是 `http://<the address listened on>:<port>/_chord/owner#<token>`（`0.0.0.0` 用 `127.0.0.1`，`::` 用 `[::1]`，IPv6 地址加方括号）。`GET /_chord/owner` 的页面把片段中的令牌提交到 `POST /_chord/owner`（公开），后者消费它并设置所有者浏览器登录的 cookie。令牌留在片段中：浏览器从不发送它，所以它永远不会进入日志。仅靠回环地址不算所有者。
- **所有者令牌文件** `<dataDir>/owner-token`：所有者的设备登录，供同一台机器上的命令行客户端使用，模式 0600，一步写入（以一个独占创建的 0600 临时文件，再链接或重命名到位）。只要其令牌仍以所有者身份认证就保留（其登录存在、secret 匹配、未过期、其主体是 `principal.owner`；其模式再次设为 0600）；否则在下一次启动时替换，当其指向另一个主体（所有者变了）时吊销其登录。
- **设备配对**面向其他地方的客户端：`POST /_chord/pair`（公开，`{ label? }`）返回 `{ code, poll }`；所有者登录后打开 `/_chord/pair/<code>`（仅所有者，一个指明设备的确认页）并批准；客户端的 `POST /_chord/pair/poll { poll }` 在此之前回答 `{ status: "waiting" }`，之后回答一次 `{ status: "approved", token }`，然后 404。码是来自 31 个无歧义字符（`crypto.randomInt`）的 `XXXX-XXXX`，单次使用，10 分钟；poll secret 以哈希保存。询问是公开的，因此匿名客户端发起的配对是有界的：总共 `limits.pendingPairings` 个，每个客户端地址 `limits.pairingsPerAddress` 个（`HttpRequest.remoteAddress`）；超过则 429。代价：填满上限的人会把匿名配对锁在外面最多 10 分钟，而在隧道或中继后面每个远程客户端共享一个地址（隧道的），因此一方的十个请求会为所有人阻塞远程配对。已登录所有者的 `POST /_chord/pair` 不计入：所有者总能发起一个。配对和所有者链接存在于内存中：重启会丢掉它们。

## 可选插件

`defineUsers(profile)`（按 id 的账户，使用应用的 profile schema：`Users` 带 `list`、`get`、`update`、`remove`）、`inviteFacet()`（所有者，`AppInfo.owner`，用 `POST /_chord/invites { principal, label }` 生成一个 7 天单次使用的链接，其页面以该主体登录受邀者）和 `ephemeralLoginFacet<P>()`（一个公开的 `POST /_chord/login { name }`，以 `{ kind: "user", id: <fresh>, name }` 登录，除非 `P` 允许否则是类型错误）。它们是导出的 facet，不是插件目录：每个都以应用的设置为参数（一个 profile schema、主体类型），而插件目录无法导入套件（插件只导入应用的 API）。应用通过其 API 重新导出其中一个，并为其根添加一行插件：

```ts
// app/v3/server.ts
export const users = defineUsers(obj({ name: str(), avatar: opt(str()) }));
// plugins/users/server.ts
import { users } from "@acme/app/v3/server";
export default users.facet;
```

## 存储与文件

```
<dataDir>/                 mode 0700, like every directory below
  server/store.sqlite      the server's store, mode 0600 (and its journal files)
  server/cookie-secret     mode 0600
  server/files/            the server's files: blobs/<id> (mode 0600), .uploads/ (uploads under way)
  workers/<kind>/<key>/    a worker's store.sqlite and files/
  plugins/                 the user's plugins root
  logs/
  cache/workers/<kind>/    the worker kind's base (files 0600), written again at every start, removed at close
  cache/node/              Node's compile cache for the workers
  owner-token              mode 0600
```

每次启动都会重新设置这些模式，服务器部分在服务器启动时、worker 部分在 worker 启动时：先前被放松（或用其他模式恢复）的数据目录会被收紧，因此其他本地用户既不能读取某个存储（它保存着登录）也不能替换它。

worker 的键被百分号编码为一个目录名（包括 `/`、`\`、`.` 和大写字母，因此仅大小写不同的键在大小写不敏感的文件系统上仍保持分开），超过 160 个字符时为 `sha256-<hex>`。

`Files`（`chord.app.files`，本地，每个宿主一个：服务器的和每个 worker 的；决策 "Files v2"）保存一个宿主的文件：字节在其 `files/` 中（`blobs/<id>`，进行中的上传在 `.uploads/`），索引在其存储中（表 `chord.app.files:files`、`:folders`、`:blobs`、`:paths` 以及文档 `summary` 和 `usage`；`files-index.ts`）。插件永远看不到磁盘上的路径。

- **空间与路径：** 每个文件都位于某个空间（`shared`，用户看到的宿主驱动器；`artifacts`、`uploads`、`discord`、…：小写字母、数字、`.`、`_`、`-`，最多 64 个字符）中的某个路径（`docs/report.md`：非空段，不含 `.` 或 `..`，最多 1,024 个字符）。空间是组织性的（冲突、列表、按空间删除），不是安全边界。文件夹是索引条目：一次写入会创建其文件夹，`mkdir({ space, path })` 创建一个；在文件夹处放文件（或反之）被拒绝为 `invalid` 并带 `{ conflict: path }`。`move({ space, from, to })` 仅在索引中重命名一个文件（所有版本）或一个文件夹（其下所有内容）。
- **版本与 blob：** 字节永不改变。对某路径的写入添加一个版本（一个新 blob），超过该路径曾有的最高编号：一个编号对某路径永不使用两次，即使在其版本、该路径或其空间被删除之后（表 `paths`；移动会携带其版本的编号，目标取更高的标记）。路径指向最新版本，较旧的版本仍被列出并可读，直到被删除。版本的 id 标识它（`FileInfo.id`）。`copy({ id, space, path })` 添加一个共享该 blob 的版本（元数据相同，键是自己的）；当没有版本引用某 blob 时它从磁盘删除（`remove(id)`，对文件或连同其下所有内容的文件夹用 `removePath({ space, path })`，`removeSpace(space)`）。崩溃留下的、未提交的 blob 在对象上线时被清扫。
- **写入：** `put({ space, path, mime, source, ref?, key?, meta?, created?, bytes })`（最多 4 MiB；`created` 仅用于导入：文件在其来源处被创建的时间，以便最新优先的顺序保持真实）和分块传输（设计 §23）：`begin`（相同的字段但没有 `bytes`：`{ kind: "upload", upload }`）、`append({ upload, offset, bytes })`（每块最多 4 MiB，通常约 1 MiB；`offset` 必须是目前已存储的字节，否则 `invalid` 并给出已存储的 `{ offset }`）、`uploaded(upload)`（写入者在中断后从何处续写）、`finish(upload)`（版本）、`cancel(upload)`（放弃的写入者）。追加可以不等待前一个而发送：每个都在已接受的追加所到达的偏移处被接受，并在其位置写入（每个上传一个文件句柄）；`uploaded`、`finish` 和过期会等待进行中的写入，失败的写入会结束其上传。每个对象最多 `limits.uploads`（64）个进行中的上传：超过后 `begin` 被拒绝为 `unavailable`（`busy`）。一小时未写入的上传过期；上传随对象结束，之前运行留下的上传在对象上线时被丢弃。
- **键：** 带空间已有 `key` 的写入不存储任何东西，并回答用它写入的版本（`begin` 回答 `{ kind: "exists", file }`，或该键下进行中的上传），因此重试的投递（Discord 的 `discord:<message>:<n>`）只存一次。删除该版本会释放其键。
- **元数据：** 固定的索引字段：`space`、`path`、`version`、`source`（`owner`、`guest:<id>`、`agent`、`discord`、…：由写入者设置）、`ref`（生产者的引用，例如消息 id）、`key`、`mime`、`size`、`created`；以及 `meta`，自由 JSON，存储并返回，从不查询。查询：`file(id)`、`get({ space, path, version? })`、`byKey({ space, key })`、`byRef({ space, ref })`（分页，最旧优先）、`versions({ space, path })`（分页，最新优先）、`list({ space, folder })`（分页：先该文件夹的文件夹，再其文件的最新版本，各按路径；`""` 是根）。分页接受 `after`（上一页的 `next`）和 `limit`（100，最多 1,000）。需要其他查询的插件保留自己的表，以版本 id 为键。
- **实时列表：** `FilesFolder({ space, folder })`（本地）显示文件夹的前 500 个条目以及是否有更多；`Files` 在空间的每次变更后重新读取该空间的每个被监视文件夹，就在做出该变更的方法内部（每个被监视文件夹和每次变更一次读取：为的是某人屏幕上的那些文件夹）。
- **摘要：** `summary` 是一个带键的成员，每个空间一个文档：`{ files, versions, bytes, newest }`（路径、版本、每个版本的字节、最新的 20 个版本），在每次变更的提交中改变。应用的 worker 把它推送到其服务器的索引，因此列表无需启动 worker 即可显示（工厂中 `files.summary.at(space)`，其他地方 `files.summary.get/watch(space, ctx)`）。
- **上限** 按宿主（`files` 选项）：超过 `maxFile` 的文件或超过 `maxTotal` 的写入（磁盘上的 blob，含进行中的上传；复制不增加）被拒绝为 `too_large`。按范围读取：`read({ id, offset, length })`，每次调用最多 4 MiB。
- **面向自行运行宿主的应用**（`@earendil-works/chord/app/files`，不含套件其余部分）：`filesFacet(dir, caps, uploads)` 在文件目录 `dir` 之上提供 `Files` 和 `FilesFolder`；`startServer` 和 `startWorker` 在各自的目录上加载它。`copyFiles({ store, files }, target, ctx)` 把一个宿主的文件（其存储导出中属于 `Files` 自己的部分，作为 `target/store.sqlite` 导入，以及其 blob，硬链接或复制到 `target/files/blobs/`）复制到新的宿主目录，此时源存储处于打开状态，而源继续进行（p2 的 fork）。

`Files` 是 `local`：客户端通过插件自己的远程方法上传，由它们调用 `Files`。

## 导出与导入

`exportData(address, path, ctx)` 把 `address` 处的 worker 创建的数据（其存储和完成的文件）写到 `path`（模式 0600，暂存后重命名），不停止任何东西（决策 "App kit naming and export"）：运行中的 worker 打包自己打开着的存储（`HostData`、`data.ts`，一个只有服务器主体可用的套件对象；存储的导出在读取期间持有提交队列，因此归档是一个一致的时间点）和它的文件；没有 worker 运行时，服务器取得该 worker 的进程锁（其间没有 worker 启动）并自己打包存储。导出期间添加或删除的文件可能在这个时间点之外（索引是存储的）：每个文件在归档轮到它时被打开（一次一个描述符），其间被删除的跳过，或从其已打开的句柄读取。`importData` 取同样的锁（已被持有：有 worker 在运行，故该地址有数据：拒绝），别的什么都不改。把导入的宿主注册到应用自己的索引中是应用的事。归档是 `manifest.json`（`{ format: 1, app, api, address }`）、`store.archive`（存储的导出，JSONL）和 `files/…` 的 ustar。`importData(archive, address, ctx)` 拒绝已有目录的地址，在其旁边解包并重命名到位：manifest 必须最先出现并指明本应用和 format 1；只接受 `manifest.json`、`store.archive` 和 `files/` 下的普通文件和目录；绝对路径、`..`、`.`、空段、反斜杠、NUL、链接、设备文件和错误校验和被拒绝（套件自己的 tar 读取器，`tar.ts`）；超过 `limits.importBytes` 的解包字节或 `limits.importEntries` 个条目（在写入前从头部计数）即被拒绝。被拒绝或损坏的归档不留下任何东西。下一次持锁会在导入的存储和文件上启动 worker。

## 插件

根：应用的 `root`（必需：其中插件失败会阻止 `startServer`；应用自带时为 `{ path, installed: true }`，因此它只被列出一次，从不被监视，也从不在 apply 时被读取，D210）和 `<dataDir>/plugins/`（用户的，一个源码根：安装去那里）。`app.plugins.state` 是 plugins 组件为应用的 "apply changes" 按钮提供的标记。

它的 `base`（"需要重启"）列出与实际运行的代码不同的基础文件，按内容比对，有一个锁存的例外。按内容：它列出某个已记录文件，其字节与运行代码构建时所用的字节不同，或该文件已消失；以及 `base` 某个目录中新增的源文件（`.ts`、`.tsx`、`.mts`、`.cts`、`.js`、`.jsx`、`.mjs`、`.cjs`、`.json`、`.css`）（启动清单缺少的那个：读取它的基础包不会让它被知道）；一旦文件回到那些字节就不再列出（格式化器重写文件而内容不变、切换分支又切回、`npm run build` 都不留标记）。列表由比对保持，因此跟随标记不读取任何东西。例外按时间戳：服务器自身代码中被扫描的文件，其 mtime 或 ctime（任一）落在进程启动（`performance.timeOrigin`）之后且不晚于扫描时间加 5 秒，则无论字节如何都被记录为不同，并在 `base` 中保持列出直到下次重启，即使其字节被恢复。Node 加载的字节可能不同于扫描读取的字节，而 Node 加载了哪些字节是未知的。这是保守的：进程启动后、Node 读取文件前所做的编辑，字节相同的重写，以及仅元数据变化（ctime）也会标记。该范围之外的时间戳被忽略（标记在未来：时钟偏移、解包的归档），但这不会在其另一个时间戳落在范围内时豁免该文件；两个时间戳都不在范围内的文件仅按内容比对。仍然看不到的：该时间窗口内时间戳未体现的编辑，在时间戳粗糙的文件系统上（FAT 上是 1 秒、2 秒），或时钟落后于进程的网络文件系统上；对 `base` 的文件和目录，启动时已哈希，Node 加载文件与其哈希之间的编辑。

记录的内容：应用的 `base` 文件和目录，启动时哈希；每个基础的字节，按其 esbuild loader 读取它们的样子（web 的、终端的、每种 worker 类型的：入口及其导入的一切），在其构建完成后（未构建的基础被记录为从未构建：其入口带一个没有字节具有的哈希，因此 `base` 会一直列出它直到某次重启构建了它，也包括其文件被修好之后）；以及服务器自己的代码，在基础构建完成之后对其入口（`process.argv[1]`，启动脚本）做的尽力而为的静态扫描：esbuild 仅以服务器的条件打包它，只为记录它读取的文件，不写不运行，在基础子进程中进行（`nodeBaseInputs`；含子进程启动约 240 ms，服务器堆中不留下任何东西；套件的 close 会杀掉它）。扫描看到启动脚本静态图里的字面导入，包括 Node 可能永不执行的惰性字面 `import()`（保守：此类文件的编辑会要求重启）；计算出的 `import(x)` 和自定义 loader 提供的模块看不到；无法解析的文件的静态导入被记录为已消失（运行代码曾有它）；动态导入或无法解析的包（未激活的可选导入、loader 的 scheme）被略过；它像 Node 一样解析（条件、`main`，没有 `tsconfig.json` 的 `paths`）。扫描的任何其他失败（esbuild 无法解析的文件）会被报告（`server_scan`），服务器在没有该记录的情况下继续运行。位于 `node_modules` 下的入口是已安装的代码（npm 安装的应用、测试运行器），并且像 `node_modules` 下的每个文件一样从不比对（npm 升级本来就是重启）。每条记录在套件开始监视它时比对一次，并在每次变更时比对。只有自动记录（基础的和扫描的）在启动后添加（应用的 `base` 文件和目录在启动期间哈希）：服务器在此期间照常回答，而在 `app.baseWatched` 落定（每条记录比对过）之前 `base` 是未知的（空列表可能意味着 "尚未比对"）；close 不等待它。

`applyChanges` 构建脏插件（以及已安装的），并先滚动发布到服务器，再依次到每种 worker 类型和客户端；没有任何东西会自行应用。调用之前完成的每次保存都算数：apply 先读取 plugins 组件跟踪的每个文件并列出其目录（`Plugins.apply`；每文件约 21 µs，3,000 个文件约 62 ms；`docs/benchmarks.md`）。它回答滚动发布的结果和 `restartNeeded`：`base` 列出的基础文件，按顺序。在 `app.baseWatched` 落定之前进行的 apply 会等待它（受其上下文和 close 约束），因此答案覆盖启动所记录的代码；一旦其滚动发布运行过，它就从不拒绝。基础变更由重启来应用（决策 "A base change answers restart needed"）：apply 不重建任何基础、不重启任何 worker、不重载任何页面。基础尚未构建的界面（surface）由其步骤先构建（被中止的 Apply 在那里停止等待：滚动发布停在该步骤，构建继续；套件的 close 结束它，杀掉其子进程，在 HTTP 排空等待它的请求之前）；基础构建失败的界面则该步骤失败。（在套件中，apply 只有在 `baseWatched` 之后才会走到那一步，而 `baseWatched` 等待首次构建结束。）

## 启动开销

一次启动的开销包括 Node 加载服务器的模块（Chord 的源码，含类型剥离，在启动脚本运行之前；桌面上一台最小服务器约 390 ms）、`startServer` 本身以及 esbuild 构建。`startServer` 不等待构建：它在服务器开始监听时即落定（最小服务器约 30 ms，示例 53 的约 40 ms）。两次启动之间不保留任何构建产物。监听之后，套件立即并基于当时文件的状态构建 web 基础包、终端基础包和每种 worker 类型的 worker 基础（`app.basesBuilt` 在所有构建结束后落定）。需要某个基础的请求会等待其构建：页面、界面的文件及其 `base` 哈希、终端启动器的启动、worker 的启动。构建失败的基础会被报告（`AppError` `{ kind: "base_build", base: "web" | "tui" | <worker kind>, error }`），并且只让需要它的东西失败：页面和界面的文件回答 503，该类型的 worker 启动失败（`worker failed to start`）；服务器继续运行，下次启动会再次构建。对服务器自身代码的扫描在构建之后运行（否则它会与首批请求所等待的构建争抢）。

示例 53（一种 worker 类型）：`startServer` 约 40 ms，所有者页面在启动开始后约 50 ms 得到回答，第一个 worker 请求在之后约 320 ms（worker 基础的构建约 170 ms，然后是 fork）；若把构建放在启动路径上则约 560 ms。示例 56（一个 web 页面）：所有者页面约 45 ms，第一个页面约 195 ms（等待 web 基础）。每种 worker 类型的基础在其首次 fork 时写入 `<dataDir>/cache/workers/<kind>/`，每次启动清空并重写，close 时删除，仅在启动持有数据目录锁期间（在其启动关闭后才结束的构建不写任何东西；之后的一次启动此时拥有该目录），worker 以 `NODE_COMPILE_CACHE=<dataDir>/cache/node` fork（除非该 worker 类型的 `env` 设置了它）：每次启动都是同一路径，因此 Node 的编译缓存认得这些文件（示例 53 的第一个 worker 比从新的临时目录快约 18 ms 回答）。服务器自己的进程在套件运行之前就加载了其模块，因此套件无法缓存它们：应用的 supervisor 或启动命令应为服务器设置 `NODE_COMPILE_CACHE`（例如设为 `<dataDir>/cache/node`）（缓存变暖后，最小服务器的模块加载约需 110 ms 而非 390 ms）。在桌面上测量（slayer，Linux x64，Node 24.4.1，文件系统已预热）。

## 内部实现

`app.ts`（`startServer`，`App`）、`worker.ts`（`startWorker`）、`layout.ts`（目录布局、私有目录和存储）、`secrets.ts`（令牌、哈希、模式 0600 的文件）、`sign-ins.ts`、`owner.ts`（所有者链接和令牌文件）、`pairing.ts`、`files.ts`（`Files`、`FilesFolder`、该 facet）、`files-index.ts`（索引的表、文档、查询和变更）、`blobs.ts`（blob 文件）、`folder-views.ts`（实时列表）、`uploads.ts`（分块上传）、`files-copy.ts`（`copyFiles`）、`info.ts`（启动数据对象）、`archive.ts` 和 `tar.ts`（导出与导入）、`ephemeral-sign-ins.ts`，以及可选插件 `users.ts`、`invite.ts`、`ephemeral.ts`。

## Web 与终端（slice 11）

有 `web` 时，套件从 `web.entry` 构建页面的基础包、发布 `web` 类型的插件脚本，并通过 `web.page` 在 `web.paths`（`["/"]`）提供页面，除非 `web.public` 否则需要登录（`webSurface`，`@earendil-works/chord/surfaces`）；有 `tui` 时构建终端的基础包和供启动器使用的 `tui` 类型脚本（`tuiSurface`）。两个基础包都用服务器进程的条件解析包（其标志和 `NODE_OPTIONS` 的 `--conditions`/`-C`：以 `--conditions=source` 启动的服务器提供由 Chord 源码构建的页面，而绝不是 `dist/`），或用 `web.conditions`/`tui.conditions`。插件资源在 `/_chord/web/assets/` 下提供（plugins 组件的 `publicPath`）。`applyChanges` 先滚动发布到服务器、worker，然后到界面（`web`、`tui`：发布新集合，不等待客户端）。两个基础包都在监听后立即构建（见 "启动开销"）；`app.web` 和 `app.tui` 在构建完成后给出它们的哈希（之前为 `undefined`，构建失败时也是）。服务器还提供 `Themes` 注册表和 `ThemeChoice`（每个主体的深色和浅色选择，保存在其存储中）。没有 `web` 和 `tui` 时应用没有客户端界面（仅 API）。
