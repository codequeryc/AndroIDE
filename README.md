<div align="center">

<h1>AndroIDE</h1>

<h3>The Android IDE for your phone: build real APKs with Gradle, Kotlin, Jetpack Compose and C++, no PC needed</h3>

<p>
  <a href="#-get-androide"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Join%20the%20beta-23A55A?style=for-the-badge&logo=googleplay&logoColor=white"></a>
  <a href="https://t.me/androide_beta"><img alt="Telegram group" src="https://img.shields.io/badge/Telegram-Join%20the%20group-5865F2?style=for-the-badge&logo=telegram&logoColor=white"></a>
  <a href="../../stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/codequeryc/AndroIDE?style=for-the-badge&color=F0B232"></a>
</p>

<p>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="arm64-v8a and armeabi-v7a" src="https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-555?style=flat-square">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-supported-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-supported-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white">
  <img alt="C++ NDK" src="https://img.shields.io/badge/C%2B%2B-CMake%20%7C%20ndk--build-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey?style=flat-square">
</p>

<p>
  <a href="#-get-androide"><b>Get it</b></a> ·
  <a href="#-features"><b>Features</b></a> ·
  <a href="#-what-you-can-build"><b>What you can build</b></a> ·
  <a href="#-faq"><b>FAQ</b></a> ·
  <a href="https://t.me/androide_beta"><b>Telegram</b></a> ·
  <a href="#-report-a-problem"><b>Report a problem</b></a>
</p>

</div>

---

**AndroIDE** is an Android IDE that runs on Android itself. Open a Gradle project, edit the code, **build the APK on your phone or tablet** and run it with one tap. It brings the Android Studio workflow to a device you already carry: no laptop, no Termux setup, no root.

It builds real projects, not toy ones: **Kotlin**, **Java**, **Jetpack Compose**, **multi-module Gradle**, **C++ with the NDK (CMake and ndk-build)**, **AIDL**, **Room with KSP**, and **product flavors**.

> [!NOTE]
> AndroIDE is installed from Google Play. This repository holds its description and the list of known problems. The source code and APK files are **not** published here.

---

## 📦 Get AndroIDE

AndroIDE is in **closed testing on Google Play**, so Google asks you to join the testers first. It is free. Use the same Google account in all three steps:

1. Join the **[tester group](https://groups.google.com/g/integer-it)**.
2. Open the **[tester page](https://play.google.com/apps/testing/com.integer.it.androide)** and tap **Become a tester**.
3. Install **[AndroIDE from Google Play](https://play.google.com/store/apps/details?id=com.integer.it.androide)**.

If Google Play says that the app is not available, wait a few minutes after step 2 and try again. Updates arrive through Google Play and keep your projects and settings.

> [!IMPORTANT]
> Google Play is the only official source. An APK from anywhere else is not from us.

## ✨ Features

### 🛠 Build Android apps on your phone
- Build **APK files on Android** without a computer
- **JDK 17** is inside the app, and AndroIDE fetches the **Gradle** version your project asks for: nothing to configure
- Works with the **Android Gradle Plugin**, **Kotlin** and **Jetpack Compose**
- Live **build console** with the full Gradle log
- Finds the built APK, including **product-flavor** variants, and installs it from the app
- **Release builds**: a signed APK or an **`.aab` bundle** for Google Play, with a keystore you create or import in the app

### 📝 Editor and tools
- Code completion, live syntax errors, go to definition and rename for Kotlin and Java
- **Usages**: see how often a class, function or property is used, and jump to every place
- **Library manager**: search Google Maven and Maven Central, add a library, and see which ones have an update
- **Layout editor**: drag and resize widgets on the screen, set every property, and give widgets **events** with the Kotlin or Java code written for you
- **Drawable preview** beside the code, in several sizes and when pressed
- **Icon editor**: app icons from layers, shapes, text and SVG files, and **Asset Studio** for vector drawables
- **Git and GitHub**: commit, push and update, **branches**, checkout and **merge**, compare, and clone your projects
- Open a project from a folder, a **ZIP file** or GitHub
- **Format code** for a file or a whole folder, and **find unused files** and remove them, with a backup and undo
- **Terminal**, and **Logcat** of your own app (with Shizuku)
- **Crash to code**: when your app crashes, see the reason in plain words and jump to the exact line (with Shizuku)
- **12 project templates**, from an empty activity to a **Lua**, **libGDX** or C++ app, with Groovy or Kotlin build files

### 🤖 AI agent (optional)
- Describe what you want: it writes code, builds the project and fixes build errors
- Works with **your own API key** from OpenRouter, Google AI Studio or Groq, and many models there are free
- You see every change, and one tap takes it back

### 🎓 Made for a phone
- **Learn**: a short course that takes you to your first Jetpack Compose app
- Light and dark themes, and code colours such as Dracula and One Dark
- In **English, Arabic, Hindi, Indonesian, Portuguese (Brazil), Spanish and Turkish**
- No account, no ads, no tracking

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
| 2D game with libGDX, in Kotlin or Java | ✅ |
| App with rules written in Lua | ✅ |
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

1. It downloads Gradle and the Android SDK parts your project needs.
2. For native projects, it downloads the ARM64 NDK.
3. It downloads the project's libraries from Google Maven and Maven Central.

Use Wi-Fi, keep the phone charging and the screen on. Later builds reuse everything and are much faster.

## 📋 Requirements

| | |
|---|---|
| **Android** | 8.0 (API 26) or newer |
| **CPU** | 64-bit ARM (`arm64-v8a`). 32-bit ARM (`armeabi-v7a`) works too, without C++ projects |
| **Storage** | Several GB free: the SDK, NDK and Gradle caches add up |
| **RAM** | 6 GB or more recommended for larger projects |
| **Network** | Needed for the first build and for new dependencies |

## ⚠️ Known limits

- C++ projects need a 64-bit phone, and they are built for **arm64-v8a** only.
- Support for 32-bit phones is new. Builds are slower there, above all release builds.
- Tools that a Maven project downloads as x86 programs (some protobuf setups) cannot run on an ARM phone.
- Large Kotlin projects can take an hour or more on a phone.
- If the SDK downloads new build tools in the middle of a build, AIDL may fail once. Build again and it passes.

## ❓ FAQ

<details>
<summary><b>Can I build an APK on Android without a PC?</b></summary>

Yes. That is the point of AndroIDE. It runs Gradle on the phone and produces a normal APK that you can install right away, or a signed release for the store.
</details>

<details>
<summary><b>Is AndroIDE an Android Studio alternative for phones?</b></summary>

It aims to build the same Gradle projects the same way, on a phone or tablet. It is a beta, so some projects will still fail. See [What you can build](#-what-you-can-build).
</details>

<details>
<summary><b>Do I need Termux, root or a computer?</b></summary>

No. The JDK is inside AndroIDE, it fetches Gradle and the SDK itself, and it runs as a normal app.
</details>

<details>
<summary><b>Can I compile C++ and use the NDK on Android?</b></summary>

Yes, on a 64-bit phone. CMake and ndk-build projects build on the device for arm64-v8a. See [Native code](#️-native-code-c-on-android).
</details>

<details>
<summary><b>Does it support Kotlin and Jetpack Compose?</b></summary>

Yes. Kotlin, Java, Jetpack Compose, XML layouts, view binding, Room with KSP and kotlinx.serialization all build.
</details>

<details>
<summary><b>Is it free? Is the source code available?</b></summary>

The app is free to install and use. The source code is not published.
</details>

<details>
<summary><b>Why is there no APK to download here?</b></summary>

So that everybody gets the real app, signed by Google Play, and every update on its own.
</details>

<details>
<summary><b>Why does it ask for access to files and to installing apps?</b></summary>

Files: your projects are in a folder on your phone. Installing apps: to put the app you built on the phone. Android shows a general warning for that permission, and it still asks you before every install. More in the [privacy policy](https://integerit.blogspot.com/p/androide-privacy-policy.html).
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

Write in the **[Telegram group](https://t.me/androide_beta)** or open an **[issue](../../issues/new)**, and include:

- Device model and Android version
- AndroIDE version (at the end of Settings)
- What you did and what you expected
- The build log (copy it from the build console), if a build failed
- The crash report, if AndroIDE closed. The crash page can copy it and open the group for you

Logs are the most useful thing you can send.

## 🧭 Status

AndroIDE is in **beta** on Google Play. Things change quickly, and bugs are expected.

## 📄 License

All rights reserved. See [LICENSE](LICENSE). The app is free to install and use. Copying, modifying or redistributing it is not allowed without written permission.

---

<sub>AndroIDE is an independent project. It is not affiliated with or endorsed by Google, the Android Studio team, or the AndroidIDE open-source project. Android, Google Play and Jetpack Compose are trademarks of Google LLC.</sub>
