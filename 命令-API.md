`weflow serve` 把每条 CLI 命令都提供为 HTTP 接口。路径就是命令路径，参数就是命令的选项，返回的就是终端看到的内容：`GET /config/list` 返回的正是 `weflow --json config list` 的输出。设计与计划见 issue [#131](https://github.com/334456777/WeFlow/issues/131)。

## 启动

```sh
weflow serve                       # 命令 API，地址 http://127.0.0.1:18108
weflow serve --port 8080 --host 127.0.0.1
weflow serve --ui-dir web/dist     # 同时提供网页，地址 http://127.0.0.1:18108/ui/
```

| 选项 | 含义 |
|---|---|
| `--host`、`--port` | 监听地址；默认 `127.0.0.1:18108` |
| `--api-token` | 访问令牌（也可用 `WEFLOW_HTTP_TOKEN`，或配置中的 `http_api_token`） |
| `--insight`、`--image-auto-download` | 与 API 一起运行这些服务 |
| `--max-tasks` | 同时运行的任务（`POST` 命令）数；默认 1（见[并发限制](#并发限制)） |
| `--max-reads` | 同时运行的其他命令数；默认为 CPU 核数 |
| `--max-media` | `/api/` 媒体路由同时解码的图片和语音数，超出的排队等待；默认为 CPU 核数（见[媒体](进程内读取#媒体)） |
| `--log-requests` | 每个请求在 stderr 输出一行：方法、路径、状态码和耗时（见[时间花在哪里](#时间花在哪里)） |
| `--ui-dir` | 只在本次运行中，从这个目录（构建好的网页，例如 `web/dist`）提供网页（见[网页](WebUI#网页)） |
| `--no-browser` | 启动时不在浏览器中打开网页 |
| `--web-version` | 只在本次运行中显示这个网页版本，需要时先下载（见[网页的版本](WebUI#网页的版本)） |
| `--api-only` | 只提供 API，不提供网页 |

这些选项也可以保存在配置文件里（[#406](https://github.com/334456777/WeFlow/issues/406)），命令行没有给出时使用：`weflow config set serve_port 8080`，同样有 `serve_host`、`serve_max_tasks`、`serve_max_reads`、`serve_max_media`，以及开关 `serve_log_requests`、`serve_insight`、`serve_image_auto_download`（`true` 等于加上对应的选项）和 `serve_open_browser`（`false` 等于 `--no-browser`）。命令行只能在一次运行里打开保存的开关，不能关掉，要关掉就 `config unset`。它们属于配置文件本身，不属于某个档案，在 `serve` 启动时生效；网页的设置里也可以修改。

启动提示（stderr 上的事件；加 `--json` 时为一行 JSON）会显示地址。默认端口低于 49152，不在 Windows 的动态端口范围内。Hyper-V、WSL 2、Docker 会在这个范围里成段保留端口，被保留的端口任何程序都无法绑定。绑定回环以外的地址时会给出警告：持有令牌的人可以在这台机器上运行任何 `weflow` 命令，使用服务端的文件系统和配置。

## 鉴权

除 `GET /health` 和 `GET /health/events` 外，所有请求都需要令牌，放在 `Authorization: Bearer <令牌>` 头里，或作为 `access_token` 查询参数。没有配置令牌时，`serve` 每次启动生成一个，显示在启动提示里（加 `--json` 时为 `generatedToken`）；设置 `http_api_token` 或传入 `--api-token` 可以固定令牌。

监听回环地址时（默认如此），服务端还会检查每个请求的 `Host` 头，`/health` 也不例外：只响应 `localhost` 和回环地址（`127.0.0.1`、`[::1]` 等），端口不限；其他名称返回 `403`，错误码为 `invalid_host`。这样网页就无法把自己的域名解析到 `127.0.0.1` 来访问 API（DNS rebinding）。用 `--host` 监听其他地址时不做这项检查，因为这时本来就要通过其他名称访问这台机器。

## 请求

### 路径与方法

路径就是命令路径：`weflow chat date-counts` 是 `/chat/date-counts`，`weflow report annual years` 是 `/report/annual/years`。不是命令的路径返回 `404`，`/serve` 也一样。

方法表示命令有哪类副作用：

| 方法 | 命令 |
|---|---|
| `GET` | 读取（可能写入可重建的缓存）：`config path/list/get`、`db *`、`chat sessions/messages/search/…`、`analytics *`、`group list/members/…`、`sns timeline/…`、`biz *`、`runtime *`、`cache list` 等 |
| `POST` | 执行任务或写文件：`export *`、`report * generate`、`key *`、`backup create/restore`、`chat voice-data/image-data/video-data/…`、`sns export/media/…`、`image decrypt`、`insight test/trigger/scan` 等 |
| `PUT` | 修改设置：`config set`、`lang`、`insight mark-read`，以及带 `set` 的 `analytics excluded` 和 `chat group-hint` |
| `DELETE` | 删除：`config unset/clear`、`cache clear/clear-account`、`insight clear` |

完整的表是 `crates/weflow-cli/src/serve_api.rs` 里的 `METHODS`，有测试保证它与命令树一致。用其他方法请求返回 `405`，并带 `Allow` 头。有三条命令的方法由参数决定：`analytics excluded` 和 `chat group-hint` 不带 `set` 时是 `GET`，带 `set` 时是 `PUT`；`sns block-delete` 在 `action=check` 时是 `GET`，`install` 时是 `PUT`，`uninstall` 时是 `DELETE`。

会写微信数据库的命令也有路由（`PATCH /chat/update-message`、`DELETE /chat/delete-message`、`POST /chat/mark-read`、`PUT`/`DELETE /chat/anti-revoke/install|uninstall`、`sns block-delete`、`DELETE /sns/delete`）；数据库是只读的，配置好账号后它们返回 `501`，错误码为 `unsupported`。

### 参数

参数名就是长选项名；位置参数用其名称的 kebab-case 形式（`session-id`）。`-` 也可以写成 `_`。

- `GET`：查询参数。其他方法：查询参数和/或 JSON 对象请求体；请求体里的键会替换查询参数里的同名键。
- 多个值：重复同一个键（`?session=a&session=b`），或使用 JSON 数组。
- 开关：`true` / `false`（`?force=true`；值为空表示 `true`）。
- 给单值参数传 JSON 值时，按 JSON 文本传入（用于接收 JSON 数据的参数）。

服务端把参数还原成命令行，再由命令像在终端里一样检查：缺少参数或参数格式错误时返回 `400`，内容是命令自己的 `invalid_arguments` 错误。命令没有的参数名在执行前就返回 `400`。

```sh
curl -H "Authorization: Bearer $TOKEN" "http://127.0.0.1:18108/chat/latest?session-id=wxid_xxx&limit=20"
curl -X PUT -H "Authorization: Bearer $TOKEN" -d '{"key":"no_progress","value":"true"}' http://127.0.0.1:18108/config/set
```

所有回复都使用服务端的语言，即启动 `weflow serve` 时的语言（`WEFLOW_LANG`，没有时 `weflow lang`，再没有时系统语言）。不论回复来自服务进程还是子进程，也不论请求的 `Accept-Language` 是什么（[#433](https://github.com/334456777/WeFlow/issues/433)）。所以同一个路由带不带 `/api/` 回复都一样，网页读到的服务端文字也只有一种语言。改了 `weflow lang` 要重启服务端才生效。

## 响应

除 [`?return=file`](#返回文件) 和[作业的事件流](#异步作业)外，响应都是 JSON（`application/json; charset=utf-8`），带 `X-WeFlow-Exit-Code` 头（命令的退出码），失败时还带 `X-WeFlow-Error-Code`。

| 请求 | 是否执行命令 | 响应体 |
|---|---|---|
| 不带 `std` | 执行，加 `--json` | 原样的 `--json` 文档：`{"success": true, "data": …}` 或 `{"success": false, "error": {"code", "message", "details"}}` |
| `?std=out` | 执行，不加 `--json` | `{"exitCode": 0, "stdout": "<终端显示的文本>"}` |
| `?std=err` | 执行，不加 `--json` | `{"exitCode": 0, "stderr": "<警告、进度等>"}` |
| `?std=in` | 不执行 | `{"argv": ["weflow", "--json", …], "stdin": null}`：等价的命令行 |
| `?return=file` | 执行，加 `--json` | 结果加上命令写出的文件（见[返回文件](#返回文件)）；不能与 `std` 同时使用 |

### 状态码

先按错误码，再按退出码。CLI 的退出码不变。

| 错误码 | 退出码 | HTTP |
|---|---|---|
| （成功） | `0` | `200`（以[作业](#异步作业)方式启动的请求为 `202`） |
| `invalid_arguments` | `2` | `400` |
| `config_error` | `3` | `409`（尚未配置账号、密钥或数据库路径） |
| `unsupported` | `4` | `501`（只读数据库拒绝，或尚未移植） |
| `native_error` | `4` | `500` |
| `runtime_error` | `1` | `500`；`details.failureKind` 为 `not_found` 时 `404` |
| `user_interrupt` | `130` | `499` |

`std=out` 和 `std=err` 没有错误码，只按退出码决定。服务端自己的错误也是同样的格式：`unauthorized`（`401`）、`invalid_host`（`403`，见[鉴权](#鉴权)）、`not_found`（`404`）、`method_not_allowed`（`405`）、`invalid_arguments`（`400`）、`busy`（`429`，见[并发限制](#并发限制)）。

### 体积

请求的 `Accept-Encoding` 接受时，响应用 gzip 或 br 压缩；浏览器总会带上这个头。图片、语音、视频、`?return=file` 的文件、文件的一部分（`206`）和事件流原样发送。`fields=<键>,<键>`（也可以重复写这个参数）让成功的 `--json` 文档里每一行只保留这些键：`data` 是列表时，处理其中的每个对象；`data` 是对象时，处理它里面每个列表中的对象；失败的文档原样返回。它由服务端处理，不是命令的参数，所以两种路由都能用，但不能与 `std`、`return=file`、`Prefer: respond-async` 或媒体路由同时使用（返回 `400`）。

| 响应（大账号，`/api/`） | 原样 | br | `fields` | `fields` 加 br |
|---|---:|---:|---:|---:|
| `chat messages`，50 条消息 | 126 KB，3.5 ms | 18 KB，5.1 ms | 87 KB | 15 KB，4.9 ms |
| `chat contacts`，全部 | 538 KB，6.1 ms | 119 KB，10.7 ms | 154 KB | 71 KB，7.4 ms |

（聊天窗口用的 `fields`，上表测量时消息行还不是 `MessageRow`（[#492](https://github.com/334456777/WeFlow/issues/492)）：`local_id,server_id,local_type,sort_seq,create_time,sender_username,is_send,message_content,_cursor`，现在是 `localId,serverId,localType,sortSeq,createTime,sender,isSend,content,_cursor`；联系人列表用的：`username,alias,remark,nick_name,small_head_url,local_type`。）gzip 比 br 稍大，耗时差不多。两者一起用，全部联系人一次约 70 KB，所以 `chat contacts` 不分页：由网页自己搜索和排序。

## 返回文件

写出单个文件的命令可以在响应里直接带回这个文件：加上 `?return=file`（默认为 `return=json`）。

| 命令 | 文件 |
|---|---|
| `chat voice-data` | WAV 文件 |
| `chat image-data` | 图片 |
| `chat video-data` | 视频（带 `thumb` 时为缩略图或封面） |
| `export sessions`、`export contacts`、`export footprint`、`export messages` | 导出的文件（`export messages --media` 只返回消息文件，媒体留在磁盘上；加 `--zip` 时返回所有格式的文件和 `media` 文件夹打成的 zip） |
| `group export-member-messages`、`group export-members` | `.csv` / `.xlsx` 文件 |
| `sns media`、`sns download-image` | 图片或视频 |
| `backup create` | 备份压缩包 |

其他命令返回 `400`：它们输出的是目录或多个文件（`export media`、`sns export`、`chat emoji` 等），或者根本不写文件。

- 可以不传 `out`，命令要求必填时也一样：服务端会写到自己的目录，即缓存目录（`<home>/cache` 或 `cache_path`）下的 `serve-files/<请求 id>/`，并自行命名文件（图片和视频的扩展名按内容判断）。传了 `out` 就写到那里，同样返回文件。
- 成功时返回 `200`，`Content-Type: multipart/form-data`，分两部分：`result` 为 `application/json`，内容是 `{"success": true, "data": {"path": "<服务端文件路径>"}}`；`file` 为文件内容，`Content-Type` 按扩展名决定，文件名写在 `filename`（UTF-8）和 `filename*`（RFC 5987）里。文件边读边发。浏览器里用 `await (await fetch(url, init)).formData()` 即可取到两部分。
- 失败时不带文件，返回普通的 JSON 错误和对应状态码。
- `serve-files/` 在 `serve` 启动时清空，并纳入 `cache list` / `cache clear --api`。
- 同时带上 `Prefer: respond-async` 时，命令改为作为[作业](#异步作业)运行，并保留它写出的文件：作业成功后，它的 `file` 给出文件名和大小（`{"name", "size"}`），`GET /jobs/<id>/file` 单独发回这个文件，带 `Content-Disposition: attachment`，网页上的链接点开即可保存。作业失败、被取消或被删除时，服务端为它选的文件夹也会删除。

```sh
curl -X POST -H "Authorization: Bearer $TOKEN" -o reply.bin "http://127.0.0.1:18108/export/sessions?return=file"
```

## 异步作业

耗时长的命令（导出、`key db`、`backup create`）不必一直占着一个请求。请求时带上 `Prefer: respond-async`，命令就作为作业在后台运行：响应为 `202 Accepted`，带 `Location: /jobs/<id>`，内容是 `{"success": true, "data": <作业>}`。

| 请求 | 响应 |
|---|---|
| `GET /jobs` | `{"success": true, "data": [<作业>, …]}`，从旧到新，不含结果 |
| `GET /jobs/<id>` | 作业及其 `result` |
| `GET /jobs/<id>/events` | 服务器推送事件（SSE），直到作业结束（见下文） |
| `DELETE /jobs/<id>` | 排队中或运行中的作业被取消（终止其命令；`key db` 会先被通知自行结束，10 秒后仍未结束才终止，见下文），返回取消后的作业；已结束的作业则从列表中删除 |
| `GET /jobs/<id>/file` | 以 `?return=file` 启动的作业成功后写出的文件（见[返回文件](#返回文件)）；否则返回 `404` |

作业的格式为 `{"id", "status", "command", "createdAt", "startedAt", "finishedAt", "exitCode", "httpStatus", "progress", "file", "result"}`：`status` 为 `queued`、`running`、`succeeded`、`failed` 或 `cancelled`；`command` 是实际运行的命令行（总是带 `--json --progress`）；时间为 Unix 毫秒；`httpStatus` 是直接请求时会返回的状态码；`progress` 是最后一个进度事件；`file` 是以 `?return=file` 启动并已成功的作业写出的文件（`{"name", "size"}`），否则为 `null`；`result` 是 `--json` 文档，与直接请求的响应相同。被取消的作业 `httpStatus` 为 `499`，错误码为 `user_interrupt`。

事件流依次发送以下事件，每个都带 `id`：

- `status`：作业出队开始运行时发送 `{"type": "status", "status": "running"}`；
- 命令的 `--progress` 事件，以其 `type` 命名（`progress`：`{"type": "progress", "stage", "message", "current", "total", "percent"}`；同时写出多种格式的导出还带 `formats`，即 `[{"name", "done"}]`，表示各个格式是否已写完），以及命令写在 stderr 上的其他事件；
- `stderr`：stderr 上的其他文本行，`{"type": "stderr", "text"}`；
- `result`：结束后的作业及其 `result`，之后事件流结束。

晚订阅或重新连接的客户端会收到已保存的事件（每个作业最多 1000 个）；带 `Last-Event-ID` 时只收到它之后的事件。作业只保存在服务端内存里：服务停止就没有了，已结束的作业只保留最近 100 个。

`?std=out` 和 `?std=err` 都是直接返回的，不能作为作业（返回 `400`）；`?std=in` 从不执行命令。

```sh
curl -i -X POST -H "Authorization: Bearer $TOKEN" -H "Prefer: respond-async" \
  -d '{"session-id":"wxid_xxx","out":"chat.html","format":"html"}' http://127.0.0.1:18108/export/messages
curl -N -H "Authorization: Bearer $TOKEN" http://127.0.0.1:18108/jobs/<id>/events
```

## 并发限制

为了不让机器卡住，有两个上限：任务（`POST` 命令：导出、取钥、备份、报告等）一次只运行一个（`--max-tasks`），其他命令最多同时运行与 CPU 核数相同的数量（`--max-reads`）。不带 `/api/` 的路由每个请求都要启动一个进程，超出上限的直接请求不会排队等待，而是返回 `429`，错误码为 `busy`，并带 `Retry-After`（任务为 5 秒，其他为 1 秒）。超出上限的作业在队列里等待（`queued`），有空位时开始运行。

[`/api/` 的读取](进程内读取#进程内读取)和它们共用 `--max-reads`，但超出上限时会排队等位置：网页会同时发出好几个请求，而每个只要几毫秒。只有已有 256 个请求在排队，或者一个请求已经等了 10 秒，才返回 `429`（`busy`，`Retry-After: 1`）。`/api/` 的媒体路由有自己的上限和队列（`--max-media`，见[媒体](进程内读取#媒体)），所以一屏图片不会挡住读取。客户端在回复前断开时，读取无法中途停下，会一直运行到结束，并在此之前一直占着位置，所以上限统计的是所有仍在运行的读取。

| 同时请求同一项读取（消息第一页，大账号，16 核） | `/api/<路径>` | `/<路径>` |
|---|---:|---:|
| 1 个 | 3.7 ms | 31 ms |
| 6 个 | 12 ms | 48 ms |
| 16 个 | 24 ms | 98 ms |
| 32 个 | 46 ms | 105 ms，一半返回 `429` |
| 64 个 | 84 ms，每秒约 760 个 | – |

浏览器对同一个服务器最多同时发 6 个请求（HTTP/1.1），打开的事件流（如 `/api/push/messages`）还要占一个，所以单个网页不会超过默认上限；更多的并发来自多个标签页或脚本。给这些读取的每个数据库多开几个连接并没有变快：时间花在生成每个回复上（一页消息约 120 KB 的 JSON），而不是等数据库。

## OpenAPI 描述

`GET /openapi.json`（需要令牌）返回 API 的 OpenAPI 3.1 描述。它由正在运行的 `weflow` 的命令树和方法表生成，所以总是与之一致；摘要和参数说明来自命令的帮助文字，使用服务端的语言。

- 每条命令的每个方法是一个操作，`x-weflow-command` 写明对应的命令。`operationId` 是用 `_` 连接的命令路径（`chat_sessions`）；方法由参数决定的命令，每个方法各有一个操作（`analytics_excluded_get`、`analytics_excluded_put`）。
- 只读数据库层总以 `501` 拒绝的操作，即会写入微信数据库的操作（`chat update-message`、`chat delete-message`、`chat mark-read`、`chat anti-revoke install/uninstall`、带 `install` 或 `uninstall` 的 `sns block-delete`、`sns delete`）和 `sns block-delete check`，带有 `"x-weflow-refused": true`，也没有 `200` 回复，客户端可以不提供它们。
- `GET` 和 `DELETE` 把参数列为查询参数，其他方法列为 JSON 请求体；两种写法对所有方法都有效（见[参数](#参数)）。类型来自 CLI：数字、开关、列表和可选值。
- 响应描述外层格式（`{"success", "data"}` 或 `{"success", "error"}`）、作业和 `?return=file`。能成功的命令都描述了 `data` 的结构（[#399](https://github.com/334456777/WeFlow/issues/399)、[#430](https://github.com/334456777/WeFlow/issues/430)），只有 `chat contact`（联系人的原始行）和 `config get`（任意键的值）除外，类型放在 `components/schemas` 下（`Session`、`ParsedMessage`、`MessageRow`、`SearchHit`、`Contact`、`ResourcePage`、`SessionDetail` 等），`Job` 和 `Error` 也一样。以请求的 ID 为键的回复（`chat statuses`、`chat counts`）是一个对象，用 `additionalProperties` 说明值的类型。这些类型就是命令回复所用的 Rust 结构体（`weflow_core::contract`），所以描述不会和回复脱节。类型的说明是英文的。时间除非字段另有说明，都是 Unix 秒；可能超过 2^53 的微信 ID 用字符串；没有内容的可选字段直接省略，可为空的字段则为 `null`。微信自己的表的原始行（不带 `parsed` 时）是 `Row`，一个列由微信决定的对象。能成功的命令没有描述时，`every_answer_is_described`（serve_api/openapi.rs）会失败。
- `web/contract/openapi.json` 只保存这些类型，不含帮助文字，也不含任何与构建相关的内容；WebUI 的类型由它生成（见 [web/README.zh-CN.md](https://github.com/334456777/WeFlow/blob/main/web/README.zh-CN.md)）。它与代码的回复不一致时，有测试会失败；改了类型之后，用 `WEFLOW_UPDATE_CONTRACT=1 cargo test -p weflow-cli --bin weflow contract_` 重新生成，同时会重新生成 `web/contract/samples.json`。
- 契约从两边测试（[#400](https://github.com/334456777/WeFlow/issues/400)）。`web/contract/samples.json` 里是 weflow-cli 用固定的行构造的各类回复样本，每个都带着客户端可能读错的边界：超过 2^53 和超过 i64 的 ID、没写发送者的行、跨过午夜的日期、两个数据库里相同的 `sort_seq`、还有下一页和已到最后一页的分页、各种状态的任务；WebUI 的测试把它们交给网页自己的代码处理。weflow-cli 有测试拿快照的 schema 校验这些样本，并确认改坏它们（ID 写成数字、可选字段写成 `null`、去掉游标、未知的状态）后校验会失败。`answers_fit_the_contract`（tests/serve_api.rs）在消息分布于三个数据库的账号上，校验运行中的服务端在进程内和子进程里给出的回复；从游标向前、向后翻完消息和资源，确认每条只出现一次；并用 `Failure` 校验失败的回复，用 `Job` 校验任务。契约描述的是完整的回复：`fields` 会去掉没要的键；带不带 `parsed` 的回复也都符合 `Row`，所以测试单独校验解析后的结构。
- `/health`、`/health/events`、`/openapi.json`、`/jobs` 和 `/api/push/messages` 归在 `server` 标签下；[进程内读取](进程内读取#进程内读取)有各自的操作，如 `api_chat_sessions`。

```sh
curl -H "Authorization: Bearer $TOKEN" -o openapi.json http://127.0.0.1:18108/openapi.json
```

客户端可以通过两个版本号判断自己连的是什么：`version`（`/health` 里，以及 `info.version`）是 `weflow` 的版本；`apiVersion`（`/health` 里，以及 `info.x-weflow-api-version`）是 API 规则的版本，涵盖路由、方法、参数、响应和作业，目前为 `2`（解析过的消息的 `serverId` 改为字符串（[#399](https://github.com/334456777/WeFlow/issues/399)）、`messageKey` 不再带数据库的路径（[#443](https://github.com/334456777/WeFlow/issues/443)）、`chat messages`、`chat latest` 和 `chat message` 不带 `parsed` 时返回的行改为 `MessageRow`（各列有了明确类型，并改用驼峰命名），`chat search` 的结果改为 `SearchHit`（即 `MessageRow` 加上 `_session_id`，[#492](https://github.com/334456777/WeFlow/issues/492)）、命令 API 去掉 `config import`（[#537](https://github.com/334456777/WeFlow/issues/537)）之前是 `1`）。只有会让现有客户端出错的改动才会提升它，新增命令或选项不会。对于 `web/contract/openapi.json` 描述的那些回复，CI 会发现这类改动：`web/scripts/contract-compat.ts` 把契约和 `weflow` 最新一个发布版的契约比较，旧的客户端可能读错新的回复而 `apiVersion` 没变时失败；还没有发布过的 `apiVersion` 可以继续改（见 [web/README.zh-CN.md](https://github.com/334456777/WeFlow/blob/main/web/README.zh-CN.md)）。`GET /health` 不需要令牌，所以 WebUI 这样的客户端可以在拿到令牌前先检查这两个版本：

```json
{"status": "ok", "apiVersion": "2", "version": "5.0.0", "data": "5f1c0a9e3b7d2c41", "lang": "en",
 "limits": {"maxTasks": 1, "maxReads": 4, "maxMedia": 4}, "insight": false}
```

`data` 是一个不透明的值：服务器每次启动、配置每次改变（例如换成另一个账号）时都会变化。变化之前读到的记录可能属于另一个账号，所以网页会丢掉已经保存的内容（消息、群成员、有消息的日期），重新读取。它是带密钥的哈希，密钥每次运行重新生成，不会透露配置的内容。

`limits` 是可同时运行的数量（`--max-tasks`、`--max-reads`、`--max-media`，见[并发限制](#并发限制)），`insight` 表示是否同时运行灵感引擎（`--insight`）；网页在设置里显示它们。它们只说明服务端的运行方式，不涉及账号。

`lang` 是服务端回复所用的语言，`zh` 或 `en`（见[参数](#参数)）；WebUI 也用这个语言显示（[#439](https://github.com/334456777/WeFlow/issues/439)）。

### 保持连接

`GET /health/events` 以服务器发送事件（SSE）的形式提供同样的内容。网页保持这一条连接，不必反复请求 `/health`。它和 `/health` 一样不需要令牌（`EventSource` 不能带请求头），同样做 `Host` 检查，也不会启动任何后台工作。

- 连上后先发 `event: hello`，数据就是 `/health` 的响应；之后每 15 秒发一次 `event: heartbeat`，数据为 `{"data": "…"}`。心跳是事件而不是注释行，网页能收到。37.5 秒（两个半心跳间隔）没有任何事件，就说明连接半开（断网、NAT 超时等），这种情况单靠连接关闭是发现不了的。
- `/api/push/messages` 开头发同样的 `hello`，也发同样的心跳，所以订阅它的网页不需要再开第二条流。
- 服务端按 Ctrl+C 停止时，这两种流最后都会发一个 `event: bye`（数据为 `{"reason": "stopped"}`，服务端最多等半秒让它发出去），客户端由此能区分服务是正常停止还是连接断了。

网页只保持一条这样的流，并据此显示连接状态：流一断开（服务停止），指示立刻变为「未连接」；之后按 1、2、4 …… 最长 30 秒的间隔重连（上下浮动五分之一），网络恢复、切回标签页或点「重新检测」时立即重连。空闲时不发任何请求。网页和服务在同一台机器上（`127.0.0.1`）时，断网不会切断两者的连接，所以这时只立即重新确认一次，不直接变红。没有 `/health/events` 的服务端（5.0.0-rc.5 及更早）网页不再支持。

打开「实时消息」时（默认打开，在设置里），网页改为保持 `/api/push/messages` 这条流，令牌放在地址的 `access_token` 里，左下角的指示显示「实时」。收到消息事件后，网页重新读取：会话列表，以及打开的会话从最后一条消息往后的部分（`after`）；撤回或断线恢复时，还会重读最新的一页。断线后带着最后一个事件的 id（`last-event-id`）重连；每次运行的事件 id 从启动时刻开始，所以连到重启后的服务端也不会漏掉事件。

## 执行方式

命令路由（不带 `/api/` 的路径，无论直接运行还是作为作业）都以子进程再运行一次 `weflow`，使用同一份配置，所以输出和退出码与终端一致，单条命令出错也不会拖垮服务。客户端在响应完成前断开连接时，它的命令随之终止；取消作业也一样。`key db` 不会被直接终止，而是让它自行结束（[#287](https://github.com/334456777/WeFlow/issues/287)）：运行期间它的 stdin 一直保持打开，一旦关闭（作业被取消、连接断开或服务端退出），命令就像按了 Ctrl+C 一样结束：先把硬件断点从微信里撤掉、解除连接，再以 `user_interrupt` 结束。取消的 `key db` 作业 10 秒内还没结束才会被终止。

代价是每个这样的请求都要付出：启动进程和读取配置约 20 ms，而且每次都要重新打开数据库，缓存都是冷的。在一个大账号上（Windows，release 构建），这样取会话列表约 37 ms，取一页消息约 31 ms。聊天客户端频繁使用的读取请改用 [`/api/`](进程内读取#进程内读取)。

每个数据库第一次打开时，都要先用配置里的密钥派生出它自己的密钥（约 0.1 秒）。服务端把已经派生出的密钥（即聊天页面要用的数据库的密钥，见下文的预热）通过 stdin 交给它启动的每条命令，命令就不必再派生；没有这一步时，上面两项读取分别约 500 ms 和 175 ms。交来的密钥打不开对应的文件时，命令会重新派生。

### 时间花在哪里

每个响应都带 `Server-Timing` 头，浏览器的开发者工具会在请求旁边显示：`cmd` 是执行命令的时间，`desc="in process"` 表示在服务进程内执行，`desc="child process"` 表示在子进程执行，`desc="refused in process"` 表示命令行不接受这些参数、由服务进程直接报错（见[进程内读取](进程内读取#进程内读取)）；`wait` 是 `/api/` 请求排队等位置的时间（见[并发限制](#并发限制)）；`total` 是请求在服务端的全部时间，从收到请求到发出响应头（事件流则到它开始）。从 `localhost` 打开的网页还会收到 `Timing-Allow-Origin`，脚本可以在 `performance.getEntriesByType("resource")` 里读到这些阶段。

```text
Server-Timing: wait;desc="in line for a place";dur=0.0, cmd;desc="in process";dur=3.1, total;dur=3.4
```

`--log-requests` 让每个请求在 stderr 输出一行：时间、方法、路径、状态码和毫秒数；带 `--json` 时输出事件 `{"type": "request", "method", "path", "status", "ms"}`。不输出查询参数，因为里面可能有会话 ID 和令牌；也不输出响应的任何内容。默认关闭。
