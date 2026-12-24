# 下载与安装

[← 返回产品介绍](../README.md) · [使用教程](guide.md) · [查看最新正式版](https://github.com/zhangxun-ai/Hongyan-extension/releases/latest)

## 下载入口

| 使用环境 | 安装方式 |
| --- | --- |
| Chrome、Dia、Ego Lite | 从 [Chrome 应用商店](https://chromewebstore.google.com/detail/pjdbnlfpofkgcglogmdgplamgabooceo)添加红研。 |
| Microsoft Edge | 在 [Edge 扩展商店](https://microsoftedge.microsoft.com/addons/detail/gbdlhnjghmnfhcmndcpjnhbgnfiojdfn)点「获取」，再选「添加扩展」。 |
| 需要离线安装 | [下载 Google 签名的 hongyan.crx](https://github.com/zhangxun-ai/Hongyan-extension/releases/latest/download/hongyan.crx)，版本与校验值见 [GitHub 最新正式版](https://github.com/zhangxun-ai/Hongyan-extension/releases/latest)。 |

商店版通过原商店自动更新。GitHub 离线包可能稍晚发布。GitHub 自动生成的 **Source code** 压缩包只包含本仓库的文档和图片。安装请选附件里的 `.crx`。

## 安装与更新

1. 安装后在扩展管理页查看红研的版本和启用状态。Chrome 输入 `chrome://extensions/`，Edge 输入 `edge://extensions/`。
2. 固定红研到工具栏，刷新已打开的小红书、抖音或哔哩哔哩页面，再点击红研图标。
3. 从较早版本升级时，浏览器可能提示新增 B 站网页、媒体和字幕的访问权限。请核对用途并按浏览器提示确认。若视频页没有侧栏，检查红研是否启用，以及是否允许访问当前站点。

**同一商店更新时保留原扩展和本机资料**，无需清除存储。切换商店前先备份资料和配置。Chrome 版的扩展 ID 为 `pjdbnlfpofkgcglogmdgplamgabooceo`，Edge 版为 `gbdlhnjghmnfhcmndcpjnhbgnfiojdfn`。两者不自动迁移本地数据，请勿同时启用两份。已关联的专业权益可用原账号登录恢复。

## 离线安装与校验

1. 从同一个正式发行页取得 CRX 和对应的 `.sha256` 校验文件。最新正式版的固定文件名 `hongyan.crx` 和带版本号的 CRX 内容相同。
2. 在下载目录打开终端。macOS 可运行 `shasum -a 256 hongyan.crx`，Windows PowerShell 可运行 `Get-FileHash -Algorithm SHA256 .\hongyan.crx`。若下载的是带版本号的文件，请替换命令中的文件名。
3. 将输出的 64 位十六进制摘要与校验文件逐位比较，字母大小写不影响结果。若不一致，请停止安装，重新从同一发行页下载。
4. 打开支持离线安装的浏览器扩展管理页，将 CRX 拖入空白处，按提示确认，无需解压。浏览器禁止离线安装时，改用对应商店并保留安全保护。后续更新请重新核对已安装版本和最新正式版。[查看离线安装图文说明](https://extensions.zhangxun.org/hongyan/crx-offline-install/)

## 免费与专业权益

三平台均可免登录红研浏览、筛选和单篇本地下载。小红书与抖音的独立评论导出、B 站可用原生字幕均免费。批量保存、飞书与 Obsidian、账号研究及整套课程整理需专业版。云转录和 AI 解读另按用量计费。[费用与数据](../README.md#费用与数据) · [套餐与价格](https://extensions.zhangxun.org/hongyan/purchase/)

## 历史版本

历史版本按独立标签保存在 [全部 Releases](https://github.com/zhangxun-ai/Hongyan-extension/releases)，发布新版不会替换旧 Release 或附件。

| 版本 | 记录与安装包 |
| --- | --- |
| 26.12.22.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.12.22.1) |
| 26.12.18.2 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.12.18.2) |
| 26.12.8.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.12.8.1) |
| 26.12.3.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.12.3.1) |
| 26.11.28.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.28.1) |
| 26.11.27.1 | [历史更新说明](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.27.1) |
| 26.11.22.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.22.1) |
| 26.11.15.2 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.15.2) |
| 26.11.14.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.14.1) |
| 26.11.7.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.7.1) |
| 26.11.3.1 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.3.1) |
| 26.10.29.6 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.10.29.6) |
| 26.10.16.12 | [更新说明、签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.10.16.12) |
| 26.10.14.3 | [签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.10.14.3) |
| 26.10.11.5 | [签名 CRX 与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.10.11.5) |

历史版本用于留存和查阅，旧版可能无法读取新格式资料，直接降级有数据丢失风险。需要恢复时先导出数据并联系支持。

<details>
<summary>早期版本的直接下载链接</summary>

- **[GitHub 下载 26.11.15.2 CRX](https://github.com/zhangxun-ai/Hongyan-extension/releases/download/v26.11.15.2/hongyan-26.11.15.2.crx)**（[更新说明与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.15.2)）。
- **[GitHub 下载 26.11.14.1 CRX](https://github.com/zhangxun-ai/Hongyan-extension/releases/download/v26.11.14.1/hongyan-26.11.14.1.crx)**：[更新说明与 SHA-256](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.14.1)。
- **[GitHub 下载 26.11.7.1 CRX](https://github.com/zhangxun-ai/Hongyan-extension/releases/download/v26.11.7.1/hongyan-26.11.7.1.crx)**：[更新说明与 SHA-256](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.7.1)。
- **[官网下载历史版 26.10.29.6 CRX](https://extensions.zhangxun.org/downloads/hongyan-26.10.29.6.crx)**：Google 签名的历史离线包。
- **[GitHub 下载 26.10.29.6 CRX](https://github.com/zhangxun-ai/Hongyan-extension/releases/download/v26.10.29.6/hongyan-26.10.29.6.crx)**：相同安装包的另一下载入口。
- **[26.10.29.6 更新说明与校验文件](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.10.29.6)**。

26.10.29.6 的历史安装包为 4,696,331 字节，SHA-256 为 `2e3322cd5f3e3dac29f8ca6107b7f65b28a66284717664e137b39d1f89e739e1`。

</details>

[反馈安装问题](https://github.com/zhangxun-ai/Hongyan-extension/issues/new/choose) · [联系作者与商业授权](mailto:support@zhangxun.org)
