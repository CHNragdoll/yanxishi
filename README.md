# 研习室 · Yanxishi

[官网](https://chnragdoll.github.io/yanxishi/) · [使用指南](https://chnragdoll.github.io/yanxishi/guide.html#guide/start) · [Docker 部署](DEPLOY.md) · [版本发布](https://github.com/CHNragdoll/yanxishi/releases) · [问题与建议](https://github.com/CHNragdoll/yanxishi/issues/new/choose)

研习室把考研真题、批注、单词和复习计划放在同一个学习空间里。比如在英语试卷里点一下 *objective*，就能查看它在红宝书里的不同词义。点开例句旁的箭头，还能回到那一年的原题。

**Windows x64 预览版**　[下载轻量版 EXE](https://github.com/CHNragdoll/yanxishi/releases/download/win-v1.0.0-preview.1/Yanxishi-Lite-1.0.0-preview.1-x64.exe) · [完整离线版与校验文件](https://github.com/CHNragdoll/yanxishi/releases/tag/win-v1.0.0-preview.1) · [安装、隐私与更新](WINDOWS.md)

轻量版按需下载。完整离线版请将 Offline 安装程序与三个书库分卷放在一起，双击 EXE 安装。两版无需 Docker，预览版未经发布者签名。

**Mac 预览版**　适用于 Apple 芯片、macOS 14 及以上，无需 Docker。

[轻量版 DMG · 301 MB](https://github.com/CHNragdoll/yanxishi/releases/download/mac-v1.0.0-preview.3/Yanxishi-Lite-1.0.0-preview.3-arm64.dmg) · [完整本地版 · 5.63 GB 与校验文件](https://github.com/CHNragdoll/yanxishi/releases/tag/mac-v1.0.0-preview.3) · [安装、隐私与更新](MAC.md)

轻量版按需下载，也可以在「下载 → 离线书库」后台下载全部书库。完整本地版自带书库、指南和视频。两版均未通过 Apple 公证，请先核对来源和 SHA-256。

**Docker 个人版**　启动 Docker 后，在 macOS、Linux 或 Windows 的 WSL 终端运行以下命令。请预留至少 25 GB。

```sh
curl -fsSL https://chnragdoll.github.io/yanxishi/install.sh | sh
```

脚本会自动下载并校验启动文件。阅读许可，同意后输入 `ACCEPT`。保存管理码，启动完成后打开 [本机研习室](http://localhost:8786/)。[部署指南与手动安装](DEPLOY.md) · [新版讨论帖](https://github.com/CHNragdoll/anki-pipeline/discussions/119)

https://github.com/user-attachments/assets/0796e004-f462-4124-ae78-55fa0f0b5372

[产品短片 · 1:31](https://chnragdoll.github.io/yanxishi/trailer.mp4?v=85f9edb3e73f)　｜　[完整演示 · 10:59](https://chnragdoll.github.io/yanxishi/tour.mp4?v=8cd3ef41fe69)　｜　[预告短片 · 1:35](https://chnragdoll.github.io/yanxishi/teaser.mp4)

## 从一道题开始

| 想做什么 | 操作指南 |
| --- | --- |
| 按科目和年份选卷，整卷计时或逐题练习 | [选卷](https://chnragdoll.github.io/yanxishi/guide.html#guide/papers) · [专注答题](https://chnragdoll.github.io/yanxishi/guide.html#guide/work) · [交卷与订正](https://chnragdoll.github.io/yanxishi/guide.html#guide/submit) |
| 在试卷里查词，听英美发音，按词义看历年例句 | [英语真题](https://chnragdoll.github.io/yanxishi/guide.html#guide/english) · [红宝书](https://chnragdoll.github.io/yanxishi/guide.html#guide/words) |
| 框选公式、手写推导，把容易混淆的选项摘成卡片 | [批注制卡](https://chnragdoll.github.io/yanxishi/guide.html#guide/mark) · [手绘与公式](https://chnragdoll.github.io/yanxishi/guide.html#guide/ink) |
| 把真题连到书页，用思维导图整理知识点 | [阅读与图谱](https://chnragdoll.github.io/yanxishi/guide.html#guide/books) · [双向链接](https://chnragdoll.github.io/yanxishi/guide.html#guide/links) |
| 分别安排单词和错题复习，回看学习记录 | [单词计划](https://chnragdoll.github.io/yanxishi/guide.html#guide/daily) · [错题本](https://chnragdoll.github.io/yanxishi/guide.html#guide/wrong) · [学习记录](https://chnragdoll.github.io/yanxishi/guide.html#guide/history) |

## 本机部署与数据

个人版在自己的电脑上运行，每个账号单独保存学习记录。电脑关机时，本机服务也会停止。请先了解[运行要求、更新和备份恢复](DEPLOY.md)。

## 许可与反馈

研习室按[英文专有许可](LICENSE)提供个人及家庭非商业学习使用。这里公开维护产品文档、发行信息和用户反馈，应用源码单独私有维护。第三方资料的权利归相应权利人所有。

Docker 个人版所用的前端依赖和字体分别附有[第三方软件许可声明](THIRD-PARTY-NOTICES.md)和[字体许可](OFL.txt)。这些声明不授予书库或音视频的再分发权。

使用问题和功能建议请[提交 Issue](https://github.com/CHNragdoll/yanxishi/issues/new/choose)。考研资料、PDF 与 Anki 卡包请前往 [Anki Pipeline](https://github.com/CHNragdoll/anki-pipeline)。
