<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.webp">
  <img src="assets/hero.webp" width="100%" alt="FindMe · 记得一点，就能找到。">
</picture>

<p align="center"><strong>Mac 上的本地文件搜索</strong><br>输入文件名、拼音，或者一句你还记得的话。</p>

<p align="center">
  <a href="https://github.com/kai-wu-cortex/FindMe/releases/latest/download/FindMe-macOS-arm64.dmg"><img src="assets/download.png" width="218" height="52" alt="下载 FindMe DMG，适用于搭载 Apple 芯片的 Mac"></a>
  <br>
  <sub>macOS 14+ · Apple 芯片 · <a href="https://github.com/kai-wu-cortex/FindMe/releases/latest">版本说明</a> · <a href="#安装">安装指南（未公证）</a></sub>
</p>

## 忘了文件名，还记得它讲什么

示例中的说明书名叫 `BH-42_CN.pdf`。输入 **「上周那份无人机电池说明」**，在图谱中选「低温存放」，就能找到这份文件。点右侧的匹配原文，直接翻到第 3 页。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/search-dark.webp">
  <img src="assets/search.webp" width="100%" alt="在 10 份示例文件中找到 BH-42_CN.pdf，图谱显示低温存放等线索，右侧预览命中第 3 页">
</picture>

<sub>按 ⌘1 看图谱，按 ⌘2 看列表，右侧预览会停在同一页。</sub>

## 试试这样搜

按 <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>空格</kbd> 或点菜单栏的放大镜。右键点击放大镜，可以设置全局快捷键、检查更新或打开微信打赏码。

| 输入示例 | 查找目标 |
| --- | --- |
| `bjb` 或 `baojia` | 用拼音首字母或全拼找「报价表」 |
| `报告 ext:pdf !副本` | 名称中含「报告」且不含「副本」的 PDF |
| `上周下载的报价表` | 按时间、下载目录和表格格式缩小范围 |
| `客户的价格清单` | 按 ⌘⇧F 切到「按描述找」，匹配已索引的正文 |

选中结果后，按 **空格** 快速查看，按 **⌘回车** 在访达中显示，按 **⌘L** 给文件加一条自己的描述。描述保存在本机，不修改原文件。

## 安装

1. [下载 DMG](https://github.com/kai-wu-cortex/FindMe/releases/latest/download/FindMe-macOS-arm64.dmg) 并双击打开。升级时先按 ⌘Q 退出旧版。
2. 将左侧的 **FindMe** 拖到右侧的 **应用程序（Applications）** 文件夹。
3. 在访达中推出 FindMe 磁盘映像，从「应用程序」打开 FindMe。

<p align="center">
  <img src="assets/install.webp" width="620" alt="黑白点阵安装窗口，沿着箭头把左侧的 FindMe 拖入右侧的 Applications 文件夹">
</p>

> **首次打开** · 当前版本采用本机临时签名，尚未通过 Apple 公证。若 macOS 提示无法验证开发者，请先核对下载来源和校验值。确认可信后，可按 [Apple 的说明](https://support.apple.com/zh-cn/102445) 在「系统设置 → 隐私与安全性」中选择「仍要打开」。

<details>
<summary>核对下载文件的 SHA-256</summary>

将 [校验文件](https://github.com/kai-wu-cortex/FindMe/releases/latest/download/FindMe-macOS-arm64.dmg.sha256) 与 DMG 保存在同一文件夹。若两个文件都在「下载」，请在终端运行

```sh
cd ~/Downloads
shasum -a 256 -c FindMe-macOS-arm64.dmg.sha256
```

看到 `FindMe-macOS-arm64.dmg: OK` 表示文件与本次发布的校验值一致。若校验失败，请停止安装，重新下载同一版本的两个文件。

</details>

## 检查更新

从 **0.7.0** 起，右键点击菜单栏放大镜，选择 **检查更新…**。也可以在应用菜单里选择 **FindMe → 检查更新…**。

<p align="center">
  <img src="assets/menu.webp" width="179" alt="右键点击 FindMe 菜单栏图标，选择检查更新">
</p>

- **从 0.6.9 或更早版本升级**，请先按上面的安装步骤手动更新一次。搜索记录、文件描述和索引会保留。
- **发现新版**，可先看更新说明，再点「更新并重启」。FindMe 会验证更新清单的签名、安装包的 SHA-256 和应用标识。启动失败时会尝试恢复旧版。
- **使用 0.7.0 升级时**，下载进度可能停在 0% 直到开始验证。0.7.1 已修复进度显示，下载期间可以取消。
- **每天自动检查** 默认关闭。勾选后，FindMe 会在运行时检查正式版，等你确认后才下载和重启。
- 如果正从磁盘映像运行，或安装目录不可写，请退出 FindMe，按上面的说明手动安装。

此处提供 GitHub 版。商店版的更新由 Mac App Store 分发。

## 索引与隐私

- **文件名** · 默认索引启动磁盘上有权限访问的文件和目录。下次打开会复用已有索引，同步应用退出期间的变化。可另行添加外接盘和已挂载的 NAS，断开后仍能查询已保存的文件名。
- **文档内容** · 首次启动会在后台为支持的文档建立本地语义索引。支持可提取文字的 PDF、DOCX、XLSX、PPTX 和常见文本文件。长文档会抽取部分内容，图片和扫描件没有 OCR。可在「索引 → 本地语义索引」中暂停、限定文件夹或清除索引。
- **检查更新** · 仅向 GitHub 获取更新清单和你确认下载的安装包。不会发送搜索词、文件路径、文档或索引。
- **本机数据** · 搜索历史、路径和语义向量保存在 Mac 上。搜索本地文件可以离线使用。只有手动连接 MCP 客户端后，它才能通过 FindMe 查询指定范围内的结果。

## 关于 FindMe

在搜索起始页点左下角的 **FindMe**，或在菜单栏选择 **FindMe → 关于 FindMe**，可以查看版本、访问 GitHub 和了解小吴的其他作品。

- [Touch Bar Lab](https://github.com/kai-wu-cortex/touchbar) 把 Touch Bar 放到 Mac 屏幕上。
- [AirSIM](https://github.com/kai-wu-cortex/AirSIM) 让 iPhone 接收安卓手机上的来电和短信。
- [RemotePilot](https://remotepilot.site) 让你用 Siri Remote 遥控 Mac。

### 微信打赏

右键点击 Mac 顶部菜单栏的放大镜，选择 **微信打赏…**，就能直接看到二维码。使用触控板时，也可以按住 <kbd>Control</kbd> 点击放大镜。

打赏码随应用保存在本机。点 **完成**、按 <kbd>Esc</kbd> 或 <kbd>⌘W</kbd> 关闭窗口。你仍可从「关于 FindMe」或「帮助 → 支持开发…」进入。打赏完全自愿，所有搜索功能均可免费使用。

<details>
<summary>查看「关于 FindMe」窗口</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/about-dark.webp">
    <img src="assets/about.webp" width="502" alt="关于 FindMe 窗口中的版本号、其他作品和微信打赏入口">
  </picture>
</p>

</details>

---

[下载最新版本](https://github.com/kai-wu-cortex/FindMe/releases/latest) · [反馈问题](https://github.com/kai-wu-cortex/FindMe/issues/new) · 这个仓库提供 GitHub 版安装包、更新清单和使用说明，不包含应用源码。提交反馈前，请隐去私人文件名和路径。
