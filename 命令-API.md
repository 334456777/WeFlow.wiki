`weflow serve` 把每条命令都提供为 HTTP 接口：路径就是命令路径，参数就是命令的选项，响应就是命令在终端上的输出。例如 `GET /config/list` 返回 `weflow --json config list` 的输出。

本页是接口的使用说明，内部实现和性能见[服务端实现](https://github.com/334456777/WeFlow/wiki/服务端实现)，网页见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI)。

## 启动

```sh
weflow serve                       # 地址 http://127.0.0.1:18108
weflow serve --port 8080 --host 127.0.0.1
weflow serve --ui-dir web/dist     # 同时提供网页，地址 http://127.0.0.1:18108/ui/
```

| 选项 | 含义 |
|---|---|
| `--host`、`--port` | 监听地址，默认 `127.0.0.1:18108`；`--host` 可以是 IPv4、IPv6（带不带方括号均可）或主机名，主机名取解析出的第一个地址 |
| `--api-token` | 访问令牌，也可用 `WEFLOW_HTTP_TOKEN` 或配置中的 `http_api_token` |
| `--insight` | 同时运行 AI 见解引擎 |
| `--max-tasks` | 同时运行的 `POST` 任务数，默认 1 |
| `--max-reads` | 同时运行的其他命令数，默认为 CPU 核数 |
| `--max-media` | `/api/` 媒体路由（图片、语音、视频和朋友圈的媒体）同时处理的请求数，默认为 CPU 核数 |
| `--log-requests` | 每个请求在 stderr 输出一行 |
| `--ui-dir` | 本次运行从这个目录提供网页 |
| `--no-browser` | 启动时不打开浏览器 |
| `--web-version` | 本次运行显示这个网页版本 |
| `--api-only` | 只提供 API |

这些选项也可以保存在配置文件中，见[缓存与配置](https://github.com/334456777/WeFlow/wiki/缓存与配置#serve-的保存设置)。原图自动下载没有命令行选项：Windows x64 上默认开启，配置 `serve_image_auto_download` 为 `false` 时关闭。

启动提示是 stderr 上的事件，带 `--json` 时为一行 JSON（`server_started`），字段见[命令参考](https://github.com/334456777/WeFlow/wiki/命令参考#stderr-上的事件)。

默认端口低于 49152，不在 Windows 的动态端口范围内：Hyper-V、WSL 2、Docker 会在这个范围成段保留端口，被保留的端口无法绑定（[#188](https://github.com/334456777/WeFlow/issues/188)）。

绑定回环以外的地址时会给出警告：持有令牌的人可以在这台机器上运行任何 `weflow` 命令，使用服务端的文件系统和配置。

## 鉴权

除 `GET /health`、`GET /health/events`、`/ui/` 下的网页文件，以及有网页时 `GET /` 跳转到 `/ui/` 外，所有请求都需要令牌，放在 `Authorization: Bearer <令牌>` 头中，或作为 `access_token` 查询参数。

没有配置令牌时，`serve` 每次启动生成一个，显示在启动提示中（带 `--json` 时为 `generatedToken`）。设置 `http_api_token` 或传入 `--api-token` 可以固定令牌。

令牌按 `--api-token`、`WEFLOW_HTTP_TOKEN`、`http_api_token` 的顺序取用，首尾空白不计。去掉空白后为空的值视为没有给出，继续取下一个来源，都没有时生成一个。因此 compose 文件里声明了但没有赋值的 `WEFLOW_HTTP_TOKEN` 不会让服务以空令牌运行。服务端令牌为空时拒绝所有请求，值为空的 `access_token` 不能通过鉴权（[#808](https://github.com/334456777/WeFlow/issues/808)）。

监听回环地址时（默认如此），服务端还检查每个请求的 `Host` 头，`/health` 也不例外：只响应 `localhost` 和回环地址，端口不限，其他名称返回 `403`，错误码为 `invalid_host`，以防止网页把自己的域名解析到 `127.0.0.1` 后访问 API（DNS rebinding）。用 `--host` 监听其他地址时不做这项检查。

跨源请求只放行本机的网页：`Origin` 的主机名是 `localhost`、`127.0.0.1` 或 `[::1]` 时（端口不限），响应才带 `Access-Control-Allow-Origin` 等头，并暴露 `X-WeFlow-Exit-Code`、`X-WeFlow-Error-Code`、`Location`、`Retry-After`、`Server-Timing`。预检请求 `OPTIONS` 不需要令牌，返回 `204`。其他来源的网页无法读取响应，命令行工具和脚本不受影响。

## 请求

### 路径与方法

路径就是命令路径：`weflow chat date-counts` 是 `/chat/date-counts`，`weflow report annual years` 是 `/report/annual/years`。不是命令的路径返回 `404`，`/serve` 也一样。

方法表示命令有哪类副作用：

| 方法 | 命令 |
|---|---|
| `GET` | 读取（可能写入可重建的缓存）：`config path/list/get`、`db *`、`chat sessions/messages/search/…`、`analytics *`、`group list/members/…`、`sns timeline/…`、`biz *`、`cache list` 等 |
| `POST` | 执行任务或写文件：`export *`、`report * generate`、`key *`、`backup create/restore`、`chat voice-data/image-data/video-data/…`、`sns export/media/…`、`image decrypt`、`insight test/trigger/scan` 等 |
| `PUT` | 修改设置：`config set`、`lang`、`web use`、`insight mark-read`，以及带 `set` 的 `analytics excluded` 和 `chat group-hint` |
| `DELETE` | 删除：`config unset/clear/remove-profile`、`cache clear/clear-account`、`web prune`、`insight clear` |

完整的表是 [`serve_api/rules.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-cli/src/serve_api/rules.rs) 中的 `METHODS`，有测试保证它与命令树一致。

用其他方法请求返回 `405`，并带 `Allow` 头。

`analytics excluded` 和 `chat group-hint` 的方法由参数决定：不带 `set` 时 `GET`，带 `set` 时 `PUT`。

### 参数

参数名就是长选项名，位置参数使用其名称的 kebab-case 形式（`session-id`），`-` 也可以写成 `_`。

| 项目 | 规则 |
|---|---|
| `GET` | 查询参数 |
| 其他方法 | 查询参数和/或 JSON 对象请求体，请求体中的键替换同名的查询参数 |
| 多个值 | 重复同一个键，或使用 JSON 数组；只接受一个值的参数给了多个值时，在执行前返回 `400` |
| 开关 | `true` / `false`，也接受 `1` / `0`、`yes` / `no`，不区分大小写；值为空表示 `true` |
| 接收 JSON 的单值参数 | 按 JSON 文本传入 |

服务端把参数还原成命令行，由命令像在终端里一样检查：缺少参数或格式错误时返回 `400`，内容是命令自己的 `invalid_arguments` 错误。命令没有的参数名在执行前就返回 `400`。请求体最大 1 MiB，超出时返回 `413`，错误码为 `invalid_arguments`。

```sh
curl -H "Authorization: Bearer $TOKEN" "http://127.0.0.1:18108/chat/messages?session-id=wxid_xxx&limit=20"
curl -X PUT -H "Authorization: Bearer $TOKEN" -d '{"key":"no_progress","value":"true"}' http://127.0.0.1:18108/config/set
```

所有回复使用服务端的语言，即启动 `weflow serve` 时的语言，与请求的 `Accept-Language` 无关（[#433](https://github.com/334456777/WeFlow/issues/433)）。修改 `weflow lang` 后要重启服务端才生效。

## 响应

命令的响应是 JSON，带 `X-WeFlow-Exit-Code` 头（命令的退出码），失败时还带 `X-WeFlow-Error-Code`。例外是 `?return=file`（`multipart/form-data`）、`/api/` 的媒体路由和 `GET /jobs/<id>/file`（文件本身），以及事件流（`/jobs/events`、`/jobs/<id>/events`、`/health/events`、`/api/push/messages`，SSE）。

| 请求 | 是否执行命令 | 响应体 |
|---|---|---|
| 不带 `std` | 执行，加 `--json` | 原样的 `--json` 文档 |
| `?std=out` | 执行，不加 `--json` | `{"exitCode": 0, "stdout": "<终端显示的文本>"}` |
| `?std=err` | 执行，不加 `--json` | `{"exitCode": 0, "stderr": "<警告、进度等>"}` |
| `?std=in` | 不执行 | `{"argv": ["weflow", "--json", …], "stdin": null}` |
| `?return=file` | 执行，加 `--json` | 结果加上命令写出的文件，不能与 `std` 同时使用 |

### 状态码

先按错误码，再按退出码。

| 错误码 | 退出码 | HTTP |
|---|---|---|
| （成功） | 0 | `200`，以作业方式启动时为 `202` |
| `invalid_arguments` | 2 | `400` |
| `config_error` | 3 | `409`，尚未配置账号、密钥或数据库路径 |
| `native_error` | 4 | `500` |
| `runtime_error` | 1 | `500`；`details.failureKind` 为 `not_found` 时 `404` |
| `user_interrupt` | 130 | `499` |

`std=out` 和 `std=err` 没有错误码，只按退出码决定。

`failureKind` 为 `not_found` 的失败表示要找的东西不存在，命令行上仍以 `runtime_error`、退出码 1 结束（[#822](https://github.com/334456777/WeFlow/issues/822)）：

- 消息不存在：`chat image-info`、`chat image-data`、`chat video-data`、`chat voice-data` 等按会话和消息 ID 查找的命令；`chat voice-data` 没有给出 `create-time`、也没有找到这条语音消息时同样如此；找到的消息不是语音时是 `400`（`chat image-data`、`image-info` 指向不是图片的消息同理）。
- 语音数据不在本机：`voice data not found (play the voice message in WeChat once first)`。
- 见解记录不存在：`insight get`、`insight mark-read`。`insight get` 的 `id` 为空时是 `invalid_arguments`。
- `backup inspect` 的文件不存在；文件存在但不是备份时仍是 `500`。
- 本机没有图片文件，见[媒体](https://github.com/334456777/WeFlow/wiki/命令-API#媒体)。

参数中含 NUL 字节时，服务端在启动子进程之前以 `400` `invalid_arguments` 拒绝，因为命令行无法携带这个字节。

计数和时间的参数（`limit`、`offset`、`cursor`、`since`、`start`、`end`）为负数、`chat resources` 和 `chat media-stream` 的 `type` 不是列出的取值、`chat message` 的 `server-id` 不是十进制数字、`group member-messages` 的 `limit` 不在 1 到 100 之内时，同样以 `400` `invalid_arguments` 拒绝。

服务端自己的错误使用相同的格式：`unauthorized`（`401`）、`invalid_host`（`403`）、`not_found`（`404`）、`method_not_allowed`（`405`）、`invalid_arguments`（`400`，请求体过大时为 `413`）、`busy`（`429`）。它们的 `message` 与命令的报错一样使用服务端的语言（[#1090](https://github.com/334456777/WeFlow/issues/1090)）。

### 体积

请求的 `Accept-Encoding` 接受时，响应用 gzip 或 br 压缩。图片、语音、视频、`?return=file` 的文件、部分内容（`206`）和事件流原样发送。

`fields=<键>,<键>`（也可以重复这个参数）让成功的 `--json` 文档中每一行只保留这些键：

- `data` 是列表时，处理其中的每个对象。
- `data` 是对象时，处理其中每个列表里的对象。
- 失败的文档原样返回。

`fields` 由服务端处理，不是命令的参数，所以两种路由都可以使用，但不能与 `std`、`return=file`、`Prefer: respond-async` 或媒体路由同时使用。

下表是 [#183](https://github.com/334456777/WeFlow/pull/183) 中的测量结果，用于比较几种方式的取舍。

| 响应（大账号，`/api/`） | 原样 | br | `fields` | `fields` 加 br |
|---|---:|---:|---:|---:|
| `chat messages`，50 条消息 | 126 KB，3.5 ms | 18 KB，5.1 ms | 87 KB | 15 KB，4.9 ms |
| `chat contacts`，全部 | 538 KB，6.1 ms | 119 KB，10.7 ms | 154 KB | 71 KB，7.4 ms |

表中的 `fields` 是测量时聊天窗口和联系人列表所取的键。网页读消息时带 `parsed=true`，用 `fields` 只取显示需要的键，列表见 [`messages.ts`](https://github.com/334456777/WeFlow/blob/main/web/src/api/messages.ts) 的 `MESSAGE_KEYS`；联系人带 `parsed=true` 读取，不带 `fields`。`chat contacts` 不分页，由网页自己搜索和排序。

## 返回文件

写出单个文件的命令可以在响应中直接带回这个文件：加上 `?return=file`。

| 命令 | 文件 |
|---|---|
| `chat voice-data` | WAV 文件 |
| `chat image-data` | 图片 |
| `chat video-data` | 视频，带 `thumb` 时为缩略图或封面 |
| `export sessions`、`contacts`、`footprint`、`messages` | 导出的文件；`--media` 只返回消息文件，`--zip` 返回 zip。`export messages` 给了多种格式而不加 `--zip` 时写出的是文件夹，在执行前返回 `400`，以作业方式启动时同样在创建作业时拒绝 |
| `group export-member-messages`、`export-members` | `.csv` / `.xlsx` |
| `sns media`、`sns download-image` | 图片或视频 |
| `backup create` | 备份压缩包 |

其他命令返回 `400`：它们输出目录或多个文件，或者根本不写文件。

- 可以不传 `out`，命令要求必填时也一样。服务端写到缓存目录下的 `serve-files/<服务 id>/<请求 id>/`，并自行命名文件。
- 成功时返回 `200`，`Content-Type: multipart/form-data`，分两部分：`result` 是 JSON，`file` 是文件内容。文件名写在 `filename` 和 `filename*`（RFC 5987）中，文件边读边发。浏览器用 `await (await fetch(url, init)).formData()` 取得两部分。
- 失败时不带文件，返回普通的 JSON 错误。
- 服务端为请求建的文件夹，在文件发送完毕或客户端断开后删除；命令失败时立即删除。异步作业的文件留到作业被忘记、或被挤出最近 100 个已结束的作业时，见[异步作业](https://github.com/334456777/WeFlow/wiki/命令-API#异步作业)。指定了 `out` 的文件不删除。
- 每个运行中的 `serve` 在 `serve-files/` 下有自己的文件夹 `<服务 id>/`，并独占锁住旁边的 `<服务 id>.lock`，锁随进程结束而释放（[#815](https://github.com/334456777/WeFlow/issues/815)）。`serve` 启动时和 `cache clear --api` 只删除没有被锁住的文件夹，因此同一个 `WEFLOW_HOME` 上的另一个 `serve` 不会删掉正在使用的文件。`serve` 正常退出时删除自己的文件夹；被强行结束时留下的，由下一次启动的 `serve` 删除。

```sh
curl -X POST -H "Authorization: Bearer $TOKEN" -o reply.bin "http://127.0.0.1:18108/export/sessions?return=file"
```

## 异步作业

耗时长的命令不必一直占着一个请求。带上 `Prefer: respond-async`，命令作为作业在后台运行，响应为 `202 Accepted`，带 `Location: /jobs/<id>`。

| 请求 | 响应 |
|---|---|
| `GET /jobs` | 全部作业，从旧到新，不含结果 |
| `GET /jobs/events` | 所有作业的进度和结束，SSE 事件流，一直保持到客户端断开或服务停止，见[所有作业的事件流](https://github.com/334456777/WeFlow/wiki/命令-API#所有作业的事件流) |
| `GET /jobs/<id>` | 作业及其 `result` |
| `GET /jobs/<id>/events` | SSE 事件流，直到作业结束 |
| `DELETE /jobs/<id>` | 排队或运行中的作业被取消；已结束的作业从列表中删除 |
| `GET /jobs/<id>/file` | 以 `?return=file` 启动的作业写出的文件，带 `Content-Disposition: attachment`，网页上的链接点开即可保存 |

作业的字段：

| 字段 | 含义 |
|---|---|
| `id`、`command` | 标识和实际运行的命令行（总是带 `--json --progress`） |
| `status` | `queued`、`running`、`succeeded`、`failed`、`cancelled` |
| `createdAt`、`startedAt`、`finishedAt` | Unix 毫秒 |
| `exitCode`、`httpStatus` | 退出码和直接请求时会返回的状态码，取消的作业为 `499` |
| `progress` | 最后一个进度事件 |
| `file` | 写出的文件 `{"name", "size"}`，否则为 `null` |
| `result` | `--json` 文档，与直接请求的响应相同 |

事件流依次发送，每个事件都带 `id`：

| 事件 | 内容 |
|---|---|
| `status` | 作业开始运行：`{"type": "status", "status": "running"}` |
| `progress` | `{"type": "progress", "stage", "message", "current", "total", "percent"}`；同时写出多种格式的导出还带 `formats`，即 `[{"name", "done"}]`，表示各格式是否已写完 |
| 命令自己的事件 | 命令在 stderr 上发出的其他 JSON 事件，事件名是它的 `type`，例如 `key db` 的 `key_phase`，列表见[命令参考](https://github.com/334456777/WeFlow/wiki/命令参考#stderr-上的事件)；没有 `type` 的 JSON 行名为 `message` |
| `stderr` | stderr 上不是 JSON 的文本行：`{"type": "stderr", "text"}` |
| `result` | 结束后的作业及其 `result`，之后事件流结束 |

作业运行期间没有事件时，按与 `/health/events` 相同的间隔发送 `event: heartbeat`（数据为 `{}`，不带 `id`，不影响 `Last-Event-ID`）。

晚订阅或重连的客户端会收到已保存的事件，每个作业最多 1000 个；带 `Last-Event-ID` 时只收到其后的事件。作业只保存在内存中，已结束的作业保留最近 100 个。

`?std=out` 和 `?std=err` 不能作为作业。

```sh
curl -i -X POST -H "Authorization: Bearer $TOKEN" -H "Prefer: respond-async" \
  -d '{"session-id":"wxid_xxx","out":"chat.html","format":"html"}' http://127.0.0.1:18108/export/messages
curl -N -H "Authorization: Bearer $TOKEN" http://127.0.0.1:18108/jobs/<id>/events
```

### 所有作业的事件流

`GET /jobs/events` 用一条事件流跟踪所有作业（[#1351](https://github.com/334456777/WeFlow/issues/1351)）：同时运行几个作业（`--max-tasks` 大于 1）时，客户端不必为每个作业各开一条连接。

| 事件 | 内容 |
|---|---|
| `progress` | `{"id", "progress"}`：作业的 ID 和它最新的进度，进度与 `/jobs/<id>/events` 的 `progress` 事件相同；还没有进度时为 `null` |
| `finished` | 结束了的作业，与 `GET /jobs` 列出的相同，不含 `result`；排队时被取消的作业也发送 |

- 连上时先为每个运行中的作业发送一个 `progress`，带它此刻的进度；之后发送每个作业的每个新进度和每个作业的结束。作业开始运行时不单独发送事件，客户端从它的第一个进度或 `GET /jobs` 得知。
- 事件不带 `id`，不支持 `Last-Event-ID`：重连后重新收到运行中作业此刻的进度，断开期间结束的作业从 `GET /jobs` 读到。
- 客户端读得太慢、错过的变化超过 256 个时，服务端按各个作业此刻的样子补上：运行中的作业发送最新的进度，客户端知道在运行、其间已经结束的作业发送 `finished`。
- 没有事件时同样发送 `heartbeat`；服务停止时以 `bye` 结束，见[保持连接](https://github.com/334456777/WeFlow/wiki/命令-API#保持连接)。

```sh
curl -N -H "Authorization: Bearer $TOKEN" http://127.0.0.1:18108/jobs/events
```

## 进程内路由

`GET /api/<命令路径>` 在服务进程内执行读命令，数据库在请求之间保持打开。参数、响应、状态码和响应头都与不带 `/api/` 的路径相同，但不启动子进程，因此更快。

支持的命令：

- `chat`：`sessions`、`messages`、`message`、`contact`、`contacts`、`counts`、`search`、`dates`、`date-counts`、`detail`（带 `fast=true`）、`resources`、`image-info`、`statuses`、`tab-counts`
- `group`：`list`、`members`、`ranking`、`hours`、`media`、`member`、`member-messages`
- `sns`：`timeline`（不带 `with-media`）、`users`、`stats`、`post-counts`
- `analytics`：`overall`、`rankings`、`time`、`excluded`（不带 `set`）、`exclude-candidates`
- `biz`：`accounts`、`messages`、`pay-records`
- 其他：`insight footprint`、`insight get`、`report annual years`、`cache list`、`config get`、`config profiles`、`db detect`、`db test`、`db wxid`

不支持 `?std`、`?return=file` 和 `Prefer: respond-async`，返回 `400`；其他命令返回 `404`。不带 `fast=true` 的 `chat detail`、带 `with-media=true` 的 `sns timeline`、带 `set` 的 `analytics excluded` 按子进程路由执行。

### 读取消息

优先使用游标分页，`offset` 随深度变慢。原理见[消息存储与读取](https://github.com/334456777/WeFlow/wiki/消息存储与读取#分页方式)。

| 参数 | 含义 |
|---|---|
| `before=<_cursor>` | 这条消息之前的页（更早的消息） |
| `after=<_cursor>` | 这条消息之后的页（更新的消息） |
| `since=<Unix 秒>` | 从这个时间在聊天顺序中的位置开始最早的若干条，仍按最新在前排列 |
| `parsed=true` | 每条消息解析成类型、文字、引用、媒体、链接、文件等字段，见下文 |

`parsed=true` 时每条消息包含 `localType`、`parsedContent`、引用（`quotedContent`、`quotedSender`，图片、语音、视频、表情和位置回复某条消息时也有，与导出的被引用内容相同，[#1263](https://github.com/334456777/WeFlow/issues/1263)）、媒体标识（`imageMd5`、`videoMd5`、`voiceDurationSeconds`、`emojiCdnUrl`）、语音在微信里「转文字」转出的文字（`voiceTranscript`，只有在微信里转过文字的语音才有，见 [packed_info_data](https://github.com/334456777/WeFlow/wiki/消息存储与读取#packed_info_data)）以及链接、文件、名片、位置、视频号、聊天记录等信息，app 消息的种类在 `appMsgKind`，与导出的种类相同，取值见[消息类型的判定](https://github.com/334456777/WeFlow/wiki/消息导出#消息类型的判定)（文字、图片、语音、视频、表情、位置、名片、通话和系统消息不是 app 消息，在这里和 `chat resources`、`chat message` 中都没有这个字段，[#1074](https://github.com/334456777/WeFlow/issues/1074)）。`isSystem` 为 `true` 表示内容说明它是系统消息（包括拍一拍）而类型不是；类型是系统消息的看 `localType`，不带这一项（[#1647](https://github.com/334456777/WeFlow/issues/1647)）：

- `serverId` 是十进制字符串，因为微信的 ID 可能超过 2^53。
- `messageKey` 在任何机器上都相同，只写数据库的名字（`message_0`），不写路径（[#443](https://github.com/334456777/WeFlow/issues/443)）。
- `fields` 可以去掉 `rawContent`，即解析前的 XML。
- `parsedContent` 是聊天窗口显示的文字：群消息开头的 `<发送者>:` 一行已去掉，文本消息按微信保存的原样显示、不解码实体（微信不转义文本，`&lt;` 就是打出的字，[#1208](https://github.com/334456777/WeFlow/issues/1208)），系统消息取其中可读的提示（如撤回提示），规则与导出相同，只是写成一行：引用只写回复本身，聊天记录和笔记只写标题，见[消息解码](https://github.com/334456777/WeFlow/wiki/消息导出#消息解码)。

`chat message` 带 `parsed=true` 时只返回这条消息，结构与 `chat messages --parsed` 相同，并带上 `_cursor`。媒体列表可以用 `local-id` 和 `create-time` 找到消息，再用游标翻到它前后的消息。

### 通讯录

`chat contacts` 带 `parsed=true` 时返回分好类的通讯录：只含好友、群聊、公众号和曾经的好友，不含账号自己（微信把自己那一行存成与好友相同的 `local_type` 1），每一项有 `type`（`friend`、`group`、`official`、`former_friend`）、`displayName`、`remark`、`nickname`、`alias`、`labels`、`region`、`detailDescription`（签名）、`avatarUrl`，最近聊过的排在前面。

`export contacts` 也接受 `parsed=true`，再加 `kind`（可重复）可以只导出这几类。

### 搜索

`chat search` 的结果带所在消息的 `_cursor` 和 `_session_id`，把游标传给 `before` / `after` 就能读取前后的消息。带 `parsed=true` 时按 `chat messages` 的方式解析。

### 媒体

`GET /api/chat/image-data`、`voice-data` 和 `video-data` 直接返回文件本身，便于用 `<img>`、`<audio>`、`<video>` 显示。参数放在查询字符串中：`session-id`、`local-id`、`create-time`，语音另有 `server-id`、`sender`。不接受 `out`，只允许 `GET`。

```html
<img src="http://127.0.0.1:18108/api/chat/image-data?session-id=wxid_xxx&local-id=123&create-time=1700000000&access_token=TOKEN">
```

图片用 `variant` 选择版本：

| 参数 | 含义 |
|---|---|
| `variant=best` | 默认，本机现有最好的版本 |
| `variant=thumb` | 微信保存的缩略图，只有几 KB；没有时返回原图 |
| `variant=normal` | 点开时的图片，没有时取现有最好的 |
| `variant=hd` | 原图，微信没下载时返回 `404` |

视频带 `thumb=true` 时返回缩略图，没有时返回封面。

本机一个文件都没有的图片，不论选哪个版本都返回 `404`，`failureKind` 为 `not_found`。`GET /api/chat/image-info` 给出本机有哪几个版本（`thumb`、`normal`、`hd`）和消息中记录的大小（`normalBytes`、`hdBytes`）。

响应的缓存与范围请求：

- 响应带 `ETag`（视频由文件大小和修改时间得出）和 `Cache-Control: private, max-age=3600`。带 `If-None-Match` 且内容没变时返回 `304`。
- 支持 `Range: bytes=…`，返回 `206` 并带 `Content-Range`，起点超出文件末尾时返回 `416`。请求多个区间，或 `If-Range` 指向文件的另一个版本时，返回整个文件。
- 视频不解码，边读边发，内存占用与视频长度无关。微信尚未下载的视频返回 `404`，需要先在微信中打开它。

媒体路由有自己的上限 `--max-media`，不计入 `--max-reads` 和 `--max-tasks`，因此同一屏的图片请求不会阻塞消息的读取。

### 朋友圈媒体

`GET /api/sns/media` 的参数与 `sns media` 相同：`sns timeline` 中某个媒体的 `url` 和 `key`。第一次请求时服务端下载并解密，之后从缓存读取。视频支持 `Range`。

只接受微信媒体服务器的 `https` 地址，其他地址返回 `400`。第一次请求要等微信服务器返回，等待期间占用一个媒体名额。

### 消息推送

`GET /api/push/messages` 以 SSE 推送新消息和撤回：

```js
const events = new EventSource("http://127.0.0.1:18108/api/push/messages?access_token=TOKEN");
events.addEventListener("message.new", (e) => console.log(JSON.parse(e.data)));
```

| 事件 | 内容 |
|---|---|
| `hello` | 数据就是 `/health` 的响应 |
| `ready` | 开始推送 |
| `message.new` | 新消息，字段包括 `sessionId`、`sessionType`、`rawid`、`sourceName`、`groupName`、`content`、`timestamp` 等 |
| `message.revoke` | 撤回；撤回提示里没有被撤回消息的 ID 时不带 `rawid`，见[识别撤回](https://github.com/334456777/WeFlow/wiki/消息推送#识别撤回) |
| `heartbeat` | 每 15 秒一次 |

重连时带 `Last-Event-ID` 或 `?last-event-id=`，收到该 id 之后的事件。两者都不带时，收到所有保留的事件。只允许 `GET`，这个连接不计入 `--max-reads`。保留范围和实现见[消息推送](https://github.com/334456777/WeFlow/wiki/消息推送#事件编号与重放)。

## OpenAPI 描述

`GET /openapi.json`（需要令牌）返回 OpenAPI 3.1 描述。它由正在运行的 `weflow` 的命令树和方法表生成，所以总是与之一致。摘要和参数说明来自命令的帮助文字，使用服务端的语言；响应中 `data` 和 `Row` 的说明同样使用服务端的语言。`components/schemas` 下类型的说明来自契约类型的文档注释，是中文。

```sh
curl -H "Authorization: Bearer $TOKEN" -o openapi.json http://127.0.0.1:18108/openapi.json
```

- 每条命令的每个方法是一个操作，`x-weflow-command` 写明对应的命令。`operationId` 是用 `_` 连接的命令路径（`chat_sessions`）；方法由参数决定的命令，每个方法各有一个操作（`analytics_excluded_get`、`analytics_excluded_put`）。
- `GET` 和 `DELETE` 把参数列为查询参数，其他方法列为 JSON 请求体，两种写法对所有方法都有效。
- 响应描述外层格式、作业和 `?return=file`。能成功的命令都描述了 `data` 的结构，`chat contact` 和 `config get` 除外。类型放在 `components/schemas` 下，如 `Session`、`ParsedMessage`、`MessageRow`、`SearchHit`、`Contact`、`ResourcePage`、`SessionDetail`。
- 时间除非字段另有说明都是 Unix 秒，可能超过 2^53 的 ID 用字符串，没有内容的可选字段省略，可为空的字段为 `null`。微信自己的表的原始行是 `Row`。
- `/health`、`/health/events`、`/openapi.json`、`/jobs` 和 `/api/push/messages` 归在 `server` 标签下，进程内读取有各自的操作，如 `api_chat_sessions`。

## 版本

客户端可以通过两个版本号判断自己连的是什么：

| 字段 | 位置 | 含义 |
|---|---|---|
| `version` | `/health`、`info.version` | `weflow` 的版本 |
| `apiVersion` | `/health`、`info.x-weflow-api-version` | API 规则的版本，涵盖路由、方法、参数、响应和作业 |

当前的 `apiVersion` 为 `4`。只有会让现有客户端出错的改动才提升它，新增命令或选项不提升。

提升到 4 的改动：

- 回答的 `data` 中去掉恒定不变的字段：见解、语音、媒体文件、朋友圈和导出的回答里的 `success`，`insight get` 和 `insight mark-read` 的 `error`，`image decrypt`、`resolve-cache` 的 `hasUpdate`，`db test` 的 `connected`，`key image` 的 `aesVerified`，足迹 `diagnostics` 的 `fallback_used`，群成员统计的 `sentMessages` 和 `receivedMessages`。`insight mark-read` 回答标为已读的记录 `id`，`insight get` 的 `record` 总是存在，`image resolve-batch` 的每一行以有无 `localPath` 区分成败（[#1020](https://github.com/334456777/WeFlow/issues/1020)）。
- 去掉总是同一个值或总等于另一个字段的字段：`key db` 的 `method`，`key image` 的 `xor_verified`（用 `verified`），`cache clear-account` 的 `profileReset`，`insight scan` 的 `generated`（即 `records` 的条数），`export media` 的 `note`，足迹 `diagnostics` 的 `truncated`、`private_truncated`、`mention_truncated`，足迹私聊的 `anchor_create_time`（即 `latest_ts`），私聊分段的 `latest_ts`、`anchor_create_time`（即 `end_ts`、`start_ts`）（[#1315](https://github.com/334456777/WeFlow/issues/1315)）。
- `config list` 的回答不再有顶层的 `extra`：配置文件里手写的顶层 `extra` 与其他不认识的顶层键一样在读取时丢掉，`config get` 不到那里找键（[#1315](https://github.com/334456777/WeFlow/issues/1315)）。
- 去掉只读数据库层总是拒绝的 `chat update-message`、`chat delete-message`、`chat mark-read`、`chat anti-revoke`（包括 `sessions`）、`sns block-delete` 和 `sns delete`，`/openapi.json` 不再有 `x-weflow-refused` 标记，错误码 `unsupported`（HTTP `501`）随之去掉（[#1022](https://github.com/334456777/WeFlow/issues/1022)、[#1024](https://github.com/334456777/WeFlow/issues/1024)）。
- `insight footprint-summary` 的 JSON 一律用 snake_case：`range_label`、`private_segments`、`mention_groups`，每一项的 `display_name`（[#1030](https://github.com/334456777/WeFlow/issues/1030)）。
- 配置键一律是蛇形写法：去掉 `dbPath`、`myWxid` 等桌面版的驼峰写法，AI 见解、足迹、消息推送、原图自动下载和统计的键使用蛇形名称（如 `ai_insight_allow_context`、`auto_download_whitelist`），见[设置值的规则](https://github.com/334456777/WeFlow/wiki/缓存与配置#设置值的规则)（[#1021](https://github.com/334456777/WeFlow/issues/1021)）。
- `config set current_profile` 对新档案名返回 `400`：空名称，含 `.`、`/`、`\` 或控制字符，或是键名、`profiles`、`serve`、`config_path`；`no_progress` 的值不是布尔写法时同样返回 `400`，见[配置档案](https://github.com/334456777/WeFlow/wiki/缓存与配置#配置档案)（[#1042](https://github.com/334456777/WeFlow/issues/1042)、[#1043](https://github.com/334456777/WeFlow/issues/1043)）。
- `report annual generate`、`report dual generate` 的 `year` 只接受 0（所有年份）或 1970–2100，其余返回 `400`（[#1045](https://github.com/334456777/WeFlow/issues/1045)）。
- `config set ai_model_api_max_tokens` 只接受 1 到 2000000，更大的值返回 `400`（[#1265](https://github.com/334456777/WeFlow/issues/1265)）。
- `insight clear` 删除前要确认：有符合条件的记录时，不带 `yes` 返回 `400`；`dry-run` 只回答将要删除的条数（`InsightClearPlan`），不删除（[#1243](https://github.com/334456777/WeFlow/issues/1243)）。
- 参数范围变严：`limit`、`offset`、`cursor`、`since`、`start`、`end`、`chat group-hint` 的 `set` 为负数时返回 `400`；`chat resources`、`chat media-stream` 的 `type` 不是列出的取值时返回 `400`；`chat message` 的 `server-id` 不是十进制数字、`chat image-data`、`image-info` 指向不是图片的消息、`chat voice-data` 查到的消息不是语音时返回 `400`；`group member-messages` 的 `limit` 不在 1 到 100 之内时返回 `400`（[#1067](https://github.com/334456777/WeFlow/issues/1067)）；`image decrypt`、`image resolve-cache` 既没有 `md5` 也没有 `dat-name`（或两者都为空）时返回 `400`（[#1076](https://github.com/334456777/WeFlow/issues/1076)）；`group ranking`、`analytics rankings` 的 `limit=0` 返回全部（[#1047](https://github.com/334456777/WeFlow/issues/1047)）。
- `chat messages` 的 `appMsgKind` 与导出给同一条消息的种类相同，带 `<refermsg>` 的链接是 `quote`（[#1263](https://github.com/334456777/WeFlow/issues/1263)）。
- 图片、语音、视频、表情和位置回复某条消息时，`chat messages` 的 `quotedContent` 是被引用内容的预览（与导出相同），`quotedSender` 是被引用的人（[#1263](https://github.com/334456777/WeFlow/issues/1263)）。
- `/api/push/messages` 的 `message.revoke`：撤回提示里没有被撤回消息的 ID 时不带 `rawid`，`content` 只说有消息被撤回（[#1358](https://github.com/334456777/WeFlow/issues/1358)）。

提升到 3 的改动：

- `backup create` 的选项是 `images`、`videos`、`files`、`emojis`，`no-images`、`no-voice`、`no-emojis` 返回 `400`（[#643](https://github.com/334456777/WeFlow/issues/643)）。
- 去掉与其他命令重复的 `db open`、`chat latest`、`chat voice`、`key scan-image`、`key image-local` 和 `chat image-data` 的 `thumb`，分别由 `db test`、`chat messages`、`export media --type voice --session <会话>`、`key image-mem`、`key image` 和 `variant=thumb` 代替（[#940](https://github.com/334456777/WeFlow/pull/940)）。
- 同一概念的参数使用同一个名字：`chat search` 的 `session-id` 改为 `session`，`chat media-stream` 的 `media-type` 改为 `type`，`sns stats` 的 `fast` 改为 `prefer-cache`，`backup restore` 的 `target` 改为 `out`（[#940](https://github.com/334456777/WeFlow/pull/940)）。
- `chat voice-data`、`image-data`、`image-info`、`video-data`、`voice-cache` 的 `msg-id` 改为 `local-id`，`chat statuses` 的 `usernames` 改为 `sessions`（[#940](https://github.com/334456777/WeFlow/pull/940)）。
- `image decrypt`、`image resolve-cache` 的 `prefer-file-path` 和 `video info` 的 `file-url` 改为 `no-data-url`（[#940](https://github.com/334456777/WeFlow/pull/940)）。
- `key image-mem` 的进程和密文改由 `pid`、`ciphertext` 选项给出（[#940](https://github.com/334456777/WeFlow/pull/940)）。
- `chat detail` 同时带 `fast` 和 `extra` 时返回 `400`（[#940](https://github.com/334456777/WeFlow/pull/940)）。
- 去掉 `runtime info`、`runtime manifest`，`cache list` 的每项不再有 `inUse`（[#129](https://github.com/334456777/WeFlow/issues/129)）。
- `/health` 增加 `platform` 字段，值为 `windows`、`macos` 或 `linux`。
- 见解记录的 `log` 去掉 `temperature`、增加 `format`，`model` 是实际回答的模型；`insight trigger` 在模型接口失败或模型回答 `SKIP` 时返回失败（[#910](https://github.com/334456777/WeFlow/issues/910)）。

提升到 2 的改动：

- 解析过的消息的 `serverId` 改为字符串（[#399](https://github.com/334456777/WeFlow/issues/399)）。
- `messageKey` 不再带数据库的路径（[#443](https://github.com/334456777/WeFlow/issues/443)）。
- 不带 `parsed` 的消息行改为 `MessageRow`，`chat search` 的结果改为 `SearchHit`（[#492](https://github.com/334456777/WeFlow/issues/492)）。
- 去掉 `config import`（[#537](https://github.com/334456777/WeFlow/issues/537)）。

`GET /health` 不需要令牌，因此客户端可以在取得令牌前检查版本：

```json
{"status": "ok", "apiVersion": "4", "version": "6.0.0", "data": "5f1c0a9e3b7d2c41", "lang": "en",
 "platform": "windows", "limits": {"maxTasks": 1, "maxReads": 4, "maxMedia": 4}, "insight": false}
```

| 字段 | 含义 |
|---|---|
| `data` | 不透明的值，服务每次启动、配置每次改变时变化（包括 `config set config_path` 换用另一个配置文件），是带密钥的哈希，不透露配置内容 |
| `lang` | 服务端回复所用的语言，`zh` 或 `en` |
| `platform` | 服务端所在计算机的系统：`windows`、`macos` 或 `linux` |
| `limits` | 可同时运行的数量 |
| `insight` | 是否同时运行见解引擎 |

## 保持连接

`GET /health/events` 以 SSE 提供与 `/health` 相同的内容。它不需要令牌（`EventSource` 不能带请求头），同样做 `Host` 检查，也不启动任何后台工作。

- 连上后先发 `event: hello`，数据就是 `/health` 的响应，之后每 15 秒发一次 `event: heartbeat`，数据为 `{"data": "…"}`。心跳是事件而不是注释行，网页才能收到。系统休眠等原因错过的心跳只补发一次，下一次在一个间隔之后（[#1623](https://github.com/334456777/WeFlow/issues/1623)）。
- 37.5 秒（两个半心跳间隔）内没有任何事件，说明连接处于半开状态；这种情况无法仅凭连接关闭检测到。
- `/api/push/messages` 发送同样的 `hello` 和心跳，订阅它的客户端不需要第二条流。
- 服务端收到停止请求时，这两种流和 `/jobs/events` 最后都发送 `event: bye`（数据为 `{"reason": "stopped"}`），客户端据此区分正常停止和连接断开。停止请求包括 Ctrl+C，Unix 上的 SIGTERM（`systemctl stop`、`docker stop`、`kill`）和 SIGHUP，以及 Windows 上的 Ctrl+Break、关闭控制台窗口、注销和关机，见[停止](https://github.com/334456777/WeFlow/wiki/服务端实现#停止)。
