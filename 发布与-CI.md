本页说明持续集成和发布流程。工作流位于 [`.github/workflows/`](https://github.com/334456777/WeFlow/tree/main/.github/workflows)。

## 工作流

| 工作流 | 触发 | 内容 |
|---|---|---|
| `ci.yml` | 每个 PR，代码变动时运行下列任务，否则跳过。PR 只改 HTML 导出模板（`template.html`、`list.html`、`moments.html`）、配色 `colours.css`、`build.mjs` 和由它们生成的副本时不算代码变动：PR 的路径是它的全部改动，`html-template.yml` 提交的副本也在其中；推送到 `main` 时副本照常触发 | Linux 和 macOS（Apple Silicon 的 `macos-15`、Intel 的 `macos-15-intel`）运行 `make ci`（rustfmt、clippy、rustdoc、全部测试），Intel 的任务另以 root 运行 DTrace 从真实调用里读取密钥的测试（镜像开启 SIP 时跳过，并给出警告）；Windows x64 构建发布版、检查 API 文档、运行测试并运行一次；单独的 Ubuntu 任务运行 `make docs-check`；汇总任务 `CI passed` |
| `docs-check.yml` | 每个 PR，两份 README、CLAUDE.md、skill（`.agents/skills/`）、子智能体的定义（`.agents/agents/`）、指向它们的符号链接（`AGENTS.md`、`.claude/skills`、`.claude/agents`），或 Rust 代码和 Makefile 以外要检查注释的文件（网页、工作流、脚本、HTML 导出的模板、SVG、`.gitignore` 等配置，类型见[文档检查](https://github.com/334456777/WeFlow/wiki/发布与-CI#文档检查)）变动时运行检查，否则跳过；推送到 `main` 时这些文件变动。Rust 代码和 Makefile 的改动由 `ci.yml` 的 `make docs-check` 检查。改动 `.github/scripts`、`.github/bench`、skill 里的脚本、`ci.yml`、本工作流或 `docs_consistency` 中注释类型的两个文件时另外运行脚本测试；改动工作流（`.github/workflows/`）、shell 脚本、`.github/actionlint.yaml` 或 `.github/zizmor.yml` 时另外检查工作流和脚本 | `make docs-check`；脚本测试 `script tests`（见[测试与基准#测试分层](https://github.com/334456777/WeFlow/wiki/测试与基准#测试分层)）；`actionlint, zizmor, shellcheck`（见[工作流和脚本的检查](https://github.com/334456777/WeFlow/wiki/发布与-CI#工作流和脚本的检查)）；汇总任务 `Docs check passed` |
| `web.yml` | 每个 PR，`web/` 或合成账号（`dev_account.rs`）变动时运行下列任务，否则跳过；推送到 `main` 时这些文件变动 | 汇总任务 `WebUI passed`；契约检查、兼容性检查、i18n 检查、导出项注释检查、类型检查、测试、构建，上传 `dist/`；另一个任务对构建做冒烟测试（见 [WebUI 实现](https://github.com/334456777/WeFlow/wiki/WebUI-实现#测试)），失败时上传截图 |
| `html-template.yml` | 推送到分支时 HTML 导出模板（`template.html`、`list.html`、`moments.html`）、配色 `colours.css` 或构建脚本变动，或手动运行 | 用 Bun 生成嵌入程序的各模板的中英文两份副本，有变化就以 github-actions[bot] 提交到该分支；不做检查，副本合并进 `main` 后由 `ci.yml` 测试（见[消息导出](https://github.com/334456777/WeFlow/wiki/消息导出#模板)） |
| `release.yml` | 推送 tag 或手动运行 | 构建、测试、发布 |
| `web-release.yml` | 推送 `web-v<版本>` tag 或手动运行 | 发布 WebUI 到 GHCR |
| `bench.yml` | 手动运行、由 release 调用，或每晚的夜间运行（runner 所在电脑的计划任务在日本时间 23:25 发起，23:30 起测量） | 测量提交的性能，夜间运行把新合并的带 `bench` 标签的 PR 排进[夜间队列](https://github.com/334456777/WeFlow/wiki/测试与基准#夜间队列)并测量队列，见[测试与基准](https://github.com/334456777/WeFlow/wiki/测试与基准#持续基准benchyml) |
| `claude.yml` | 新建的 issue、评论、评审或行内评论中出现 `@claude`，或手动运行。只回应有写权限的用户；fork 的 PR 上的评审和行内评论拿不到 secret，不触发 | [`.github/claude`](https://github.com/334456777/WeFlow/tree/main/.github/claude) 用 Claude Agent SDK 运行只读的 Claude Code，以 weflow-bot[bot] 在原处回复：开始时加 👀，末尾写模型名和运行记录的链接，失败时回复「没有回答」和原因；被拒绝的工具调用写进日志。配置见 [claude.yml 的配置](https://github.com/334456777/WeFlow/wiki/发布与-CI#claudeyml-的配置) |

CI 使用的 Rust 和 Bun 版本与本地相同，见[开发指南](https://github.com/334456777/WeFlow/wiki/开发指南#工具链)。

## claude.yml 的配置

仓库的 Actions 变量都以同名环境变量交给 Claude Code，API Key 放在 secret `ANTHROPIC_API_KEY`。Claude Code 用模型别名 `opus` 回答，手动运行时可选 `sonnet`。

| 变量 | Claude API | DeepSeek |
|---|---|---|
| `ANTHROPIC_BASE_URL` | 不设 | `https://api.deepseek.com/anthropic` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL` | 不设 | `deepseek-flash[1m]` |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 不设 | `786432` |
| `CLAUDE_CODE_EFFORT_LEVEL` | `xhigh` | `max` |
| `CLAUDE_CODE_MAX_RETRIES` | `5` | `5` |

DeepSeek 一列取自它的 [Claude Code 接入文档](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code)。不设 `CLAUDE_CODE_MAX_RETRIES` 时，被拒绝的 Key 约 4 分钟后才报错。

回复由 GitHub App weflow-bot 发出：它安装在本仓库，有 issue 和 PR 的读写权限；变量 `WEFLOW_BOT_CLIENT_ID` 是它的 Client ID，secret `WEFLOW_BOT_PRIVATE_KEY` 是它的私钥。作业自己的令牌只读。

## 合并的条件

`main` 有一条 ruleset「CI 通过才能合并」，要求 GitHub Actions 给出的三项检查通过：`CI passed`、`WebUI passed`、`Docs check passed`。

- 三个工作流在每个 PR 上都运行，所以这三项检查总有结果。`changes` 任务通过 API 读取 PR 的文件列表（改名的文件包括旧路径），按上表的路径决定其余任务运行还是跳过。汇总任务在其余任务都通过或被跳过时通过，有任务失败或被取消时失败；重新运行失败的任务时，汇总任务一起重跑。每个工作流在无关的 PR 上只多出这两个几秒钟的任务。
- 不要求 PR 分支与 `main` 同步：叠层 PR 合并下层后，上层不必重跑。
- 绕过列表中只有仓库管理员角色（Repository admin）。其他人在检查通过前不能用 `gh pr merge` 或网页上的合并按钮合并 PR，直接推送到 `main` 的提交没有检查结果，推送会被拒绝。
- 仓库允许自动合并。在 PR 上开启后（`gh pr merge --auto --merge`，或网页上的 Enable auto-merge），三项检查通过时 GitHub 自动合并；每个 PR 单独开启。PR 合并后 GitHub 自动删除它的 head 分支，本地只需删除 worktree 和本地分支。
- `html-template.yml` 以 github-actions[bot] 把副本推送到 PR 分支后，新的提交不会自动运行工作流，PR 页面出现批准运行的按钮，批准后检查才有结果。副本在合并前已提交到 PR 分支，合并后 `main` 上的副本相同，`html-template.yml` 不再推送；需要推送时会被 ruleset 拒绝。
- 新增在 PR 上运行的工作流时，同样加上 `changes` 和汇总任务，并把汇总任务加进 ruleset。

## 发版步骤

一次同时发布 weflow 和 WebUI 时按以下顺序：

1. 查看现有 tag 和上次发布以来的提交，确定版本号，并决定是否勾选 `bench`。
2. 在真实账号上对比上一个发布版和要发布的 `main`：用 [`compare_commands.py`](https://github.com/334456777/WeFlow/blob/main/.agents/skills/weflow-real-account/scripts/compare_commands.py) 运行 [`release_commands.txt`](https://github.com/334456777/WeFlow/blob/main/.agents/skills/weflow-real-account/scripts/release_commands.txt) 的命令，比较两个二进制的 `--json` 输出，导出的文件另外逐字节比较。每一处不同都要对应到这一版的某个 PR，对应不上的作为 bug 修复后再发版；汇总写进发版 PR。各 PR 合并前单独验证，合在一起的行为由这一步验证（[#1537](https://github.com/334456777/WeFlow/issues/1537)）。
3. 提交发版 PR：改根 `Cargo.toml` 的 `[workspace.package] version`，运行 `cargo update -w` 刷新 `Cargo.lock`；有网页改动时，改 `web/package.json` 的 `version`，需要时改 `weflow.minBackendVersion`。发版 PR 带 `Release` 标签，历次的发版 PR 都可以按这个标签查到。
4. 这个 PR 自己的 CI 全部通过后再合并。只改版本号的 PR 同样如此，因为版本号本身会改变行为：`weflow` 的版本决定网页是否适用，版本一变，`serve_api` 的测试可能开始下载真实的网页而失败（[#381](https://github.com/334456777/WeFlow/pull/381)）。
5. 在合并后的提交上推送附注 tag `web-v<版本>`，等 `web-release.yml` 发布完成。
6. 运行 `release.yml`：

   ```sh
   gh workflow run release.yml --ref main -f tag=vX.Y.Z -f notes="…"
   ```

   tag 不存在时由 github-actions[bot] 建在 `main` 的最新提交上。`notes` 是更新日志开头这一版的概述（见下面的[发布说明](https://github.com/334456777/WeFlow/wiki/发布与-CI#发布说明)），在发版前写好，经维护者确认后填写。
7. 发布完成后，检查 `build` job 的日志中有没有 PGO 训练的警告。
8. 在 Wiki 仓库（`WeFlow.wiki.git`）的最新提交上打与这个版本同名的附注 tag 并推送，供使用旧版本的读者查看当时的文档。

网页必须先于 weflow 发布：`weflow` 的默认网页版本在编译时从 `web/package.json` 读取（[`crates/weflow-cli/build.rs`](https://github.com/334456777/WeFlow/blob/main/crates/weflow-cli/build.rs)），`serve` 启动时要能从仓库下载到这个版本。

### 补发旧版本

`release.yml` 在旧提交上运行时，`GITHUB_TOKEN` 创建 release 会得到 `HTTP 403 Resource not accessible by integration`：旧提交的 workflow 文件与默认分支不同，需要 workflows 权限。此时在分支上修改 `release.yml`，由 Actions 只负责编译，再用个人凭据在本地运行 `gh release create --verify-tag`。

修改 `release.yml` 时注意 GitHub 表达式中 `null == false` 为真，推送 tag 触发时 `inputs.x` 是 `null`，判断手动输入要加上 `github.event_name == 'workflow_dispatch'`。

### 试跑

`test.<名称>` 形式的 tag 按发版的方式执行 prepare、build、test，但不发布 Release、不创建 tag、不运行基准测试。各平台的压缩包作为这次运行的 artifact 保留 7 天（发版和试跑的构建产物都保留 7 天，正式发布的包在 Release 中）。修改发版的构建或检查后，先试跑一次：

```sh
gh workflow run release.yml --ref <分支> -f tag=test.<名称>
```

手动运行时，tag 不存在则使用 `--ref` 所选分支的最新提交。也可以推送一个 `test.<名称>` tag，此时使用 tag 指向的提交，试跑后删除这个 tag。试跑不比较 `weflow --version` 与 tag。

## 发布 weflow

`release.yml` 依次执行 prepare → licenses → build → test → release。

### 版本与 tag

- 版本号遵循语义化版本：`vMAJOR.MINOR.PATCH`，预发布版用 `-rc.1` 后缀。
- tag 一律为附注 tag。手动运行且 tag 不存在时，由 github-actions[bot] 在所选分支的最新提交上创建；已有的轻量 tag 会被拒绝。
- 正式版 tag 与根 `Cargo.toml` 的版本号不一致时只给出警告，不拦截。

### 构建

构建 6 个平台：Windows、Linux、macOS 各 x64 和 ARM64。

发布版使用 `lto = "thin"` 和 `codegen-units = 1`；其中 `weflow-cli` 按体积优化（`opt-level = "z"`），读取、解密和导出所在的 `weflow-core`、`weflow-native` 按速度优化（[#1562](https://github.com/334456777/WeFlow/pull/1562)）。发布版进行 PGO（[#500](https://github.com/334456777/WeFlow/issues/500)、[#575](https://github.com/334456777/WeFlow/pull/575)）。[`pgo-build.sh`](https://github.com/334456777/WeFlow/blob/main/.github/scripts/pgo-build.sh) 在各平台自己的 runner 上执行：

1. 编译插桩版的 `weflow` 和 `bench_account`。
2. 用固定种子生成带媒体的小型合成账号，真实数据不会进入 CI。
3. 运行训练：各格式的导出和带媒体的导出、CLI 的常用读取、`serve` 命令 API 的全部读取路由（`pgo-serve.py`）。
4. 合并 profile，用它编译发布版。

训练没有执行到的代码按冷代码优化，因此修改参数或 API 时要同步核对训练清单，单条训练失败只产生警告。

`aarch64-pc-windows-msvc` 的插桩版启动即崩溃（rustc 的 profiler 运行时问题），因此按普通方式构建。

Windows 目标静态链接 C 运行库（`+crt-static`），`weflow.exe` 只导入系统自带的 DLL，不需要 Visual C++ 可再发行组件包（[#676](https://github.com/334456777/WeFlow/issues/676)）。参数写在 [`.cargo/config.toml`](https://github.com/334456777/WeFlow/blob/main/.cargo/config.toml)。

构建需要额外的编译参数时，用 `cargo --config "target.<目标>.rustflags=['…']"` 传入，它与 `config.toml` 中的同名数组合并。环境变量 `RUSTFLAGS` 会取代 `config.toml` 中的 `rustflags`，不要用它。`pgo-build.sh` 用这种方式传 `-Cprofile-generate` 和 `-Cprofile-use`；TOML 的单引号字符串使 Windows 路径中的反斜杠无需转义。

### 打包

每个压缩包包含 `weflow` 程序、`README.md`、`README.zh-CN.md`、`LICENSE` 和 `licenses` 文件夹，并附 `.sha256` 文件。打包时文件属主设为 `0:0`，以 root 解压时不会还原无关的 UID（[#125](https://github.com/334456777/WeFlow/issues/125)）。

`licenses` 文件夹是程序中所含第三方代码的许可证（[#1111](https://github.com/334456777/WeFlow/issues/1111)），由 licenses 任务生成一次，各平台的包共用：

- [`third-party-licenses.sh`](https://github.com/334456777/WeFlow/blob/main/.github/scripts/third-party-licenses.sh) 用 cargo-about 按 [`.github/about/`](https://github.com/334456777/WeFlow/tree/main/.github/about) 的配置列出 6 个发布目标链接的全部 crate，与各自许可证的全文一起写成 `THIRD-PARTY-LICENSES.html`。
- cargo-about 只读取 crate 的元数据，并按 `about.toml` 的 `private = { ignore = true }` 跳过本仓库自己的 crate（这个设置只跳过 `publish = false` 的 crate，所以 workspace 的每个 crate 都设了 `publish = false`，新增的 crate 同样要设），下列许可文件由脚本复制：
  - 本仓库的 crate 中取自其他项目的代码，许可文件放在代码所在的文件夹：
    - SILK SDK（`silk.txt`）。
    - Windows x64 的数据库密钥获取所用的 wx_key 版本特征码和偏移量（`wx_key.txt`，MIT）。
    - macOS 和 Linux 的密钥获取（`macos_key_helper`、`linux_key_helper`）是桌面版 [hicccc77/WeFlow](https://github.com/hicccc77/WeFlow) 所附辅助程序的 Rust 重写（`weflow-desktop.txt`，CC BY-NC-SA 4.0）。
  - 向仓库加入其他项目的代码时，同时在 `licenses.hbs` 的「Code that is not a crate's own」一节和脚本中登记它的许可文件。
  - 程序内置的 C 库 Zstandard 和 mimalloc：许可文件从各自 crate 的源码复制。脚本复制许可的 crate 和许可页面列出的 crate 都要在 `Cargo.lock` 里，`.github/scripts/tests/test_third_party_licenses.py` 检查，改动 `Cargo.lock` 的 PR 上运行。SQLite 属于公有领域，清单里只有一句说明。
- `about.toml` 的 `accepted` 列出可以随程序分发的许可证。依赖的许可证不在其中或无法确定时，licenses 任务失败，发布停止：先确认这个许可证允许随二进制分发，再加进列表。
- weflow 的 JPEG 编码器沿用 IJG 的整数 DCT 和量化表的缩放方法，IJG 的许可要求随程序声明「this software is based in part on the work of the Independent JPEG Group」：两份 README 的知识产权一节和 `THIRD-PARTY-LICENSES.html` 都写有这句话。

### 测试

在每个平台上运行测试，并由 [`release-check.sh`](https://github.com/334456777/WeFlow/blob/main/.github/scripts/release-check.sh) 校验：

- 压缩包的 SHA-256。
- 压缩包的内容完整，包括 `licenses/THIRD-PARTY-LICENSES.html`。
- 包里的 `weflow --version` 与 tag 一致。
- Windows 包里的 `weflow.exe` 不导入 `VCRUNTIME*`、`MSVCP*`（`llvm-objdump -p`）。

全部通过才发布。

### 发布说明

发布说明来自 `.github/release-notes.md`，开头的「更新日志」由 `release-changelog.sh` 生成：

- 手动运行时填写的 notes：以 `### <版本>` 为小标题，说明版本的类别、是否兼容、命令 API 的版本和 WebUI 与 weflow 之间的版本要求，再按用户可感知的效果列出主要改动，每项附 PR 编号。
- 与上一个版本（按版本号大小比较，`release-previous.sh`）相比关闭的 issue，按标签分组，不含文档类。
- 没有关联 issue 的 PR。
- 新登记的 issue。

各行使用 issue 和 PR 的标题，其中代码之外的 `@名字` 放进反引号：GitHub 将发布说明中的 `@名字` 识别为提及，并把同名账号列入发布页的 Contributors，代码中的文字则不构成提及。

读取某个 PR 的 GitHub 调用失败（网络、限流、5xx）时重试两次，仍失败则带 `::error::` 中止「Write the changelog」一步，不会少列条目；编号不是 PR（直接推送的提交标题以 issue 编号结尾）的跳过。

手动运行时勾选 `bench`，会在发布之后调用 `bench.yml`，测量 `bench_base` 和新 tag（[#516](https://github.com/334456777/WeFlow/issues/516)、[#601](https://github.com/334456777/WeFlow/issues/601)）：

- `bench_base` 留空时使用上一个版本，正式版对比上一个正式版。
- 已经测过的提交不重测。
- 查看页的对比链接和几行结论补进更新日志的「性能基准」一节。
- 两个提交进入[夜间队列](https://github.com/334456777/WeFlow/wiki/测试与基准#夜间队列)，在日本时间 23:30–05:00 测量；白天发版时，这一节在夜间测完后才补上，发版流程本身不等待。

## 发布 WebUI

网页与二进制分开发布（[#148](https://github.com/334456777/WeFlow/issues/148)），与 weflow 同时发布时的顺序见[发版步骤](https://github.com/334456777/WeFlow/wiki/发布与-CI#发版步骤)。只发布网页时，提高 `web/package.json` 的 `version` 后推送 tag `web-v<版本>`，或手动运行 *WebUI release*。

`web-release.yml` 用 [`web-release-check.sh`](https://github.com/334456777/WeFlow/blob/main/.github/scripts/web-release-check.sh) 校验版本与 `web/package.json` 一致、这个版本尚未发布，构建后打成 zip，再用 ORAS 发布到 `ghcr.io/334456777/weflow-web:<版本>`。已发布的版本拒绝覆盖：只有 GHCR 明确回答没有这个版本时才继续，查询出错（网络、登录、5xx）时重试三次后中止，并在日志里给出 oras 的报错，不推送。

`package.json` 的 `weflow.apiVersion` 和 `minBackendVersion` 声明需要的 API，构建时写入 `dist/weflow-web.json` 和 manifest。`weflow web` 和 `serve` 下载时的校验方式见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI#网页的版本)。

## 第三方依赖补丁

根 `Cargo.toml` 的 `[patch.crates-io]`：

| 依赖 | 修改 | 上游合并后 |
|---|---|---|
| `heic-rs` | 补上 4:2:2、4:4:4 帧内解码；另有只在 fork 上的提速（[#1103](https://github.com/334456777/WeFlow/issues/1103)）：参考样本的可用性每块只算一次，CABAC 的判定不按解出的值分支，反量化和反变换只算残差编码记下的非零范围，反变换用 16 位的矩阵和输入，x86-64 上亮度去块滤波用 SSE2，去块按八行一条带交错处理垂直边和水平边，一致性窗口从左上角开始时解码出的平面直接交给 `Frame`、不再复制，参考样本写进调用方的缓冲区。fork 只在 SSE2 的模块里允许 `unsafe`，用于向量的读写；还检查超出 HEVC 规定的范围就会溢出的几个值（SAO 偏移缩放位数、色度 QP 偏移、位深、POC 位数、缩放矩阵），按损坏的码流报告（[#1545](https://github.com/334456777/WeFlow/issues/1545)），这项检查也只在 fork 上 | 上游发布含 4:2:2、4:4:4 修复的版本后，换回 crates.io 会失去 fork 上的提速和范围检查 |
| `sha2` | SHA-512 的 AVX2 后端同时启用 BMI1/BMI2（[RustCrypto/hashes#940](https://github.com/RustCrypto/hashes/pull/940)） | 换回 crates.io |

## 文档检查

`make docs-check` 运行 `crates/weflow-native/tests/docs_consistency/` 中的测试：

- 两份 README、CLAUDE.md、`.agents/skills/` 下各个 skill 和 `.agents/agents/` 下各个子智能体的定义中的相对链接和锚点有效。
- 这些文件中汉字旁的逗号是全角。
- 每个 skill 的 `SKILL.md` 符合 Agent Skills 格式：front matter 的 `name` 与目录名相同，由小写字母和数字以单个连字符连接，不超过 64 个字符；`description` 是一行，不超过 1024 个字符。
- 每个子智能体的定义是 Markdown 文件，front matter 的 `name` 与去掉 `.md` 的文件名相同，`name` 和 `description` 的要求与 skill 相同。
- `AGENTS.md`、`.claude/skills` 和 `.claude/agents` 检出为符号链接，见[开发指南#Windows 上的符号链接](https://github.com/334456777/WeFlow/wiki/开发指南#windows-上的符号链接)。
- 代码注释符合[开发指南#注释与文档](https://github.com/334456777/WeFlow/wiki/开发指南#注释与文档)的写法（`comments.rs`）：汉字旁的逗号、句号、冒号、分号和括号是全角（句号和冒号只看汉字之后）；同一段注释中前一行以汉字结尾时，后一行不以汉字开头，标题行除外；整行的注释不超过 120 列显示宽度，前 120 列中没有空格或中文标点可以断开的行（如很长的网址）除外。

检查注释的文件与 weflow-trim-prose 的 `list_comments.py` 列出的类型相同，包括还没有加入版本控制、也没有被忽略的文件，跳过 `vendor/`、`web/contract/`、`contract.gen.ts` 和模板生成的副本。注释按各语言的语法识别（`comments/syntax.rs`）：字符串、正则表达式、heredoc 和 YAML 块标量中的 `//`、`#`、`<!--` 不算注释，工作流中 `run:` 的块按 shell 脚本识别；行内代码、链接的目标、网址和代码块不检查。检查只报告，不自动改写。

Wiki 不在主仓库中，由人工同步。

## 工作流和脚本的检查

`docs-check.yml` 的作业 `actionlint, zizmor, shellcheck`（[#1404](https://github.com/334456777/WeFlow/issues/1404)）运行 [`.github/scripts/workflow-lint.sh`](https://github.com/334456777/WeFlow/blob/main/.github/scripts/workflow-lint.sh)，依次用三个工具检查，有一个报告问题就失败：

| 工具 | 检查 | 版本 |
|---|---|---|
| actionlint | 工作流的语法和表达式，并对 `run:` 里的脚本调用 shellcheck | 1.7.12 |
| zizmor | 工作流的安全问题，如不可信的输入进入 `run:`、权限过宽、检出时留下令牌、缓存投毒；作业给了 `GH_TOKEN`，需要联网的审计也运行 | 1.33.1 |
| shellcheck | 受版本控制的 `*.sh` | 0.11.0 |

- 三个工具从各自在 GitHub 上的官方发布物下载，按脚本里写明的 SHA-256 核对（Linux 和 macOS 的 x86_64、arm64），缓存在 `~/.cache/weflow-lint`。shellcheck 用下载的版本，不用 runner 自带的。升级三个工具按 skill weflow-upgrade。
- 本地运行 `bash .github/scripts/workflow-lint.sh`，Windows 上在 WSL 里运行；设了 `GH_TOKEN` 时 zizmor 也做需要联网的审计。
- 有意放过的报告写在配置（`.github/actionlint.yaml`、`.github/zizmor.yml`）或行内的 `# zizmor: ignore[…]`、`# shellcheck disable=…` 中，每处的注释写明原因。现在放过的有：`bench.yml` 里调用 Git 的 bash 的 `shell: cmd`，`claude.yml` 的 `issue_comment` 触发，`release.yml` 以 `./` 调用 `bench.yml`，以及 `release-changelog.sh` 里 GraphQL 查询的变量和有意按空白拆开的 PR 列表。

工作流的写法：

- 第三方的 action 固定到提交，行尾注释版本号；`actions/*` 用大版本的 tag（`.github/zizmor.yml` 的 `unpinned-uses`）。仓库不用 Dependabot，升级按 weflow-upgrade 手动做。
- `actions/checkout` 都写明 `persist-credentials`：默认为 `false`；之后要用检出时留下的令牌推送的检出写 `true` 并注明用途，即 `bench.yml` 的两处 gh-pages 检出、`html-template.yml` 和 `release.yml` 的 release 作业。
- 工作流级的 `permissions` 只给 `contents: read`（`claude.yml` 为 `{}`），写权限写在需要它的作业上。
- 调用本仓库的工作流（`release.yml` 调用 `bench.yml`）时，调用的作业给出的权限不少于被调用的工作流各处要求的权限，否则调用方的工作流文件无效，每次运行一开始就失败（startup failure），不论输入是什么。`.github/scripts/tests/test_workflow_permissions.py` 核对这一点（[#1504](https://github.com/334456777/WeFlow/issues/1504)）。
- 发版不恢复 Actions 缓存（[#1506](https://github.com/334456777/WeFlow/issues/1506)）：`release.yml` 的 build 和 test 每次从头编译，`web-release.yml` 每次下载 Bun 和依赖的包。在 `main` 上运行的工作流都能往 `main` 的缓存里存东西，包括由评论触发的 `claude.yml`；`main` 的缓存对所有分支和 tag 可见，发版找不到完全相同的 key 时按前缀取最新的一条，存进去的内容就会进入发布物。zizmor 报的 cache-poisoning 因此不放过。
