# 研习室 Docker 个人版

[返回项目首页](README.md) · [查看发布记录](https://github.com/CHNragdoll/yanxishi/releases) · [查看完整演示](https://chnragdoll.github.io/yanxishi/guide.html#guide/start)

> 镜像支持 ARM64 和 AMD64，首次安装由脚本自动拉取，无需 GitHub 令牌。

## 镜像与隐私

安装和更新脚本指向 `ghcr.io/chnragdoll/yanxishi-docker`。GitHub 项目名仍为 `CHNragdoll/yanxishi`。请勿用同名的旧测试镜像替换正式镜像。

学习记录保存在部署电脑的 Docker 数据卷里。更新检查会向 GitHub Container Registry 请求镜像版本信息。访问外部资源时，服务提供方能看到网络请求。提交问题时，请先遮住账号信息、管理码和个人笔记，不要上传数据库或备份。

[英文软件许可](LICENSE)适用于研习室自有软件。另见[前端依赖许可声明](THIRD-PARTY-NOTICES.md)和[字体许可](OFL.txt)。

## 运行要求

- Apple 芯片或 x86-64 电脑，使用 Linux 容器和 Docker Compose v2.20 或更高版本。Windows 用户在 WSL 中操作。
- 至少预留 25 GB 空间，另为备份和旧镜像预留空间。首次安装需要访问 Docker Hub 和 GitHub Container Registry。
- 默认学习入口为 `http://localhost:8786/`，管理入口为 `http://127.0.0.1:8787/`。两者仅监听本机。部分发音和外部资源下载需要联网。

## 首次安装

启动 Docker，在交互式终端运行下方命令。可先查看[安装脚本](https://chnragdoll.github.io/yanxishi/install.sh)和[英文许可](LICENSE)。

```sh
curl -fsSL https://chnragdoll.github.io/yanxishi/install.sh | sh
```

脚本会下载 v1.0.0 的启动文件并核对 SHA-256。阅读许可，同意后输入 `ACCEPT`。首次拉取书库需要一些时间。启动后保存管理码，打开 [学习入口](http://localhost:8786/) 注册账号。已有安装请直接在管理页更新。

### 手动安装（可选）

从[同一版本的发行页](https://github.com/CHNragdoll/yanxishi/releases/latest)下载 `study` 和 `study.sha256`，放在同一目录。先阅读[英文许可](LICENSE)，再在该目录打开终端。macOS 使用 `shasum -a 256 -c study.sha256`，Linux 使用 `sha256sum -c study.sha256`。校验失败请停止操作。

校验通过后运行 `sh study install`。阅读并同意许可后输入 `ACCEPT`，等待终端显示启动完成。请保存终端给出的管理码。打开学习入口，注册个人账号。管理码与学习密码分开保管。

## 更新、备份与恢复

管理页每六小时检查一次更新。也能手动检查，确认后点击「备份并更新」。程序、指南、视频和书库随同一个版本发布。Docker 会复用本机已有且摘要未变的层。仅更新功能时，未变化的书库和视频无需重新下载。更新期间学习服务会短暂停止，完成后需要重新登录。

一键安装后，先运行 `cd ~/.yanxishi-docker`，再执行下表命令。

| 操作 | 在启动脚本所在目录执行 |
| --- | --- |
| 查看状态和备份编号 | `sh study status` |
| 打开管理服务 | `sh study manage` |
| 立即备份 | `sh study backup` |
| 备份后更新 | `sh study update` |
| 恢复指定快照 | `sh study restore 备份编号` |
| 回退到上一个版本及配套数据 | `sh study rollback` |
| 停止或重新启动 | `sh study stop` 或 `sh study start` |

备份目录为 `~/.yanxishi-docker/backups`。备份包含账号、学习记录、批注、笔记和图片，未加密。请把完整编号目录另存到安全磁盘。只读书库和登录会话不在备份里。

恢复和回退会切换到快照时的数据，之后新增的记录不会自动合并。先备份并核对编号，再按提示输入 `RESTORE`。请勿删除 Docker 数据卷或将管理端口开放到公网。
