# 本地数据与隐私 / Local data and privacy

画序通过 Photoshop Generator 读取文档状态和画布合成图。计时会记录文档名称、路径、作画时长和按日统计。设置、图层排除项、片段索引和故障日志在本机保存。开始录制或启用自动录制后，画面帧会写入所选目录。展开详情或手动刷新可能读取一张画布预览。

- 设置和索引位于 `%APPDATA%\PaintLog`。这是兼容旧版的内部目录名。
- 全新安装的录制帧默认位于 `%LOCALAPPDATA%\BrushTempo\Frames`，视频默认位于 `%USERPROFILE%\Videos\BrushTempo`。升级保留已有设置。可在设置中更改两个位置，旧片段仍从原目录读取。
- 面板与剪辑页只连接本机 `127.0.0.1` 的临时端口。插件没有云端上传或使用统计上报功能。请勿分享 `connection.json`、面板网址、运行日志或录制帧目录。浏览器、同步盘及系统备份可能会另行留存数据。
- 笔刷优先模式会查询鼠标主键按下状态、最近输入的时间或磁盘余量。可选的输入法助手会识别 Photoshop 的焦点窗口和控件类型。两者均不记录键入的内容。全新安装默认关闭输入法助手。
- 隐藏图层只影响之后采集的画面。更改隐藏项会另起片段。导出全过程前请检查早期片段，必要时在剪辑页排除不应公开的帧。
- 卸载保留你的数据。清理片段会删除对应的帧文件，请先备份。

## English

BrushTempo reads document state and the composited canvas through Photoshop Generator. It stores document names and paths, drawing time, daily totals, preferences, layer exclusions, clip indexes and diagnostic logs locally. Recording, including optional automatic recording, writes frames to the selected folder. Opening or refreshing the preview can request a canvas image.

- Settings and indexes use the legacy-compatible folder `%APPDATA%\PaintLog`.
- A fresh installation uses `%LOCALAPPDATA%\BrushTempo\Frames` for recordings and `%USERPROFILE%\Videos\BrushTempo` for exports. Upgrades keep existing paths. You can change both folders in Settings. Older clips still use their original locations.
- The panel and editor connect to a temporary port on `127.0.0.1` only. BrushTempo has no cloud upload or analytics reporting. Keep `connection.json`, panel URLs, logs and frame folders private. Your browser, sync tools and backups may retain copies.
- Brush priority checks the primary pointer button, last input time or free disk space. The optional input helper detects Photoshop focus and control types. Neither helper records typed text. The input helper is off on fresh installations.
- A layer exclusion affects future captures only. Changing it starts a new clip. Review older clips and exclude sensitive frames before sharing a full-process export.
- Uninstalling keeps your data. Deleting a clip removes its frame files. Back up important recordings first.
