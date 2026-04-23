# 📥 Download Guide

To ensure the best performance and access to all features, it is important to choose the right file for your device. Booming is distributed in two main **Variants** and several **Architecture (ABI)** options.

---

### 1. Choose your Variant

| Feature | Standard (Recommended) | F-Droid |
| :--- | :--- | :--- |
| **Updates** | **In-app Updater:** Get the latest features and bug fixes immediately without waiting. | Managed by the F-Droid client according to their update cycle. |
| **Connectivity** | **Full Network Features:** Includes native support for Last.fm scrobbling and other advanced connectivity features out of the box. | Limited to follow strict FOSS (Free and Open Source Software) repository policies. |
| **Independence** | A more complete and independent experience, directly from the source. | Follows F-Droid's specific build and distribution policies. |

> **Note:** For most users, the **Standard** variant is the recommended choice for a seamless and feature-rich experience.

---

### 2. Choose the right APK for your device

To reduce the download size and optimize the native audio engine performance, Booming is now divided by **ABI (Application Binary Interface)**.

* **`universal`**: Contains all libraries. Works on any Android device but results in a larger file size. **If you are unsure which one to pick, download this one.**
* **`arm64-v8a`**: For modern 64-bit devices (most phones from 2016 onwards). This version offers the best performance and power efficiency.
* **`armeabi-v7a`**: For older 32-bit ARM devices.
* **`x86` / `x86_64`**: Primarily for Android emulators or specific Intel/AMD-based tablets.

---

### 🔍 How to check your architecture?

If you want to save space by downloading the specific APK for your hardware, you can check your device's architecture using these methods:

1.  **System Info Apps:** Use apps like *DevCheck* or *CPU-Z* (available on the Play Store) and look for the "Architecture" or "Instruction Set" field.
2.  **Via ADB:** If you have platform tools installed, run the following command:
    ```bash
    adb shell getprop ro.product.cpu.abi
    ```

---

*Need help? Feel free to open an [Issue](https://github.com/mardous/BoomingMusic/issues) or check our [Community](https://t.me/mardousdev) discussions.*