# 📥 Download Guide

Follow this guide to choose the best version of Booming Music for your device.

---

### 1️⃣ Choose your Variant

| Feature | GitHub | F-Droid |
| :--- | :--- | :--- |
| **Updates** | Built-in OTA updater. | Managed by F-Droid client. |
| **Lyrics/Metadata** | Full network features. | Limited / Manual. |
| **Scrobbling** | Last.fm & ListenBrainz. | ListenBrainz only. |

---

### 2️⃣ Choose the right APK (ABI)

To optimize performance and reduce file size, Booming offers specific builds for different device architectures.

- 📱 **`arm64-v8a`**: **Most common.** For modern 64-bit devices (Android 5.0+). Best performance.
- 📱 **`armeabi-v7a`**: For older 32-bit devices.
- 💻 **`x86` / `x86_64`**: Primarily for Android Emulators.
- 🌏 **`universal`**: Compatible with **all** platforms. 

> [!IMPORTANT]
> **Not sure?** Download the **`universal`** APK. It includes all libraries and is guaranteed to work on any device.

---

### 🔍 How to check your device architecture?

> [!WARNING]
> This option is intended for **advanced users**.

If you want to save space and download the specific APK for your hardware, you can verify your architecture.

Run the following command in your terminal:

```bash
adb shell getprop ro.product.cpu.abi