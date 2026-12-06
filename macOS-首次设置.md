本页按顺序给出在 macOS 上开始使用 `weflow` 的步骤：安装、设置数据目录和账号、取得数据库密钥和图片密钥、确认数据库可以打开、导出聊天记录、打开网页界面。各步骤的原理、参数和排障见所链接的主题页。`db detect`、`db wxid`、数据库取钥、`key image` 和读取导出已在 macOS 15 上的微信 4.2.0（Intel）真实账号上验证过；Apple Silicon 尚未在真实微信上实测（[#999](https://github.com/334456777/WeFlow/issues/999)）。

## 前提

- macOS，已安装 Mac 版微信 4.x，并在这台 Mac 上登录过要导出的账号。图片密钥要用账号中的图片缩略图验证，因此至少收发过一张图片。
- 取数据库密钥要用 `sudo` 运行：WeFlow 在登录时从微信进程读取密钥（ARM64 通过 `ptrace` 附加，Intel 使用系统自带的 DTrace）。Intel Mac 还需要用 `csrutil status` 确认 SIP 已关闭，修改 SIP 后要重启；DTrace 位于 `/usr/sbin/dtrace`。系统拒绝附加或 DTrace 权限不足时的处理见 [macOS 排障](https://github.com/334456777/WeFlow/wiki/密钥获取#macos-排障)。
- Intel Mac 使用 DTrace 读取数据库密钥；Apple Silicon 的 ARM64 路径尚未在真实微信上实测。取图片密钥与架构无关。同一账号在不同设备上的数据库密钥不同，其他电脑上取得的密钥打不开这台 Mac 上的数据库。

## 安装

从 [Releases](https://github.com/334456777/WeFlow/releases/latest) 下载与处理器对应的压缩包和同名的 `.sha256` 文件：Apple Silicon 为 `weflow-<版本>-macos-arm64.tar.gz`，Intel 为 `weflow-<版本>-macos-x64.tar.gz`。在下载目录中打开「终端」，校验后解压，把 `weflow` 放到 `/usr/local/bin`（以 Apple Silicon 为例）：

```bash
shasum -a 256 -c weflow-<版本>-macos-arm64.tar.gz.sha256
tar -xzf weflow-<版本>-macos-arm64.tar.gz
sudo mkdir -p /usr/local/bin
sudo install -m 755 weflow-<版本>-macos-arm64/weflow /usr/local/bin/weflow
weflow --version
```

压缩包中是 `weflow` 程序、两份 README、`LICENSE` 和 `licenses` 文件夹（程序所含第三方代码的许可证，见[发布与 CI](https://github.com/334456777/WeFlow/wiki/发布与-CI#打包)）。`/usr/local/bin` 在 macOS 默认的 `PATH` 中（见 `/etc/paths`），新装的系统上可能还没有这个目录，所以先创建。从源码构建时，`make install` 同样安装到 `/usr/local/bin`。

用浏览器下载的压缩包带有隔离属性（`com.apple.quarantine`），解压和 `install` 都会把它带到 `weflow` 上。`weflow` 没有用开发者证书签名，也没有经过 Apple 公证，开启 Gatekeeper 时，macOS 拒绝运行带隔离属性的这类程序。核对校验和之后，去掉这个文件的隔离属性：

```bash
sudo xattr -d com.apple.quarantine /usr/local/bin/weflow
```

在终端中用 `curl -LO <下载地址>` 下载的文件没有隔离属性，不需要这一步。

需要中文输出时运行 `weflow lang zh`。这个设置保存在本人的配置中，用 sudo 运行时同样生效，见[命令参考](https://github.com/334456777/WeFlow/wiki/命令参考#语言)。

## 数据目录与账号

Mac 版微信 4.x 把账号数据放在微信的容器中，即 `~/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files`，目录布局见[微信数据目录](https://github.com/334456777/WeFlow/wiki/微信数据目录#目录布局)。

```bash
weflow db detect
weflow config set db_path ~/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files
weflow db wxid
weflow config set wxid wxid_xxxxxxxx
```

`db detect` 检查上面这个目录，`db wxid` 列出其中的账号（去掉目录名后缀的 wxid）。数据目录不在默认位置时，用 `db scan <文件夹>` 查找。这个目录在微信的容器中，系统询问是否允许「终端」访问其他 App 的数据时，选择允许。

## 数据库密钥

```bash
sudo weflow key db --save
```

macOS 上命令不等待微信重启，而是直接在当前运行的微信主进程上准备捕获，所以运行命令前微信应停留在登录窗口：

1. 打开微信，停在登录窗口，不要登录。微信已经登录时，用 Command + Q 完全退出（只关闭窗口不会退出），再重新打开。
2. 运行上面的命令。捕获准备好之后（ARM64 是断点，Intel 是 DTrace 探针），才提示在登录窗口点击「进入微信」。
3. 在登录窗口点击「进入微信」，需要时在手机上确认登录。
4. 命令取得密钥后输出「已获取数据库密钥，已保存到当前档案」。

默认最多等待 180 秒，可用 `--timeout` 调整。没有运行微信时，命令报 `WeChat process not found`。用 sudo 运行时，`weflow` 使用调用者本人的配置（`~/Library/Application Support/weflow`），写入的文件交还本人，所以之后以本人身份运行的命令可以直接使用这个密钥，规则见 [Linux x64 的实现](https://github.com/334456777/WeFlow/wiki/密钥获取#linux-x64-的实现) 中的 sudo 一项（Linux 和 macOS 相同）。

不用 sudo 时，命令在提示登录之前就报 `permission denied: cannot attach to WeChat`（Intel 的 DTrace 同样需要 root）。用 sudo 运行仍报这个错误，或报 `DTrace requires additional privileges`、`could not enable tracing` 时，用 `csrutil status` 确认 SIP 已关闭，修改后重启。ARM64 上若报 `cannot find where WeChat takes its database key`、`cannot hook WeChat`，**不要连续重试**：macOS 和微信对反复挂钩比较敏感，可能触发系统级的拦截。按 `原因：` 一行对照 [macOS 排障](https://github.com/334456777/WeFlow/wiki/密钥获取#macos-排障)，必要时按其中的恢复步骤处理。

## 图片密钥

```bash
weflow key image --save
```

这一步不需要 root，以本人身份运行：命令读取微信容器中 `Documents/app_data/net*/kvcomm` 的缓存文件名推导密钥，再用账号的缩略图验证，只保存验证通过的一组。它不访问微信进程，微信是否在运行都可以。用 sudo 运行时同样到本人的主目录查找，结果相同。

在 macOS 微信 4.2.0（Intel）的一个真实账号上，`key image` 经 25 张缩略图验证后得到的密钥与同一账号在 Windows 上的图片密钥相同；`key image-mem`（扫描微信内存）在这个版本上得不到图片密钥（[#875](https://github.com/334456777/WeFlow/issues/875)），见[验证范围](https://github.com/334456777/WeFlow/wiki/密钥获取#验证范围)。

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

启动提示给出带令牌的地址；终端中运行时，`weflow` 用 `open` 在默认浏览器中打开它。网页第一次使用时由 `weflow` 下载，见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI)。

`weflow serve` 以本人身份运行，所以网页首次配置向导的「数据库密钥」一步会报 `permission denied` 的权限错误。这时让微信停在登录窗口，在终端运行 `sudo weflow key db --save`：正在运行的 `weflow serve` 会读到新保存的密钥，不需要重启服务，保存后在向导中点「验证」一步确认即可；也可以在向导中手动填写 64 位十六进制的密钥。不要用 root 运行 `weflow serve`。向导的其他步骤见 [WebUI 使用](https://github.com/334456777/WeFlow/wiki/WebUI-使用#首次配置)。

## 遇到问题

取钥、sudo 和配置文件权限相关的报错，按现象查[故障排查](https://github.com/334456777/WeFlow/wiki/故障排查#取得密钥)；macOS 取数据库密钥的报错形式、恢复步骤和诊断对照见 [macOS 排障](https://github.com/334456777/WeFlow/wiki/密钥获取#macos-排障)。
