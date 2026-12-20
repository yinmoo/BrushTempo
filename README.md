<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/mark-night.png">
    <img src="images/mark.png" width="54" alt="画序 BrushTempo">
  </picture>
</p>
<h1 align="center">画序 BrushTempo｜Photoshop 绘画过程录制与自动计时</h1>
<p align="center"><strong>只录画布，自动记下每幅画的用时。</strong><br>参考图留在屏幕上，录像里可以单独隐藏。分几天画完，也能把各次录制合成一条视频。</p>

<p align="center"><a href="https://github.com/yinmoo/BrushTempo/releases/download/v1.6.1/BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip"><b>下载 Windows 版 1.6.1</b></a>　·　<a href="INSTALL.md">安装指南</a>　·　<a href="README.en.md">English</a><br><sub>Photoshop 2025（26.x） · 需安装 FFmpeg · 个人与商业创作免费</sub></p>

<p align="center">
  <img src="images/minimal-day.png" width="31%" alt="白天模式，作画计时和录制键">
  <img src="images/lighthouse.gif" width="29%" alt="灯塔从草图到成稿的缩时回放">
  <img src="images/minimal-en.png" width="31%" alt="夜间模式，录制状态与已存帧数">
</p>
<p align="center"><sub>《灯塔与海》演示 · 3 段录制，20 张画面，合成 6 秒缩时视频</sub></p>

## 画画时，哪些内容会被录下来？

**只录画布。** 放大画眼睛、拖动画布、打开色板，视频的视角不会跟着来回跳。工具栏、鼠标指针和桌面通知都不会入镜。

**参考图自己看，观众只看画。** 在「展开详情 → 隐藏图层」勾选参考图、辅助线或整个图层组。它们在 Photoshop 里照常显示，后续录制的画面会隐藏这些图层。已经录进去的内容可以在剪辑时排除对应帧。

**小稿也看得清。** 在大画布的一角起稿，智能取景会放大有内容的区域。画面铺开后，取景范围也跟着变。中途调整画布大小或分辨率可以继续录，导出前还能改回全画布。

## 这幅画到底画了多久？

- **落笔自动计时。** 默认空闲 30 秒后暂停，继续画就恢复。切换文档时，每幅画分开累计用时。
- **计时和录像独立。** 只想计时，打开画稿直接画。想留过程，点红色圆键开始，方键停止。也可以在详情里开启自动录制。
- **少打扰画笔。** 笔刷优先模式会等抬笔再取图，负载高时自动降低采集频率。连续快画的几笔可能合在同一帧里。
- **随时回看。** 收起详情后继续录制。展开后能看已存帧数，按作品名找回片段，或查看近 7 天的作画时间。

## 分几次画，导出一条视频

今天打草稿，明天铺色，周末再精修。打开同一份画稿的任一片段，在「导出视频」里选 **这幅画的全过程**，画序会按时间接上各段保留的画面。也可以只导出当前片段。停录期间没有采集的内容无法补回。

![画序视频工作台，左侧剪辑与导出，底部逐帧回放](images/workbench-day.png)

| 想要的效果 | 在视频工作台里这样做 |
| --- | --- |
| 去掉试色或误触 | 逐帧回看，选中后点「排除」。需要时可以恢复。 |
| 让观众看清线稿 | 给这张画面增加停留时间，再接上铺色过程。 |
| 只画了一小会儿，回放太快 | 调长「绘画过程至少（秒）」。自动时长默认给绘画过程留出至少 12 秒，片头和片尾另计。 |
| 发竖屏或横屏视频 | 选 9:16、16:9、1:1 或原画幅，预览构图后导出 MP4。也可选 MKV 无损编码。 |

[查看录制详情](images/recording.png) · [安装和常见问题](INSTALL.md) · [下载校验值](https://github.com/yinmoo/BrushTempo/releases/download/v1.6.1/BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip.sha256)

**作品归创作者。** 画序可免费用于个人创作与商业委托，可免费转发完整原包，禁止转卖插件或分发改版。画稿记录和录像保存在本机。

[使用许可](LICENSE.md) · [隐私说明](PRIVACY.md) · [第三方软件](NOTICES.md) · [所有版本](https://github.com/yinmoo/BrushTempo/releases)
