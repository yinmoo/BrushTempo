<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/mark-night.png">
    <img src="images/mark.png" width="68" alt="画序 BrushTempo">
  </picture>
</p>
<h1 align="center">画序 BrushTempo</h1>
<p align="center">Photoshop 绘画计时与缩时录像<br>Drawing timer and canvas time-lapse recorder for Photoshop</p>
<p align="center"><a href="https://github.com/yinmoo/BrushTempo/releases/download/v1.6.0/BrushTempo-1.6.0.zip"><b>下载 Windows 版 · Download v1.6.0</b></a>　 · 　<a href="https://github.com/yinmoo/BrushTempo/releases/download/v1.6.0/BrushTempo-1.6.0.zip.sha256">SHA-256</a>　 · 　<a href="#installation-and-first-recording">English</a></p>

<p align="center">
  <img src="images/minimal-day.png" width="280" alt="中文日间面板，点圆键开始录制">
  <img src="images/minimal-en.png" width="280" alt="English night panel while recording">
</p>

画序记录 Photoshop 画布的变化。你可以在画布中保留参考图层，让它在录像中隐藏。默认只显示计时和录制键，展开后可以预览、剪辑、查看历史和统计。画布尺寸或分辨率变化时，智能取景会跟随画面调整。

BrushTempo records changes to the Photoshop canvas. Keep reference layers visible while drawing and omit them from the recording. Expand the compact timer for preview, editing, history and stats. Smart framing follows your artwork as the canvas changes.

**免费用于个人和商业创作，作品权利归创作者。** 可免费转发完整原包，禁止转卖插件和分发改版。本仓库仅用于发布。请下载 [BrushTempo-1.6.0.zip](https://github.com/yinmoo/BrushTempo/releases/download/v1.6.0/BrushTempo-1.6.0.zip)。GitHub 自动生成的 Source code 压缩包仅含说明和示意图。

**Free for personal and commercial creation.** Creators keep their rights. Free redistribution of the intact official archive is permitted. Resale and distribution of modified versions are prohibited. Get the installer above. GitHub’s Source code archives contain only documentation and screenshots.

[免费使用许可 / License](LICENSE.md) · [本地数据与隐私 / Privacy](PRIVACY.md) · [第三方说明 / Notices](NOTICES.md)

## 安装与首次录制

适用于 64 位 Windows，Photoshop 2025（26.x）须安装在默认的 `C:\Program Files\Adobe\Adobe Photoshop 2025`。需要启用生成器，并能在 PATH 中找到带有 MJPEG、PNG、libx264 和 FFV1 编码器的 [FFmpeg](https://ffmpeg.org/download.html)。建议使用 RGB 8 位画稿，给录制盘预留超过 12 GB 的空间。

1. 完整解压安装包到本地目录，双击 `Check.cmd` 检查环境。若缺少 FFmpeg，可在终端执行 `winget install --id Gyan.FFmpeg -e`，重新打开终端后再检查。
2. 保存画稿并退出 Photoshop。双击 `Install.cmd`。安装包未做数字签名，首次安装将请求管理员权限写入 Photoshop 的 Generator 加载目录。请核对来源和校验值。
3. 打开 Photoshop。在「编辑 → 首选项 → 增效工具」确认启用「生成器」。如果刚启用，请重启 Photoshop。
4. 双击 `OpenPanel.cmd` 打开本机浏览器面板。已配置 CEP 12 开发环境的电脑还可从「窗口 → 扩展功能（旧版）→ 画序 BrushTempo」打开停靠面板。安装程序不会更改 CEP 注册表设置。
5. 打开画稿，落笔会自动计时。要录制，请点击大圆键。显示红色方块和已存帧数时正在录制，再点一次停止。录制过程中收起详情不影响录制。
6. 点击「展开详情」可查看画面，调整画质、智能取景、隐藏图层、录制范围和自动录制。建议在开始前选好需要隐藏的参考图层。点击「导出视频」，在浏览器工作台选择「这幅画的全过程」或「仅当前片段」。

用「中」或「EN」切换语言，按钮显示当前界面语言。点击太阳或月亮切换日夜配色。设置里可启用自动录制、修改保存目录、调整计时空闲时长，或开启画布英文和图层命名中文的输入法助手。

**录制边界**　插件按画布变化采样。笔刷优先会在抬笔后抓取画面，连续笔画可能合并。全过程导出按时间合并同一画稿已保存、未排除的帧。停录期间的步骤无法补录。修改隐藏项前保存的帧仍可能包含参考图，请在分享前检查。

**升级与卸载**　升级沿用旧版绘时的设置和记录。退出 Photoshop 后双击 `Uninstall.cmd` 卸载，保留画稿、用时、录制帧和已导出视频。首次安装的加载文件供本机 Photoshop 2025 使用，卸载也会移除此文件，多用户电脑请留意。

## Installation and first recording

Requires 64-bit Windows, Photoshop 2025 (26.x) in the default folder `C:\Program Files\Adobe\Adobe Photoshop 2025`, Generator and [FFmpeg](https://ffmpeg.org/download.html) on PATH with the MJPEG, PNG, libx264 and FFV1 encoders. Use RGB 8-bit artwork and leave more than 12 GB free on the recording drive.

1. Extract the entire ZIP and run `Check.cmd`. If FFmpeg is missing, one installation option is `winget install --id Gyan.FFmpeg -e`. Reopen the terminal and check again.
2. Save your work, quit Photoshop and run `Install.cmd`. The package is unsigned. Check its origin and checksum. First installation requests administrator access to install the Generator loader.
3. In Photoshop, check **Edit → Preferences → Plug-ins → Enable Generator**. Restart Photoshop if you just enabled it.
4. Run `OpenPanel.cmd` to open the local panel in your browser. If CEP 12 development mode is already enabled, a dockable panel is also available under **Window → Extensions (Legacy) → 画序 BrushTempo**. The installer leaves CEP registry settings alone.
5. Open a document and draw to start the timer. Press the large circle to record. A red stop square and a saved frame count indicate recording. Press again to stop. Hiding the details keeps recording active.
6. Choose **Show details** to view the canvas and adjust capture quality, framing, hidden layers, recording scope and auto-record. Exclude reference layers before starting. Use **Export video** to open the browser editor and export the full drawing process or a single clip.

The language button shows the current language. Press **中** to switch to English or **EN** to switch to Chinese. Use the sun or moon to change the theme. Settings include auto-record, folder locations, timer idle delay and an optional Chinese input helper.

**Capture limits**　Brush priority waits for pen-up and can merge rapid changes. Full-process export combines retained frames from the same artwork in time order. It cannot recover edits made while recording was off. Earlier frames can still contain layers excluded later. Review them before sharing.

**Upgrades and removal**　Existing PaintLog settings and history are preserved. Quit Photoshop and run `Uninstall.cmd` to remove the plug-in while keeping your artwork, times, frames and exports. The Generator loader is shared across Windows users of Photoshop 2025 and is removed during uninstall.

## 预览与剪辑 / Preview and editing

<p align="center"><img src="images/recording.png" width="240" alt="展开详情"><img src="images/workbench-day.png" width="680" alt="画序剪辑工作台，示例为灯塔插画"></p>

[English editor screenshot](images/workbench-en.png) · [Releases](https://github.com/yinmoo/BrushTempo/releases)
