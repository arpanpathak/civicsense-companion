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

<p align="center">
  <img src="assets/architecture.svg" alt="CivicSense Companion Kotlin Multiplatform and gRPC architecture" width="960"/>
</p>

### Technology Stack

<table width="100%">
  <thead>
    <tr>
      <th width="28%" align="left">Layer</th>
      <th width="72%" align="left">Implementation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/Shared_Logic-6D28D9?style=flat-square" alt="Shared Logic"/></td>
      <td><strong>Kotlin Multiplatform</strong> (<code>Kotlin 2.1.20</code>), Coroutines, <code>StateFlow</code></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Android_UI-047857?style=flat-square" alt="Android UI"/></td>
      <td><strong>Jetpack Compose</strong> + Material 3</td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/iOS_UI-1E293B?style=flat-square" alt="iOS UI"/></td>
      <td><strong>SwiftUI</strong> native views</td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Android_Transport-0E7490?style=flat-square" alt="Android Transport"/></td>
      <td>gRPC <code>v1.71</code> over OkHttp</td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/iOS_Transport-0E7490?style=flat-square" alt="iOS Transport"/></td>
      <td>Ktor HTTP client bridge</td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Build_System-475569?style=flat-square" alt="Build System"/></td>
      <td>Gradle 8.12 with TOML Version Catalog (<code>gradle/libs.versions.toml</code>)</td>
    </tr>
  </tbody>
</table>

---

## Project Structure

<table width="100%">
  <thead>
    <tr>
      <th width="36%" align="left">Path</th>
      <th width="64%" align="left">Responsibility</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>proto/civicsense.proto</code></td><td>Canonical Protocol Buffers / gRPC service contract</td></tr>
    <tr><td><code>shared/src/commonMain/</code></td><td>Cross-platform domain models, alert repository interface, and shared ViewModel</td></tr>
    <tr><td><code>shared/src/androidMain/</code></td><td>Android gRPC client transport (OkHttp)</td></tr>
    <tr><td><code>shared/src/iosMain/</code></td><td>iOS Ktor transport bridge</td></tr>
    <tr><td><code>androidApp/</code></td><td>Native Android UI (<code>MainActivity</code>, Dashboard, Alert Log)</td></tr>
    <tr><td><code>iosApp/iosApp/</code></td><td>Native SwiftUI views (<code>ContentView</code>, <code>DashboardView</code>, <code>AlertListView</code>)</td></tr>
    <tr><td><code>build.gradle.kts</code></td><td>Multi-module Gradle configuration &amp; <code>settings.gradle.kts</code></td></tr>
  </tbody>
</table>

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

<table width="100%">
  <thead>
    <tr>
      <th width="24%" align="left">Screen</th>
      <th width="76%" align="left">Displayed Information</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Dashboard</strong><br/><sub>Live telemetry</sub></td>
      <td>Pipeline connection state, live FPS and uptime, active alert severity counters (<code>Critical</code>, <code>Warning</code>, <code>Info</code>)</td>
    </tr>
    <tr>
      <td><strong>Alert Log</strong><br/><sub>Chronological feed</sub></td>
      <td>Timestamped alert history with severity indicators, distance/speed context, and resolution state</td>
    </tr>
  </tbody>
</table>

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
