WebUI 是 `weflow serve` 的网页界面（[#130](https://github.com/334456777/WeFlow/issues/130)），本页说明它的托管和版本管理。各页面的功能和用法见 [WebUI 使用](https://github.com/334456777/WeFlow/wiki/WebUI-使用)，内部结构见 [WebUI 实现](https://github.com/334456777/WeFlow/wiki/WebUI-实现)。

## 网页

`serve` 在 `/ui/` 下提供网页。使用哪个网页由以下规则依次决定：

1. 加 `--api-only` 时不提供网页。
2. `--ui-dir` 指定的目录，只对本次运行有效；目录中没有 `index.html` 时启动报错。
3. `--web-version` 指定的版本，只对本次运行有效，需要时先下载。
4. `weflow web use` 选定的版本；没有选定时，使用这个 `weflow` 的默认版本，即构建时 `web/package.json` 中的版本。二进制中只记录版本号，不含网页本身。

第 4 种情况下版本尚未下载时，服务立即启动，先使用本机已有的、适用的最新版本，没有时只提供 API，同时在后台下载。下载完成后发出事件 `webui_ready`，失败时发出 `webui_unavailable`，已有的版本保持不变。

本机没有可用的网页时，`/ui/` 按网页的状态回答（[#946](https://github.com/334456777/WeFlow/issues/946)），网页文字跟随服务端的语言：

| 状态 | 回答 |
|---|---|
| 正在后台下载 | `503`，带 `Retry-After: 3` 和 `X-WeFlow-Error-Code: webui_downloading`；页面每 3 秒自动刷新，下载完成后显示网页 |
| 下载失败 | `503`，带 `X-WeFlow-Error-Code: webui_unavailable`；页面给出失败原因和处理办法，不再刷新 |
| 没有网页（`--api-only`，或没有要显示的版本） | JSON 格式的 `404` |

`/` 只在有网页时跳转到 `/ui/`。

本机已有但不适用于这个 `weflow` 的版本（例如由更新的 `weflow` 下载的）不会显示。选定的版本不适用时，服务端改用本机其他适用的版本；本机没有其他适用版本时，下载这个 `weflow` 的默认版本，与没有选定过时相同（[#635](https://github.com/334456777/WeFlow/issues/635)）。选定的版本保持不变，所以服务端每次启动时都给出警告，说明它不适用的原因和处理办法：用 `weflow web update` 选定适用的最新版本，或用 `weflow web use <版本>` 选定其他版本。

`web info` 和 `web list` 按同样的规则给出 `serve` 显示的版本（[#945](https://github.com/334456777/WeFlow/issues/945)）：`inUse` 是启动时显示的版本，`web info` 的 `wanted` 是最终显示的版本（尚未下载时在后台下载），`downloaded` 表示它是否已在本机，`note` 给出选定的版本被跳过的原因和处理办法，没有跳过时为 `null`。

### 令牌

有网页时，启动提示给出带令牌的地址 `http://127.0.0.1:18108/ui/?token=…`（带 `--json` 时为 `uiUrl`），令牌经过百分号编码。stderr 是终端时，服务端会打开浏览器，`--no-browser` 可以关闭。

网页把令牌存在当前标签页的 `sessionStorage` 中，并从地址栏去掉。令牌不写入 `localStorage`，也不进入构建产物。收到 HTTP 401 时提示重新输入。

### 双击启动

在 Windows 上双击 `weflow.exe` 等于运行 `weflow serve`（[#986](https://github.com/334456777/WeFlow/issues/986)）：服务启动后在浏览器中打开网页，[serve 的保存设置](https://github.com/334456777/WeFlow/wiki/缓存与配置#serve-的保存设置)照常生效。判断条件是 `weflow` 不带参数，且它的控制台只属于它自己（`GetConsoleProcessList` 只返回本进程）。从资源管理器、开始菜单或「运行」对话框启动时，Windows 为它新建控制台，满足这个条件；从 cmd、PowerShell、Windows Terminal 或 Git Bash 运行时，shell 与它共用控制台，不带参数仍然显示帮助。判断写在 `crates/weflow-cli/src/launch.rs`。

关闭这个窗口就停止服务，收尾过程与 Ctrl+C 相同，见[服务端实现-停止](https://github.com/334456777/WeFlow/wiki/服务端实现#停止)。浏览器中的网页不会关闭，它收到 `bye` 后显示离线。

Linux 和 macOS 不做这个判断，双击时不启动服务。Linux 的文件管理器运行二进制文件时大多不打开终端，启动的服务没有窗口可以关闭。macOS 的 Terminal 运行双击的文件时，进程关系与在终端中输入命令相同，无法区分两者。

### 静态文件的规则

| 路径 | 行为 |
|---|---|
| `/ui` | `308` 跳转到 `/ui/` |
| `/` | 有网页时 `302` 跳转到 `/ui/`，查询参数保留 |
| `/ui/chat` 等无扩展名路径 | 不是文件时返回 `index.html`，由网页处理 |
| 带扩展名的文件或 `/ui/assets/` 下的文件不存在 | `404` |
| `/ui/` 以外的未知路径 | JSON 格式的 `404` |
| `..` 和指向目录外的链接 | `404` |

网页的文件不需要令牌，但 `Host` 检查照样进行，只响应 `GET` 和 `HEAD`。

构建出的资源（`/ui/assets/`，文件名随内容变化）长期缓存。`index.html` 等文件带 `Cache-Control: no-cache`，所以新版本立刻生效。所有文件带 `X-Content-Type-Options: nosniff`，网页还带 `Referrer-Policy: no-referrer`、`X-Frame-Options: DENY` 和下面的 `Content-Security-Policy`（[#818](https://github.com/334456777/WeFlow/issues/818)）。

网页持有命令 API 的令牌，页面中一旦执行了别人的脚本，就等于能运行任意 `weflow` 命令，所以内容安全策略只放行网页自己的脚本：

| 指令 | 取值 | 原因 |
|---|---|---|
| `default-src` | `'self'` | 其余资源只从本服务取得 |
| `script-src` | `'self'` 和 `index.html` 中内联脚本的 `sha256` 哈希 | 内联脚本是首次绘制前设定颜色主题的那一段；哈希由服务端在发送 `index.html` 时按文件内容计算，任何版本的网页都适用 |
| `style-src` | `'self' 'unsafe-inline'` | 渲染器会写 `style` 属性；图片可以来自任何站点，样式能带出的信息不超过图片 |
| `img-src` | `'self' data: blob: http: https:` | 头像、表情、链接封面直接从微信的服务器加载，其中不少是 `http:` 地址 |
| `media-src` | `'self' data: blob:` | 语音和视频经由 `/api/` |
| `connect-src` | `'self'` | 网页只与本服务通信 |
| `object-src`、`base-uri` | `'none'` | |
| `form-action` | `'self'` | |
| `frame-ancestors` | `'none'` | 其他站点不能把网页嵌入框架 |

`bun run dev` 的网页由 Vite 提供，不带这些响应头。

## 网页的版本

网页和 `weflow` 分开发布（[#148](https://github.com/334456777/WeFlow/issues/148)），作为 OCI artifact 发布在 `ghcr.io/334456777/weflow-web:<版本>`，由 `weflow` 自己下载，不需要 Docker、ORAS、Bun 或 Node.js。没有网页时 CLI 和 API 照常使用。发布流程见[发布与 CI](https://github.com/334456777/WeFlow/wiki/发布与-CI#发布-webui)。

| 命令 | 作用 |
|---|---|
| `web info` | `serve` 显示的版本、选定的版本、默认版本、本机已有的版本，以及选定的版本不适用时的原因 |
| `web list [--remote]` | 本机已有的版本；`--remote` 列出已发布的版本及其是否适用 |
| `web install <版本>` | 下载并校验 |
| `web use <版本>` | 选定 `serve` 显示的版本 |
| `web update` | 下载并选定适用的最新版本，正式版优先于预发布版 |
| `web prune` | 删除既没有选定、也不是默认版本的版本；正在显示的版本保留 |

**适用条件。** 版本需要的 API 正是这个 `weflow` 提供的（`/health` 的 `apiVersion`），并且它要求的最低 `weflow` 版本不高于这个 `weflow`，开发构建的 `git describe` 版本按它所在的 tag 计算。manifest 中写有这两项，缺少其中任何一项的版本视为不适用（`web list --remote` 和 `web update` 判断一致），不适用的版本在下载前就被拒绝；下载后、每次安装、选定或显示时都会再次检查。

**切换。** 网页跟随选定的版本时，通过服务端自己的 API 执行的 `web use` 或 `web update` 立即生效，不需要重启，刷新网页即显示新版本。在终端中执行时，下次启动 `serve` 才生效。

**校验（[`webui.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/webui.rs)）。**

- 下载内容必须与 manifest 给出的大小和 SHA-256 一致。
- 在限制下解压到单独的目录：压缩包最大 64 MB，解压后最多 256 MB、10,000 个文件，不允许指向目录外的路径和链接。
- 检查 `index.html`、元数据和版本之后，用一次重命名放到正式位置。
- 下载失败、损坏或中断时，已有的版本保持不变；同时下载同一版本时只保留一份。
- 下载先解到 `<home>/cache/web/.download-<版本>-<pid>-<随机数>/`。进程被中断时这个目录会留下，下次安装同一版本时，取得该版本的安装锁后删除同版本中进程已不存在的 `.download-*` 目录；判断不了进程是否存在时保留。其他版本留下的目录用 `cache clear --web` 清理（[#904](https://github.com/334456777/WeFlow/issues/904)）。

**存放。** 版本保存在 `<home>/cache/web/<版本>/`，选定的版本记在 `<home>/cache/web/current`。正在运行的 `serve` 对显示的版本持有 `.lock-<版本>` 的共享锁，`web prune` 和 `cache clear --web` 删除前检查这个锁，服务无论以什么方式结束，锁都会释放。

访问仓库的方式遵循 OCI Distribution API，`WEFLOW_WEB_REGISTRY` 可以指定其他仓库。
