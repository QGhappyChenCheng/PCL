> [!IMPORTANT]
> **二次创作声明**
>
> 本项目为第三方基于 [Meloong-Git/PCL](https://github.com/Meloong-Git/PCL)（原版 `2.99.0.1`，提交 `93ede5d`）**独立进行的二次创作与修改版**，与原作者及官方团队无任何隶属、授权或合作关系。
>
> - 本仓库遵守 [LICENCE](LICENCE) 中的《PCL 存储库合理使用指南》与《PCL 分发有限许可》，继续公开源代码并沿用原许可文件。
> - 原作者：**龙腾猫跃（LTCat）**｜[爱发电赞助链接](https://meloong.com/afd/a/LTCat)｜[BiliBili 动态](https://space.bilibili.com/11343203/dynamic)
> - 本修改版发布页：[Releases（v2.99.0.1-mc-download）](https://github.com/QGhappyChenCheng/PCL/releases/tag/v2.99.0.1-mc-download)
> - 如有问题请在本仓库反馈，请勿向官方仓库提交由本修改版引发的 Issue。

### 与原版的差异

基于原版 `2.99.0.1`（`93ede5d`），本仓库目前仅包含以下改动：

1. **保留 MC 下载功能**：在 [`Plain Craft Launcher 2/Modules/ModSecret.vb`](Plain%20Craft%20Launcher%202/Modules/ModSecret.vb) 中将 `RestrictMcDownload` 由 `True` 改为 `False`，恢复原版被隐藏/禁用的 MC 下载页面、整合包安装、版本修改中的 MC 版本卡片、更新提示下载按钮等相关入口。
2. **自动发布工作流**：在 [`.github/workflows/build.yml`](.github/workflows/build.yml) 中增加 `v*` 标签触发条件与 `Publish GitHub Release` 步骤，用于在 GitHub Actions 中自动编译 `Release` 并上传 `Plain.Craft.Launcher.2.exe` 到 Release。
3. **其余内容未修改**：界面外观、蓝色主题色相、Minecraft 启动逻辑、`McLaunchPrecheck` 正版购买与赞助提示、关于页面署名等均与原版保持一致。

---

# Plain Craft Launcher

[![Stars](https://img.shields.io/github/stars/Meloong-Git/PCL?style=flat&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiI+PHBhdGggZD0iTTggLjI1YS43NS43NSAwIDAgMSAuNjczLjQxOGwxLjg4MiAzLjgxNSA0LjIxLjYxMmEuNzUuNzUgMCAwIDEgLjQxNiAxLjI3OWwtMy4wNDYgMi45Ny43MTkgNC4xOTJhLjc1MS43NTEgMCAwIDEtMS4wODguNzkxTDggMTIuMzQ3bC0zLjc2NiAxLjk4YS43NS43NSAwIDAgMS0xLjA4OC0uNzlsLjcyLTQuMTk0TC44MTggNi4zNzRhLjc1Ljc1IDAgMCAxIC40MTYtMS4yOGw0LjIxLS42MTFMNy4zMjcuNjY4QS43NS43NSAwIDAgMSA4IC4yNVoiIGZpbGw9IiNlYWM1NGYiLz48L3N2Zz4=&logoSize=auto&label=Stars&labelColor=444444&color=eac54f)](https://github.com/Meloong-Git/PCL/)
[![Issues](https://img.shields.io/github/issues/Meloong-Git/PCL?style=flat&label=Issues&labelColor=444444&color=1F883D)](https://github.com/Meloong-Git/PCL/issues)
[![哔哩哔哩](https://img.shields.io/badge/动态-BiliBili-00A4DB?style=flat&labelColor=444444&logoSize=auto)](https://space.bilibili.com/11343203/dynamic)
[![爱发电](https://img.shields.io/badge/赞助-爱发电-946ce6?style=flat&labelColor=444444&logoSize=auto)](https://meloong.com/afd/a/LTCat)

包含 PCL 的大部分源代码，包括 UI 库、动画模块、下载模块、Minecraft 启动模块等！<br/>
代码并不是实时更新的，它会在每次 PCL 发布更新时同步一次。<br/>
非常感谢社区的大力支持！

<br/>

### 相关资源
- [PCL 下载](https://meloong.com/pcl)：下载可免费使用的正式版 PCL！
- [PCL 功能投票](https://github.com/Meloong-Git/PCL/discussions/2)：来参加投票吧，开发者会优先处理票数较高的项目！
- [帮助文档库](https://github.com/LTCatt/PCL2Help)：PCL 内置帮助文档的存储库
