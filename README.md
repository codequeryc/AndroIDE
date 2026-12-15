<div align="center">

<h1>AndroIDE</h1>

<h3>The Android IDE for your phone: build real APKs with Gradle, Kotlin, Jetpack Compose and C++, no PC needed</h3>

<p>
  <a href="../../releases"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK-5865F2?style=for-the-badge&logo=android&logoColor=white"></a>
  <a href="../../releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/codequeryc/AndroIDE?include_prereleases&style=for-the-badge&label=Release&color=23A55A"></a>
  <a href="../../stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/codequeryc/AndroIDE?style=for-the-badge&color=F0B232"></a>
</p>

<p>
  <img alt="Downloads" src="https://img.shields.io/github/downloads/codequeryc/AndroIDE/total?style=flat-square&color=23A55A&label=downloads">
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="arm64-v8a" src="https://img.shields.io/badge/ABI-arm64--v8a-555?style=flat-square">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-supported-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-supported-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white">
  <img alt="C++ NDK" src="https://img.shields.io/badge/C%2B%2B-CMake%20%7C%20ndk--build-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey?style=flat-square">
</p>

<p>
  <a href="../../releases"><b>Download</b></a> ·
  <a href="#-features"><b>Features</b></a> ·
  <a href="#-what-you-can-build"><b>What you can build</b></a> ·
  <a href="#-faq"><b>FAQ</b></a> ·
  <a href="#-report-a-problem"><b>Report a problem</b></a>
</p>

</div>

---

**AndroIDE** is an Android IDE that runs on Android itself. Open a Gradle project, edit the code, **build the APK on your phone or tablet** and install it with one tap. It brings the Android Studio workflow to a device you already carry: no laptop, no Termux setup, no root.

It builds real projects, not toy ones: **Kotlin**, **Java**, **Jetpack Compose**, **multi-module Gradle**, **C++ with the NDK (CMake and ndk-build)**, **AIDL**, **Room with KSP**, and **product flavors**.

> [!NOTE]
> This repository only distributes the app. The source code is **not** published here.

---

## 📦 Download and install

1. Open **[Releases](../../releases)** and download the newest `AndroIDE-*.apk`.
2. Open the file. When Android asks, allow **Install unknown apps** for your browser or file manager.
3. Start **AndroIDE**, open a project and press **Build**.

Updates install over the old version and keep your projects and settings, because every release is signed with the same key.

> [!TIP]
> **Verify the download.** Each release lists a SHA-256 checksum. Run `sha256sum AndroIDE-*.apk` and compare.

## ✨ Features

### 🛠 Build Android apps on your phone
- Build **APK files on Android** without a computer
- Bundled **JDK 17** and **Gradle**: nothing to install or configure
- Works with the **Android Gradle Plugin**, **Kotlin** and **Jetpack Compose**
- Live **build console** with the full Gradle log
- Finds the built APK, including **product-flavor** variants, and installs it from the app

### ⚙️ Native code: C++ on Android
- **CMake** projects: static and shared libraries, several native modules, **C++20**
- **ndk-build** projects with `Android.mk` and `Application.mk`
- `find_package` with libraries from Maven (for example **Oboe**) and prebuilt `.so` files
- An ARM64 NDK toolchain, fetched once on the first native build

### 📱 Real Android project features
| | |
|---|---|
| **Multi-module** Gradle projects | **AIDL** interfaces and Binder services |
| **Room** with **KSP** | **kotlinx.serialization** |
| **Java** and **Kotlin** in one module | **Product flavors**, manifest placeholders, build config |
| **View binding** and XML layouts | **Jetpack Compose** with Material 3 |

## 🧪 What you can build

These kinds of projects have been built and run on a phone with AndroIDE:

| Project type | Status |
|---|:---:|
| Kotlin + Jetpack Compose app | ✅ |
| Multi-module Gradle project | ✅ |
| C++ with CMake, several native modules | ✅ |
| C++ with ndk-build (`Android.mk`) | ✅ |
| AIDL and a Binder service in its own process | ✅ |
| Room + KSP, kotlinx.serialization | ✅ |
| Java and Kotlin mixed, view binding | ✅ |
| Product flavors (`free` / `pro`) | ✅ |
| Very large projects | ⚠️ builds, but slow on a phone |
| RenderScript | ❌ not tested |

Project not on the list? [Tell us](#-report-a-problem). Real projects are how the list grows.

## 🚀 Your first build

The first build is slower, because AndroIDE sets itself up once:

1. It downloads the Android SDK parts your project needs.
2. For native projects, it downloads the ARM64 NDK.
3. It downloads the project's libraries from Google Maven and Maven Central.

Use Wi-Fi, keep the phone charging and the screen on. Later builds reuse everything and are much faster.

## 📋 Requirements

| | |
|---|---|
| **Android** | 8.0 (API 26) or newer |
| **CPU** | 64-bit ARM (`arm64-v8a`) |
| **Storage** | Several GB free: the SDK, NDK and Gradle caches add up |
| **RAM** | 6 GB or more recommended for larger projects |
| **Network** | Needed for the first build and for new dependencies |

## ⚠️ Known limits

- Native builds target **arm64-v8a** only.
- Tools that a Maven project downloads as x86 programs (some protobuf setups) cannot run on an ARM phone.
- Large Kotlin projects can take an hour or more on a phone.
- If the SDK downloads new build tools in the middle of a build, AIDL may fail once. Build again and it passes.

## ❓ FAQ

<details>
<summary><b>Can I build an APK on Android without a PC?</b></summary>

Yes. That is the point of AndroIDE. It runs Gradle on the phone and produces a normal debug APK that you can install right away.
</details>

<details>
<summary><b>Is AndroIDE an Android Studio alternative for phones?</b></summary>

It aims to build the same Gradle projects the same way, on a phone or tablet. It is a beta, so some projects will still fail. See [What you can build](#-what-you-can-build).
</details>

<details>
<summary><b>Do I need Termux, root or a computer?</b></summary>

No. AndroIDE ships its own JDK and Gradle and runs as a normal app.
</details>

<details>
<summary><b>Can I compile C++ and use the NDK on Android?</b></summary>

Yes. CMake and ndk-build projects build on the device for arm64-v8a. See [Native code](#️-native-code-c-on-android).
</details>

<details>
<summary><b>Does it support Kotlin and Jetpack Compose?</b></summary>

Yes. Kotlin, Java, Jetpack Compose, XML layouts, view binding, Room with KSP and kotlinx.serialization all build.
</details>

<details>
<summary><b>Is it free? Is the source code available?</b></summary>

The app is free to install and use. The source code is not published; this repository only holds the APK releases.
</details>

<details>
<summary><b>Why does it need so much storage?</b></summary>

A real Android build needs the SDK, Gradle and dependency caches. They live on your device.
</details>

<details>
<summary><b>Why is the first build so long?</b></summary>

Downloads and one-time setup. See [Your first build](#-your-first-build).
</details>

## 🐞 Report a problem

Open an **[issue](../../issues/new)** and include:

- Device model and Android version
- AndroIDE version
- What you did and what you expected
- The build log (copy it from the build console), if a build failed

Logs are the most useful thing you can send.

## 🧭 Status

AndroIDE is in **beta**. Releases are pre-releases named `beta-NNN`. Things change quickly, and bugs are expected.

## 📄 License

All rights reserved. See [LICENSE](LICENSE). The app is free to install and use. Copying, modifying or redistributing it is not allowed without written permission.

---

<sub>AndroIDE is an independent project. It is not affiliated with or endorsed by Google, the Android Studio team, or the AndroidIDE open-source project. Android and Jetpack Compose are trademarks of Google LLC.</sub>
