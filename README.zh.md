# cyber-red-ui

面向 DeepSeek Harness 的长征机插件，包含实验状态栏、动态会话背景、播放器和设置页。内置静态背景包括「第一次接触」「一号船闸」等选项。

设置页支持上传自定义头像，以及图片、GIF 或视频会话背景；自定义媒体保存在浏览器 IndexedDB 中，可从对应列表删除。

## 从 GitHub 安装

推荐使用 GitHub **最新 Release** 的安装包，而不是直接从仓库源码安装。安装指引以 GitHub 的 `releases/latest` 为唯一版本来源，会自动读取最新版本号、资产文件名和 SHA256：

- 最新 Release：https://github.com/huzhengcai471-crypto/cyber-red-ui/releases/latest
- 最新 Release API：https://api.github.com/repos/huzhengcai471-crypto/cyber-red-ui/releases/latest

当前最新版本为 **v1.3.1**，安装包为 `dsh-cyber-red-ui-1.3.1.tgz`，约 **157 MiB**（164.5 MB 十进制），共 48 个文件。版本更新后，请以 `releases/latest` 返回的 `tag_name`、`assets[].name`、`browser_download_url` 和 `digest` 为准，不要继续使用旧版本号或旧哈希。

下载后先按 API 返回的 `digest`（`sha256:...`）校验 SHA256，再安装：

```powershell
dsh plugin --profile desktop add file:C:/Users/me/Downloads/dsh-cyber-red-ui-1.3.1.tgz
```

如果 `dsh plugin add` 提示 profile 被桌面端独占管理而拒绝执行，请按 [README.md](README.md) 的「手动安装」一节处理。镜像下载、PowerShell 校验命令和完整安装提示词也在 [README.md](README.md) 中。

## 关于 Git LFS

仓库里的媒体文件（`assets/`）使用 **Git LFS** 存储。如果没有安装 git-lfs 就克隆，拿到的只是指针文本而不是真实文件，插件将无法播放任何壁纸和音轨。

```powershell
git lfs install          # 每台机器执行一次
git clone https://github.com/huzhengcai471-crypto/cyber-red-ui.git
```

已经用普通方式克隆过的话，就地补齐：

```powershell
git lfs install
git lfs pull
```

**安装插件不需要克隆仓库。** Release 里的 `dsh-cyber-red-ui-1.3.1.tgz` 本身就包含真实媒体文件，这是推荐的安装方式。只有在需要开发时才需要克隆源码。
