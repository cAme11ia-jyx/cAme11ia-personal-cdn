# 大医精诚 · 课程表（体验版）

右江民族医学院课表应用「大医精诚」的**体验版 / 抢先测试通道**。  
新功能先在这里发布、测试，确认稳定后再同步到正式版。体验版与正式版**包名不同，可以同时安装**；图标底色已与正式版统一为校徽绿。

## 当前体验版

| 项目 | 内容 |
| --- | --- |
| 版本 | **v1.1.1 / versionCode 98** |
| 包名 | `app.yike.timetable.personal` |
| 应用名 | 大医精诚·体验版 |
| 更新通道 | `experience.json`（本仓库） |
| 系统要求 | Android 8.0+（minSdk 26） |

## 下载与更新

- **最新体验版 APK**：[下载 v1.1.1](https://raw.githubusercontent.com/cAme11ia-jyx/dayi-jingcheng-experience/main/yike-experience-1.1.1.apk)
- **Release 页面**：[查看体验版发布](https://github.com/cAme11ia-jyx/dayi-jingcheng-experience/releases)
- **App 内更新**：在「我的 → 版本更新」中检查更新。体验版固定读取本仓库的 [`experience.json`](https://raw.githubusercontent.com/cAme11ia-jyx/dayi-jingcheng-experience/main/experience.json)，不再沿用旧版遗留的自定义地址。
- **小体量增量更新**：延续 YKD1 增量更新，vc96 → vc97 补丁 `yike-experience-1.1.0-from-96.patch` 约 **1.59 MB**（完整包约 6.76 MB，节省约 **76.5%**）；校验大小与 SHA-256，不匹配时自动回退完整包。
- **网络兼容**：清单请求自动加时间戳绕过 raw CDN 缓存，raw 读取失败时回退 jsDelivr 镜像。

### 更新清单

- [`experience.json`](experience.json) —— 体验版专用清单
- 当前版本：`v1.1.0`，完整包 `yike-experience-1.1.1.apk`
- 增量补丁：`yike-experience-1.1.0-from-96.patch`

### 旧 WebView 个性化版迁移入口

为兼容仍在使用旧 WebView 个性化版（vc87 / 1.6.4 及更早）的同学，本仓库保留：

- [`personal.json`](personal.json) —— 旧个性化版读取的更新清单，已指向体验版 1.1.0 / vc97
- [`yike-personal.apk`](yike-personal.apk) —— 旧个性化版迁移安装包（即体验版 1.1.0）

旧个性化版在 App 内检查更新即可直接覆盖升级为原生体验版；升级完成后，后续更新改走本仓库的 `experience.json`。

## 当前体验内容

相对正式版 v1.0.6，体验版 v1.1.1 主要包含：

- **「我的」页面 UI/UX 优化**：统一 16dp 圆角卡片、16dp 内边距、12dp 卡片间距与 16dp 页面边距
- **教务账号卡片重排**：状态徽章、学号、同步信息独立成行，退出收至右上角；「立即同步课表」主按钮与「重新登录」描边按钮等宽等高
- **外观设置分段控件**：浅色 / 深夜 / 自动三等分，选中态橙色填充 + 深色文字，并配太阳 / 月亮 / 自动图标
- **统一设置列表组**：仅保留版本更新入口（已移除导出到系统日历入口）；版本号改为胶囊徽章
- **紧凑关于卡片**：应用介绍完整显示、不再截断；「隐私与安全说明」默认收起、点击展开
- **更新检测修复**：固定读取 `experience.json`，忽略旧版遗留更新源；支持防缓存与镜像回退

## 隐私与安全

- 课表、成绩、考试与评价缓存**只保存在本机**，账号密码加密存储在本机
- 直接连接学校教务系统，**不经过任何第三方服务器**
- 只读取你自己的教务数据，不修改成绩、不代抢课
- 不收集、不上传任何个人信息

## 相关仓库

- **正式版仓库**：[cAme11ia-jyx/dayi-jingcheng](https://github.com/cAme11ia-jyx/dayi-jingcheng)
- **体验版仓库**（本仓库）：[cAme11ia-jyx/dayi-jingcheng-experience](https://github.com/cAme11ia-jyx/dayi-jingcheng-experience)

## 说明

体验版用于提前验证新功能，可能包含尚未完全稳定的改动；追求稳定建议使用正式版。本项目为个人自制并面向右江民族医学院同学公开分发的课表工具，与学校官方无关。