# 在 Mac 上使用研习室

[下载预览版与 SHA-256 校验文件](https://github.com/CHNragdoll/yanxishi/releases/tag/mac-v1.0.0-preview.3)

支持 macOS 14 及以上的 Apple 芯片 Mac。两版共用本机账号和学习记录。切换时请先按 ⌘Q 完全退出另一版。

## 选择安装包

- 轻量版直接下载带 Lite 的 DMG。打开资料时按需联网下载。在「下载 → 离线书库」可以按科目预存，或选择「后台下载全部」。离开下载页后任务继续，退出后可手动续传。整科原卷与逐题练习分开下载。全部书库约 4.83 GB，不含在线播放的演示视频。
- 完整本地版下载 .part01、.part02、.part03 三份及 Join-Yanxishi.zip。解压后把 Join-Yanxishi.command 与三份分卷放在同一目录。核实来源后双击工具，等待校验通过后打开 DMG。请预留约 18 GB。也可在下载目录用以下命令合并，已有同名文件时请先确认是否需要保留。

```sh
(set -C; cat Yanxishi-1.0.0-preview.3-arm64.dmg.part0{1,2,3} > Yanxishi-1.0.0-preview.3-arm64.dmg)
```

## 首次打开

在终端键入 `shasum -a 256 `，把 DMG 拖入终端后回车。将输出的摘要与对应 .sha256 文件核对。打开 DMG，将应用拖入「应用程序」，推出磁盘映像，再从「应用程序」启动。

此预览版采用本地临时签名，没有 Developer ID 签名和 Apple 公证。仅在确认文件来源、校验无误且 macOS 仅提示无法验证开发者时，首次尝试打开后进入「系统设置 → 隐私与安全性」，找到对应应用并选择「仍要打开」。若提示损坏、恶意软件或摘要不符，请停止安装。不要关闭系统安全保护。[Apple 官方说明](https://support.apple.com/zh-cn/102445)

## 本机数据与网络

账号、笔记和学习记录保存在 `~/Library/Application Support/Yanxishi/`，与 Docker 数据分开。密码无法找回。备份前先按 ⌘Q 退出，再复制整个目录。不要公开备份或启动日志。

轻量版从 ghcr.io 下载经校验的书库区段，从 chnragdoll.github.io 播放演示视频。两版的 PDF 下载、在线发音、外链与更新需要联网。GitHub 等服务会收到相应网络请求。下载中心的 PDF 来自 Anki Pipeline 的 GitHub Releases。

## 检查更新

在应用菜单选择「检查更新…」。两版分别检查对应的更新清单。自动下载与安装默认关闭，可在菜单开启。有可直接安装的签名更新包时，选「安装更新」并按提示重启。完整本地版此次采用分卷发布，旧预览版升级至此版需手动合并安装。替换前请先备份数据。更新组件使用 [Sparkle](SPARKLE-LICENSE.txt)。

[研习室仓库与 Star](https://github.com/CHNragdoll/yanxishi) · [反馈问题](https://github.com/CHNragdoll/yanxishi/issues/new/choose)
