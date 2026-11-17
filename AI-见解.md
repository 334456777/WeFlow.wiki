本页说明 AI 见解（灵感信箱）的实现。相关代码：[`insight.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/insight.rs)、[`services/insight.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/services/insight.rs)、[`weibo.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-core/src/weibo.rs)。

## 运行方式

`weflow serve --insight` 与 API 一起运行见解引擎，每条生成的见解输出到 stderr，带 `--json` 时为 JSON 行。桌面版的通知弹窗没有对应实现。

命令行入口：

| 命令 | 作用 |
|---|---|
| `insight test` | 测试模型连接 |
| `insight trigger [会话 ID]` | 强制为第一个符合条件的私聊生成一条见解，给出会话 ID 时为这个会话生成 |
| `insight scan` | 执行一次静默扫描 |
| `insight records` | 列出记录，最新在前；`--keyword`、`--session`、`--start`、`--end`（Unix 秒）筛选，`--limit`、`--offset` 分页 |
| `insight get <ID>`、`insight mark-read <ID>` | 读取一条记录；标为已读 |
| `insight clear` | 删除记录；`--session`、`--start`、`--end` 限定范围，不带时全部删除 |
| `insight today-stats` | 当日触发次数，只在运行中的 `serve --insight` 内有意义 |
| `insight footprint` | 足迹统计，`--start`、`--end` 是本地时间的 `YYYY-MM-DD` |
| `insight footprint-summary <JSON>` | 足迹的 AI 总结，JSON 为 `{rangeLabel, summary, privateSegments, mentionGroups}` |

## 触发条件

| 触发 | 说明 |
|---|---|
| 静默（`silence`） | 扫描长时间没有联系的会话（`runSilenceScan`），`serve --insight` 启动 3 分钟后第一次扫描，之后默认每 4 小时一次，静默默认 3 天算长时间没有联系 |
| 活动 | 分析最近的活动，每次调用最多处理一个会话，遵守冷却时间（`analyzeRecentActivity`），`serve --insight` 每 5 秒检查一次，冷却时间默认 120 分钟 |

只有 `ai_insight_enabled` 为 `true` 时引擎才工作，`insight scan` 同样受这个开关限制，`insight test` 和 `insight trigger` 不受限制。可以处理的会话由 `aiInsightFilterMode` 和 `aiInsightFilterList` 决定：`blacklist` 时排除名单中的会话，其他取值都按 `whitelist` 处理，只处理名单中的会话，因此没有配置名单时，这两种触发都不会生成见解。这些配置键的完整列表见[缓存与配置](https://github.com/334456777/WeFlow/wiki/缓存与配置#其他配置键)。

## 生成

`generateInsightForSession` 按以下部分组装提示词：

1. 静默信息：触发原因和静默天数。
2. 最近的聊天内容。
3. 可选的朋友圈内容。
4. 可选的社交内容：绑定 UID 的公开微博。
5. 提问部分。

最近的聊天内容、朋友圈和微博默认都不发送，要分别用 `aiInsightAllowContext`、`aiInsightAllowMomentsContext`、`aiInsightAllowSocialContext` 开启。

默认提示词跟随 CLI 的语言，`aiInsightSystemPrompt` 可以替换它。模型调用使用 OpenAI 兼容的 API，相关配置为 `ai_model_api_base_url`、`ai_model_api_key`、`ai_model_api_model`（默认 `gpt-4o-mini`）和 `ai_model_api_max_tokens`，保存在配置档案中。

`config profiles` 只显示 API Key 是否已设置，不显示其内容。

未配置 API Key 时，`insight test` 按错误处理：`success` 为 `false`，退出码非零。

## 推送

配置 `aiInsightTelegramEnabled`、`aiInsightTelegramToken` 和 `aiInsightTelegramChatIds`（逗号分隔）后，见解同时推送到 Telegram。令牌或聊天 ID 缺失时给出提示，推送失败时在 stderr 报告失败的聊天 ID 和原因。机器人令牌是请求地址的一部分，报错中不包含这个地址，因此令牌不会出现在终端、`serve --insight` 的日志和命令 API 作业的 `stderr` 事件中。

## 隐私

启用见解后，聊天内容和可选的上下文会发送给所配置的模型服务。CLI 本身不收集数据，发送的目的地完全由 `ai_model_api_base_url` 决定。

与真实服务商的对接验证仍在跟踪（[#26](https://github.com/334456777/WeFlow/issues/26)）。测试使用本地的假 HTTP 服务器（`crates/weflow-core/tests/insight_e2e.rs`）。
