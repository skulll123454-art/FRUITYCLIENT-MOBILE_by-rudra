<h1 align="center">FruityClient</h1>

<p align="center"><strong>A blue-themed Android launcher for Minecraft: Java Edition.</strong></p>

<p align="center">FruityClient is based on the Angel Aura Amethyst Android project and its PojavLauncher foundations.</p>

## Features

- Launch Minecraft: Java Edition on supported Android devices.
- Microsoft and local account support provided by the upstream project.
- Minecraft version/profile management.
- Supported mod-loader installation and mod management.
- Custom touch controls, renderer options, and Java runtime support from the upstream project.

## Build

This repository includes an Android Gradle project and a GitHub Actions workflow.

To build a debug APK in an Android build environment with the required JDK, Android SDK, NDK, and submodules available:

```bash
./scripts/languagelist_updater.sh
./gradlew :app_pojavlauncher:assembleDebug
```

The APK is generated at:

`app_pojavlauncher/build/outputs/apk/debug/app_pojavlauncher-debug.apk`

## Upstream project and license

FruityClient is a rebranded derivative of [Angel Aura Amethyst Android](https://github.com/AngelAuraMC/Amethyst-Android), which is based on [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher).

The upstream Amethyst project is licensed under the **GNU LGPL v3**. This repository retains the upstream license and attribution. Please review [LICENSE](LICENSE) and the upstream project’s credits and dependency licenses before redistributing builds.

- [Angel Aura Amethyst Android](https://github.com/AngelAuraMC/Amethyst-Android)
- [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)
