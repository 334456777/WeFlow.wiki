本页按顺序给出在 Windows 上开始使用 `weflow` 的步骤：安装、设置数据目录和账号、取得数据库密钥和图片密钥、确认数据库可以打开、导出聊天记录、打开网页界面。各步骤的原理、参数和排障见所链接的主题页。数据库取钥在 Windows x64 微信 4.1.13.65 上实测过，`key image` 在一个 Windows 真实账号上验证过，见[平台与验证范围](https://github.com/334456777/WeFlow/wiki/不支持的功能#平台与验证范围)。

## 前提

- Windows x64，已安装 Windows 版微信 4.x，并在这台电脑上登录过要导出的账号。图片密钥要用账号中的图片缩略图验证，因此至少收发过一张图片。
- 取数据库密钥需要管理员终端：在开始菜单中右键 PowerShell 或「终端」，选择「以管理员身份运行」。其他步骤在普通终端中运行即可。
- Windows ARM64 构建可以读取、导出和取图片密钥，但不能取数据库密钥，见[不支持的功能](https://github.com/334456777/WeFlow/wiki/不支持的功能#平台与验证范围)。

## 安装

从 [Releases](https://github.com/334456777/WeFlow/releases/latest) 下载 `weflow-<版本>-windows-x64.zip` 和同名的 `.sha256` 文件，在下载目录中打开 PowerShell，校验后解压：

```powershell
(Get-FileHash .\weflow-<版本>-windows-x64.zip).Hash -eq (Get-Content .\weflow-<版本>-windows-x64.zip.sha256).Split()[0]
Expand-Archive .\weflow-<版本>-windows-x64.zip -DestinationPath .
```

第一条命令输出 `True` 表示校验通过（`Get-FileHash` 默认计算 SHA-256）。发布页还为每个压缩包附有构建来源证明，安装 [GitHub CLI](https://cli.github.com/) 后，`gh attestation verify weflow-<版本>-windows-x64.zip --repo 334456777/WeFlow` 同时验证文件的完整性和构建来源。

压缩包中是 `weflow.exe`、两份 README、`LICENSE` 和 `licenses` 文件夹（程序所含第三方代码的许可证，见[发布与 CI](https://github.com/334456777/WeFlow/wiki/发布与-CI#打包)）。`weflow.exe` 静态链接 C 运行库，不需要安装 Visual C++ 可再发行组件包，见[发布与 CI](https://github.com/334456777/WeFlow/wiki/发布与-CI#构建)。把它放到一个固定的文件夹，并把这个文件夹加入本人的 `Path`：

```powershell
$dir = "$env:LOCALAPPDATA\Programs\weflow"
New-Item -ItemType Directory -Force $dir | Out-Null
Copy-Item .\weflow-<版本>-windows-x64\weflow.exe $dir
[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path', 'User') + ";$dir", 'User')
```

新的 `Path` 在之后打开的终端中生效，在新终端中运行 `weflow --version` 确认。以本人账户提升的管理员终端读取的也是本人的 `Path`，因此同样能直接运行 `weflow`。升级时用新版本的 `weflow.exe` 覆盖这个文件夹中的旧文件，`Path` 不需要再改；正在运行的 `weflow serve` 占用着这个文件，要先停止。从源码构建时，`make install` 把 `weflow.exe` 安装到 `%USERPROFILE%\.cargo\bin`，这个文件夹已由 rustup 加入 `Path`。

需要中文输出时运行 `weflow lang zh`，见[命令参考](https://github.com/334456777/WeFlow/wiki/命令参考#语言)。

## 数据目录与账号

Windows 微信默认把账号数据放在「文档」下的 `xwechat_files`，目录布局见[微信数据目录](https://github.com/334456777/WeFlow/wiki/微信数据目录#目录布局)。

```powershell
weflow db detect
weflow config set db_path "$env:USERPROFILE\Documents\xwechat_files"
weflow db wxid
weflow config set wxid wxid_xxxxxxxx
```

`db detect` 检查用户目录下的 `Documents\xwechat_files` 和 `Documents\WeChat Files`，列出其中存在的目录。`WeChat Files` 是微信 3.x 的目录，数据库层不支持读取，`db_path` 应设为 `xwechat_files`。`db wxid` 列出其中的账号（去掉目录名后缀的 wxid）。在微信的设置中把文件存储位置改到其他文件夹（例如另一块磁盘），或者「文档」文件夹被重定向到别处时，`db detect` 找不到数据目录，这时用 `db scan <文件夹>` 列出某个文件夹下的账号目录，再把这个文件夹设为 `db_path`，见[账号检测](https://github.com/334456777/WeFlow/wiki/命令参考#账号检测)。

## 数据库密钥

在管理员终端中运行：

```powershell
weflow key db --save
```

数据库密钥只在微信登录、打开数据库时出现在内存中，所以命令要等微信重新启动：

1. 命令发现微信正在运行时，提示先完全退出微信：右键任务栏右下角托盘中的微信图标，选择「退出微信」。只关闭窗口不会退出微信。
2. 微信退出后，重新打开微信。
3. 在登录窗口点击「进入微信」，需要时在手机上确认登录。
4. 命令取得密钥后输出「已获取数据库密钥，已保存到当前档案」。

默认最多等待 180 秒，可用 `--timeout` 调整。命令以调试器的方式连接微信进程、在登录时读取密钥，读取后撤除断点并断开连接，不修改微信，见 [Windows x64 的实现](https://github.com/334456777/WeFlow/wiki/密钥获取#windows-x64-的实现)。

WeFlow 的配置在当前 Windows 账户的 `%APPDATA%\weflow` 下（见[缓存与配置](https://github.com/334456777/WeFlow/wiki/缓存与配置)）。管理员终端由本人账户提升（UAC 只要求确认）时，密钥存进本人的配置，之后在普通终端中运行的命令直接使用它。UAC 要求输入另一个管理员账户的密码时，提升后的终端以那个账户运行，密钥会存进那个账户的配置；这时先不带 `--save` 运行 `weflow key db`，再在本人的终端中用 `weflow config set decrypt_key <密钥>` 保存。

报 `permission denied: cannot open the WeChat process` 时，终端没有管理员权限、安全软件拦截了调试器连接，或者微信本身以管理员身份运行。`weflow.exe` 没有代码签名，安全软件可能拦截它：确认文件来自发布页并核对校验和后，只对这个文件放行。各种报错的处理见[故障排查](https://github.com/334456777/WeFlow/wiki/故障排查#取得密钥)。

## 图片密钥

```powershell
weflow key image --save
```

这一步不需要管理员权限：命令读取 `%APPDATA%\Tencent\xwechat\net*\kvcomm` 中的缓存文件名推导密钥，再用账号的缩略图核对，恰好一组密钥能解开缩略图时才保存。它不访问微信进程，微信是否在运行都可以。原理和错误码见[图片密钥](https://github.com/334456777/WeFlow/wiki/密钥获取#图片密钥)。

不加 `--save` 时，命令输出密钥而不保存。输出中 `image_xor_key`、`image_aes_key` 两行的名称就是配置项的名称，可以用 `weflow config set` 逐项保存：

```powershell
weflow config set image_xor_key <XOR 密钥>
weflow config set image_aes_key <AES 密钥>
```

## 确认与导出

```powershell
weflow db test
weflow chat sessions
weflow export messages <会话 ID> --format html --out chat.html
```

`db test` 输出打开的账号目录（`accountDir`）即可读取，打不开时报告原因。会话 ID 是私聊对方的 wxid，或群聊的 `…@chatroom`。导出其他格式、筛选日期、连同媒体导出见[消息导出](https://github.com/334456777/WeFlow/wiki/消息导出)。带媒体导出时要注意：

- 没有在微信中打开过的图片只有缩略图，导出结果的 `thumbOnly` 计入这些图片；在微信中打开后重新导出即可得到普通尺寸的图。
- 文件消息要先在微信中下载，否则计入 `missing`。

## 网页界面

```powershell
weflow serve
```

启动提示给出带令牌的地址；终端中运行时，`weflow` 在默认浏览器中打开它。网页第一次使用时由 `weflow` 下载，见 [WebUI](https://github.com/334456777/WeFlow/wiki/WebUI)。

网页首次配置向导的「数据库密钥」一步由服务端运行 `key db --save`，权限与启动 `weflow serve` 的终端相同，所以要在向导中取数据库密钥时，从管理员终端启动 `weflow serve`。这一步报 `permission denied` 时，也可以另开一个管理员终端运行 `weflow key db --save`：正在运行的 `weflow serve` 会读到新保存的密钥，不需要重启服务，保存后在向导中点「验证」一步确认即可；也可以在向导中手动填写 64 位十六进制的密钥。向导的其他步骤见 [WebUI 使用](https://github.com/334456777/WeFlow/wiki/WebUI-使用#首次配置)。

Windows x64 上 `weflow serve` 默认开启原图自动下载：挂钩微信，使白名单中的会话下载原图。白名单为空时不下载任何会话，`serve_image_auto_download` 设为 `false` 时关闭，见[原图自动下载](https://github.com/334456777/WeFlow/wiki/平台辅助程序#原图自动下载)。

## 遇到问题

取钥、数据目录和配置相关的报错，按现象查[故障排查](https://github.com/334456777/WeFlow/wiki/故障排查)。
