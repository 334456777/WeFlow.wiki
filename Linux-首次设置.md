本页按顺序给出在 Linux x64 上开始使用 `weflow` 的步骤：安装、设置数据目录和账号、取得数据库密钥和图片密钥、确认数据库可以打开、导出聊天记录、打开网页界面。各步骤的原理、参数和排障见所链接的主题页。这些步骤在 Linux 微信 4.1.13.26 的真实账号上验证过（[#852](https://github.com/334456777/WeFlow/issues/852)）。

## 前提

- Linux x64，已安装 Linux 版微信 4.x，并在这台机器上登录过要导出的账号。图片密钥要用账号中的图片缩略图验证，因此至少收发过一张图片。
- 取数据库密钥需要以 root 运行（`sudo`），或者系统允许普通用户 ptrace（`/proc/sys/kernel/yama/ptrace_scope` 为 0）。
- Linux ARM64 构建可以读取和导出，但不能取数据库密钥，见[不支持的功能](https://github.com/334456777/WeFlow/wiki/不支持的功能#平台与验证范围)。

## 安装

从 [Releases](https://github.com/334456777/WeFlow/releases/latest) 下载 `weflow-<版本>-linux-x64.tar.gz` 和同名的 `.sha256` 文件，校验后解压，把 `weflow` 放到 `/usr/local/bin`：

```bash
sha256sum -c weflow-<版本>-linux-x64.tar.gz.sha256
tar -xzf weflow-<版本>-linux-x64.tar.gz
sudo install -m 755 weflow-<版本>-linux-x64/weflow /usr/local/bin/weflow
weflow --version
```

压缩包中是 `weflow` 程序、两份 README、`LICENSE` 和 `licenses` 文件夹（程序所含第三方代码的许可证，见[发布与 CI](https://github.com/334456777/WeFlow/wiki/发布与-CI#打包)）。放在 `/usr/local/bin` 的原因是 `sudo` 只在 `secure_path` 中查找命令，而 `~/.local/bin` 等用户目录不在其中；放在其他位置时，用 sudo 运行要写出完整路径，如 `sudo "$(command -v weflow)" key db --save`。从源码构建时，`make install` 同样安装到 `/usr/local/bin`。

需要中文输出时运行 `weflow lang zh`。这个设置保存在本人的配置中，用 sudo 运行时同样生效，见[命令参考](https://github.com/334456777/WeFlow/wiki/命令参考#语言)。

## 数据目录与账号

Linux 微信把账号数据放在 `~/xwechat_files` 下，目录布局见[微信数据目录](https://github.com/334456777/WeFlow/wiki/微信数据目录#目录布局)。

```bash
weflow db detect
weflow config set db_path ~/xwechat_files
weflow db wxid
weflow config set wxid wxid_xxxxxxxx
```

`db detect` 列出存在的候选目录，`db wxid` 列出其中的账号（去掉目录名后缀的 wxid）。数据目录不在默认位置时，用 `db scan <文件夹>` 查找。

## 数据库密钥

```bash
sudo weflow key db --save
```

数据库密钥只在微信登录、打开数据库时出现在内存中，所以命令要等微信重新启动：

1. 命令发现微信正在运行时，提示先完全退出微信。从托盘图标或微信的菜单中选择退出；桌面没有托盘（例如在 WSLg 中运行）时，可以在另一个终端运行 `pkill -x wechat`。
2. 微信退出后，重新打开微信。
3. 在登录窗口点击「进入微信」，需要时在手机上确认登录。
4. 命令取得密钥后输出「已获取数据库密钥，已保存到当前档案」。

默认最多等待 180 秒，可用 `--timeout` 调整。用 sudo 运行时，`weflow` 使用调用者本人的配置，写入的文件交还本人，所以之后以本人身份运行的命令可以直接使用这个密钥。

不用 sudo 时，命令先检查 `ptrace_scope` 和本进程的能力：`ptrace_scope` 为 1 或 2 且没有 `CAP_SYS_PTRACE` 时，在要求重启微信之前就报错；为 3 时连 root 也不能附加。各取值的处理见 [Linux x64 的实现](https://github.com/334456777/WeFlow/wiki/密钥获取#linux-x64-的实现)。

## 图片密钥

```bash
weflow key image --save
```

这一步不需要 root，以本人身份运行：命令读取 `~/.xwechat/net*/kvcomm` 等位置的缓存文件名推导密钥，再用账号的缩略图核对，恰好一组密钥能解开缩略图时才保存。用 sudo 运行时同样到本人的主目录查找 `kvcomm`，结果相同。

`key image-mem`（扫描微信内存）在 Linux 微信 4.1.13.26 上得不到图片密钥，因为这个版本的微信不把图片密钥留在进程内存中，见[验证范围](https://github.com/334456777/WeFlow/wiki/密钥获取#验证范围)。

## 确认与导出

```bash
weflow db test
weflow chat sessions
weflow export messages <会话 ID> --format html --out chat.html
```

`db test` 输出打开的账号目录（`accountDir`）即可读取，打不开时报告原因。会话 ID 是私聊对方的 wxid，或群聊的 `…@chatroom`。导出其他格式、筛选日期、连同媒体导出见[消息导出](https://github.com/334456777/WeFlow/wiki/消息导出)。带媒体导出时要注意：

- 没有在微信中打开过的图片只有缩略图，导出结果的 `thumbOnly` 计入这些图片；在微信中打开后重新导出即可得到普通尺寸的图。
- 文件消息要先在微信中下载，否则计入 `missing`。

## 网页界面

```bash
weflow serve
```

启动提示给出带令牌的地址；终端中运行时，`weflow` 用 `xdg-open` 在默认浏览器中打开它。网页第一次使用时由 `weflow` 下载，见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI)。

`weflow serve` 以本人身份运行，所以在 `ptrace_scope` 不为 0 的系统上，网页首次配置向导的「数据库密钥」一步会报 `ptrace_scope` 的权限错误。这时在终端运行 `sudo weflow key db --save`：正在运行的 `weflow serve` 会读到新保存的密钥，不需要重启服务，保存后在向导中点「验证」一步确认即可；也可以在向导中手动填写 64 位十六进制的密钥。不要用 root 运行 `weflow serve`：服务和它运行的每个命令都会带着 root 权限。向导的其他步骤见 [WebUI 使用](https://github.com/334456777/WeFlow/wiki/WebUI-使用#首次配置)。

## 遇到问题

取钥、sudo 和配置文件权限相关的报错，按现象查[故障排查](https://github.com/334456777/WeFlow/wiki/故障排查#取得密钥)。
