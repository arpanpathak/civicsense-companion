<div align="center">

# CivicSense Companion

**Kotlin Multiplatform mobile HUD for real-time driver alerts and pipeline telemetry over gRPC.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-2f7f86?style=for-the-badge&logo=apache&logoColor=white)](LICENSE)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7f52ff?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-Jetpack%20Compose-3ddc84?style=for-the-badge&logo=android&logoColor=black)](#build-and-run)
[![iOS](https://img.shields.io/badge/iOS-SwiftUI-000000?style=for-the-badge&logo=apple&logoColor=white)](#build-and-run)
[![gRPC](https://img.shields.io/badge/Transport-gRPC%20v1.71-244c5a?style=for-the-badge&logo=grpc&logoColor=white)](#grpc-service-contract)
[![CivicSense](https://img.shields.io/badge/Ecosystem-CivicSense-14508c?style=for-the-badge&logo=github&logoColor=white)](https://github.com/arpanpathak/driving-civicsense-vision-model)

</div>

---

## Overview

**CivicSense Companion** is the mobile human-machine interface (HMI) for the [CivicSense](https://github.com/arpanpathak/driving-civicsense-vision-model) on-device Rust perception pipeline. Built with **Kotlin Multiplatform**, it shares domain models, state management, and service abstractions across Android and iOS while rendering native UIs in **Jetpack Compose** and **SwiftUI**.

The application connects directly to the edge inference node over the local in-vehicle network (`:50051`) to display live intersection blockage warnings, dilemma-zone alerts, lane-discipline feedback, and pipeline health metrics with zero cloud relay.

---

## Architecture

```text
Edge Node (driving-civicsense-vision-model)        Mobile Device (civicsense-companion)
┌─────────────────────────────────────────┐        ┌─────────────────────────────────────────┐
│  YOLO + Deep SORT + Kinematic Engine    │  gRPC  │  shared/ (KMP commonMain)               │
│  CivicSenseAlertService (:50051)        │ ─────► │  Coroutines + StateFlow ViewModel       │
└─────────────────────────────────────────┘        │   ├── androidMain (gRPC + OkHttp)       │
                                                   │   │   └── androidApp (Jetpack Compose)  │
                                                   │   └── iosMain (Ktor HTTP / gRPC-web)    │
                                                   │       └── iosApp (SwiftUI)              │
                                                   └─────────────────────────────────────────┘
```

### Technology Stack

| Layer | Implementation |
| :--- | :--- |
| **Shared Logic** | Kotlin Multiplatform (`Kotlin 2.1.20`), Coroutines, `StateFlow` |
| **Android UI** | Jetpack Compose + Material 3 |
| **iOS UI** | SwiftUI |
| **Android Transport** | gRPC `v1.71` over OkHttp |
| **iOS Transport** | Ktor HTTP client |
| **Build System** | Gradle 8.12 with TOML Version Catalog (`gradle/libs.versions.toml`) |

---

## Project Structure

| Path | Responsibility |
| :--- | :--- |
| `proto/civicsense.proto` | Canonical Protocol Buffers / gRPC service contract |
| `shared/src/commonMain/` | Cross-platform domain models, alert repository interface, and shared ViewModel |
| `shared/src/androidMain/` | Android gRPC client transport (OkHttp) |
| `shared/src/iosMain/` | iOS Ktor transport bridge |
| `androidApp/` | Native Android UI (`MainActivity`, Dashboard, Alert Log) |
| `iosApp/iosApp/` | Native SwiftUI views (`ContentView`, `DashboardView`, `AlertListView`) |
| `build.gradle.kts` / `settings.gradle.kts` | Multi-module Gradle build configuration |

---

## gRPC Service Contract

The companion connects to the edge pipeline's `CivicSenseAlertService` (defined in [`proto/civicsense.proto`](proto/civicsense.proto)):

```protobuf
service CivicSenseAlertService {
  // Server-streaming live safety alerts
  rpc SubscribeAlerts(AlertSubscription) returns (stream AlertEvent);

  // On-demand snapshot of current pipeline state
  rpc GetCurrentState(Empty) returns (CivicSenseState);

  // Liveness probe
  rpc Ping(Empty) returns (Pong);
}
```

### Application Views

| Screen | Displayed Information |
| :--- | :--- |
| **Dashboard** | Pipeline connection state, live FPS and uptime, active alert severity counters (`Critical`, `Warning`, `Info`) |
| **Alert Log** | Chronological alert feed with severity indicators, distance/speed context, and resolution state |

---

## Build and Run

### Prerequisites

- **Android:** Android Studio Ladybug+ and JDK 17
- **iOS:** Xcode 16+ with CocoaPods or Swift Package Manager
- **Edge Backend:** Running gRPC server from [`driving-civicsense-vision-model`](https://github.com/arpanpathak/driving-civicsense-vision-model)

### Android

```bash
./gradlew :androidApp:assembleDebug
# Install the generated APK onto a device or emulator on the same LAN/hotspot
```

### iOS

```bash
# 1. Compile the shared KMP framework for Apple Silicon simulator
./gradlew :shared:linkDebugFrameworkIosSimulatorArm64

# 2. Open iosApp in Xcode, verify CivicSenseShared.framework is in search paths, and run
```

---

## License

Licensed under the **Apache License 2.0** ([`LICENSE`](LICENSE)). The parent Rust perception pipeline ([`driving-civicsense-vision-model`](https://github.com/arpanpathak/driving-civicsense-vision-model)) is licensed separately under **GNU AGPL-3.0**.
