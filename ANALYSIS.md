# 红果短剧 App 分析报告

> 用于 The Red 项目参考

## 📦 应用信息

| 项目 | 值 |
|-----|-----|
| 包名 | `com.phoenix.read.oversea.gp` |
| 版本 | 7.1.3.32 |
| APK 大小 | ~180MB (26 个 dex 文件) |
| 目标 SDK | 35 (Android 15) |

---

## 🎯 核心功能模块

### 1. 短剧/视频播放
- `activity_short_series.xml` - 短剧列表
- `activity_short_series_detail.xml` - 短剧详情
- `activity_audio_player.xml` - 音频/视频播放器
- `aos_activity_landscape_video.xml` - 横屏播放
- 支持投屏 (`activity_video_coll_landing.xml`)

### 2. 会员/VIP 系统
- VIP 开通/续费
- 免广告特权
- 金币奖励系统
- 听书时长兑换

### 3. 金币/钱包系统
- 每日签到 (`audio_inspire_daily_sign`)
- 任务系统 (`POLARIS_LYNX_TASK_PAGE_URL`)
- 金币兑换现金 (`coin_to_cash`)
- 邀请好友

### 4. 账户系统
- 手机号登录
- 第三方登录 (微信、QQ、微博)
- 隐私设置

### 5. 社区功能
- 评论 (`aos_common_feed_layout_video_comment_count`)
- 点赞 (`aos_common_feed_layout_video_digg`)
- 分享 (`aos_common_feed_layout_video_share`)
- 收藏

### 6. 广告系统
- 开屏广告
- 信息流广告
- 视频广告
- 激励视频广告

---

## 📱 页面结构

### 底部 Tab 导航
1. **首页/推荐** - `activity_main_fragment`
2. **发现** - 探索内容
3. **消息** - 通知消息
4. **我的** - 个人中心

### 主要页面
| 页面 | 布局文件 |
|-----|---------|
| 首页 | `aos_activity_home_feed.xml` |
| 详情页 | `activity_short_series_detail.xml` |
| 播放页 | `activity_audio_player.xml` |
| 搜索 | `aos_feed_top_tab_container.xml` |
| 个人中心 | `aos_profile_item_profile_tab.xml` |

---

## 💰 变现模式

### 1. 会员订阅
- 月卡/季卡/年卡
- 免广告
- 免费畅读/畅听

### 2. 金币系统
- 签到送金币
- 看视频领金币
- 邀请好友得金币
- 金币可提现

### 3. 广告收入
- 激励视频广告
- 开屏广告
- 信息流广告

---

## 🎨 UI 特点

### 设计风格
- 简洁现代
- 暗色模式支持 (`drawable-night`)
- 圆角卡片设计

### 动画效果
- Lottie 动画 (`*.json`)
- 点赞爆炸效果 (`aos_anim_likes_explode`)
- 收藏动画

### 资源文件
- 11000+ drawable 资源
- 多语言支持 (中文 `config.zh.apk`)
- 多分辨率支持 (hdpi, xhdpi, xxhdpi, xxxhdpi)

---

## 🔧 技术栈推测

| 类型 | 技术 |
|-----|------|
| 框架 | 原生 Android (可能基于字节跳动框架) |
| 架构 | MVVM + Jetpack |
| 推送 | 小米 Push (MIPUSH_RECEIVE) |
| 支付 | 支付宝、微信支付 |
| 视频 | 自研播放器 |
| 存储 | 本地 SQLite + 服务器 |

---

## 📋 The Red 可参考的功能

| 功能 | 参考实现 |
|-----|---------|
| 沉浸式播放器 | 参考 `activity_audio_player.xml` |
| 签到系统 | `audio_inspire_daily_sign_*` 字符串 |
| VIP 会员 | `vip_entrance_text`, `buy_vip_*` |
| 金币/钱包 | `coin_*` 字符串资源 |
| 底部导航 | `activity_main_fragment_bottom_anim.xml` |
| 视频卡片 | `aos_common_feed_layout_video_*` |
| 分享功能 | `aos_share_text` |

---

## 📂 资源位置

反编译文件位置: `~/.openclaw/workspace/hongguo-drama/`

```
sources/
├── AndroidManifest.xml    # 清单文件
├── assets/                 # 资源文件 (JS, JSON, Lottie)
├── res/
│   ├── layout/             # 布局 XML
│   ├── drawable/           # 图片资源
│   ├── values/strings.xml # 字符串资源
│   └── ...
└── classes*.dex            # 编译后的代码
```
