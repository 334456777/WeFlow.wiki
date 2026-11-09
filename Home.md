本 Wiki 是 WeFlow 的技术文档，内容包括项目的使用方式、设计方式和所遵循的原则。

## 核心原则

**只读。** WeFlow 从不写入微信的文件。数据库通过只读 VFS 打开，会修改数据库的命令一律拒绝。原因是微信同时打开着这些数据库，写入可能损坏它们，SQLCipher 文件也需要逐页重新加密。

**明文不落盘。** 数据库页在内存中按需解密。解密后的图片和解码后的语音是 WeFlow 自己的缓存，由 `weflow cache` 管理。密钥不写入缓存；为避免重复校验，只保存无法反推密钥的单向指纹。

**运行中的微信不影响结果。** 每次查询都在一致的快照上进行。微信在读取期间做 checkpoint 时，查询在新快照上重新执行，不会混合两个时间点的数据。

**不依赖闭源组件。** 数据库层、WXGF 解码、朋友圈的 ISAAC-64 都是 Rust 实现，不加载 `wcdb_api`，也不需要 ffmpeg。尚未完成替换的平台辅助程序列在[平台辅助程序](https://github.com/334456777/WeFlow/wiki/平台辅助程序)中。

**命令行与 HTTP 行为一致。** HTTP 路由由命令树生成，响应就是命令的 `--json` 输出。高频读取在服务进程内执行，有测试逐字节比较两者。

**结果可比。** 消息解码和各导出格式的文本与桌面版保持一致，以便对照。

**用测量决定优化。** 是否增加进程内路由、线程数上限、页大小等决定都依据实测数据，基准结果长期保存，见[测试与基准](https://github.com/334456777/WeFlow/wiki/测试与基准)。

## 系统总览

```mermaid
flowchart LR
    CLI["weflow 命令行"] --> Reads["类型化读取与服务层<br/>weflow-core"]
    Serve["weflow serve"] -->|"/api/ 进程内"| Reads
    Serve -->|"其他路由，子进程"| CLI
    Web["WebUI"] -->|HTTP / SSE| Serve
    Reads --> Native["只读数据库层<br/>weflow-native"]
    Reads --> Silk["SILK 解码<br/>weflow-silk"]
    Native --> VFS["按需解密的 VFS"]
    VFS --> DB[("微信数据库<br/>db_storage")]
    Reads --> Files[("媒体文件<br/>msg/")]
```

各 crate 的职责和数据流见[架构](https://github.com/334456777/WeFlow/wiki/架构)。

## 阅读路径

| 目的 | 从这里开始 |
|---|---|
| 第一次使用 | [README 的首次设置](https://github.com/334456777/WeFlow/blob/main/README.zh-CN.md#首次设置与导出必要步骤) |
| 查某条命令的行为 | [命令参考](https://github.com/334456777/WeFlow/wiki/命令参考) |
| 查 `chat`、`image`、`video`、`biz` 的参数 | [聊天与媒体命令](https://github.com/334456777/WeFlow/wiki/聊天与媒体命令) |
| 导出聊天记录，或了解输出格式 | [消息导出](https://github.com/334456777/WeFlow/wiki/消息导出) |
| 用脚本或其他程序调用 WeFlow | [命令 API](https://github.com/334456777/WeFlow/wiki/命令-API) |
| 确认某个功能是否可用 | [不支持的功能](https://github.com/334456777/WeFlow/wiki/不支持的功能) |
| 取得数据库或图片密钥失败 | [密钥获取](https://github.com/334456777/WeFlow/wiki/密钥获取) |
| 了解微信的数据如何存放 | [微信数据目录](https://github.com/334456777/WeFlow/wiki/微信数据目录) → [数据库解密](https://github.com/334456777/WeFlow/wiki/数据库解密) → [消息存储与读取](https://github.com/334456777/WeFlow/wiki/消息存储与读取) |
| 修改后端 | [架构](https://github.com/334456777/WeFlow/wiki/架构) → [服务端实现](https://github.com/334456777/WeFlow/wiki/服务端实现) |
| 了解网页各页面的功能 | [WebUI 使用](https://github.com/334456777/WeFlow/wiki/WebUI-使用) |
| 搭建开发环境、提交改动 | [开发指南](https://github.com/334456777/WeFlow/wiki/开发指南) |
| 修改网页 | [WebUI 实现](https://github.com/334456777/WeFlow/wiki/WebUI-实现) |
| 运行测试或测量性能 | [测试与基准](https://github.com/334456777/WeFlow/wiki/测试与基准) |
| 发布版本 | [发布与 CI](https://github.com/334456777/WeFlow/wiki/发布与-CI) |
