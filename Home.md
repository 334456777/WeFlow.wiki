`weflow` 是 [WeFlow](https://github.com/hicccc77/WeFlow) 后端的 Rust 原生命令行版本，直接在终端读取、分析和导出本地的微信 4.0 及以上版本聊天记录。

- 默认输出便于阅读的文本（对齐的 `键: 值` 和表格；错误写到 stderr）。加 `--json` 则在 stdout 输出一个 JSON 文档（`{"success": true, "data": ...}`），方便脚本处理。
- 会话、消息、联系人、朋友圈，私聊/群聊统计分析，年度报告与双人报告。
- 消息导出支持 9 种格式：`txt`、`json`、`arkme-json`、`chatlab`、`chatlab-jsonl`、`excel`、`weclone`、`html`、`sql`。
- 图片（`.dat` 解密）、语音（SILK → WAV）、视频查找、表情。
- 所有命令的 HTTP 接口（`serve`）、消息推送、AI 见解。
- `serve` 在 `/ui/` 下提供网页界面（WebUI，[详情](WebUI#网页)）。
- `--help`、参数错误、运行错误和生成的文本默认跟随系统语言(中文或英文);`./weflow lang en|zh` 可保存选择。

## 构建

```bash
make release
cp target/release/weflow .
./weflow --help
```

## 切换中英文

```bash
./weflow lang zh
```

语言会影响 `--help`、参数错误、运行时错误和生成的文本;JSON 键和错误码仍为英文。完整的优先级见 [命令参考](命令参考#语言)。

## CLI 不支持的功能

WeFlow Rust CLI ~~因为本人技艺不精湛所以~~**只读**数据库，不会修改微信数据库~~有些锅我不背~~，会修改微信数据库的命令(`chat update-message`、`chat delete-message`、
`chat anti-revoke`、`chat mark-read`、`sns block-delete`、`sns delete`)设计为占位符，另有一些 WeFlow 桌面端的功能缺失
(语音转文字、弹窗等桌面进程功能)。

详细清单见 [不支持的功能](不支持的功能)

## 页面

**上手**

- [首次设置](首次设置)

**命令行**

- [命令参考](命令参考)
- [消息导出](消息导出)
- [缓存与配置](缓存与配置)

**密钥**

- [Windows 数据库密钥](密钥-Windows)
- [图片密钥](密钥-图片)
- [macOS 密钥排障](密钥-macOS排障)

**服务与网页**

- [命令 API](命令-API)
- [进程内读取](进程内读取)
- [WebUI](WebUI)

**工程**

- [架构](架构)
- [测试与基准](测试与基准)
- [不支持的功能](不支持的功能)
- [后端覆盖率](后端覆盖率)

**其他**

- [免责声明](免责声明)
