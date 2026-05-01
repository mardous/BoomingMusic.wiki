# 📥 Download Guide

Follow this guide to choose the best version of Booming Music for your device.

---

### 1️⃣ Choose your Variant

| Feature | Normal (GitHub) | F-Droid |
| :--- | :--- | :--- |
| **Updates** | **Instant:** Built-in OTA updater. | Managed by F-Droid client. |
| **Lyrics/Metadata** | **Automatic:** Full network features. | Limited / Manual. |
| **Scrobbling** | Last.fm & ListenBrainz. | ListenBrainz only. |

> [!TIP]
> **Recommended:** The **Standard** variant offers the most complete experience with automated features.

---

### 2️⃣ Choose the right APK (ABI)

To optimize performance and reduce file size, Booming is divided by architecture.

- 📱 **`arm64-v8a`**: **Most common.** For modern 64-bit devices (2016+). Best performance.
- 📱 **`armeabi-v7a`**: For older 32-bit devices.
- 💻 **`x86` / `x86_64`**: Primarily for Emulators or specialized tablets.
- 🌏 **`universal`**: Works on **all** devices. 

> [!IMPORTANT]
> **Not sure?** Download the **`universal`** APK. It's larger but guaranteed to work on any device.

---

### 🔍 How to check your architecture?

If you want to download the specific APK for your hardware, you can check it here:

#### Method A: Using an App
Download **DevCheck** or **CPU-Z** and look for "Architecture" or "Instruction Set".

#### Method B: Via ADB
Run the following command in your terminal:
```bash
adb shell getprop ro.product.cpu.abi
```

---

*Need more help? [Open an Issue](https://github.com/mardous/BoomingMusic/issues) or join our [Community](Community).*
