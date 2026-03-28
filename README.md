[English](./README.md) | [中文](./README_CN.md)

# FitKid

![Swift](https://img.shields.io/badge/Swift-5.9-F05138?logo=swift&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-16%2B-000000?logo=apple&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-15-147EFB?logo=xcode&logoColor=white)
![CocoaPods](https://img.shields.io/badge/CocoaPods-1.12-EE3322?logo=cocoapods&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> An AI-powered iOS fitness app for children that combines pose detection, AR robot coaching, food recognition, and gamified exercise tracking.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        FitKid iOS App                           │
│                                                                 │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌─────────────┐  │
│  │  Home    │   │  Sport   │   │   Diet   │   │   Profile   │  │
│  │  主页    │   │  运动    │   │   饮食   │   │    我的     │  │
│  └──────────┘   └──────────┘   └──────────┘   └─────────────┘  │
│        │              │               │               │         │
│  ┌─────▼──────┐  ┌────▼──────┐  ┌────▼──────┐  ┌────▼──────┐  │
│  │  ChartView │  │ QuickPose │  │  Core ML  │  │  ARKit /  │  │
│  │  + Jihua   │  │ AI Pose   │  │   Food    │  │RealityKit │  │
│  │  Planning  │  │ Detection │  │   Recog.  │  │ 3D Robot  │  │
│  └────────────┘  └───────────┘  └───────────┘  └───────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │               Core Data  (Local Persistence)             │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
FitKiddemo/
├── Fit Kid  use pod/                  # Main app source
│   ├── Api-----------/                # Utilities, extensions, button styles
│   │   ├── CodableBundleExtension.swift
│   │   ├── extension.swift
│   │   ├── PressButtonStyle.swift
│   │   ├── RobotModelApiForAR.swift   # AR robot asset loader
│   │   └── timeAPI.swift
│   ├── Model---------/                # Data models & Core Data
│   │   ├── Model.swift                # Central data model
│   │   ├── FoodModel.swift
│   │   ├── CoreDataModel.swift
│   │   ├── CaloriesFakeModel.swift
│   │   ├── JiHuaType.swift            # Exercise plan types
│   │   ├── Choose3DModelData.swift
│   │   └── Badge/ RingShape/          # UI shape models
│   ├── View----------/                # SwiftUI views
│   │   ├── TabLayoutView.swift        # Root tab container
│   │   ├── HomeView.swift             # Dashboard
│   │   ├── FoodView.swift             # Diet tracking
│   │   ├── MineView.swift             # User profile
│   │   ├── HonorView.swift            # Achievements & certificates
│   │   ├── ChartView.swift            # Calorie charts
│   │   ├── JihuaView.swift            # Exercise plan
│   │   ├── FitKidQuickPose/           # AI pose detection views
│   │   │   ├── FitKidQuickPoseView.swift        # Jumping jacks
│   │   │   └── FitKidQuickPoseView_Situps.swift # Sit-ups
│   │   ├── SportView/                 # Exercise list & ranking
│   │   ├── SportDetailView/           # Exercise detail pages
│   │   ├── Administrators/            # Camera & capture features
│   │   └── View/                      # Nutrition detail views
│   ├── ViewModel---------/            # MVVM ViewModels
│   │   ├── ARRobotView/               # AR 3D robot coach
│   │   ├── CaptureSample/             # LiDAR 3D object capture
│   │   └── Utility/
│   └── Resources---------/            # Static assets
│       ├── food.mlmodel               # Core ML food recognition model
│       ├── JSON/food.json             # Food nutrition database
│       └── Object/                    # 3D USDZ model assets
├── Fit Kid.xcodeproj/
├── Fit Kid  use pod.xcworkspace/
├── Model.xcdatamodeld/                # Core Data schema
├── Podfile
└── Podfile.lock
```

---

## Features

| Tab | Feature | Technology |
|-----|---------|------------|
| Home | Daily exercise plan, activity summary | SwiftUI Charts |
| Home | Leaderboard & ranking | Core Data |
| Home | Calorie history charts | ChartView SPM |
| Sport | Exercise library (跳绳, 开合跳, 仰卧起坐…) | SwiftUI |
| Sport | AI real-time rep counting | QuickPose SDK |
| Sport | 3D AR robot coach that mirrors your moves | ARKit + RealityKit |
| Diet | Food nutrition lookup & logging | Core ML + food.json |
| Diet | Meal planner (breakfast / lunch / dinner) | Core Data |
| Profile | Achievement medals & certificates | SwiftUI animations |
| Profile | Virtual avatar showcase | ARKit |
| Profile | LiDAR 3D object scanning | RealityKit Capture |

---

## Quick Start

### Requirements

| Tool | Version |
|------|---------|
| Xcode | 15.0+ |
| iOS Deployment Target | 16.0+ |
| CocoaPods | 1.12+ |
| macOS | 13 Ventura+ |

### Build & Run

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd FitKiddemo

# 2. Install CocoaPods dependencies
pod install

# 3. Open the workspace (NOT the .xcodeproj)
open "Fit Kid  use pod.xcworkspace"

# 4. Select a real device or simulator (iOS 16+) and press Run (⌘R)
```

> **Note:** QuickPose pose detection and ARKit features require a physical device with an A12 chip or later. The simulator will not run these features.

---

## Tech Stack

| Category | Library / Framework | Purpose |
|----------|--------------------|---------|
| UI | SwiftUI | Declarative UI |
| Architecture | MVVM | View / ViewModel separation |
| Persistence | Core Data | Local data storage |
| AI Pose | [QuickPose iOS SDK](https://github.com/quickpose/quickpose-ios-sdk) | Real-time body pose & rep counting |
| AR | ARKit + RealityKit | 3D robot coach overlay |
| AR utility | [ARKit-SmartHitTest](https://github.com/maxxfrazer/ARKit-SmartHitTest) | Accurate surface detection |
| AR focus | [FocusEntity](https://github.com/maxxfrazer/FocusEntity) | AR placement guide |
| ML | Core ML | Food image recognition |
| Charts | [ChartView](https://github.com/AppPear/ChartView) | Calorie & activity graphs |
| Tab bar | [AxisTabView](https://github.com/jasudev/AxisTabView) | Animated custom tab bar |
| Cards | [SlideOverCard](https://github.com/joogps/SlideOverCard) | Slide-up card sheets |
| Cards | [CardCarousel](https://github.com/bkeys818/CardCarousel) | Swipeable card carousel |

---

## License

This project is licensed under the [MIT License](./LICENSE).
