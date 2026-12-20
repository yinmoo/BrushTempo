# 画序 BrushTempo 1.6.1

[返回功能介绍](README.md) · [English](#installation-and-first-recording) · [下载 Windows 安装包](https://github.com/yinmoo/BrushTempo/releases/download/v1.6.1/BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip) · [SHA-256](https://github.com/yinmoo/BrushTempo/releases/download/v1.6.1/BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip.sha256)

请下载 **BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip**。GitHub 的 Source code 压缩包仅含说明和示例。

## 安装与首次录制

适用于 64 位 Windows，Photoshop 2025（26.x）须安装在默认的 `C:\Program Files\Adobe\Adobe Photoshop 2025`。需要启用生成器，并能在 PATH 中找到带有 MJPEG、PNG、libx264 和 FFV1 编码器的 [FFmpeg](https://ffmpeg.org/download.html)。建议使用 RGB 8 位画稿，给录制盘预留超过 12 GB 的空间。

1. 完整解压安装包到本地目录，双击 `Check.cmd` 检查环境。若缺少 FFmpeg，可在终端执行 `winget install --id Gyan.FFmpeg -e`，重新打开终端后再检查。
2. 保存画稿并退出 Photoshop。双击 `Install.cmd`。安装包未经数字签名，首次安装将请求管理员权限写入 Photoshop 的 Generator 加载目录。请核对来源和校验值。
3. 打开 Photoshop。在「编辑 → 首选项 → 增效工具」确认启用「生成器」。如果刚启用，请重启 Photoshop。
4. 双击 `OpenPanel.cmd` 打开本机浏览器面板。已配置 CEP 12 开发环境的电脑还可从「窗口 → 扩展功能（旧版）→ PS 绘画录制与计时 · 画序 BrushTempo」打开停靠面板。安装程序不会更改 CEP 注册表设置。
5. 打开画稿，落笔会自动计时。要录制，请点击大圆键。显示红色方块和已存帧数时正在录制，再点一次停止。录制过程中收起详情不影响录制。
6. 点击「展开详情」可查看画面，调整画质、智能取景、隐藏图层、录制范围和自动录制。建议在开始前选好需要隐藏的参考图层。点击「导出视频」，在浏览器工作台选择「这幅画的全过程」或「仅当前片段」。

用「中」或「EN」切换语言，按钮显示当前界面语言。点击太阳或月亮切换日夜配色。设置里可启用自动录制、修改保存目录、调整计时空闲时长，或开启画布英文和图层命名中文的输入法助手。

**录制边界**　插件按画布变化采样。笔刷优先会在抬笔后抓取画面，连续笔画可能合并。全过程导出按时间合并同一画稿已保存、未排除的帧。停录期间的步骤无法补录。修改隐藏项前保存的帧仍可能包含参考图，请在分享前检查。

**升级与卸载**　升级沿用旧版绘时的设置和记录。退出 Photoshop 后双击 `Uninstall.cmd` 卸载，保留画稿、用时、录制帧和已导出视频。首次安装的加载文件供本机 Photoshop 2025 使用，卸载也会移除此文件，多用户电脑请留意。

### 常见问题

**为什么计时在走，录像里没有新画面？**<br>
计时和录制分开控制。圆形按钮表示可以开始录制。录制时按钮变为方形，下方显示已存帧数。静止画面和重复画面不会持续增加帧数。

**怎么在下次打开画稿时自动续录？**<br>
「当前文档」模式下，开启自动录制并让该文档在录制状态下关闭。下次启动 Photoshop，再打开同一路径的画稿时会恢复录制。若想自动录制所有文档，选「全部文档」并开启自动录制，重启 Photoshop 后生效。分享前注意检查录制范围和隐藏图层。

**大画布或电脑同时跑其他任务时，选哪个档位？**<br>
从「性能优先」开始。它将采集图的长边限制在 1280 像素。「流畅录制」和「精细录制」的上限分别为 1536 和 2048 像素。设置里可以查看最近一次取图和编码的耗时。

**选了隐藏图层，为什么开头还有参考图？**<br>
旧片段按当时的图层状态保存。在「历史」里打开早期片段，排除含有参考图的帧，再导出全过程。开始录制前先选好要隐藏的图层最省事。

## Installation and first recording

[Feature overview](README.en.md) · [Windows download](https://github.com/yinmoo/BrushTempo/releases/download/v1.6.1/BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip) · [SHA-256](https://github.com/yinmoo/BrushTempo/releases/download/v1.6.1/BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip.sha256)

Download **BrushTempo-Photoshop-Recorder-Timer-1.6.1-Windows.zip**. GitHub’s Source code archives contain documentation and samples only.

Requires 64-bit Windows, Photoshop 2025 (26.x) in the default folder `C:\Program Files\Adobe\Adobe Photoshop 2025`, Generator and [FFmpeg](https://ffmpeg.org/download.html) on PATH with the MJPEG, PNG, libx264 and FFV1 encoders. Use RGB 8-bit artwork and leave more than 12 GB free on the recording drive.

1. Extract the entire ZIP and run `Check.cmd`. If FFmpeg is missing, one installation option is `winget install --id Gyan.FFmpeg -e`. Reopen the terminal and check again.
2. Save your work, quit Photoshop and run `Install.cmd`. The package is unsigned. Check its origin and checksum. First installation requests administrator access to install the Generator loader.
3. In Photoshop, check **Edit → Preferences → Plug-ins → Enable Generator**. Restart Photoshop if you just enabled it.
4. Run `OpenPanel.cmd` to open the local panel in your browser. If CEP 12 development mode is already enabled, a dockable panel is also available under **Window → Extensions (Legacy) → PS 绘画录制与计时 · 画序 BrushTempo**. The installer leaves CEP registry settings alone.
5. Open a document and draw to start the timer. Press the large circle to record. A red stop square and a saved frame count indicate recording. Press again to stop. Hiding the details keeps recording active.
6. Choose **Show details** to view the canvas and adjust capture quality, framing, hidden layers, recording scope and auto-record. Exclude reference layers before starting. Use **Export video** to open the browser editor and export the full drawing process or a single clip.

The language button shows the current language. Press **中** to switch to English or **EN** to switch to Chinese. Use the sun or moon to change the theme. Settings include auto-record, folder locations, timer idle delay and an optional Chinese input helper.

**Capture limits**　Brush priority waits for pen-up and can merge rapid changes. Full-process export combines retained frames from the same artwork in time order. It cannot recover edits made while recording was off. Earlier frames can still contain layers excluded later. Review them before sharing.

**Upgrades and removal**　Existing PaintLog settings and history are preserved. Quit Photoshop and run `Uninstall.cmd` to remove the plug-in while keeping your artwork, times, frames and exports. The Generator loader is shared across Windows users of Photoshop 2025 and is removed during uninstall.

### FAQ

**Why is the timer running while the frame count stays the same?**<br>
Timing and recording are independent. A circle means you can start recording. A square and a saved frame count indicate active recording. Static or duplicate images do not keep adding frames.

**How do I resume automatically?**<br>
In **This document** mode, enable auto-record and leave recording active when closing the document. Reopen the same file at the same path after restarting Photoshop. To cover every document, choose **All documents** and enable auto-record before restarting Photoshop. Check the scope and hidden layers before sharing.

**Which mode should I choose for large canvases?**<br>
Try Light first. It caps the captured image’s long edge at 1280 pixels. Smooth and Detail use caps of 1536 and 2048 pixels. Settings show recent capture and encoding times.

**Why is an excluded layer still in the opening frames?**<br>
Earlier frames retain the layers visible at the time of capture. Open the earlier clip in History and exclude sensitive frames before exporting the full process.
