# Surge 模块集合

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/5jwoj/Surge/blob/main/LICENSE)
[![Surge](https://img.shields.io/badge/Surge-iOS%205.0%2B%20%7C%20Mac%204.0%2B-orange.svg)](https://nssurge.com)

精选实用的Surge模块集合，提升您的网络体验。

## 📦 模块列表

### 1️⃣ IPPure - IP纯净度检测

实时监控代理节点的IP纯净度，帮助您选择最优质的代理服务器。

**功能特点**：
- 🎯 单节点监控
- 📊 纯净度评分 (0-100%)
- 🏠 IP类型识别（住宅/机房、原生/广播）
- 🌍 地理位置显示
- ⚡ 实时延迟测量

**安装地址**：
```
https://raw.githubusercontent.com/5jwoj/Surge/main/ippure/ippure.sgmodule
```

**详细文档**：[IPPure README](./ippure/README.md)

---

### 2️⃣ Gemini节点检测器

检测Gemini策略组中哪些节点可以访问Gemini API，并按延时排序显示结果。

#### 📌 两个版本可选：

##### 原版 (简化版)
**功能特点**：
- ✅ 自动节点发现
- ✅ Gemini API连通性测试
- ✅ 延时测量和排序
- 🥇 前三名节点特殊标记
- 📊 可用/不可用节点统计

**安装地址**：
```
https://raw.githubusercontent.com/5jwoj/Surge/main/gemini-checker/gemini_checker.sgmodule
```

**详细文档**：[Gemini Checker README](./gemini-checker/README.md)

##### V2 版本 (完整版 - 多平台)
**功能特点**：
- ✅ 单节点检测 + 批量检测
- ✅ 自动切换到最优节点
- ✅ 可用节点历史记录
- ⚡ 快速检测模式
- 📱 支持 Surge / Quan X / Loon / Shortcuts

**详细文档**：[Gemini Checker V2 README](./gemini-checker-v2/README.md)

**版本对比**：[版本说明](./gemini-checker-v2/VERSION_INFO.md)

---

### 3️⃣ X (Twitter) 网页版去广告

移除网页版 X (Twitter) 广告，包括时间线推荐信息流广告、正在关注页面广告以及推文详情评论区的推广内容。

**功能特点**：
- 🎯 HomeTimeline / HomeLatestTimeline 信息流广告过滤
- 💬 TweetDetail 推文详情与评论区推广过滤
- 📱 支持 **Loon 插件** 与 **Surge 模块**

**Loon 插件安装地址**：
```
https://raw.githubusercontent.com/5jwoj/Surge/main/X/X_ads.plugin
```

**Surge 模块安装地址**：
```
https://raw.githubusercontent.com/5jwoj/Surge/main/X/X_ads.sgmodule
```

**详细文档**：[X Ads README](./X/README.md)

---

### 4️⃣ 拼多多打卡（自动获取 CK）— Loon 插件

自动抓取拼多多登录凭证（`PDDAccessToken`），每日定时完成拼多多百亿补贴会员页签到打卡，并推送打卡结果。

**功能特点**：
- 🍪 打开拼多多百亿补贴会员页自动获取 CK
- ⏰ 每日定时自动打卡（默认 08:18）
- 🎁 打卡抽奖日自动跳过
- 📊 签到成功 / 已打卡 / CK 失效 / 风控等情况推送通知

**Loon 插件安装地址**：
```
https://raw.githubusercontent.com/5jwoj/Surge/main/pdd-daka/pdd_daka.plugin
```

**致谢**：本插件由 **5jwoj** 改写自 **TG@ZenMoFiShi** 的 Quantumult X 脚本（[ZenmoFeiShi/Qx](https://github.com/ZenmoFeiShi/Qx)），感谢原作者的无私分享！

**详细文档**：[拼多多打卡 README](./pdd-daka/README.md)

---

## 🚀 快速开始

### Loon 插件安装方法

1. 打开 Loon 应用
2. 点击「配置」->「插件」
3. 点击右上角「+」，粘贴上方对应的插件 URL
4. 确保已开启 MITM 并信任证书

### Surge 模块安装方法

1. 打开Surge应用
2. 点击底部「模块」标签
3. 点击右上角「+」
4. 选择「安装新模块」
5. 粘贴上方对应的模块URL
6. 点击「确定」

### 使用建议

- **IPPure**：适合需要监控代理IP质量的场景，特别是访问流媒体、电商等服务
- **Gemini Checker**：适合使用Gemini AI服务，需要找到最优节点的用户
- **拼多多打卡**：适合需要每日自动完成拼多多百亿补贴会员签到的用户

## 📁 仓库结构

```
Surge/
├── README.md                # 本文件
├── X/                       # X (Twitter) 网页版去广告
│   ├── X_ads.js             # 广告过滤脚本 (v1.0.0)
│   ├── X_ads.plugin         # Loon 插件
│   ├── X_ads.sgmodule       # Surge 模块
│   └── README.md
├── pdd-daka/                # 拼多多打卡（Loon 插件）
│   ├── pdd_daka.js          # Loon 脚本 (v1.0.0)
│   ├── pdd_daka.plugin      # Loon 插件
│   └── README.md
├── ippure/                  # IP纯净度检测模块
│   ├── ippure.sgmodule
│   ├── ippure_panel.js
│   ├── README.md
│   └── TROUBLESHOOTING.md
├── gemini-checker/          # Gemini节点检测模块 (原版)
│   ├── gemini_checker.sgmodule
│   ├── gemini_checker.js
│   ├── README.md
│   └── USAGE.md
└── gemini-checker-v2/       # Gemini节点检测模块 (V2 完整版)
    ├── gemini-checker.js
    ├── gemini-quick-check.js
    ├── README.md
    ├── CHANGELOG.md
    ├── VERSION_INFO.md
    ├── Surge/               # Surge 配置
    ├── QuantumultX/         # Quan X 配置
    ├── Loon/                # Loon 配置
    └── Shortcuts/           # iOS 快捷指令
```

## 🔧 要求

- **Surge iOS**: 5.0 或更高版本
- **Surge Mac**: 4.0 或更高版本

## 💡 常见问题

### 模块无法加载？
- 检查Surge版本是否符合要求
- 确认网络连接正常
- 查看Surge日志获取详细错误信息

### 面板不显示？
- 确认模块已启用
- 检查策略组名称是否正确
- 重启Surge应用

更多问题请查看各模块的详细文档。

## 📝 版本历史

### v1.0.0 (2026-01-06)
- 🎉 重构仓库结构
- ➕ 新增Gemini节点检测模块
- ✅ IPPure模块稳定版本

## 🤝 贡献

欢迎提交Issue和Pull Request！

## 📄 许可证

本项目采用 MIT 许可证。

## ⭐ Star

如果这些模块对您有帮助，请给个⭐支持一下！

---

**问题反馈**: [GitHub Issues](https://github.com/5jwoj/Surge/issues)
