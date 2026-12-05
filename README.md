# 直播录制台和热点监控工作台

#大冰的小屋

两套工作台共用天台电台的像素风界面。一套用来录直播、回看现场反应，另一套用来找歌、查热点和翻日报。

![上方是直播录制台，下方是热点监控工作台](preview/workbenches.png)

## 直播录制台

粘贴抖音或快手直播间链接，选择 Chrome 标签页并勾选分享音频，录制结束后即可在 Mac 的“影片/直播录制”里找到录像、弹幕和指标。在线人数、点赞和累计观看按直播间可取得的数据展示。

Apple 芯片 Mac 可以从[版本下载页](https://github.com/mzwmw2v484-commits/live-hotspot-workbenches/releases/latest)下载 `live-recording-desk-macos-arm64.zip`，解压后打开“直播录制台”。此版本为本地签名。装有 Google Chrome 和 Node.js 18+ 的 Mac 也可在仓库根目录运行下面的命令。

```sh
node skills/live-recording-desk/scripts/studio.cjs
```

## 热点监控工作台

音乐、话题、视频和 AI 资讯各占一栏。日报保留采集时间、原始来源和往期日期，AI 资讯来自 AIHOT 首页精选。需要 Python 3.9+ 和网络。安装技能后说“跑一份今天的热点日报，单列 AI 资讯”，也可以按[采集与发布说明](skills/yifan-pixel-hotspot-workbench/SKILL.md)运行脚本。

## 在 WorkBuddy 中使用

从[版本下载页](https://github.com/mzwmw2v484-commits/live-hotspot-workbenches/releases/latest)下载 `live-recording-desk.zip` 或 `yifan-pixel-hotspot-workbench.zip`。在 WorkBuddy 桌面端打开「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，选择对应 ZIP。直播录制台需要在有图形界面的本地 Mac 上运行。
