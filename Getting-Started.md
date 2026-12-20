# Getting Started

XrayFA is a proxy client powered by [Xray-core](https://github.com/XTLS/Xray-core). You must provide your own node link, subscription URL, or complete Xray JSON configuration before connecting.

## Download & Installation

Official Android builds require **Android 9.0 (API 28) or later**:

- **[GitHub Releases](https://github.com/Q7DF1/XrayFA/releases)**
- **[F-Droid](https://f-droid.org/packages/com.android.xrayfa/)**

### Choosing an APK Architecture

When a GitHub Release includes multiple APK variants, pick the one matching your device:

| Architecture | Target devices |
| --- | --- |
| `arm64-v8a` | Most modern Android phones and tablets |
| `armeabi-v7a` | Older 32-bit ARM devices |
| `x86_64` / `x86` | Matching emulators or x86 Android devices |
| Universal APK | Best fallback if you are unsure of your device architecture |

> [!WARNING]
> Packages from different distribution channels (GitHub Releases, F-Droid, or self-built APKs) may use different signing keys. Switching channels can require uninstalling the existing app, which clears local app data. **Back up important configurations first.**

## Quick Start

1. Install XrayFA and import a node link, add a subscription, or import a complete Xray JSON file.
2. Select a node in the **Config** list.
3. Open **Home**, start the connection, and approve Android's system VPN permission prompt.
4. Confirm connection status and traffic speeds, then adjust routing or DNS if needed.

## Android Home Screen Widget

XrayFA includes a resizable home screen widget that displays the active node, connection duration, and session traffic.

1. Open **Settings → General** and enable **Home screen widget** (disabled by default).
2. Long-press your launcher home screen, open **Widgets**, and add **XrayFA**.
3. Resize the widget to choose between a compact toggle and an expanded connection card.

> [!NOTE]
> Disabling **Home screen widget** in settings removes existing widget instances from your launcher; they must be added again after re-enabling.
