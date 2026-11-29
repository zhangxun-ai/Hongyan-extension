<!-- project-cover:20261104:start -->
<p align="center">
  <img src="assets/project-cover-20261104.png" alt="红研 Hongyan — 小红书 / 抖音内容研究插件：找选题、研究对标、沉淀素材" width="1280" />
</p>
<!-- project-cover:20261104:end -->

<p align="center">
  <img src="assets/hongyan-logo.png" alt="红研 Hongyan" width="112" height="112">
</p>

<h1 align="center">红研 · 小红书与抖音选题研究插件</h1>

<p align="center">发现选题 · 研究对标 · 解读内容 · 整理资料</p>
<p align="center">把值得研究的图文、视频与评论，保存到本地、飞书或 Obsidian。</p>

<p align="center">
  <a href="https://extensions.zhangxun.org/hongyan/">官网直达</a> ·
  <a href="#主要功能">主要功能</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="docs/downloads.md">下载与安装</a> ·
  <a href="docs/guide.md">使用教程</a> ·
  <a href="https://github.com/zhangxun-ai/Hongyan-extension/issues/new/choose">问题反馈</a>
</p>

红研是一款桌面浏览器插件，适合寻找选题、研究对标账号和积累创作资料的内容创作者。在平台页面上筛选与选择作品，按需分析账号、获取逐字稿或解读内容，再导出或保存到自己的资料库。

> **Chrome 应用商店与 Microsoft Edge 加载项均已公开发布 26.11.28.1。** 小红书和抖音批量导出可附带首屏评论，侧栏支持预览和连续浏览作品。
>
> [安装 Chrome 版](https://chromewebstore.google.com/detail/pjdbnlfpofkgcglogmdgplamgabooceo) · [安装 Edge 版](https://microsoftedge.microsoft.com/addons/detail/hongyan-%E2%80%94-content-researc/gbdlhnjghmnfhcmndcpjnhbgnfiojdfn?hl=zh-CN) · [本版更新说明](https://github.com/zhangxun-ai/Hongyan-extension/releases/tag/v26.11.28.1) · [离线安装与历史版本](docs/downloads.md)

## 主要功能

| 需求 | 红研功能 |
| --- | --- |
| **寻找选题** | 从首页榜单浏览已加载作品，或用双平台「关键词洞察」研究选题方向、对标账号和长尾需求。可导出 CSV 词表与 HTML 词图。 |
| **筛选作品** | 按日期、图文／视频类型收窄列表，用粉丝上限和点赞下限寻找低粉高赞作品。 |
| **研究对标账号** | 在关键词洞察中找对标账号，或通过「对标监控 → 按领域找博主」发现候选。可分析已加载作品的互动表现，对比同平台账号，或并排查看 2–3 篇作品。 |
| **拆解单篇内容** | 在作品详情点击「拆解这篇」，查看作品结构、表达方式和评论需求，按需复制或下载报告。需配置自己的 DeepSeek API Key。 |
| **获取视频逐字稿** | 选择本地 Whisper 或豆包云端转录，导出 TXT、Markdown 和 SRT 字幕（SRT 需有效时间轴）；已取得的逐字稿可复用。 |
| **保存创作资料** | 下载 CSV、HTML 研读，或保存到飞书多维表格、Obsidian。详情页可单独下载可取得的图片和视频。 |
| **整理评论** | 两平台批量保存 2–30 篇时，可为 CSV、HTML 研读、飞书和 Obsidian 附带首屏评论。详情页可单独导出评论 CSV。 |
| **查看保存任务** | 从侧栏查看下载和保存进度、结果与可重试的缺项。 |
| **连接 AI Agent** | 专业版可安装本机助手，在 Claude Code、Codex 或 WorkBuddy 中调用红研。 |

## 界面预览

<details>
<summary>查看采集、账号研究、作品对照、转录与保存位置</summary>

下图使用产品实际界面的组合图与合成示例数据，不代表真实账号、采集结果或 AI 分析结论。点击可查看大图。

| 账号分析 | 作品并排对照 |
| :---: | :---: |
| [![账号分析界面，演示数据](assets/account-analysis.png)](assets/account-analysis.png) | [![作品并排对照界面，演示数据](assets/work-comparison.png)](assets/work-comparison.png) |
| 采集与保存条件 | 视频转录配置 |
| [![采集与保存条件](assets/collection-26.10.29.6.png)](assets/collection-26.10.29.6.png) | [![视频转录配置](assets/transcripts-26.10.29.6.png)](assets/transcripts-26.10.29.6.png) |

[![保存到本地、飞书或 Obsidian](assets/destinations-26.10.29.6.png)](assets/destinations-26.10.29.6.png)

</details>

## 平台与功能范围

红研支持小红书、抖音的首页、搜索页、博主主页与作品详情，按当前网站显示对应工作区。

| 功能 | 小红书 | 抖音 |
| --- | --- | --- |
| 作品筛选、资料保存、账号分析与作品对照 | 支持 | 支持 |
| 关键词拓展 | 关联词拓展、CSV／HTML 词图 | 原生搜索下拉联想逐层拓展、CSV／离线 HTML 词图 |
| 搜索赛道导出 | 支持 | — |
| 评论 | 批量附带首屏评论、独立导出及已保存作品补采 | 批量附带首屏评论、独立导出 |
| 视频逐字稿与单篇内容解读 | 支持 | 支持 |

首页榜单与账号分析基于本次已加载样本，不代表全站排名、账号历史全集或增长趋势；账号对比限同一平台。未取得的指标留空，真实 0 保留，平台约数不冒充精确值。

## 快速开始

1. **安装并刷新页面**：按[安装说明](docs/downloads.md)启用红研，固定到浏览器工具栏，刷新平台页面。先确认安装版本支持所需功能。
2. **浏览与选择**：打开小红书或抖音页面，点击红研图标打开工作区。在首页、搜索页或博主主页筛选、预览和勾选作品，或在详情页直接操作当前作品。
3. **研究或保存**：点击「分析账号」「并排对照」，或选择本地、飞书、Obsidian 保存。视频逐字稿和内容解读按需单独使用。

| 保存位置 | 首次使用准备 | 保存形式 |
| --- | --- | --- |
| **本地** | 无需连接资料库 | CSV 表格、HTML 研读和逐字稿 |
| **飞书** | 按引导导入模板，填写自己的 Base 链接与授权码，完成连接检查 | 多维表格中的作品与对标博主资料 |
| **Obsidian** | 选择并授权本地知识库目录 | Markdown 与图片资料 |

**筛选提示**：列表筛选决定当前看见和选择的作品；保存／导出另按底栏显示的输出条件核验。「已选 N 篇」表示选择数量，实际完成数以任务结果为准。账号分析按已加载作品及日期／类型统计，不套用低粉高赞条件。

[查看详细操作、转录配置与常见问题 →](docs/guide.md)

## 费用与数据

- **免费与专业权益**。小红书和抖音均可免登录浏览、筛选及单篇本地下载，也可查看已有结果。批量本地下载、飞书与 Obsidian 保存、关键词洞察、账号研究、独立评论 CSV、新转录与 AI 拆解需专业版。已有永久授权继续有效。当前套餐、价格与续费方式见[官网套餐与价格](https://extensions.zhangxun.org/hongyan/purchase/)。
- **账号登录**：通过 Google 或邮箱验证码登录并恢复专业权益。Google 仅请求基础身份权限，不读取 Gmail 或 Google Drive；采集资料与 API Key 不随账号上传。
- **本地 Whisper**：新任务需有效专业权益、独立助手和模型，使用本机算力，不产生云端转录接口费用；不会自动切换到付费云端。Apple Silicon Mac 已有实机验证，其他桌面系统仍需分别验证。
- **云端转录与内容解读**：自行配置豆包／DeepSeek 服务，费用由对应服务商收取。新增云端转录需确认；内容解读仅在主动点击后调用，重新解读会再次请求模型。
- **数据去向**：选择云端转录时，媒体材料提交给对应转录服务；内容解读会将所用正文、逐字稿、图片／关键帧及评论样本发送给 DeepSeek，具体取决于模型与可用材料。Pro 仅分析文字。
- **密钥与结果**：服务密钥保存在本机扩展中，不写入网页或导出。已完成解读按作品与模型保留最新成功结果，重开直接复用；结果需主动复制或下载，不自动写入飞书／Obsidian。

## 使用边界与帮助

- 仅处理页面可访问、已取得的材料；评论不保证全量，关键词联想不等于搜索量，媒体下载与转录取决于可用地址、音轨和权限。
- 作者自测暂未遇到封控，但不保证零风险。担心账号安全可先用小号测试；出现平台提醒或异常时暂停并按平台提示处理。
- [使用教程](docs/guide.md) · [下载与更新](docs/downloads.md) · [提交问题](https://github.com/zhangxun-ai/Hongyan-extension/issues/new/choose)
- [官网与联系作者](https://extensions.zhangxun.org/hongyan/) · [隐私说明](https://license.zhangxun.org/privacy/) · [support@zhangxun.org](mailto:support@zhangxun.org)

反馈时附插件版本、浏览器版本和复现步骤，遮挡个人信息，勿提交 API Key、授权码或 Cookie。源码须[联系作者获得授权](https://extensions.zhangxun.org/hongyan/#wechat)，加入作者的 GitHub 私有仓库后获取。

本公开仓库用于产品介绍、使用说明、版本下载与问题反馈，不包含扩展开发源码。
