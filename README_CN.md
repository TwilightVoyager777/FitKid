[English](./README.md) | [中文](./README_CN.md)

# FitKid

![Swift](https://img.shields.io/badge/Swift-5.9-F05138?logo=swift&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-16%2B-000000?logo=apple&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-15-147EFB?logo=xcode&logoColor=white)
![CocoaPods](https://img.shields.io/badge/CocoaPods-1.12-EE3322?logo=cocoapods&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> 一款面向儿童的 AI 健身 iOS 应用，集姿态识别、AR 机器人教练、食物识别和游戏化运动记录于一体。

---

## 架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        FitKid iOS 应用                          │
│                                                                 │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌─────────────┐  │
│  │  主页    │   │  运动    │   │   饮食   │   │    我的     │  │
│  └──────────┘   └──────────┘   └──────────┘   └─────────────┘  │
│        │              │               │               │         │
│  ┌─────▼──────┐  ┌────▼──────┐  ┌────▼──────┐  ┌────▼──────┐  │
│  │  图表/计划 │  │ QuickPose │  │  Core ML  │  │  ARKit /  │  │
│  │  卡路里统计│  │ AI 姿态   │  │ 食物识别  │  │RealityKit │  │
│  │  今日计划  │  │ 动作计数  │  │   模型    │  │ 3D 机器人 │  │
│  └────────────┘  └───────────┘  └───────────┘  └───────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │               Core Data（本地持久化存储）                 │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 目录结构

```
FitKiddemo/
├── Fit Kid  use pod/                  # 主应用源码
│   ├── Api-----------/                # 工具类、扩展、按钮样式
│   │   ├── CodableBundleExtension.swift
│   │   ├── extension.swift
│   │   ├── PressButtonStyle.swift
│   │   ├── RobotModelApiForAR.swift   # AR 机器人资产加载
│   │   └── timeAPI.swift
│   ├── Model---------/                # 数据模型 & Core Data
│   │   ├── Model.swift                # 核心数据模型
│   │   ├── FoodModel.swift
│   │   ├── CoreDataModel.swift
│   │   ├── CaloriesFakeModel.swift
│   │   ├── JiHuaType.swift            # 运动计划类型
│   │   ├── Choose3DModelData.swift
│   │   └── Badge/ RingShape/          # UI 图形模型
│   ├── View----------/                # SwiftUI 视图
│   │   ├── TabLayoutView.swift        # 根 Tab 容器
│   │   ├── HomeView.swift             # 首页仪表盘
│   │   ├── FoodView.swift             # 饮食记录
│   │   ├── MineView.swift             # 用户个人中心
│   │   ├── HonorView.swift            # 奖章与证书
│   │   ├── ChartView.swift            # 卡路里图表
│   │   ├── JihuaView.swift            # 运动计划
│   │   ├── FitKidQuickPose/           # AI 姿态识别视图
│   │   │   ├── FitKidQuickPoseView.swift        # 开合跳
│   │   │   └── FitKidQuickPoseView_Situps.swift # 仰卧起坐
│   │   ├── SportView/                 # 运动列表与排行
│   │   ├── SportDetailView/           # 运动详情页
│   │   ├── Administrators/            # 相机与拍摄功能
│   │   └── View/                      # 营养素详情视图
│   ├── ViewModel---------/            # MVVM ViewModel
│   │   ├── ARRobotView/               # AR 3D 机器人教练
│   │   ├── CaptureSample/             # LiDAR 3D 物体扫描
│   │   └── Utility/
│   └── Resources---------/            # 静态资源
│       ├── food.mlmodel               # Core ML 食物识别模型
│       ├── JSON/food.json             # 食物营养数据库
│       └── Object/                    # 3D USDZ 模型资产
├── Fit Kid.xcodeproj/
├── Fit Kid  use pod.xcworkspace/
├── Model.xcdatamodeld/                # Core Data 数据库 Schema
├── Podfile
└── Podfile.lock
```

---

## 功能列表

| 标签页 | 功能 | 技术 |
|--------|------|------|
| 主页 | 今日运动计划、活动摘要 | SwiftUI Charts |
| 主页 | 排行榜与积分 | Core Data |
| 主页 | 卡路里历史图表 | ChartView SPM |
| 运动 | 运动项目库（跳绳、开合跳、仰卧起坐…） | SwiftUI |
| 运动 | AI 实时动作计数 | QuickPose SDK |
| 运动 | 3D AR 机器人教练同步镜像动作 | ARKit + RealityKit |
| 饮食 | 食物营养查询与记录 | Core ML + food.json |
| 饮食 | 一日三餐计划（早/午/晚餐） | Core Data |
| 我的 | 成就奖章与证书展示 | SwiftUI 动画 |
| 我的 | 虚拟形象展示 | ARKit |
| 我的 | LiDAR 3D 物体扫描 | RealityKit Capture |

---

## 快速开始

### 环境要求

| 工具 | 版本 |
|------|------|
| Xcode | 15.0+ |
| iOS 最低版本 | 16.0+ |
| CocoaPods | 1.12+ |
| macOS | 13 Ventura+ |

### 构建与运行

```bash
# 1. 克隆仓库
git clone <your-repo-url>
cd FitKiddemo

# 2. 安装 CocoaPods 依赖
pod install

# 3. 打开 workspace（注意：不是 .xcodeproj）
open "Fit Kid  use pod.xcworkspace"

# 4. 选择真机或模拟器（iOS 16+），按下运行（⌘R）
```

> **注意：** QuickPose 姿态识别和 ARKit 功能需要搭载 A12 及以上芯片的真机设备，模拟器无法运行这些功能。

---

## 技术栈

| 类别 | 库 / 框架 | 用途 |
|------|-----------|------|
| UI | SwiftUI | 声明式 UI |
| 架构 | MVVM | 视图 / ViewModel 分离 |
| 持久化 | Core Data | 本地数据存储 |
| AI 姿态 | [QuickPose iOS SDK](https://github.com/quickpose/quickpose-ios-sdk) | 实时身体姿态识别与动作计数 |
| AR | ARKit + RealityKit | 3D 机器人教练叠加显示 |
| AR 辅助 | [ARKit-SmartHitTest](https://github.com/maxxfrazer/ARKit-SmartHitTest) | 精确平面检测 |
| AR 焦点 | [FocusEntity](https://github.com/maxxfrazer/FocusEntity) | AR 放置引导 |
| 机器学习 | Core ML | 食物图像识别 |
| 图表 | [ChartView](https://github.com/AppPear/ChartView) | 卡路里与活动图表 |
| Tab 栏 | [AxisTabView](https://github.com/jasudev/AxisTabView) | 动画自定义标签栏 |
| 卡片 | [SlideOverCard](https://github.com/joogps/SlideOverCard) | 上拉卡片弹层 |
| 卡片 | [CardCarousel](https://github.com/bkeys818/CardCarousel) | 可滑动卡片轮播 |

---

## 许可证

本项目基于 [MIT License](./LICENSE) 开源。
