<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.webp">
  <img src="assets/hero.webp" width="100%" alt="FindMe · 记得一点，就能找到。">
</picture>

<p align="center"><strong>Mac 上的本地文件搜索</strong><br>输入文件名、拼音，或者一句你还记得的话。</p>

<p align="center">
  <a href="https://github.com/kai-wu-cortex/FindMe/releases/latest/download/FindMe-macOS-arm64.dmg"><img src="assets/download.png" width="218" height="52" alt="下载 FindMe DMG，适用于搭载 Apple 芯片的 Mac"></a>
  <br>
  <sub>macOS 14 及以上 · Apple 芯片 · 简体中文 · <a href="https://github.com/kai-wu-cortex/FindMe/releases/latest">版本说明</a> · <a href="#安装">未公证，查看安装指南</a></sub>
</p>

## 忘了文件名，还记得它讲什么

在这组示例里，搜 **「上周那份无人机电池说明」**，就能找到名字里没有「电池」的 `BH-42_CN.pdf`。在意图图谱里选中「低温存放」，就能看到相关文件。点右侧的匹配原文，直接翻到第 3 页。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/search-dark.webp">
  <img src="assets/search.webp" width="100%" alt="在 10 份示例文件中找到 BH-42_CN.pdf，图谱显示低温存放等线索，右侧预览命中第 3 页">
</picture>

<sub>按 ⌘1 看图谱，按 ⌘2 看列表，右侧预览会停在同一页。</sub>

## 试试这样搜

按 <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>空格</kbd> 唤起 FindMe，或点菜单栏的放大镜。

| 还记得什么 | 可以输入 | 用法 |
| --- | --- | --- |
| 名字里有「报价表」 | `bjb` 或 `baojia` | 用拼音首字母或全拼查中文文件名 |
| 是一份报告 | `报告 ext:pdf;docx !副本` | 限定格式，排除名字带「副本」的文件 |
| 只记得时间和位置 | `上周下载的报价表` | 按时间、目录和文件类型缩小范围 |
| 文件里写过什么 | `客户的价格清单` | 按 ⌘⇧F 切到「按描述找」，匹配已索引的正文 |

选中结果后，按 **空格** 快速查看，按 **⌘回车** 在访达中显示，按 **⌘L** 给文件加一条自己的描述。描述保存在本机，不修改原文件。

## 安装

1. [下载 DMG](https://github.com/kai-wu-cortex/FindMe/releases/latest/download/FindMe-macOS-arm64.dmg) 并双击打开。升级时先按 ⌘Q 退出旧版。
2. 将左侧的 **FindMe** 拖到右侧的 **应用程序（Applications）** 文件夹。
3. 在访达中推出 FindMe 磁盘映像，从「应用程序」打开 FindMe。

<p align="center">
  <img src="assets/install.webp" width="620" alt="实际安装窗口，左边是 FindMe，箭头指向右边的 Applications 文件夹">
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

## 索引与隐私

- **文件名** · 默认索引启动磁盘上有权限访问的文件和目录。下次打开会复用已有索引，同步应用退出期间的变化。可另行添加外接盘和已挂载的 NAS，断开后仍能查询已保存的文件名。
- **文档内容** · 首次启动会在后台为支持的文档建立本地语义索引。支持可提取文字的 PDF、DOCX、XLSX、PPTX 和常见文本文件。长文档会抽取部分内容，图片和扫描件没有 OCR。可在「索引 → 本地语义索引」中暂停、限定文件夹或清除索引。
- **本机数据** · 搜索历史、路径和语义向量保存在 Mac 上。搜索本地文件可以离线使用。只有手动连接 MCP 客户端后，它才能通过 FindMe 查询指定范围内的结果。

---

[下载最新版本](https://github.com/kai-wu-cortex/FindMe/releases/latest) · [反馈问题](https://github.com/kai-wu-cortex/FindMe/issues/new) · 这个仓库用于发布安装包和使用说明。提交反馈前，请隐去私人文件名和路径。
