# 大医精诚 · 体验版更新源（旧个性化版迁移通道，公开分发）

本仓库是旧 WebView 个性化版内置的更新清单地址，现保留用于让已安装的旧个性化版在 App 内「检查更新」后直接覆盖升级到原生体验版。
新体验版后续更新走主仓库 cAme11ia-jyx/cAme11ia--app 的 experience.json。

- personal.json —— 旧版更新清单，指向体验版 1.0.7 / versionCode 94
- yike-personal.apk —— 对应的体验版安装包，size 6742220，sha256 379a66434abf655478d9131eaca3abb17707e47c818a550e0b58a2f9d3e19158

## 为什么公开

App 的更新器是匿名 HTTPS GET，不带令牌；清单里只有版本号、哈希与更新说明，没有网盘提取码等敏感信息。

## 维护

首次迁移完成后旧个性化版会安装新体验版（包名仍为 app.yike.timetable.personal），之后由体验版读取主仓库 experience.json 更新。