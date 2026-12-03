# Xhongguo · X红果 正式发布

Xhongguo 是基于 libxposed API 102 的 Android Xposed / LSPosed 模块，为红果免费短剧提供播放体验优化、界面精简及独立设置。

**[下载最新正式版 APK](https://github.com/yagay/Xhongguo-release/releases/latest/download/Xhongguo-release.apk)** · [版本记录](https://github.com/yagay/Xhongguo-release/releases) · [最新发布详情](https://github.com/yagay/Xhongguo-release/releases/latest)

## 主要功能

| 分类 | 功能 |
| --- | --- |
| 播放设置 | 画质策略、默认倍速、音频暂停恢复、滑动优化、禁用双击与下拉刷新 |
| 后台与小窗 | 系统媒体、应用内持续播放、迷你播放条、视频小窗（条件性/实验性） |
| 播放器显示 | 独立进度条隐藏、时间及当前集数、沉浸显示 |
| 界面清理 | 首页/全集独立控件、收藏/搜图引导气泡、底部导航、我的页面、长按与弹幕菜单 |
| 广告与内容过滤 | 已适配的广告、推广、金币、红包和直播数据过滤 |
| 模块管理 | 外观、快捷入口、设置备份恢复、运行状态、日志导出、自动更新 |

各 Hook 的效果取决于当前客户端、作用域和原生结构，后台、小窗、搜图浮层等仍需真机确认，不承诺所有版本和控件均有效。

## 安装和更新

1. Android 10（API 29）或以上，兼容 libxposed API 102 的 LSPosed/Xposed 环境。
2. 安装 `Xhongguo-release.apk`，在 LSPosed 启用模块与红果国版作用域，打开模块启用总开关和所需功能，再重启红果。外部音频检测需要系统框架作用域，首次启用后重启手机。
3. 推荐红果国版 7.4.7.32；源码静态分析参考 7.4.7.67，不代表全部功能通过。其他版本以运行检测为准。红果客户端从[官方渠道](https://hongguoduanju.com/download)或[应用宝](https://sj.qq.com/appdetail/com.phoenix.read)下载。
4. 新版模块首页支持匿名自动/手动检查更新，下载后校验 SHA-256、版本、包名及已安装签名，经系统安装器确认。无需 GitHub Token。旧测试签名不同可能不能覆盖，先备份配置。

## 发布资产与支持

每个正式 Release 提供签名 APK 与 [latest.json](https://github.com/yagay/Xhongguo-release/releases/latest/download/latest.json)。版本清单用于 App 检查更新，不需手动安装。公开仓库不包含私人源码；GitHub 自动生成的 Source code 压缩包仅包含此公开仓库文件，不是模块源码。

遇到问题请在红果复现后从 Xhongguo 首页或工具导出诊断 ZIP，提供模块/红果版本、设备环境、开关及复现步骤。分享前检查个人信息。QQ群：**106204749**。

本模块仅用于个人学习及技术交流，请遵守适用法律与服务规则。
