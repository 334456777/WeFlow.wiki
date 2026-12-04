本页说明 AI 见解（灵感信箱）的实现。相关代码：[`insight.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/insight.rs)、[`services/insight.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/services/insight.rs)、[`model_api.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/model_api.rs) 与 [`model_api/`](https://github.com/334456777/WeFlow/tree/main/crates/weflow-core/src/model_api)、[`weibo.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/weibo.rs)。

## 运行方式

`weflow serve --insight` 与 API 一起运行见解引擎，每条生成的见解输出到 stderr，带 `--json` 时为 JSON 行。桌面版的通知弹窗没有对应实现。

命令行入口：

| 命令 | 作用 |
|---|---|
| `insight test` | 测试模型连接，结果的 `probe` 给出请求地址、回答的模型、回复、用时（`durationMs`）和重试次数 |
| `insight models` | 列出服务提供的模型（`GET /insight/models`），每项为 `id` 和服务给出的 `displayName` |
| `insight trigger [会话 ID]` | 强制为第一个符合条件的私聊生成一条见解，给出会话 ID 时为这个会话生成；模型接口失败或模型回答 `SKIP` 时报告失败并说明原因 |
| `insight scan` | 执行一次静默扫描 |
| `insight records` | 列出记录，最新在前；`--keyword`、`--session`、`--start`、`--end`（Unix 秒，`--end` 包含那一秒，0 表示不限）筛选，`--limit`（不给或 0 为 100，至多 200）、`--offset` 分页 |
| `insight get <ID>`、`insight mark-read <ID>` | 读取一条记录；标为已读 |
| `insight clear` | 删除记录；`--session`、`--start`、`--end`（与 `insight records` 相同，Unix 秒）限定范围，不带时全部删除。删除前显示将要删除的条数，要求输入 `y` 确认；`-y` / `--yes` 跳过询问，没有终端时（管道、脚本、命令 API）必须加上；`--dry-run` 只统计条数、不删除。没有符合条件的记录时直接回答删除了 0 条（[#1243](https://github.com/334456777/WeFlow/issues/1243)） |
| `insight today-stats` | 当日触发次数，只在运行中的 `serve --insight` 内有意义 |
| `insight footprint` | 足迹统计，`--start`、`--end` 是本地时间的 `YYYY-MM-DD` |
| `insight footprint-summary <JSON>` | 足迹的 AI 总结，JSON 为 `{range_label, summary, private_segments, mention_groups}`，键名与 `insight footprint` 的回答相同，每个会话和群另带 `display_name` |

## 触发条件

| 触发 | 说明 |
|---|---|
| 静默（`silence`） | 扫描长时间没有联系的会话，`serve --insight` 启动 3 分钟后第一次扫描，之后默认每 4 小时一次，静默默认 3 天算长时间没有联系；同一段静默只提醒一次：会话的最后一条消息之后已有静默见解时不再生成，直到新消息结束这段静默 |
| 活动 | 分析最近的活动，每次调用最多处理一个会话，遵守冷却时间，`serve --insight` 每 5 秒检查一次，冷却时间默认 120 分钟；只有引擎第一次检查之后的新消息算活动，启动时会话里已有的消息不算，冷却时间也参考记录中该会话最近一条活动见解的时间，重启后同样有效；冷却期间到的新消息不触发见解，留到冷却结束后处理，白名单和黑名单两种模式相同 |

只有 `ai_insight_enabled` 为 `true` 时引擎才工作，`insight scan` 同样受这个开关限制，`insight test` 和 `insight trigger` 不受限制。可以处理的会话由 `ai_insight_filter_mode` 和 `ai_insight_filter_list` 决定：`blacklist` 时排除名单中的会话，其他取值都按 `whitelist` 处理，只处理名单中的会话，因此没有配置名单时，这两种触发都不会生成见解。静默扫描和不指定会话的 `insight trigger` 只在名单允许的私聊中选择会话，不选群聊、与自己的会话、文件传输助手、公众号（`gh_` 开头）、`weixin` 等系统会话和折叠的会话夹、企业微信与客服账号，判定与统计和年度报告的私聊相同。`blacklist` 时活动分析处理私聊和群聊，同样不选其余几类；`whitelist` 时活动分析处理名单中的每个会话，给出会话 ID 的 `insight trigger` 也为这个会话生成。WebUI 在设置的「AI 见解」中的「会话名单」里设置这两个键，见 [WebUI 使用](https://github.com/334456777/WeFlow/wiki/WebUI-使用#设置)。这些配置键的完整列表见[缓存与配置](https://github.com/334456777/WeFlow/wiki/缓存与配置#其他配置键)。

无法读取会话列表时，静默扫描和黑名单模式的活动分析跳过这一轮；白名单模式下无法读取名单中某个会话时跳过它，接着检查其余的会话。两种情况都给出警告，同一个原因连续出现时只警告一次（[#1612](https://github.com/334456777/WeFlow/issues/1612)）。

## 生成

生成见解时按以下部分组装提示词：

1. 静默信息：触发原因和静默天数。
2. 最近的聊天内容。
3. 可选的朋友圈内容。
4. 可选的社交内容：绑定 UID 的公开微博。
5. 提问部分。

最近的聊天内容、朋友圈和微博默认都不发送，要分别用 `ai_insight_allow_context`、`ai_insight_allow_moments_context`、`ai_insight_allow_social_context` 开启。不发送聊天内容时，模型通常只收到提问部分和当前时间，几乎总是回答 `SKIP`；`ai_insight_allow_context` 关闭时，`insight trigger` 遇到 `SKIP` 的报错说明没有发送聊天内容，并给出开启的命令 `weflow config set ai_insight_allow_context true`。

读取绑定 UID 的微博失败时（UID 不合法，Cookie 中没有可用于微博的条目或已失效，请求失败或超时，不带 Cookie 时对方最近没有公开微博），这次提问不带微博，见解照常生成，在 stderr 以警告报告会话的显示名和原因，带 `--json` 时为 `warning` 事件（[#1406](https://github.com/334456777/WeFlow/issues/1406)）。

绑定的朋友圈读取失败时同样不带朋友圈照常提问，并以警告报告会话的显示名和原因。开启了发送聊天内容、聊天记录读取失败时不提问：`insight trigger` 报错，引擎以警告报告。账号没有对应的数据库、表或列时按没有内容处理，不警告（[#1612](https://github.com/334456777/WeFlow/issues/1612)）；会话只有部分消息库缺少要用的表或列时用其余的（[#1643](https://github.com/334456777/WeFlow/issues/1643)）。

默认提示词跟随 CLI 的语言，`ai_insight_system_prompt` 可以替换它。模型回答 `SKIP`（或以 `SKIP` 开头）时不保存记录。

## 模型接口

见解和足迹总结通过同一个模型接口提问，支持两种格式，由 `ai_model_api_format` 选择：

| 格式 | 取值 | 请求 | 认证 | 系统提示词 | 回复上限 |
|---|---|---|---|---|---|
| OpenAI 的 Chat Completions | `openai`（默认） | `POST {base}/chat/completions` | `Authorization: Bearer` | `role: system` 的消息 | `max_completion_tokens` |
| Anthropic 的 Messages | `anthropic` | `POST {base}/v1/messages`，基础地址以 `/v1` 结尾时为 `{base}/messages` | `x-api-key` 与 `Authorization: Bearer` 同时发送，`anthropic-version: 2026-10-21` | 顶层的 `system` | `max_tokens`（必填） |

相关配置保存在配置档案中：

| 键 | 说明 |
|---|---|
| `ai_model_api_format` | `openai` 或 `anthropic`，其他取值被拒绝 |
| `ai_model_api_base_url` | 基础地址；留空时用该格式的官方地址（`https://api.openai.com/v1`、`https://api.anthropic.com`）。OpenAI 格式不自动补 `/v1`，兼容服务通常要写到 `/v1` |
| `ai_model_api_key` | API Key；基础地址指向自建服务时可以不填 |
| `ai_model_api_model` | 模型名称，必填，`insight models` 列出可选的值 |
| `ai_model_api_max_tokens` | 单次回复的 token 上限，1～2000000，默认 4096；推理模型的推理也计入这个上限 |

两种格式都不发送 `temperature`：Anthropic 的 2026-10-21 版本拒绝它，OpenAI 的推理模型只接受默认值。`insight test` 每次请求最多等 30 秒，生成见解和足迹总结最多等 60 秒。

`config profiles` 只显示 API Key 是否已设置，不显示其内容。未配置 API Key 时，`insight test` 失败，退出码非零。

### 错误与重试

先检查 HTTP 状态码，再解析回复。失败时的报错依次给出状态码、服务商的错误类型和代码、错误内容（不是两种格式的错误体时引用正文开头）、按状态码给出的检查方向；请求 ID 和重试次数另起一行：

| 状态码 | 检查方向 |
|---|---|
| 401 | API Key |
| 402 | 账户的付费状态 |
| 403 | Key 是否有权使用该模型或地址 |
| 404 | 接口地址、接口格式和模型名称；列模型时为「这个地址没有模型列表」，见下文 |
| 413 | 提示太长 |
| 429 | 额度、余额或消费上限已用完，或请求太频繁 |
| 408、5xx | 服务暂时不可用 |

按两家官方 SDK 的做法重试：连接失败、408、409、429 和 5xx（含 Anthropic 的 529）最多再试 2 次。服务在 `retry-after-ms` 或 `retry-after` 中给出等待时间时照做，超过 60 秒时不再等待，直接报错；没有给出时按 0.5 秒起、每次翻倍、最多 8 秒的间隔退避，并随机缩短至多四分之一。额度、余额或消费上限用完的 429 不重试：错误类型或代码中含 `quota`、`credit`、`billing`、`spend_limit`、`usage_limit`，或者是 Anthropic 格式且没有给出等待时间。

状态码正常时，以下情况分别报错：模型拒绝回答（OpenAI 的 `refusal` 或 `content_filter`、Anthropic 的 `refusal`），在 token 上限前没有写出回答（`length`、`max_tokens`），回答为空，回复不是所选格式。

### 模型列表

`insight models` 请求 `GET {base}/models`（OpenAI 格式）或 `GET {base}/v1/models?limit=1000`（Anthropic 格式），不需要模型名称。有的服务不提供这个列表（例如部分服务商的 Anthropic 兼容接口），这时返回 404 或 405，报错说明这个地址没有模型列表，可以直接填写模型名称；`insight test` 也失败时再检查接口地址和接口格式。

## 记录

记录保存在 `WEFLOW_HOME` 的 `insights/` 下，每个账号一个文件（[#1014](https://github.com/334456777/WeFlow/issues/1014)）：配置了 `wxid` 时为 `<wxid>.json`；没有配置时为 `db-<哈希>.json`（数据目录路径 SHA-1 的前 16 位十六进制），两者都没有时为 `default.json`。文件名中 ASCII 字母、数字、`_` 和 `-` 以外的字符换成 `_`。每条记录带有所属账号（`accountScope`，如 `wxid:<wxid>`），文件名相同的两个账号共用一个文件，`insight` 命令只读到、只删除各自的记录。每个账号保留最新的 1000 条。

`wxid` 写成账号目录的路径时，记录归属按账号目录名去掉后缀的 ID。WeFlow 8.0.0 及更早的版本按去掉后缀的路径写记录，读写见解记录时这些记录改记到这个账号的文件（先写好新文件，再从旧文件去掉；旧文件里没有别的记录就删除）；去掉后缀后是另一个名字的路径（`wxid_me_ab12/../wxid_bob_cd34`），以及 `db_path` 就是账号目录而 `wxid` 是别的账号目录的路径时，可能属于别的账号，不移（[#1663](https://github.com/334456777/WeFlow/issues/1663)）。

记录是模型生成的内容，不能像缓存那样重新生成，因此不跟随 `cache_path`，`cache clear` 也不删除它们。`insight clear` 删除当前账号中符合条件的记录，`cache clear-account` 删除当前账号的整个文件，见[缓存与配置](https://github.com/334456777/WeFlow/wiki/缓存与配置#缓存)。记录中含有发给模型的提示词和聊天内容，在 Linux 和 macOS 上，新建的 `insights/` 只允许所有者访问，记录文件每次写入后都只允许所有者访问。

`serve --insight` 的引擎在服务进程里添加记录，WebUI 的标为已读和删除在子进程里修改同一个文件，因此每次修改都先锁住旁边的 `<账号>.json.lock`，在锁内重新读取文件、修改、再写回；写回时先写临时文件，再改名替换，其他进程不会读到写了一半的文件（[#1137](https://github.com/334456777/WeFlow/issues/1137)）。修改时文件存在但无法解析，就把它改名为 `<账号>.json.corrupt-<YYYYMMDD-HHMMSS-毫秒>` 保留下来，在标准错误输出一条警告，再从空列表开始写入新记录，原有的记录不会被覆盖。`insight records` 只读取、不加锁，读到无法解析的文件时显示 0 条，要等下一次修改时才把它改名保留。锁住、读取或写入失败时，`insight clear`、`insight mark-read`、`insight trigger` 报错；引擎在服务里写入失败时记入日志，这条见解不推送。

WeFlow 7.0.0 及更早的版本把所有账号的记录写在 `WEFLOW_HOME/weflow-insight-records.json` 一个文件中。读写见解记录或运行 `cache clear-account`（包括 `--dry-run`）时，其中的记录按账号并入各自的文件，账号文件中已有同一 id 的记录时保留账号文件中的那条；全部写入后删除这个文件。任何一个账号文件写入失败时保留旧文件，下一次再并入；旧文件无法解析时保持原样。并入同样在账号文件的锁内进行，账号文件无法解析时按上面的规则改名保留。

每条见解记录保存生成时的 `log`：接口格式（`format`）、请求地址、实际回答的模型（`model`）、token 上限、触发原因、是否发送聊天内容和条数、系统提示词、用户提示词、模型的原始回答、最终见解、用时和时间。

## 推送

配置 `ai_insight_telegram_enabled`、`ai_insight_telegram_token` 和 `ai_insight_telegram_chat_ids`（逗号分隔）后，见解同时推送到 Telegram。推送按纯文本发送（不设 `parse_mode`），见解里的 `<`、`>`、`&` 和类似 HTML 标签的文字都原样显示。令牌或聊天 ID 缺失时给出提示，推送失败时在 stderr 以警告报告失败的聊天 ID 和原因，带 `--json` 时为 `warning` 事件。机器人令牌是请求地址的一部分，报错中不包含这个地址，因此令牌不会出现在终端、`serve --insight` 的日志和命令 API 作业的事件中。

## 隐私

启用见解后，聊天内容和可选的上下文会发送给所配置的模型服务。CLI 本身不收集数据，发送的目的地完全由 `ai_model_api_base_url` 决定，留空时为所选接口格式的官方地址。

## 测试

自动化测试使用假模型服务 `weflow-fake-model`（见[测试与基准](https://github.com/334456777/WeFlow/wiki/测试与基准#假模型服务)）：`model_api_e2e.rs` 测试两种格式的请求内容、各种错误、重试和模型列表，`insight_e2e.rs`（只在 Linux 上编译）测试连接、触发、静默扫描、`SKIP` 和足迹总结。

两种格式都在真实服务商上做过端到端验收，结果记录在 [#26](https://github.com/334456777/WeFlow/issues/26)；`serve --insight` 的后台触发和 Telegram 推送尚未在真实服务商上验证。
