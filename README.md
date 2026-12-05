# 直播录制台和热点监控工作台

![天台电台的像素机器人站在日落的楼顶。开播前找歌和选题，下播后按时间码回看。](preview/rooftop-cover.png)

**给唱播主播、运营和复盘搭档的两款本地工具。** 想知道今晚有哪些歌可以试唱？打开热点监控工作台，能看到歌名、榜位和入选依据。想知道观众喊“再唱一遍”时你唱到了哪一句？直播录制台把录像、弹幕和直播指标存在同一场次里，可以按时间码找回来。

[下载安装](#下载安装) · [看热点工作台](#开播前用热点工作台选歌) · [看直播录制台](#下播后按弹幕找回现场) · [完整使用手册](docs/guide.md)

## 下载安装

| 我想做什么 | 下载哪个文件 | 运行条件 |
| --- | --- | --- |
| 直接在 Mac 上录一场直播 | [Mac 桌面版 ZIP](https://github.com/mzwmw2v484-commits/live-hotspot-workbenches/releases/download/v1.0.1/live-recording-desk-macos-arm64.zip) | Apple 芯片 Mac、Google Chrome，应用内置 Node.js |
| 让 WorkBuddy 打开录制台 | [直播录制台 Skill](https://github.com/mzwmw2v484-commits/live-hotspot-workbenches/releases/download/v1.0.1/live-recording-desk.zip) | 本地 Mac、Google Chrome、Node.js 18+ |
| 让 WorkBuddy 生成热点日报 | [热点监控工作台 Skill](https://github.com/mzwmw2v484-commits/live-hotspot-workbenches/releases/download/v1.0.1/yifan-pixel-hotspot-workbench.zip) | Python 3.9+、网络 |

**桌面版**解压后打开「直播录制台」，Google Chrome 需安装在 Mac 的「应用程序」中。**WorkBuddy 用户**打开「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，选择下载的 Skill ZIP。两款技能可以分别安装。[查看全部发布文件](https://github.com/mzwmw2v484-commits/live-hotspot-workbenches/releases/latest)

## 开播前用热点工作台选歌

在 WorkBuddy 里可以直接这样问。

> 跑一份今天的热点日报，单列 AI 资讯。我要准备今晚的弹唱，帮我挑一首值得先试听的歌，并告诉我它上了哪些榜。

![热点监控工作台音乐频道实拍。左边列出多榜热门歌曲，右边是有“查看依据”按钮的选题调谐器。](preview/hotspot-radio.png)

上图来自 **2026 年 12 月 5 日的归档**。以许嵩的《天龙八部之宿敌》为例，左侧列表只显示一条代表榜位。选中歌曲，再点右侧的「查看依据」，就能看到它同时出现在 **4 个平台的 5 张榜单**，还有曲目入口和当次试听状态。选择今晚的歌时，可以先听这一版是否合适，再决定要不要排进歌单。

| 频道 | 能查到什么 | 适合用来回答 |
| --- | --- | --- |
| 音乐 | 多榜热门、飙升与新进、配乐 BGM，附曲目和榜位 | 今晚想换首歌，先听哪一版？ |
| 话题 | 最新、平台最热、跨榜或上升的话题，保留平台和依据 | 这个话题刚上榜，还是已经在多个平台出现？ |
| 视频 | 各平台热门作品、经核实的可复拍音乐精选 | 想参考一个拍法，该去看哪条原作？ |
| AI 资讯 | 每次采集都查询 AIHOT 首页精选，按站内顺序收录最近最多 20 条 | 今天有哪些 AI 消息可以回到原文细看？ |

右上角切换日报日期，就能回到那天看到的榜单。AI 资讯会区分原文发布时间和收录时间，外部来源暂时不可用时，先看日报里的来源状态。[查看歌曲依据示例和日报读法](docs/guide.md#怎么看一条热点的依据)

## 下播后按弹幕找回现场

在 WorkBuddy 里说 **“打开直播录制台，我要录自己的直播。”** 使用 Mac 桌面版时，直接打开应用就能看到同一界面。

![直播录制台待机界面。顶部粘贴直播间链接，中部显示录制监视器和直播数据，底部是弹幕时间线。](preview/live-desk.png)

1. 粘贴**抖音或快手直播间**的官方链接或分享文字，点「打开直播间」。
2. 等直播开始播放，点「返回录制台 → 开始录制」。在 Chrome 中选刚打开的**直播标签页**，勾选**共享标签页音频**。
3. 下播时点「停止并保存」，保存完成后点「打开本场文件」。每场单独存到 Mac 的「影片 → 直播录制」。

**一次复盘怎么做？** 假设观众在副歌唱完时发来一句“再唱一遍副歌”。在本场的 `弹幕.csv` 搜这句话，把同一行的录像时间码带回播放器。想知道当时在线人数有没有变化，再看 `直播数据.csv` 里邻近的两条采样。

![示意时间线。一条弹幕发生在 00:18:42.380，可以回看录像 18 分 42 秒，并对照 18 分 40 秒和 18 分 45 秒附近的指标记录。](preview/recording-timecode.png)

录像按浏览器支持的编码保存为 MP4 或 WebM。弹幕时间按本机收到消息的时刻记录，指标约每 5 秒采样，平台未提供的指标留空。[查看文件字段和录制排查方法](docs/guide.md#录完一场会留下哪些文件)

## 使用资料

- [完整使用手册](docs/guide.md)包含首次运行、按时间码复盘、查看选题依据、历史日报迁移和命令行操作。
- [热点数据来源与入选规则](skills/yifan-pixel-hotspot-workbench/references/sources.md)说明音乐、话题、视频和 AI 资讯分别从哪里来。
- [直播录制台技能说明](skills/live-recording-desk/SKILL.md)和[热点监控工作台技能说明](skills/yifan-pixel-hotspot-workbench/SKILL.md)保留了可直接运行的工作流程。

**#大冰的小屋**
