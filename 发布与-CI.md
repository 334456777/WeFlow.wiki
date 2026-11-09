本页说明持续集成和发布流程。工作流位于 [`.github/workflows/`](https://github.com/334456777/WeFlow/tree/main/.github/workflows)。

## 工作流

| 工作流 | 触发 | 内容 |
|---|---|---|
| `ci.yml` | 代码变动 | Linux、macOS 运行 `make ci`（rustfmt、clippy、全部测试）和 `make docs-check`；Windows x64 构建发布版、运行测试并运行一次 |
| `docs-check.yml` | 两份 README 或 CLAUDE.md 变动 | `make docs-check` |
| `web.yml` | `web/` 变动 | 契约检查、兼容性检查、i18n 检查、类型检查、测试、构建，上传 `dist/` |
| `release.yml` | 推送 tag 或手动运行 | 构建、测试、发布 |
| `web-release.yml` | 推送 `web-v<版本>` tag 或手动运行 | 发布 WebUI 到 GHCR |
| `bench.yml` | 手动运行或由 release 调用 | 见[测试与基准](https://github.com/334456777/WeFlow/wiki/测试与基准#持续基准benchyml) |

`rust-toolchain.toml` 固定 Rust 版本，本地与 CI 共用。

## 发布 weflow

`release.yml` 依次执行 build → test → release。

### 版本与 tag

- 版本号遵循语义化版本：`vMAJOR.MINOR.PATCH`，预发布版用 `-rc.1` 后缀。
- tag 一律为附注 tag。手动运行且 tag 不存在时，由 github-actions[bot] 在所选分支的最新提交上创建；已有的轻量 tag 会被拒绝。
- 正式版 tag 与根 `Cargo.toml` 的版本号不一致时只给出警告，不拦截。

### 构建

构建 6 个平台：Windows、Linux、macOS 各 x64 和 ARM64。

发布版使用 `lto = "thin"` 和 `codegen-units = 1`，并进行 PGO（[#500](https://github.com/334456777/WeFlow/issues/500)）。[`pgo-build.sh`](https://github.com/334456777/WeFlow/blob/main/.github/scripts/pgo-build.sh) 在各平台自己的 runner 上执行：

1. 编译插桩版的 `weflow` 和 `bench_account`。
2. 用固定种子生成带媒体的小型合成账号，真实数据不会进入 CI。
3. 运行训练：各格式的导出和带媒体的导出、CLI 的常用读取、`serve` 命令 API 的全部读取路由（`pgo-serve.py`）。
4. 合并 profile，用它编译发布版。

训练没有执行到的代码按冷代码优化，因此修改参数或 API 时要同步核对训练清单，单条训练失败只产生警告。

`aarch64-pc-windows-msvc` 的插桩版一启动就崩溃（rustc 的 profiler 运行时问题），按普通方式构建。

### 打包

每个压缩包包含 `weflow` 程序、`README.md`、`README.zh-CN.md` 和 `LICENSE`，并附 `.sha256` 文件。打包时文件属主设为 `0:0`，以 root 解压时不会还原无关的 UID（[#125](https://github.com/334456777/WeFlow/issues/125)）。

### 测试

在每个平台上运行测试，并由 [`release-check.sh`](https://github.com/334456777/WeFlow/blob/main/.github/scripts/release-check.sh) 校验：

- 压缩包的 SHA-256。
- 压缩包的内容完整。
- 包里的 `weflow --version` 与 tag 一致。

全部通过才发布。

### 发布说明

发布说明来自 `.github/release-notes.md`，开头的「更新日志」由 `release-changelog.sh` 生成：

- 手动运行时填写的 notes。
- 与上一个版本（按版本号大小比较，`release-previous.sh`）相比关闭的 issue，按标签分组，不含文档类。
- 没有关联 issue 的 PR。
- 新登记的 issue。

手动运行时勾选 `bench`，会在发布之后调用 `bench.yml`，测量 `bench_base` 和新 tag（[#516](https://github.com/334456777/WeFlow/issues/516)、[#601](https://github.com/334456777/WeFlow/issues/601)）：

- `bench_base` 留空时使用上一个版本，正式版对比上一个正式版。
- 已经测过的提交不重测。
- 查看页的对比链接和几行结论补进更新日志的「性能基准」一节。

## 发布 WebUI

网页与二进制分开发布（[#148](https://github.com/334456777/WeFlow/issues/148)）：

1. 提高 `web/package.json` 的 `version`。
2. 推送 tag `web-v<版本>`，或手动运行 *WebUI release*。
3. `web-release.yml` 校验版本与 `web/package.json` 一致，构建后打成 zip。
4. 用 ORAS 发布到 `ghcr.io/334456777/weflow-web:<版本>`，manifest 中注明 API 版本和最低 weflow 版本。

已发布的版本拒绝覆盖。`weflow web` 和 `serve` 从这里下载，校验方式见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI#网页的版本)。

`package.json` 的 `weflow.apiVersion` 和 `minBackendVersion` 声明需要的 API，构建时写入 `dist/weflow-web.json`。

## 第三方依赖补丁

根 `Cargo.toml` 的 `[patch.crates-io]`：

| 依赖 | 修改 | 上游合并后 |
|---|---|---|
| `heic-rs` | 补上 4:2:2、4:4:4 帧内解码 | 换回 crates.io |
| `sha2` | SHA-512 的 AVX2 后端同时启用 BMI1/BMI2（RustCrypto/hashes#940） | 换回 crates.io |

## 文档检查

`make docs-check` 运行 `crates/weflow-native/tests/docs_consistency.rs`，检查两份 README 的相对链接和锚点，以及两份 README、CLAUDE.md 中汉字旁的逗号是否为全角。Wiki 不在主仓库中，由人工同步。

## 看板

GitHub Project「WeFlow」跟踪所有 issue 和 PR 的状态。
