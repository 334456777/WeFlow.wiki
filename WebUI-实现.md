本页说明 WebUI 的内部结构。托管和版本管理见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI)，各页面的用法见 [WebUI 使用](https://github.com/334456777/WeFlow/wiki/WebUI-使用)。代码位于 [`web/`](https://github.com/334456777/WeFlow/tree/main/web)，开发环境和脚本见 [`web/README.zh-CN.md`](https://github.com/334456777/WeFlow/blob/main/web/README.zh-CN.md)。

## 技术栈

| 项目 | 选择 |
|---|---|
| 框架 | 源码按 React 19 来写，构建时由 Preact 11 渲染（`preact/compat`） |
| 构建 | Vite |
| 包管理与脚本 | Bun，不需要 Node.js（[#359](https://github.com/334456777/WeFlow/issues/359)、[#364](https://github.com/334456777/WeFlow/issues/364)） |
| 测试 | `bun test` 和 happy-dom（[#361](https://github.com/334456777/WeFlow/issues/361)）；生产构建的冒烟测试用无头 Chrome（[#789](https://github.com/334456777/WeFlow/issues/789)） |
| 图标 | Phosphor，只保留用到的粗细 |

## 目录

| 路径 | 内容 |
|---|---|
| `src/App.tsx` | 工作台（[#401](https://github.com/334456777/WeFlow/issues/401)）：左侧导航，中间是页面，右侧是操作控制台；持有各页面共用的连接、账号、会话列表和任务，负责从一个页面打开另一个页面 |
| `src/shell/` | 所有页面共用的外壳：侧栏与连接状态、媒体预览、整个网页的偏好、页面的两种形状（`ScrollPage`、`BrowserPanel`），以及 `page.ts` 定义的页面接口（`Shell`、`Page`） |
| `src/api/` | 调用命令 API，每个领域一个文件。`client.ts` 是入口，`backend.ts` 管理连接状态，`presence.ts` 判断看不见的页面何时放开长连接，`live.ts` 分发实时消息，`scope.ts`、`kept.ts` 见[请求与状态](https://github.com/334456777/WeFlow/wiki/WebUI-实现#请求与状态)，`contract.gen.ts` 由契约生成 |
| `src/chat/` | 聊天页（[#196](https://github.com/334456777/WeFlow/issues/196)～[#199](https://github.com/334456777/WeFlow/issues/199)），以及控制台的会话资料、群成员和媒体卡片（[#200](https://github.com/334456777/WeFlow/issues/200)） |
| `src/moments/` | 朋友圈（[#202](https://github.com/334456777/WeFlow/issues/202)） |
| `src/payments/` | 微信支付（[#204](https://github.com/334456777/WeFlow/issues/204)）：逐页读取全部通知，从各行文字拆出金额、方式、状态和收款方；没有带标签的方式、状态行时，用服务端从卡片取出的 `method`、`status` |
| `src/contacts/` | 通讯录（[#205](https://github.com/334456777/WeFlow/issues/205)） |
| `src/resources/` | 资源浏览（[#206](https://github.com/334456777/WeFlow/issues/206)） |
| `src/analytics/` | 聊天分析（[#207](https://github.com/334456777/WeFlow/issues/207)） |
| `src/reports/` | 报告（[#208](https://github.com/334456777/WeFlow/issues/208)） |
| `src/footprint/` | 我的足迹（[#209](https://github.com/334456777/WeFlow/issues/209)） |
| `src/insights/` | AI 见解（[#210](https://github.com/334456777/WeFlow/issues/210)） |
| `src/exports/`、`src/jobs/` | 导出页和后台任务（[#211](https://github.com/334456777/WeFlow/issues/211)） |
| `src/backup/` | 数据库备份（[#212](https://github.com/334456777/WeFlow/issues/212)） |
| `src/settings/` | 设置（[#213](https://github.com/334456777/WeFlow/issues/213)～[#217](https://github.com/334456777/WeFlow/issues/217)） |
| `src/format.ts`、`sessionKind.ts`、`useSessions.ts`、`messageKind.ts`、`MessageMedia.tsx`、`charts.tsx`、`exportOptions.tsx`、`FormatLanes.tsx`、`usePageRead.ts` | 几个页面共用的模型和组件（[#1268](https://github.com/334456777/WeFlow/issues/1268)、[#1271](https://github.com/334456777/WeFlow/issues/1271)）：数字、大小、时间和语音时长的写法；会话的种类（私聊、群聊、公众号，按用户名的 `@chatroom`、`gh_` 判断）和会话列表的时间；会话列表及其状态；消息的种类（聊天窗口按它画消息，双人报告按它显示非文字消息的标签，应用消息的种类取服务端给的 `appMsgKind`，内容判成的系统消息取 `isSystem`）；预览、视频的播放标记和语音按钮；柱状图；导出的格式和附带的媒体（芯片、名称、是否打包）；同时写出几种格式时每种一条进度条；页面打开后才读取、离开再回来时保留结果的读取 |
| `src/calendar/` | 网页自己的日历（[#224](https://github.com/334456777/WeFlow/issues/224)）：单月视图、选择日期范围和单个日期，日期用本地时间的 `YYYY-MM-DD` 表示 |
| `src/VirtualList.tsx`、`Scrollbar.tsx`、`Popover.tsx`、`CardStack.tsx` | 基础组件：虚拟列表、自绘滚动条（及滚动区两端的渐隐）、依附控件的浮层、控制台的卡片（展开状态和顺序保存在 `localStorage`） |
| `src/motion.ts`、`theme.ts` | 从令牌读取时长和曲线（`timing`、`contentIn`）、换页的进入动画（`pageIn`）和 `usePresence`（播完退出动画再移除）；颜色主题，`index.html` 在首次绘制前设好 `data-theme`（[#252](https://github.com/334456777/WeFlow/issues/252)） |
| `src/skin.ts`、`Backdrop.tsx`、`pageTurn.ts` | 皮肤的登记、加载和选择；皮肤的背景装饰层；换页的计数（见[设计语言](https://github.com/334456777/WeFlow/wiki/WebUI-实现#设计语言)） |
| `src/TokenForm.tsx`、`files.ts`、`zip.ts` | 令牌输入（[#214](https://github.com/334456777/WeFlow/issues/214)）；生成 .xlsx 和触发下载；把 .xlsx 的各个文件打成 zip |
| `src/i18n/` | 界面语言 |
| `src/mock/` | 示例服务端：还没有连上服务时回答网页的请求，改动和作业在页面里模拟，见[示例数据](https://github.com/334456777/WeFlow/wiki/WebUI-实现#示例数据) |
| `src/styles/tokens.css` | 各皮肤共用的设计令牌 |
| `src/styles/neumorphism.css` | 默认皮肤（新拟态）：颜色、原始令牌和角色令牌 |
| `src/styles/skins/` | 其他皮肤：每个皮肤一个样式表 `<id>.css`，它用到的图片和字体放在同名目录里；贴纸皮肤是 `sticker.css` 和 `sticker/`（见[贴纸皮肤](https://github.com/334456777/WeFlow/wiki/WebUI-实现#贴纸皮肤)） |
| `src/app.css` | 各页面共用的样式；只属于一个页面的样式在该页面目录下的 CSS 文件里（见[设计语言](https://github.com/334456777/WeFlow/wiki/WebUI-实现#设计语言)） |
| `plugins/` | Vite 插件：包体积上限（`sizeBudget`）、`react` 指向 `preact/compat`（`reactAlias`）、JSX 交给 Preact 的 `createElement`（`jsxFactory`）、图标粗细（`iconWeights`）、去掉图标的 `displayName`（`iconNames`）、`import()` 不带预加载（`plainImport`）、版本元数据（`webMeta`），见[性能](https://github.com/334456777/WeFlow/wiki/WebUI-实现#性能) |
| `scripts/` | 开发服务器、启动读合成账号的 `weflow serve`（`account.ts`，开发服务器和冒烟测试共用）、契约生成和兼容性检查、i18n 检查、导出项注释检查（`jsdoc.ts`） |
| `contract/` | 契约快照和样本，由 weflow-cli 的测试生成 |
| `test/`、`smoke/` | `bun test` 的测试 API 和 preload；生产构建的冒烟测试，见[测试](https://github.com/334456777/WeFlow/wiki/WebUI-实现#测试) |

## 页面结构

每个页面是其目录下的一个 hook，`use…Page`（如 `src/chat/useChatPage.tsx`）：它保存页面的状态，返回页面显示的内容、它在控制台的卡片，以及要显示的卡片。App 每次渲染都调用全部页面，因此重新打开的页面保持离开时的状态；每个页面只在打开时读取记录。

状态放在用到它的地方：页面的筛选和选择放在页面的 hook 里；几个页面共用的（会话列表、任务、配置档案）放在 App，通过 `Shell` 交给它们；只有一个组件用到的放在那个组件里。一个页面只能通过 App 打开另一个页面（`chatWith`、`openInChat`）。读取数据的 hook 都以 `(enabled, scope)` 调用。

### 外部链接

链接卡片、公众号文章和朋友圈分享的地址来自聊天记录和朋友圈的 XML，不是 WeFlow 生成的。这些地址经 `src/links.ts` 的 `safeUrl` 检查，只有 `http:` 和 `https:` 地址显示为链接，在新标签页打开并带 `rel="noopener noreferrer"`；`javascript:`、`file:` 和唤起本机程序的自定义协议显示为同样的卡片，但不能点击（[#818](https://github.com/334456777/WeFlow/issues/818)）。发布的构建由 Preact 渲染，它不拦截 `javascript:` 地址，所以检查必须在交给 `href` 之前完成。服务端另外给网页加了内容安全策略，见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI)。

## 请求与状态

`src/api/client.ts` 是所有调用的入口，`call` 返回 `data` 或抛出 `ApiError`（含状态码、错误码和 `details`）。页面显示失败的原因时用同一文件的 `apiReason`（只用 `ApiError` 的说明）或 `errorReason`（页面和 api 代码自己抛出的 `Error` 的说明也用）。能走 `/api/` 的读取都走进程内路由（[#413](https://github.com/334456777/WeFlow/issues/413)）。`chat detail --extra` 要起子进程，逐个执行（[#200](https://github.com/334456777/WeFlow/issues/200)）；`backup inspect` 和 `web list` 没有 `/api/` 路由，同样走子进程。图片、语音和视频用媒体元素直接请求，令牌放在 `access_token` 查询参数中。

**useRead。** 把一次读取表示为 `loading`、`ready` 或 `error`。键变化时重新读取，并通过 `AbortController` 取消上一次请求。

**keptRead。** 用于多个视图共享、只随服务端和账号变化的读取，例如联系人列表（[#402](https://github.com/334456777/WeFlow/issues/402)）。同时请求的视图共享一个请求，重新打开视图时直接取得结果，失败的结果不保留。视图离开时不取消请求，因为其他视图可能在等待。

**未识别的内容。** `src/settings/useUnrecognized.ts` 读 `GET /db/unrecognized`：连上 5 秒后一次，之后页面可见时每 60 秒一次，作业结束时和打开设置的「未识别的内容」时各一次；服务端没有这条路由（`404`）时不再定时读取。报告的正文和链接由服务端生成，网页不另写一份，链接经 `safeUrl` 检查。关掉过的形状记在 `localStorage` 的 `weflow.unrecognized` 里，只记形状。示例数据里的报告不能提交。

### 账号隔离

页面保存的记录属于特定的服务端和账号。`api/scope.ts` 管理当前的作用域（[#198](https://github.com/334456777/WeFlow/issues/198)）：

- `/health/events` 的 `data` 在每次启动 `weflow serve`、每次配置变化时都会改变。
- `data` 变化或服务端失联后恢复时，开始新的作用域。
- 新作用域开始时清空所有保存的内容，旧作用域请求的结果不再保留。

### 缓存

| 缓存什么 | 在哪里 | 按什么区分 | 什么时候重新读 |
|---|---|---|---|
| 会话列表及其状态 | `useSessions.ts`，由 App 持有 | 作用域 | 新的作用域；实时消息（不显示加载）；重试 |
| 最多 20 个会话的消息（[#159](https://github.com/334456777/WeFlow/issues/159)） | `chat/useMessages.ts` | 作用域和会话；只缓存读到最新消息的 | 新的作用域；这个会话有实时消息；重新连接（全部） |
| 联系人列表（解析过的和完整的表） | `api/kept.ts` 的 `keptRead`：解析过的由 `api/contacts.ts` 的 `contactList` 读取，完整的表由 `moments/useMomentPeople.ts` 读取 | 作用域和哪一份列表 | 新的作用域；重试 |
| 群成员（消息窗口里的名字和会话资料共用） | `api/messages.ts` 的 `getMembers`（`keptRead`） | 作用域和群 | 新的作用域；这个群有实时消息；重新连接（全部）；失败后重试。在事件之前开始的读取，结果不进缓存。打开着的群在本群有新消息或断线恢复后，把 500 毫秒内的事件合并为一次重读，读完之前保留已显示的名字（[#1148](https://github.com/334456777/WeFlow/issues/1148)） |
| 有消息的日子（日历） | `chat/useDateCounts.ts` | 作用域和会话 | 新的作用域；这个会话有实时消息后，下次打开日历时 |
| 私聊分析、群列表 | `analytics/useAnalytics.ts`，由 `usePageRead.ts` 保留 | 作用域 | 新的作用域；「重新统计」；不统计的好友有变化 |
| 微信支付的全部通知 | `payments/usePayments.ts` | 作用域 | 新的作用域；重试；微信支付公众号或服务通知有实时消息、实时流恢复（500 毫秒内的事件合并为一次，页面不开着时等下次打开再读）；上次没读完或读取失败 |
| 其余：朋友圈动态、资源、灵感、足迹、报告的年份、设置 | 显示它们的组件 | – | 每次打开页面或卡片时，因为它们会增长 |

## 连接状态与实时消息

网页只保持一条事件流（[#221](https://github.com/334456777/WeFlow/issues/221)），并据此显示连接状态：

- 流一断开，指示立刻变为「已断开」（此前连上过）或「未连接」，然后按 1、2、4 秒直到最长 30 秒的间隔重连，上下浮动五分之一。
- 网络恢复、切回标签页或点「重新检测」时立即重连。
- 看不见的页面不占连接（[#799](https://github.com/334456777/WeFlow/issues/799)）：页面隐藏超过 10 秒（切到别的标签页、窗口最小化或被遮住），或进入往返缓存（bfcache）、被浏览器冻结时，关闭事件流，连接状态保持原样，期间也不重连；页面重新可见时立即重连。Chrome 对同一主机最多同时开 6 条 HTTP/1.1 连接，由同一浏览器的所有标签页共用，每个页面若一直占一条，开到第 6 个页面时请求就会全部排队。判断在 `src/api/presence.ts`，事件流、后台任务和设置向导都按它开关；10 秒的宽限让来回切换标签页时不必每次重连。
- 空闲时不发任何请求。
- 网页和服务在同一台机器上时，断网不会切断两者的连接，因此网络断开时只立即重新确认一次连接，不直接显示为未连接。
- 网页将 `hello` 中的版本与自己需要的版本比对，不满足时显示「版本不兼容」。

打开「实时消息」时（默认打开），网页改为保持 `/api/push/messages` 这条流，左下角显示「实时」。收到消息事件后重新读取会话列表和打开的会话从最后一条消息往后的部分；撤回或断线恢复时还重读最新的一页。会话列表、公众号推送页、聊天的媒体卡片和微信支付页在第一个事件后 500 毫秒读一次，消息持续不断时也每 500 毫秒最多读一次，不被后来的事件一直推迟；推送页重读时保留已加载的更早推送。打开的会话同一时间只追读一次，追读期间来的事件在读完后合并为一次。微信支付公众号或服务通知有新消息时，支付页重新读取全部通知。重连（包括页面重新可见后的重连）时带上最后一条消息事件的 `last-event-id`，服务端补发其间的消息。

### 断开后的记录

连上过的服务端断开后（服务端停止或崩溃、网络中断），网页继续显示断开前读到的记录，不换成示例数据；连接状态显示「已断开」，悬停时说明页面上是断开前读到的记录。

- `api/backend.ts` 在断开前的状态为 `ready` 时，把断开记为 `{ state: 'offline', held: true }`，重连失败期间保留这个标记；从未连上，或在版本不兼容、令牌被拒绝之后断开时，不带这个标记。
- `api/records.ts` 的 `holdsRecords` 据此判断页面是否显示服务端的记录，`recordsOf` 再区分服务端的记录、示例数据和两者都不显示（检测连接中、令牌被拒绝）。App 把前者作为 `Shell` 的 `held`，把服务端的记录或示例数据合为 `records` 交给各页面。页面的显示、读取记录的 hook 和 `Connected`、`ConnectedList` 都以 `records` 为准，所以断开期间已经读到的会话列表、打开的会话和各页面的列表保持原样。
- 断开期间还没读过的内容（另一个会话、未缓存的消息、第一次打开的页面），以及每次打开页面或卡片都重新读取的内容（朋友圈动态、资源、灵感、足迹等，见[缓存](https://github.com/334456777/WeFlow/wiki/WebUI-实现#缓存)），读取失败，显示「无法连接 weflow serve」。
- 任务中心、配置档案和设置中需要服务端的分类以 `connected`（当前连接着）为准，断开期间不可用，任务中心的摘要显示「已断开」。
- 服务端恢复后开始新的作用域（见[账号隔离](https://github.com/334456777/WeFlow/wiki/WebUI-实现#账号隔离)），所有记录重新读取。

## 后台任务

`jobs/useJobs.ts` 被所有页面共用（[#211](https://github.com/334456777/WeFlow/issues/211)）。有任务在运行时，网页只打开一条 `GET /jobs/events`，从中得到所有运行中任务的进度，按任务的 ID 合并（[#1351](https://github.com/334456777/WeFlow/issues/1351)）：浏览器对一个服务端能开的连接有限，`--max-tasks` 调大后同时运行的任务也只占这一条连接。收到 `finished` 时立刻重读列表，这个标签页启动的任务和失败的任务连同结果一起换上，看到任务结束的地方（如设置向导）当即就能说明结果。排队中的任务通过每 2 秒重新读取列表观察它开始运行。页面看不见时（见[连接状态与实时消息](https://github.com/334456777/WeFlow/wiki/WebUI-实现#连接状态与实时消息)）关闭这条事件流、停止重读列表，重新可见时读一次列表再打开，服务端先发送运行中任务此刻的进度。设置向导里 `key db` 的阶段流是 `/jobs/<id>/events`，同样处理，重新打开时由服务端补发保留的事件，进度和阶段以最后一条为准。

## 性能

- `VirtualList` 只渲染可见的行（[#159](https://github.com/334456777/WeFlow/issues/159)）：行高固定，绝对定位在一个与全部内容等高的容器中，几千个会话滚动时不会产生几千个元素。它只在要画的行的范围变化时重新渲染，滚动的每一帧只移动已画出的行；会话行用 `memo`，范围变化时只画新进入的行（[#961](https://github.com/334456777/WeFlow/issues/961)）。
- 每帧都会运行的脚本先读后写（[#961](https://github.com/334456777/WeFlow/issues/961)）：自绘滚动条和滚动区两端的渐隐（`Scrollbar.tsx`）在滚动和面板尺寸变化（侧栏收起、卡片展开）的每一帧都运行，悬停槽（`HoverTrack.tsx`）在每次移到另一行时运行。它们先读完布局和计算样式再写，只在值变化时写样式、加类名：读写交错会让浏览器在一帧里反复排版，同一个类名再加一次也算一次属性变化，会通知监听页面的 `MutationObserver`。需要新样式立即生效、不经过渡时（悬停槽跳到位、`pageIn` 重播皮肤的进入动画），读一个不依赖布局的计算样式（`opacity`、`animationName`），只重新计算样式，不排版。
- 漫游焦点（`roving.ts`）监听整个页面的变化，只在变化发生在某个组里或有新的组出现时重新安排 Tab 停靠点，`tabIndex` 只在变化时写（[#961](https://github.com/334456777/WeFlow/issues/961)）。
- 加载占位的扫光在主线程上播放，每一帧都要重新计算样式、重绘。会话信息、媒体等卡片折叠时显示加载占位、展开后才读取，折叠的卡片里因此一直有占位；卡片折叠到底后，`--sweep` 暂停其中的扫光，开始展开时立即继续（与卡片 `overflow` 的切换同一做法：注册的属性加 `allow-discrete` 的过渡，折叠时延迟 `--duration-panel`），因此看不见的动画不会让页面其他动画的每一帧多做这份工作（[#961](https://github.com/334456777/WeFlow/issues/961)）。扫光不交给合成线程播放：平移的伪元素各自成为合成层，折叠卡片里常驻的占位会让页面每次出帧的分层开销更大。
- `plugins/sizeBudget.ts` 限制首屏需要加载的 JavaScript：700 kB，gzip 后 200 kB，超出时构建失败。
- 构建把 `react`、`react-dom` 指到 `preact/compat`（`plugins/reactAlias.ts`）。页面用到的钩子、`createPortal` 和 `flushSync` 都在这个兼容层里，首屏因此不包含 `react-dom`。
- 页面从 `react`、`react-dom` 只用具名导入（[#783](https://github.com/334456777/WeFlow/issues/783)）。默认导入和命名空间导入会读兼容层的默认导出对象，构建因此保留 `lazy`、`Suspense`、`hydrate` 等页面不用的部分；`plugins/reactAlias.test.ts` 检查这一点。
- 网页的 JSX 按经典运行时编译成对 Preact 的 `createElement` 的调用，子节点是调用的参数：`<a b>c</a>` 编译成 `createElement('a', { b }, c)`（`plugins/jsxFactory.ts`，[#783](https://github.com/334456777/WeFlow/issues/783)）。自动运行时把子节点写进属性对象（`jsx('a', { b, children: c })`），每个带子节点的元素多一个 `children` 键，首屏会多出约 15 kB（gzip 后约 1.4 kB）。图标包同样调用 `createElement`，两种写法得到的节点相同。oxc 的经典运行时不导入工厂函数，这个插件给每个 `.tsx`、`.jsx` 文件补上导入，工厂函数和 `<>…</>` 的组件在文件里叫 `_jsx`、`_Fragment`，网页的代码不使用这两个名字；它还让 oxc 在开发服务器上不给元素加供 React 报错时用的 `__source`、`__self`：`createElement` 会把它们当成元素的属性写到页面上。`plugins/jsxFactory.test.ts` 用 `vite.config.ts` 解析出的设置编译一段 JSX，检查开发服务器和构建编译出的都是这种调用。`bun test` 不经过 Vite：Bun 按 `tsconfig.json` 的 `react-jsx` 编译，交给 React。
- 图标只保留 regular、fill、bold 三种粗细（`plugins/iconWeights.ts`），代码用到其他粗细时测试失败。生产构建删去图标组件给 React DevTools 看的 `displayName`（`plugins/iconNames.ts`），开发服务器保留。
- 英文翻译是单独的 chunk，需要英文时才下载。它不导入其他 chunk 和 CSS，构建把 Vite 为 `import()` 准备的预加载辅助函数换成只调用导入的版本（`plugins/plainImport.ts`）；被 `import()` 的 chunk 有东西要预加载（导入了别的 chunk 或 CSS），或 Vite 的辅助函数换了模块时，构建失败。唯一的例外是皮肤的脚本（`src/styles/skins/<id>/runtime.tsx`，见下文「设计语言」）：它要用页面的 Preact，可以导入首屏已经加载的 chunk（入口和它静态导入的 chunk），这些 chunk 不需要预加载。构建也不写 `<link rel="modulepreload">`，因此不带 modulepreload 的 polyfill。
- 首屏不带压缩库：.xlsx 的每个文件由浏览器的 `CompressionStream('deflate-raw')` 压缩，`src/zip.ts` 只写文件头、中央目录和 CRC-32。
- 聊天窗口使用游标分页，列表请求用 `fields` 只取需要的键。

## 语言

界面跟随服务端的语言（[#439](https://github.com/334456777/WeFlow/issues/439)），即 `/health` 的 `lang`。服务端告知之前使用上一次所连服务端的语言（保存在 `localStorage`），没有记录时用中文，`<html lang>` 随之设置。

- 文字以中文原文作键：`t('…')`，`en.ts` 没有对应英文时显示中文。
- 英文在 `src/i18n/en.ts`，变量写 `{name}`，英文的计数写 `{n|one|other}`。
- 模块顶层的标签用 `msg()` 标出，显示时再 `t()`。
- 日期和星期用 `formatDate`、`relativeDay`，基于 `Intl`。
- `bun run i18n --check` 在 CI 中检查缺失和多余的英文。
- 读取的数据中的中文写 `// i18n-ignore: <原因>`。

## 设计语言

界面的颜色、底色和阴影由皮肤给出（[#784](https://github.com/334456777/WeFlow/issues/784)）。默认皮肤是新拟态（Neumorphism，[#191](https://github.com/334456777/WeFlow/issues/191)、[#220](https://github.com/334456777/WeFlow/issues/220)）：所有表面与页面同为中性灰，靠凸起和凹陷的阴影区分层次，选中只靠深浅和加粗表达，不用颜色。另外两个皮肤是贴纸和液态玻璃，见下文「贴纸皮肤」「液态玻璃皮肤」。各皮肤的令牌、组件和预览见 [WeFlow 设计系统](https://claude.ai/artifact/XD1CaYzWcxznXUU4XkY7pt)，它从 `web/` 的样式整理而成，与代码不一致时以代码为准。

- 令牌分三种（[#192](https://github.com/334456777/WeFlow/issues/192)、[#828](https://github.com/334456777/WeFlow/issues/828)）：
  - 各皮肤共用的令牌：字号、控件高度、圆角、间距、布局、时长和缓动，在 `styles/tokens.css`。
  - 皮肤的颜色和原始令牌。颜色是文字（`--fg`、`--fg-muted`、`--fg-subtle`）、焦点框、对话框下的遮罩、状态色，以及给用颜色表达选中的皮肤留的强调色 `--accent` 和其上的文字色 `--on-accent`。原始令牌以皮肤的前缀开头，只在该皮肤自己的样式表里使用：新拟态的是 `--neu-*`，即表面色、光影的颜色和由它们组成的凸起、凹陷、按下、浮起等表面；其他皮肤的是 `--<id>-*`，`<id>` 是皮肤登记的 id。
  - 角色令牌：按控件的用途命名，状态写成后缀，页面只用这一种。后缀 `-bg`、`-fg`、`-shadow` 分别是背景、文字和阴影；状态有静止（无后缀）、`-hover`、`-pressed`（按住）、`-selected`/`-on`/`-marked`/`-own`（在同组中与众不同的那个：选中、打开、标记、自己的）和 `-disabled`。同一皮肤里一个角色各状态的阴影层数相同，状态之间的过渡因此连续；`--shadow-none` 是同样层数的「无阴影」。

  | 角色 | 前缀 | 状态 | 用在 |
  |---|---|---|---|
  | 主要按钮 | `--button-` | hover、pressed、disabled | 主要按钮、导出按钮展开的按钮、聊天里「回到最新」 |
  | 次要按钮与图标按钮 | `--control-` | hover、pressed、disabled、on、on-pressed | 次要按钮、图标按钮、预览的翻页和「原图」、资源页的格子、群聊分析的群选择、命令列表中悬停和选中的命令 |
  | 可选的项 | `--option-` | hover、pressed、disabled、selected | 芯片、设置向导的选项、手机导航面板里的页 |
  | 导航与列表行 | `--row-` | hover、pressed、selected | 侧栏导航、会话行、搜索结果、媒体项、成员行、公众号文章、日历的日和年月、手机标签栏、设置向导的步骤、悬停凹陷 |
  | 输入框 | `--field-` | — | 搜索框、令牌、日期、命令参数 |
  | 勾选框 | `--check-` | pressed、on | 勾选框、任务完成的步骤 |
  | 开关与分段控件 | `--track-`、`--thumb-` | pressed | 轨道（包括进度条）和在其中滑动的滑块 |
  | 滚动条 | `--scrollbar-` | pressed | 页面自绘滚动条的滑块 |
  | 面板 | `--panel-` | — | 布局的面板、操作控制台的卡片、年度报告的开头 |
  | 卡片 | `--card-` | marked | 朋友圈、支付记录、设置分组、排行、账号（当前的标记）、足迹（提到我的标记） |
  | 消息气泡 | `--bubble-` | own、own-pressed | 消息、图片的框、双人报告里的对话 |
  | 凹陷的区域 | `--well-` | shallow | 消息区、图表、命令列表、预览的图片区；shallow 是引用 |
  | 骨架屏 | `--skeleton-` | — | 加载占位和扫过的光 |
  | 徽标与标签 | `--badge-`、`--tag-` | — | 未读数、播放按钮、头像首字、设置分类的图标；联系人标签 |
  | 浮层与对话框 | `--float-`、`--dialog-` | — | 弹出层、提示条、拖动中的卡片；遮罩上的预览、设置向导、手机导航面板 |
  | 手机标签栏 | `--tab-bar-` | — | 手机底部的标签栏 |

  另有页面背景 `--page-bg`（可以是图片，报告导出的画布也用它）、滚动区两端渐隐所用的底色 `--fade-bg`（见下文「滚动渐隐」），以及背景装饰的张数 `--backdrop-count` 和换页的进入动画 `--page-in`（见下文「装饰层与换页」）。
- 新拟态是默认皮肤，样式表是 `styles/neumorphism.css`，在 `tokens` 层，`main.tsx` 紧接着 `tokens.css` 导入。它给出全部颜色、原始令牌和角色，其他皮肤只覆盖要改的令牌，没有覆盖的沿用新拟态的值。静止时没有底色的元素在其他状态也不加底色，角色的 `-bg` 只作用于静止时就有底色的元素；新拟态里列表行选中时的底色是 `transparent`。`styles/roles.test.ts` 检查四点：
  - 每个皮肤的原始令牌只出现在它自己的样式表里。皮肤的 id 因此不能与角色的前缀相同（如 `card`），否则读取该角色的地方都会报出。
  - 默认以外的皮肤只设置新拟态或其他样式表、脚本已经给出的令牌，以及自己的原始令牌。只有它给出的令牌在别的皮肤下没有定义。
  - 样式表和脚本读取的变量都有定义（样式表里声明或脚本里设置），拼错的角色名会在这里报出。
  - 默认皮肤给出的角色都有地方使用。
- 皮肤维度（[#830](https://github.com/334456777/WeFlow/issues/830)）：皮肤与浅色、深色分开选择，当前皮肤是 `<html>` 的 `data-skin`，选择保存在浏览器的 `localStorage`（`weflow.skin`，与主题的 `weflow.theme` 分开），由 `src/skin.ts` 维护。
  - 登记与加载：可选的皮肤登记在 `skin.ts` 的 `SKINS`，默认皮肤排在第一个。其他皮肤的样式表是 `styles/skins/<id>.css`，全部规则在 `skin` 层里、写在 `:root[data-skin='<id>']` 下（`styles/layers.test.ts` 检查），只在选中时生效。它用 `import('…css?inline')` 取成 CSS 文本：打包后是一个只含字符串的脚本 chunk，第一次选中时下载，放进页面的 `<style>`。这样构建对 `import()` 不预加载任何东西的约定（`plugins/plainImport.ts`）仍然成立。样式表取不到时显示默认皮肤，下次再试；先后选了两个皮肤时，以后选的为准。
  - 皮肤的脚本（[#1733](https://github.com/334456777/WeFlow/issues/1733)）：样式表画不出的部分（液态玻璃的 WebGL 玻璃）由皮肤登记的 `runtime` 画，它是 `styles/skins/<id>/runtime.tsx`，默认导出启动它、返回停止它的函数。
    - 加载：选中皮肤时脚本与样式表同时开始下载。样式表到了皮肤就换上，页面不等脚本；脚本到了、皮肤仍是它时才启动。换成别的皮肤时，旧皮肤的脚本在新皮肤换上的同时停止。脚本下载失败时皮肤只有样式表的样子，下次选中再试。
    - 所以样式表本身就是皮肤完整的样子：脚本还没到、浏览器不支持（没有 WebGL2）以及导出的报告里，都是样式表画的样子。
    - 脚本要用页面的 Preact，可以导入首屏已经加载的 chunk，`plugins/plainImport.ts` 只对皮肤的脚本放开这一点（见[性能](https://github.com/334456777/WeFlow/wiki/WebUI-实现#性能)）。
  - 首帧：`index.html` 的首帧脚本和设主题一起设好 `data-skin`。保存的是默认以外的皮肤时，先给 `<html>` 加上 `data-skin-pending` 隐藏页面（规则在 `tokens.css`），`skin.ts` 放上样式表后去掉；样式表迟迟不到时最多隐藏 3 秒，之后以默认皮肤显示。`main.tsx` 等语言和皮肤都就绪后才渲染。页面的内容安全策略按哈希放行内联脚本（见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI#静态文件的规则)），改首帧脚本不需要另外设置。
  - 只有一种主题的皮肤：只在 `:root[data-skin='<id>']` 下写颜色（以及 `color-scheme`）。`skin` 层胜过 `tokens` 层，所以在另一种主题下，它的颜色仍胜过默认皮肤在 `:root[data-theme='dark']` 下的值。`SKINS` 里的 `themes` 写明它有哪几种主题，设置页据此说明。
  - 设置页：有两个以上皮肤时，「外观」里显示「皮肤」。
  - 报告导出：导出的 HTML 的 `<html>` 和生成 PNG 用的 SVG 根元素都带上 `data-theme`、`data-skin`，皮肤的规则在副本里同样生效；皮肤的 `<style>` 和其他样式表一起复制。皮肤用到的图片要内联（`data:`），因为导出的文件离开了网页的地址，SVG 作为图片绘制时也不加载外部资源。
- 样式表按页面划分（[#732](https://github.com/334456777/WeFlow/issues/732)）：`app.css` 是各页面共用的部分（基础控件、布局、侧栏、列表行、骨架屏、卡片、字段、日历和窄屏的媒体查询等）；只属于一个页面的规则放在该页面目录下的 CSS 文件里（如 `backup/BackupPage.css`、`chat/chat.css`、`shell/PreviewDialog.css`），由页面的模块导入。一条规则的每个选择器都含有只被这个页面的组件使用的类名（`:is()`、`:has()` 里的不算），才放进页面的样式表。
- 层叠层（[#827](https://github.com/334456777/WeFlow/issues/827)）：样式表分在五个 `@layer` 里，从低到高是 `tokens`（`styles/tokens.css` 和默认皮肤 `styles/neumorphism.css`）、`app`（`app.css`）、`pages`（各页面的样式表）、`roles`（交互角色各状态的样子，`styles/roles.css`，见下一条）和 `skin`（皮肤，[#784](https://github.com/334456777/WeFlow/issues/784)）。层与层之间只比先后、不比优先级：作用于同一元素、同一属性时，页面规则不论选择器长短都胜过共用规则，角色的状态胜过这两者，皮肤的规则又胜过前面所有的层；同一层里仍按优先级和先后比较。所以页面规则只写页面自己的类名，不需要在选择器里加上共用的类名来提高优先级（[#737](https://github.com/334456777/WeFlow/issues/737)）；反过来，共用规则（包括窄屏的媒体查询和减少动画的规则）也盖不过页面规则，页面元素在某种状态、宽度或减少动画时要变的样式写在页面自己的样式表里。`!important` 的声明按相反的顺序比较，前面的层胜出。层的顺序在第一次出现时确定，所以写在 `tokens.css` 开头，`main.tsx` 最先导入 `tokens.css`；每个样式表的全部规则都包在所属的层里，不在任何层里的规则会胜过所有层。`styles/layers.test.ts` 检查这几点。声明的最前面还有一个 `components` 层，它不是 WebUI 自己的：液态玻璃皮肤用的组件库把玻璃要的定位（`position: relative`）写在这个名字的层里，排在最低，页面给元素设的定位才胜过它；不先声明的话，它会排到所有层之后。报告导出（`reports/reportFiles.ts`）复制页面的样式表时层一并复制，导出自己追加的少量规则不在层里，胜过页面的规则。
- 交互状态（[#829](https://github.com/334456777/WeFlow/issues/829)）：按钮、控件、可选的项、列表行和勾选框，在静止、悬停、选中或打开、按住、禁用时的阴影、底色和选中时的文字颜色，以及过渡和按下的缩小，都写在 `styles/roles.css`（`roles` 层），每个角色只写一处。
  - 选择器都包在 `:where()` 里，没有权重，同一角色里后写的状态胜出，顺序依次是静止、悬停、选中或打开、按住、禁用。选中的行在悬停时保持选中的样子；按住时不论是否选中都一样；禁用时没有悬停和按下。
  - 各状态给出的是这个状态的底色 `--face` 和阴影 `--lift`，再由一条规则画成元素的 `background`、`box-shadow`；皮肤有外形层时改由外形层画（见下文「外形层」）。两个变量用 `@property` 注册为不继承，嵌套在角色里的角色不会取到外层的值。按钮、控件和可选的项静止时就有底色，列表行只在选中时有。
  - 成员：`.primary-button`、`.secondary-button`、`.icon-button`、`.chip`、`.nav-item`、`.conversation-row` 本身就是对应的角色；页面里的元素用类名加入：
    - `as-button`：导出按钮旁的按钮、「回到最新消息」；
    - `as-control`：预览的翻页和「原图」、资源的格子、群选择；
    - `as-option`：设置向导的选项、手机导航面板的页；
    - `as-row`：搜索结果、媒体、群成员、有链接的公众号文章、日历的日和年月及标题、手机标签栏、设置向导的步骤、命令列表的命令。
  - 变体：
    - 控件「打开」的状态是 `.on`、`.shown`、`.playing`；带 `aria-expanded` 或 `aria-pressed` 的控件按住时，不论开关都显示打开时按住的样子；
    - `press-on-hover`：悬停时已显示按下的样子，按住时显示打开时按住的样子；
    - `in-well`：凹陷区域里的行，悬停和选中时显示为控件，不往凹陷里沉；
    - 日历的范围里的日子显示悬停的样子。
  - 有悬停凹陷（`HoverTrack`）的列表里，行在悬停时取 `--row-shadow-tracked`，凹陷显示按下时取 `--row-shadow-tracked-pressed`；新拟态里两者都是静止的样子，悬停和按下由凹陷显示。悬停指示由皮肤决定：`--row-hover-track` 是凹陷的 `display`，皮肤设为 `none` 并把这两个令牌设为行自己悬停和按下的样子，就由各行自己显示悬停。
  - 分段控件的选项、日期框、聊天里的照片和文件只共用按下缩小那条规则；分段控件的滑块和自绘滚动条是单个组件，状态写在 `app.css` 自己的规则里；开关只在设置页使用，旋钮的状态写在 `settings/settings.css` 里。
  - 按下的缩小用 `scale` 属性，不占用 `transform`。
  - 元素之间的差别用变量表达：`--press` 是按住时的缩放，日历和设置向导的选项是 `--press-scale-sm`；`--transition` 是元素完整的过渡列表，用于除角色的过渡外还有其他变化的元素（导出按钮旁的按钮展开、淡入）。
  - 因为 `roles` 层高于页面，页面和 `app.css` 只写这些元素的布局和文字（悬停时的文字颜色、选中时的粗细）。写在页面里的阴影、底色或过渡会被 `roles` 层盖掉，不会生效。
- 外形层（[#831](https://github.com/334456777/WeFlow/issues/831)）：皮肤可以把按钮、控件、可选的项和列表行画成任意外形（如贴纸的锯齿边、随机角度、贴着外形的投影）。默认皮肤不用。
  - 开启：`skin.ts` 里登记皮肤时写 `shapes: true`，这个皮肤生效时 `<html>` 带 `data-shapes`，`styles/roles.css` 里外形层的规则只在它下面生效。
  - 画法：这四种角色的底色和阴影（`--face`、`--lift`）改画在元素的 `::before` 上。`::before` 铺满元素、`z-index` 为 -1，元素设 `isolation: isolate`，所以它在元素的内容之下。`clip-path` 和 `mask` 会把元素自己的焦点框和阴影一起裁掉，`filter` 在裁剪之前应用、同样会被裁掉，所以裁剪只加在 `::before` 上，元素本身不被裁剪，焦点框始终完整。投影用元素上的 `filter: drop-shadow()`：它沿元素全部内容（包括被裁剪的 `::before`）的轮廓投出，文字的投影被不透明的外形挡住。
  - 令牌：每种角色一组，新拟态全为空。`-clip` 是外形（`::before` 的 `clip-path`），`-stroke` 是描边（`::before` 的 `border`），`-tilt` 是最大倾斜角（元素按自己的种子在正负之间取一个角度，设为 `rotate`），`-drop` 是元素的 `filter`。底色和背景图仍由角色的 `-bg` 令牌给出，它们本来就是 `background` 的完整取值。
  - 定位：`::before` 需要元素是定位元素。外形层开启时，`app.css`（`app` 层，低于页面）把这些元素设为 `position: relative`，页面把元素设为 `absolute`、`fixed`、`sticky` 的规则仍然胜出。元素带有 `rotate` 后，会成为其中 `fixed` 后代的包含块，给有外形的皮肤设计页面时要注意。
  - 伪元素的占用：角色元素的 `::before` 留给外形层，页面不使用。会话行的选中条在 `::after`；日历里今天的横条和有消息的圆点画在日期数字（`span`）的 `::before`、`::after` 上，相对日期格定位。加粗占位的副本（`.steady-label::after`）和开关的旋钮（`.toggle span::after`）在子元素上，不受影响。
  - 种子：外形层开启时，按钮、控件、可选的项和列表行各有一个 `--seed`，取值在 0 到 1 之间，同一个元素每次渲染、悬停时都不变，供倾斜和皮肤自己的规则让相邻的元素各不相同。它由元素在兄弟中的位置按 3、5、7 三个互质的数取模得出（`:nth-child`，105 个位置才重复一次，相邻元素的种子相差约 0.68），再加上祖先给出的 `--key-seed`。虚拟列表的行在滚动时会复用给别的条目，位置随之变化，所以 `VirtualList` 按条目的键（FNV-1a 散列）给每行 `--key-seed`，行里元素的种子随条目而不随位置。读取其他变量的自定义属性在声明它的元素上求值，种子只在这四种角色的元素上有值：皮肤在自己针对这些元素的规则里使用 `--seed`，不在 `:root` 的令牌里使用。种子不声明在页面的每个元素上，是因为每个元素都带着各自的自定义属性时，每次样式重算都更慢（[#961](https://github.com/334456777/WeFlow/issues/961)）。
  - `HoverTrack` 不假定圆角：凹陷取所在行的圆角、`clip-path`（元素自己的，没有时取其外形层的）和 `rotate`。
- 滚动渐隐（[#194](https://github.com/334456777/WeFlow/issues/194)、[#831](https://github.com/334456777/WeFlow/issues/831)）：滚动区还能往上或往下滚时，那一端渐隐。`Scrollbar` 在滚动区上放一个同尺寸的框，照搬滚动区计算后的圆角和 `clip-path`；框里上下各一条 28px 的带子，用 `--fade-bg` 填充，由带子自己的 `mask-image` 做出先快后慢的渐隐，带子以透明度淡入淡出。
  - `--fade-bg` 是滚动区下面的东西：页面或面板。皮肤的页面或面板是图片时，这里给同一张图片，两边都用 `background-attachment: fixed` 对齐视口；写在容器（面板、控制台）上时对其中的滚动区生效。
  - 带子放在一个上下各外扩 2px、四边有 2px 透明边框的框里，框的内边距盒正好是滚动区去掉两侧各 2px，内圆角是滚动区的圆角向内 2px：两侧留出凹框的边，圆角与凹框同心。
  - 遮罩加在带子上，不加在滚动区的内容上：滚动区本身带 `mask-image` 时，Chrome 不再预先加载区内尚未进入视口的懒加载图片。
  - 页面上有带 `mask-image` 的元素时，Chrome 把按住缩小的控件留在合成层里，按住期间它的文字从亚像素抗锯齿变为灰度抗锯齿；高分屏本来就使用灰度抗锯齿。
- 时长和缓动也在令牌中，脚本从那里读取，所以「减少动画」开关和 `prefers-reduced-motion` 对脚本同样生效（[#193](https://github.com/334456777/WeFlow/issues/193)）。
- 过渡短而不回弹（[#780](https://github.com/334456777/WeFlow/issues/780)）：动画只用于表现状态的变化，不让用户等待动画结束。控件在 120ms 内到位；悬停凹陷的移动速度足以跟上指针，点击总是落在当前显示凹陷的那一行上。

  | 时长和曲线 | 用在 |
  |---|---|
  | `--duration-snap`（120ms）+ `--ease-snap` | 分段控件的滑块、开关的旋钮和亮起的圆点、勾选框的对勾、悬停凹陷的滑动、会话选中条、卡片的箭头 |
  | `--duration-panel`（300ms）+ `--ease-snap` | 卡片展开收起、导出按钮旁的选项展开、手机端的导航面板、侧栏折叠、拖动的卡片松手后落位和其他卡片让位 |
  | `--duration-base`（200ms）+ `--ease-out` | 弹出层、对话框、提示条出现、内容的进入动画 |

  退出动画用 `--duration-exit` 和 `--ease-out`。用 Web Animations API 的地方（卡片拖动、内容的进入动画）经 `motion.ts` 的 `timing` 读取同样的令牌。
- 选中时加粗的标签始终按粗体宽度占位（[#772](https://github.com/334456777/WeFlow/pull/772)）：芯片和设置向导的步骤在选中时把标签设为 semibold，拉丁字母和数字的粗体比常规体宽。标签写成 `Chip.tsx` 的 `SteadyLabel`（芯片用同一文件的 `Chip`），`.steady-label` 在标签下面放一份 `content: attr(data-label)` 的粗体副本（`visibility: hidden`、高度 0），使标签不论是否选中都和粗体一样宽，选中一项不会挤动同一行后面的项。副本不可见，不进入无障碍树，不改变按钮的可访问名称。宽度由等宽网格列、`flex: 1` 或整行决定的控件（分段控件、侧栏导航、日历、手机标签栏和导航面板）不受加粗影响，不用 `SteadyLabel`。
- 内容的进入动画（[#776](https://github.com/334456777/WeFlow/issues/776)）：从透明、下移半个 `--enter-offset` 的位置进入，时长 `--duration-base`，缓动 `--ease-out`，与 `app.css` 的 `content-in` 关键帧相同。切换主导航时，App 让新页面的面板进入，操作控制台显示的卡片有变化时一起进入（设置页沿用之前浏览的记录页的卡片，进入设置页时控制台不动）；`BrowserPanel` 的 `detailKey` 是右侧显示的那一项（会话、联系人、发布者、商户、设置的分类），同一页里它变化时右侧内容进入，换页时只播放面板的动画。两处都经 `motion.ts` 的 `pageIn`，由 `contentIn` 用 Web Animations API 播放（皮肤给出 `--page-in` 时改播皮肤的动画，见下一条），不重新挂载组件，页面的状态不受影响；减少动画时时长令牌为 0，不播放。
- 装饰层与换页（[#832](https://github.com/334456777/WeFlow/issues/832)）：皮肤可以在页面下面挂装饰（贴纸、手绘图），每次换页时更换，并用自己的动画让新的页面进来。
  - 装饰层：`Backdrop.tsx` 渲染 `.backdrop`，固定在窗口、`z-index` 为 -1，位于所有内容之下，不接收指针，带 `aria-hidden`。皮肤在自己的样式表里画它：`--backdrop-count` 是轮换的装饰张数，`data-turn` 是当前一张（换页次数对张数取模），按 `.backdrop[data-turn='n']` 选图；`data-page` 同样对张数取模，但只数换页、不数换详情（见下一条）；轮换两张以上时，每次换页这一层按新的 key 重新挂载，皮肤给它的动画随之重播。只有一张时没有可换的，这一层一直留着：皮肤给它的循环动画（液态玻璃流动的光晕）不因换页从头开始。页面背景只画在 `html` 上，`body` 没有背景，否则会盖住装饰层。
  - 没有装饰（`--backdrop-count` 为 0，新拟态）时不渲染这一层：Chrome 把固定在窗口的层单独合成，压在它上面的内容随之合成，文字失去亚像素抗锯齿。张数是皮肤的令牌，换皮肤时由 `skin.ts` 的 `useSkinOn` 让装饰层重新读取。
  - 换页：App 切换主导航、`BrowserPanel` 的 `detailKey` 变化时调用 `pageIn`。`pageTurn.ts` 记两个数：`turn` 每次都加一，装饰层随之换下一张；`page` 只在换页时加一，`BrowserPanel` 换详情时向 `pageIn` 传 `detail: true`，不加。装饰层把 `page` 对张数取模写在 `data-page` 上，供皮肤贴在页面本身、换详情时应当留着的东西使用（如贴纸皮肤的胶带）。`pageIn` 再播放皮肤的 `--page-in`（`animation` 的取值，关键帧写在皮肤的样式表里），没有时由 `contentIn` 淡入上移。皮肤的动画写在元素的行内样式上，放完后清掉，`animation` 回到样式表的值。打开页面时自动选中第一项（详情从无到有）只算内容进入，不翻页。
    - 动画放完之前又换页时从头重播：`pageIn` 先把行内的 `animation` 设为 `none` 再设回。浏览器取消正在播放的那一次，`animationcancel` 到下一帧才发出，这时同名的动画已经重新开始。所以 `pageIn` 收到 `animationcancel` 时先用 `getAnimations()` 查同名的动画是否仍在播放：仍在播放就不当作结束；不在播放（如元素被隐藏）才清掉行内样式。
  - 遵守过渡的约定（[#780](https://github.com/334456777/WeFlow/issues/780)）：动画不阻塞操作；减少动画时 `pageIn` 什么都不做，既不播放动画，也不换装饰。皮肤给装饰层的动画应使用时长令牌，减少动画时随之为 0。
  - 图片：皮肤样式表里的图片在构建时，小于 4 KB 的内联成 `data:`，更大的放在 `/ui/assets/` 下（同源），皮肤的规则用到时才下载；`url(…?inline)` 不论大小都内联。报告导出只复制样式表，导出的报告里要显示的图片要这样内联；装饰层不在导出的报告里。
- 媒体预览的图片从缩略图飞出、关闭时飞回（[#194](https://github.com/334456777/WeFlow/issues/194)），由 `shell/previewMotion.ts` 用 view transition 实现：缩略图和预览中的图片在变化前后取同一个 `view-transition-name`（`preview-media`），浏览器把一个移动、缩放成另一个；预览的框架（标题栏、凹陷和底栏）取 `preview-frame`，从图片下面随图片长出、缩回（[#339](https://github.com/334456777/WeFlow/issues/339)），飞行时长 260ms，样式在 `shell/PreviewDialog.css`。
  - 飞行不挡住页面（[#844](https://github.com/334456777/WeFlow/issues/844)）：根元素的 `view-transition-name` 为 `none`，只截取图片和框架，页面其余部分照常绘制；`::view-transition` 的 `pointer-events` 为 `none`，飞行期间的点击落到页面上。根元素被截取时，整个页面在飞行结束前只是一张快照，期间的点击都落在 `<html>` 上而丢失。正在飞的图片和框架本身不接收点击：飞入途中点在框架上的点击落到对话框上，按位置判断不在遮罩上，不关闭预览。
  - 遮罩：打开时 `::backdrop` 照常淡入；关闭时对话框在飞行开始时就已关闭，遮罩由 `::view-transition` 的背景色代替，在 `--duration-base` 内淡出。
  - 飞行途中再开始一次飞行（飞回途中点了缩略图、飞入途中关闭）时，新的飞行接替旧的：先取下旧飞行设置的名字，旧飞行结束时不再清理新飞行的名字、框架的位置变量和对话框的 `data-flown` 标记。
  - 浏览器不支持 view transition 或要求减少动画时不飞行，预览以淡入淡出打开和关闭。
- `HoverTrack` 实现悬停凹陷的平移：指针移到另一个可点击元素时，凹陷从上一个位置滑过去（[#232](https://github.com/334456777/WeFlow/issues/232)）。
- `roving.ts` 实现列表的键盘焦点移动（[#195](https://github.com/334456777/WeFlow/issues/195)）。

### 贴纸皮肤

贴纸皮肤（id `sticker`，[#784](https://github.com/334456777/WeFlow/issues/784)）参照该 issue 里的蜡笔插画设计：
- 页面是一张有纸纹的彩纸，面板和卡片是铺在上面的米色纸；
- 能按的东西是手剪的贴纸，列表行用和纸胶带表示状态；
- 每次换页，纸上的手绘装饰随之更换。

它有浅色和深色两种主题，登记时开启外形层（`shapes: true`）。样式表是 `styles/skins/sticker.css`，图片和字体在 `styles/skins/sticker/` 下，原始令牌以 `--sticker-` 开头。

- 纸与颜色：
  - 浅色时页面是陶土橙色，面板和卡片是米色的纸。主要按钮、选中的选项、打开的控件和开关用陶土色。
  - 深色时是同一幅画的夜晚：页面是靛蓝色的纸，面板是藏青色，贴纸的颜色更深。
  - 页面叠一层细颗粒的纸纹（`grain.svg`，深色时是更淡的 `grain-night.svg`），用 `background-attachment: fixed` 铺在窗口上。页面上滚动区的渐隐（`--fade-bg`）用同一张图对齐；面板里的滚动区渐隐成纸的颜色。
- 贴纸：按钮、控件和可选的项由外形层画成贴纸。外形、颜色和倾斜角都由元素的种子决定，所以相邻的贴纸各不相同，同一张贴纸每次渲染都一样。种子乘以六个不同的系数后取小数部分，得到六个随机数。
  - 外形：`::before` 的 `clip-path` 是一个 18 个点的多边形，四角和各边的凹口按随机数向里切进 0 到 3.5px（`--sticker-cut`）。
  - 颜色：
    - 控件和可选的项的底色是 `oklch()`，色相是种子乘以 360°，亮度和彩度固定，主要按钮是陶土色，底色上同样叠纸纹。
    - 彩度取该亮度下所有色相都在 sRGB 色域内的最大值，因为超出色域的颜色在 Chrome 里沿裁剪边缘混合出错，边上会出现杂色的点。
  - 白边和投影：
    - 元素的 `filter` 是四个分别向上下左右偏移 1.6px 的 `drop-shadow()`，沿裁剪后的外形描出白边，最后再加一层投影。
    - 投影的偏移是贴纸浮起的高度 `--sticker-float`：静止时 2.5px，悬停时 6px，按住时 0.5px，禁用时为 0。它随 `filter` 的过渡变化，看起来是贴纸被抬起、压下。
  - 倾斜：主要按钮、控件和可选的项的最大倾斜角分别是 2°、3°、4°。
- 列表行：侧栏导航、会话行和其他 `as-row` 的行是平的，悬停、按住和选中时盖上一条和纸胶带。
  - 胶带：
    - 外形是两端撕开的锯齿（`--row-clip`）。颜色是按种子取色相的 `oklch()`，按 `--sticker-tape-a` 调成半透明。
    - 上面是斜 55°、每 11px 一组的条纹，浅色条纹之间露出胶带本身颜色的深色条带，宽 `--sticker-band`（6px）。
    - 有悬停凹陷的列表不显示凹陷（`--row-hover-track: none`），由各行自己的胶带表示悬停。
  - 悬停：指针移到未选中的行上时，胶带从左往右铺开，像从卷上拉出胶带，没有淡入。做法是 `::before` 的 `mask-image` 取一条边缘锐利的渐变，`@property` 注册的 `--sticker-unroll` 在 `--duration-hover`（150ms）内用 `--ease-snap` 从 0% 走到 100%。
  - 日历的日子：范围里的日子（`.between`）和悬停时一样盖上胶带，不能选的日子不盖胶带。
    - 日子的胶带不铺开，而是在 `--duration-hover`（150ms）内淡入、淡出。指针在日子之间移动频繁；选择结束日时，范围从开始日延伸到指针下的日子，每次移动都有日子进入或离开范围，铺开的动画会接连不断。
    - 胶带一直画在日子的 `::before` 上，只由 `opacity` 显示和隐藏：悬停、按住、在范围里和选中时为 1，其余为 0。指针继续后移时，上一个结束日成为范围里的日子，两种状态都显示胶带，所以它保持不变，不会重新播放动画。
    - 淡入淡出是行的过渡加上 `opacity`（日子的 `--transition`），按住时和其他过渡一样缩短到 `--duration-micro`。
  - 按住和松开：
    - 按住时，每条深色条带以自己的中线为轴收窄到一半（`--sticker-band` 变为 3px），与按下的缩小同时进行，用时 `--duration-micro`。
    - 松开后，条带随行恢复大小一起向两侧展开回 6px，用时 `--duration-panel`。
    - 不经按下而选中的行直接显示条纹。
- 字体：
  - 导航、手机标签栏、分段控件的选项、日期框、卡片标题、各级标题和贴纸上的字用站酷快乐体（`--sticker-hand`）。
  - 文件是用 fontTools 截取的子集，只含 ASCII，以及界面自身文字用到的汉字和标点（不含示例数据和测试），共 661 个字形，woff 格式约 78 KB。联系人的名字等子集里没有的字，由界面的默认字体（`--font-sans`）显示。
  - 字体以 SIL Open Font License 1.1 发布，没有保留字体名。子集的 name 表保留了版权声明和授权说明，授权全文是同一目录下的 `OFL.txt`。
- 装饰：`--backdrop-count` 是 24。`:root` 用 `:has(.backdrop[data-turn='n'])` 读出当前一张，交给下面两处：
  - 侧栏底部是一幅画，8 张轮换：
    - 7 张蜡笔画：风筝、夜里的云、山丘上的小屋、屋顶和电线、纸飞机、海边的灯塔、山丘上的热气球；
    - 1 张白色中性笔的线稿。
    - 蜡笔画用 SVG 滤镜做出线条的抖动（`feDisplacementMap`）和蜡笔的颗粒（`feTurbulence` 做成的遮罩）。
  - 操作控制台底部、卡片留出的空间里是一组贴纸，12 种轮换：8 套贴纸，以及邮票、两张用胶带贴着的拍立得、钉起来的便签、盖在纸条上的印章。
  - 两处的周期是 8 和 12，同样的组合每 24 次换页出现一次。新的一组在 `--duration-page`（450ms）内分五帧从下往上画出（`clip-path`，`steps(5)`）。
- 胶带：面板顶上贴着两条和纸胶带，是 `.main-area` 的 `::before`、`::after`，不接收指针。
  - 位置：一条斜贴在左上角；另一条横贴在顶边，离右边缘留出空隙，不会盖住沿右边缘的滚动条。
  - 花纹：有四种（条纹、圆点、格子、斜纹），两条胶带各取一种，互不相同。
  - 只在换页时重贴：胶带属于面板，不属于面板里的内容，所以花纹、角度和位置按 `data-page` 而不是 `data-turn` 变化。只有从侧栏换页时才重贴；同一页里换会话、换详情时，胶带不动，也不重播贴上去的动画。
  - 随机值：
    - 每页有一个 0 到 1 之间的 `--sticker-luck`：第 n 页取 n 乘以 0.618（黄金分割比）的小数部分，第 0 页取 0.45，各页的值在 0 到 1 之间均匀地散开。
    - 胶带把它乘以 1、2、4、7、9 等整数后取小数部分，分给角度、位置和长度。系数取整数，是为了让相邻两页之间的步长（系数乘以 0.618 后的小数部分）远离 0 和 1；否则相邻两页的胶带几乎一样，看起来是在缓慢挪动，而不是重新贴过。
  - 范围：
    - 左上角的胶带长 78px，角度在 -56° 到 -25° 之间。它的中点在面板角向里 8px 处，水平浮动最多 6px，竖直最多 4px。
    - 顶边的胶带长 56 到 72px，角度在 -7° 到 7° 之间，右端离面板右边缘 26 到 86px。
  - 贴上去的动画：
    - 从放大 1.25 倍、透明的状态开始，在 `--duration-base` 内分三帧压到纸上。
    - 动画名在相邻两页之间交替（`sticker-tape-a`、`sticker-tape-b`，关键帧相同），因为名字变了动画才会重播。
- 进入动画：`--page-in` 是 `sticker-page-in`，用时 `--duration-page`。
  - 它像一拍二的手绘动画，只有几个停顿的帧：页面从 40% 的透明度、下移 12px、略向左倾的位置升起，摆过头，再回正。
  - 第一帧就显示内容，不会有一帧是空白的页面。
- 手机（宽度不超过 640px）：
  - 进入动画：页面和窗口一样宽，倾斜的进入动画会让页面伸出窗口，出现横向滚动。所以手机上的进入动画是不倾斜的 `sticker-page-rise`，`.main-area` 设为 `overflow-x: clip`，伸出面板角的胶带由窗口裁掉。
  - 装饰：面板几乎盖住整张纸，控制台底部的贴纸会从标签栏下面露出来。所以手机上这组贴纸不画在装饰层上，而是淡淡地印在面板右下角（100×120px），上面盖一层半透明的纸色，压在上面的行仍然清楚。

### 液态玻璃皮肤

液态玻璃皮肤（id `liquid-glass`，[#1733](https://github.com/334456777/WeFlow/issues/1733)）还原 [Liquid Glass UI](https://liquidglass.onemorethink.dev/) 的玻璃：按钮、控件和可选的项是一块块会弯折背后页面的玻璃，指针下鼓起，按下时变大，边缘有光和投影。它有浅色和深色两种主题，不用外形层。样式表是 `styles/skins/liquid-glass.css`，脚本是 `styles/skins/liquid-glass/runtime.tsx`，原始令牌以 `--liquid-glass-` 开头。

- 玻璃的来源：
  - 玻璃由 Liquid Glass UI（MIT）的三个文件画出，原样放在 `web/vendor/liquid-glass/`，带上它的 LICENSE：`engine.ts` 是共用的 WebGL2 引擎和着色器，`dom-snapshot.ts` 把页面画成一张图，`glass-layer.tsx` 是把一个元素变成玻璃的 React 组件 `GlassLayer`。库要求不改写引擎和着色器，外观就是其中的常数。
  - 清玻璃先把元素背后的页面画成一张图（只画 body 里的东西：背景色、渐变、图片、文字和内联 SVG，不画阴影、伪元素、遮罩和滤镜，但处理 `backdrop-filter` 的模糊），再弯折边缘、磨砂、着色，画在元素自己的 canvas 上；着色玻璃取元素自己的底色。所有玻璃共用一个 WebGL2 上下文，静止时不画。
  - 许可要求随代码附上，构建又会去掉注释，所以许可全文是脚本的一项导出（`LIQUID_GLASS_LICENSE`，以 `?raw` 导入），和库的代码打包在同一个文件里。
- 皮肤的脚本：
  - 页面的组件不知道皮肤，脚本用 `MutationObserver` 按角色的类名找出要画成玻璃的元素：主要按钮和 `as-button` 是着色玻璃；次要按钮、图标按钮、`as-control`、芯片和 `as-option` 是清玻璃，其中选中的可选项和打开着的控件是着色玻璃。资源页的格子（`.resource-open`）不画成玻璃：缩略图铺满格子，玻璃只剩一圈边。列表行、面板和卡片也不画成玻璃，照库的版面规则，玻璃只用在控件上。
  - 每个元素带上 `data-glass-host`，脚本给它一个 `GlassLayer`。这些组件渲染在一个不在页面上的 React 根里，经 portal 放进各自的元素，玻璃的 canvas 排在元素原有的子节点之后、绝对定位，不影响页面的组件更新元素。元素离开页面、类名变了或选中状态变了时，脚本取下或改换它的玻璃；停止时取下所有玻璃和属性。
  - `GlassLayer` 用 React 19 的 `<style href precedence>` 把库的样式（`GLASS_CSS`）放进 `<head>`、只放一份；Preact 不支持，脚本在 Preact 创建这样的节点时（`options.vnode`）把样式放进 `<head>`，节点本身不渲染。样式里的定位规则在 `components` 层（见上文「层叠层」）。
  - 玻璃画出第一帧后元素带 `data-glass-ready`，库的样式用 `!important` 去掉元素的底色、边框、阴影和模糊，由玻璃来画；之前是皮肤样式表给的样子。
  - 引擎把鼓起、按下变大和拉长写在元素的 `scale`、`translate` 上，每帧一次，所以玻璃元素的过渡里去掉了 `scale`（过渡会拖慢每一帧的值），角色按下时的缩小（`--press`）设为 1。
  - 玻璃只在自己有变化时（指针、大小、滚动）重画背后的图。新页面进来时，玻璃画第一帧的那一刻页面还在淡入，所以脚本等页面上有限长的动画和过渡都结束后，给每块玻璃发一次库约定的 `glass-measure` 事件，让它重新量、重新画。
  - 「减少动画」时（`<html>` 的 `reduced-motion` 类）玻璃不鼓起、不随指针拉长；系统的 `prefers-reduced-motion` 由引擎自己处理。
- 画出之前的样子：样式表给出库里各组件自己的 CSS 外观。
  - 清玻璃是 60% 的白色、12px 的模糊、黑色 10% 的细边和一层很浅的投影（GlassButton 的回退），深色时是 10% 的白色和白色 15% 的细边。
  - 主要操作是 `#171717` 的着色玻璃，深色时是白色；会删除东西的主要操作是玫红色（`#e11d48`）。选中的可选项是蓝色（`#1f6feb`，库的蓝色 `#3291ff` 上的白字对比度不够 4.5:1），打开着的控件是白色。图标按钮是正圆，不能用的按钮淡到 40%。
- 页面：
  - 底是纯白（深色时近黑），上面五团 Apple 系统色的光晕（蓝、靛、粉、橙、青），每团是一层径向渐变，中心最浓，向外淡到透明。它们画在装饰层上（`--backdrop-count` 是 1），清玻璃背后的图里因此有这些颜色。
  - 光晕的位置由一个用 `@property` 注册、不继承的角度 `--liquid-glass-flow` 算出，它在约 40 秒里转一圈，每团光晕按各自的正弦、余弦绕着自己的地方画椭圆，一圈之后接上开头。这个角度只在装饰层上变化，页面上别的元素不跟着重算样式；位置写成视口单位，算出来是像素，玻璃拍下的就是那一刻的位置。减少动画时时长为 0，光晕不动。
  - 装饰层在 `app.css` 里固定在窗口上，而玻璃拍下的图里固定在窗口上的元素画在最上面，会盖住面板。页面本身不滚动时（比手机宽、也不太矮的窗口），这个皮肤的装饰层绝对定位，位置与固定时相同，又按负的 `z-index` 画在最下面；页面滚动时仍然固定，玻璃背后的图里光晕盖着面板，与面板上透出的颜色相差不多。
- 面板：布局的面板、操作控制台的卡片和侧栏是普通的面板（照库的版面规则），66% 的白色加 24px 的磨砂，透出下面流动的颜色；侧栏在 `app.css` 里直接画在页面上，这个皮肤同样给它一块磨砂的白色。面板里的卡片是 85% 的白色（GlassCard 的白色），不磨砂。文字在这些面板上的对比度不低于 4.5:1。
- 浮层与对话框：弹出层、提示条、手机导航面板和对话框是库里弹出的表面和 GlassDialog 的玻璃，60% 的白色、10.25px 的磨砂、0.3px 的细边和更深的投影。设置向导的对话框是 38px 的圆角，打开时从 92% 弹到自己的大小，用 GlassDialog 的弹簧（`linear()` 写出的曲线），略微超过再落定。
- 开关和勾选框：库的 Switch、Checkbox 停下来时的样子，灰色的轨道（`#c6c5c9`）和白色的旋钮，打开、勾上时是库的蓝色；分段控件是浅灰的轨道里一条白色的胶囊，与 GlassTabs 停下来时相同。
- 进入动画：`--page-in` 是 `liquid-glass-rise`，新页面从 97% 的大小弹到自己的大小，同时淡入，用同一条弹簧；透明度超过 1 的部分不起作用，所以淡入在前约 0.17 秒就完成。手机上页面和窗口一样宽，超过自己大小的那一下由 `.main-area` 的 `overflow-x: clip` 裁掉。
- 字体：`--font-sans` 以系统界面字体打头，在 Apple 设备上是 SF。

## 示例数据

还没有连上服务时，以及服务端不适用于这个网页（版本不兼容）时，网页的读取由 `src/mock/` 的示例服务端回答（[#879](https://github.com/334456777/WeFlow/issues/879)）。令牌被拒绝或仍在检测连接时不显示示例；连上过的服务端断开后也不显示，见[断开后的记录](https://github.com/334456777/WeFlow/wiki/WebUI-实现#断开后的记录)。

- **回答方式**：App 在这时调用 `api/client.ts` 的 `setSample`。之后 `call` 不发出请求，交给示例服务端按命令 API 的格式回答：数据、带状态码和错误码的失败，或者它没有这个路由时的拒绝，拒绝时页面现有的错误提示显示「这是示例数据，连接 weflow serve 后才能这样做。」`mediaAddress` 把图片、语音等媒体和作业文件的地址换成示例的。各页面因此用读取服务端记录的同一套组件显示示例，没有单独的示例界面。
- **回答的形状**：`src/mock/server.ts` 的路由表以「方法 路径」为键，键对应的命令（`GET api/chat/sessions` 是 `chat sessions`）必须在契约的 `Answers`（`contract.gen.ts`）中，每个路由的回答在类型检查时与契约中这条命令的 `data` 比较（[#1267](https://github.com/334456777/WeFlow/issues/1267)）；契约之外的只有 `health`（网页的 `Health`）和 `config get`。因此后端改了回答的字段而示例没有跟着改时，`bun run typecheck` 报错。计数、过滤这类口径上的规则不受检查，仍需人工与后端保持一致。
- **读取**：聊天（会话、消息、搜索、日历、会话资料、群成员、媒体文件）、公众号、通讯录、朋友圈、微信支付、资源、私聊和群聊统计、年度报告和双人报告、我的足迹、灵感信箱和备份内容。生成报告和足迹的 AI 总结是 POST，但不改动数据，同样由示例服务端回答。
- **改动**：设置（启动选项、AI 模型接口、档案的添加和切换）、不统计的人、见解的已读、生成和删除、缓存的清理由示例服务端保存在页面的内存里（[#896](https://github.com/334456777/WeFlow/issues/896)），各页面随即读到改动后的结果；刷新网页后回到初始的示例，浏览器里不留存。不统计的人不计入私聊统计的总数和排行。
- **本机和微信**：查找数据目录和账号、取数据库密钥和图片密钥、打开数据库和清除账号数据返回成功的示例结果，路径是虚构的。新添加的档案从空白开始，配置向导可以从查找数据目录一直走到打开数据库。
- **作业**：以 `Prefer: respond-async` 发出的请求由 `src/mock/jobs.ts` 作为作业运行。作业像同时只运行一个任务的服务端那样依次开始，各按页面的时钟运行几秒：导出聊天记录按会话的消息数计时，进度按时间推进，多个格式时各格式依次完成；排队和运行中的作业可以取消，结束的可以删除。示例的作业没有事件流，任务中心在示例时每 400 毫秒读一次作业列表。要文件的作业（`return=file`）完成后给出一个说明文本，说明这是示例数据、连接 weflow serve 后才能导出真实记录，并列出这次要导出的会话、格式、时间范围和附带的媒体；示例不按格式生成导出文件，以免成为 weflow 导出的另一份实现。取数据库密钥的作业完成时把密钥存进当前档案。
- **可用的范围**：`Shell` 的 `usable` 表示服务端在回答，或者示例服务端在代替它回答；任务中心、设置里的账号、启动选项、AI 见解和缓存，以及配置向导以它为准。网页版本和命令控制台只在连上服务端时可用：示例服务端不提供已发布的版本，也不另写一份命令列表，这两节在示例时显示「连接后可用」（`SettingsNav` 的 `sample` 标出示例服务端代替回答的各节）。`health` 是它的 `/health`（`shell/acting.ts`）：示例服务端回答这个网页需要的 API 版本和最低的 weflow 版本，平台为 Windows，灵感引擎按启动选项里的开关。
- **内容**：示例记录以 WeFlow 和 WebUI 为主线，也包括账号主人自己的生活，读起来像一个真实的微信账号。
  - 开发群、设计讨论群和用户交流群里讨论发版、皮肤、性能、导出和密钥；公众号推送 WeFlow 的发布说明。
  - 生活：和恋人的私聊、和妈妈的私聊（把外婆的语音导出来保存）、家族群、乒乓球群、书法学习群、读书会群和大学寝室群，以及书法日课、健康生活两个公众号。
  - 各处互相呼应：聊天里说的事，在朋友圈、微信支付、报告和见解里也有对应，例如纪念日的花先记在文件传输助手里、再出现在支付记录和朋友圈中，年度报告里聊得最多的人与聊天里说的一致。几处对话会提到示例数据本身。
  - 私聊覆盖聊天窗口能显示的各种消息：文字、图片、语音、表情、文件、链接、引用、聊天记录、名片、位置、通话、转账、红包和系统消息。
  - 私聊统计的排行和见解里出现的人都有私聊，「查看聊天」可以打开。
  - 人名、微信号和地址都是虚构的。
- **时间**：示例的时间从打开网页的时刻往前推算，列表里始终是最近的记录。`src/mock/clock.ts` 的 `ago` 按「几天几小时前」计算，用于不讲究钟点的消息；`at` 取「几天前的几点几分」，用于和钟点有关的内容（早上的问候、深夜催睡、晚饭），`daysSince` 取上一个星期几，用于每周固定的活动。
- **打包**：示例服务端是单独的 chunk，没连上时才下载，不计入首屏。`plugins/plainImport.ts` 要求 `import()` 的 chunk 不再导入其他 chunk，所以示例服务端只从网页的代码导入类型：它回答 `{ data }`、`{ failed }` 或 `{ refused }`，由 `client.ts` 构造 `ApiError`。
- **作用域**：示例数据与服务端的记录互相替换时开始新的作用域，两者的缓存不会混用，见[账号隔离](https://github.com/334456777/WeFlow/wiki/WebUI-实现#账号隔离)。
- **标明示例**：`shell/sample.tsx` 的 `SampleContext` 由 App 提供，`SampleNote` 在示例时显示「示例数据 · 连接 weflow serve 后显示真实记录」：列表显示在工具栏下，滚动的页面显示在标题下；聊天页的导出卡片另有「示例数据」标记。

## API 的类型

网页最常读的回复的类型在 `src/api/contract.gen.ts` 中，由 `contract/openapi.json` 生成（[#399](https://github.com/334456777/WeFlow/issues/399)），生成和校验的方式见[类型化契约](https://github.com/334456777/WeFlow/wiki/服务端实现#类型化契约)。`src/api/` 在它的基础上定义自己的类型：用 `Pick` 取出请求用 `fields` 要的键，并用 `satisfies` 核对这些键在契约中存在。

`bun scripts/contract-compat.ts <之前的 openapi.json>` 列出按之前的契约写的客户端在现在的回复中可能读错的地方（字段可能省略或变为可为空、出现原来没有的类型或取值、路由不再描述），有这类改动而 `info.version` 没变时失败。新增字段或路由不算这类改动。`web.yml` 用 weflow 最新发布版的契约运行它；最新发布版不含契约快照时只能取得它的 API 版本，与当前的 API 版本相同时，改为与改动所基于的提交比较。

## 测试

- 测试从 `#test`（`test/index.ts`）导入 `bun:test` 的内容和一个 `vi`，后者补上 Bun 没有的 Vitest 方法。`test/setup.ts` 由 `bunfig.toml` 指定为最先加载的文件，注册 happy-dom 并调整其行为。
- Bun 在同一个进程中运行所有测试文件，所以测试结束时不能留下改过的全局状态：在 `afterEach` 中调用 `vi.unstubAllGlobals()`、`vi.useRealTimers()` 和 `cleanup()`。
- `src/api/contract.test.ts` 把 weflow-cli 生成的 `contract/samples.json` 交给网页自己的代码，验证读取和显示，见[类型化契约](https://github.com/334456777/WeFlow/wiki/服务端实现#类型化契约)。
- `src/requests.test.tsx` 固定了常用流程的请求，包括迟到回复的情况；这些请求列表有变化时，要在 PR 中说明。
- 冒烟测试（[#789](https://github.com/334456777/WeFlow/issues/789)）检查发布出去的网页。`bun test` 用 React 渲染，生产构建由 Preact 渲染，两者的更新时机、事件和部分钩子的实现不同，单元测试通过不能说明生产构建也正确。`bun run smoke` 在 `bun run build` 之后运行，代码在 `web/smoke/`：`run.ts` 编译并启动合成账号的 `weflow serve --ui-dir web/dist`（与 `bun run dev` 共用 `scripts/account.ts`），先用中文的服务端、再用英文的服务端运行各项检查；`cdp.ts` 启动无头 Chrome，经 Chrome DevTools Protocol 操作页面，不依赖其他包；`checks.ts` 是各项检查，覆盖记录浏览（向上滚动加载更早的消息）、会话搜索和类型筛选、侧栏的收起和展开、颜色主题（含跟随系统）、图片预览的打开、翻页和关闭（含飞回途中点击缩略图再次打开）、朋友圈、微信支付、日历浮层、操作控制台的卡片和会话内搜索、链接卡片与内容安全策略（「周舟」的会话最后是一张网页链接卡片和一张 `javascript:` 地址的卡片，后者不能是链接）、设置里缓存的清理计划（路径很长时截断，确认框的「取消」「确认清理」在桌面宽度和手机宽度都在可见范围内，[#1072](https://github.com/334456777/WeFlow/issues/1072)）、手机宽度、同一浏览器开 8 个标签页和同一标签页 7 次离开再打开（[#799](https://github.com/334456777/WeFlow/issues/799)），以及英文界面。
- 每项检查在新的标签页里打开网页，开始前清空 localStorage，检查完关闭它打开的所有标签页，所以各项检查互不影响。点击、滚轮、输入和按键由 CDP 发出真实的输入事件，点击前确认目标位置没有被其他元素挡住。
- 冒烟测试只断言显示的文字和元素个数，不做像素对比。点击落在元素的中心，点击前等元素在 50ms 内不再移动、中心不被别的元素盖住，所以正在平滑滚动的列表（如关闭预览后焦点回到可视区外的缩略图）会等滚动结束再点；`clickAt` 直接点击指定位置，用于在动画进行中点击。页面在检查期间出现控制台错误、未捕获的异常或加载失败，或打开地址后 15 秒内没有加载完时，检查同样失败；唯一允许的是「图片测试」中三个文件都没有的那张图片返回的 404。失败时打印还在等待回复的请求，并在 `target/web-smoke/` 留下截图，CI 把截图上传为 artifact。`bun run smoke <词>` 只运行名字含这个词的检查。
- 截图对比（[#827](https://github.com/334456777/WeFlow/issues/827)）：只改样式的写法、不该改变外观的改动（如层叠层、[#828](https://github.com/334456777/WeFlow/issues/828) 的角色令牌），在改动前后各截一次图，逐像素比较。`bun run shots <名字>` 在 `bun run build` 之后运行，与冒烟测试共用合成账号的服务和 `smoke/cdp.ts`，把 `smoke/scenes.ts` 的各个场景截到 `target/web-shots/<名字>/`：各页面和设置的各个分组、操作控制台、图片预览、日历浮层、收起的侧栏、手机宽度的列表、会话和导航面板，以及共用控件（侧栏导航、会话行、分段控件、图标按钮、卡片标题、芯片、日期字段、主要按钮、开关、勾选框、日历的日期、年月和标题）和页面里的控件与行（搜索结果、群成员、资源的格子、群选择、命令列表的命令、预览的翻页和「原图」、手机标签栏和导航面板的页，[#829](https://github.com/334456777/WeFlow/issues/829)）悬停、按下和松开后的样子；按下的控件在别处松开，不触发点击，在对话框里的控件在对话框里松开（点在遮罩上会关掉对话框）。每个场景用浅色和深色各截一次，聊天页另加高对比度。每个场景在独立的浏览器上下文和窗口里打开，存储和连接互不影响，同时运行 3 个。截图前等页面稳定：字体和视口内的图片加载完、过渡和有限次的动画结束、滚动条和连接状态已淡出、没有提示条、折叠的卡片之外没有加载占位，然后把无限循环的动画（加载占位的扫光、转圈）停在开头，并让输入框失去焦点（光标会闪烁）。截图用的 Chrome 关闭 GPU、单线程光栅化、固定 sRGB 色彩，否则圆角阴影的边角会在两次之间差一两个像素。服务端固定为第一次截图时编译的 weflow 的副本（`target/web-shots/weflow`）：重新编译后版本号和构建时间会变，设置页显示它们，这不是网页的变化；删掉这个副本，下一次截图会复制新编译的。`bun run shots <名字> --skin <id>` 用 `src/skin.ts` 里登记的另一个皮肤截图，不写时用默认皮肤：每个标签页在页面的第一个脚本运行前把皮肤写进 localStorage；正式截图前先在一个标签页里确认页面显示的就是这个皮肤，皮肤没有登记或样式表取不到时页面退回默认皮肤，截图随之失败，已有的截图不变。一套截图只属于一个皮肤，记在截图目录里的 `skin` 文件：往一套截图里补截另一个皮肤的场景会失败，比较两个不同皮肤的截图时先说明两边各是哪个皮肤。`bun run shots --compare <a> <b>` 比较两次截图：字节相同的文件视为相同，其余在 Chrome 里解码后逐像素比较，有差异的写出差异图（不同的像素标红，其余为第二张的浅灰副本）到 `target/web-shots/<a>-vs-<b>/`。字体和 Chrome 版本会影响截图，日期按与今天的相对关系显示，所以只比较同一台机器、同一天截的两次；不进 CI。截图只覆盖场景里出现的状态，禁用、减少动画、窄卡片等状态要另外按选择器和优先级核对。
- CI 中的检查见[发布与 CI](https://github.com/334456777/WeFlow/wiki/发布与-CI#工作流)。
- `bun run dev` 只启动 Vite。`vite.config.ts` 只在设置了 `WEFLOW_SERVE_URL` 时把 `/ui/` 以外的请求代理给那个 `weflow serve`，不设时不代理，也不转给 `weflow serve` 的默认端口（那里可能是读真实账号的服务端），网页因此没有服务端应答，显示[示例数据](https://github.com/334456777/WeFlow/wiki/WebUI-实现#示例数据)。设置 `WEFLOW_DEV_ACCOUNT=dev` 时同时启动读合成账号的 `weflow serve`，`WEFLOW_DEV_ACCOUNT=bench` 改用规模接近真实的基准账号。这时它还启动[假模型服务](https://github.com/334456777/WeFlow/wiki/测试与基准#假模型服务)，账号的 AI 设置没有指向别的服务时指向它，AI 设置的各种结果（成功、重试、额度用完、拒绝回答）可以用模型名切换。服务端和假模型服务运行的是编译产物在 `target/web-run/<进程号>/` 下的副本（`bun run smoke` 相同）：Windows 上正在运行的程序文件不能被替换，直接运行 `target/debug` 下的文件时，同一 target 目录里的其他编译会在链接这两个程序时失败。脚本退出时删除自己的副本，服务端尚未退出而没有删掉的，由下一次运行删除。
