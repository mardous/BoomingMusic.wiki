# 🦾 Advanced Information

Technical details about permissions, setup, and the technology behind Booming Music.

---

## 🔐 Permissions

We only request permissions that are strictly necessary for the app's functionality.

| Permission                   | Description                                                                                 | Android version |
|------------------------------|---------------------------------------------------------------------------------------------|-----------------|
| **READ\_MEDIA\_AUDIO**       | Allows access to audio files on the device. Required starting from Android 13.              | From 13         |
| **READ\_MEDIA\_IMAGES**      | Allows the app to read image files (such as album covers) stored on the device.             | From 13         |
| **POST\_NOTIFICATIONS**      | Required to show playback notifications on Android 13 or higher.                            | From 13         |
| **SCHEDULE\_EXACT\_ALARM**   | Allows the sleep timer to work with precision on Android 12 and above.                      | From 12         |
| **BLUETOOTH\_CONNECT**       | Replaces `BLUETOOTH` on Android 12+ for detecting and interacting with Bluetooth devices.   | From 12         |
| **READ\_EXTERNAL\_STORAGE**  | Needed to list music files on devices running Android 12 or lower.                          | Up to 12        |
| **BLUETOOTH**                | Used on Android 11 and below to detect Bluetooth devices (e.g., headphones) or share files. | Up to 11        |
| **WRITE\_SETTINGS**          | Needed to set a song as ringtone directly from the app.                                     | Up to 10        |
| **WRITE\_EXTERNAL\_STORAGE** | Required on older versions to fully access external storage.                                | Up to 10        |
| **FOREGROUND\_SERVICE**      | Allows the app to run a foreground service, essential for continuous playback.              | All             |
| **INTERNET**                 | Used to download artist images, artwork, lyrics, and check for updates.                     | All             |
| **ACCESS\_NETWORK\_STATE**   | Checks internet connection status before downloading content.                               | All             |
| **MODIFY\_AUDIO\_SETTINGS**  | Required to apply audio effects and control volume from within the app.                     | All             |
| **WAKE\_LOCK**               | Prevents the device from sleeping during playback.                                          | All             |

> [!NOTE]
> **Privacy First:** Booming Music does not collect or share any personal data. Internet access is only used for metadata fetching and update checks.

---

## 🚘 Android Auto Setup

If Booming Music doesn’t appear in your car's dashboard, you may need to enable "Unknown Sources" in the Android Auto Developer Settings.

1. Open **Android Auto settings**.
2. Scroll to the bottom and tap **Version** 10 times.
3. Open **Developer settings** from the top-right menu.
4. Enable **Unknown sources**.

---

## 🎧 Supported Formats

Booming Music leverages the power of **Media3**. See [ExoPlayer’s supported formats](https://developer.android.com/media/media3/exoplayer/supported-formats) for complete details.

> [!TIP]
> While most formats are supported, we recommend **FLAC** or **MP3 (320kbps)** for the best balance between quality and performance.

---

## 💻 Tech Stack

Modern technologies for a modern experience.

| Layer                      | Technology                                 |
|:---------------------------|:-------------------------------------------|
| **Audio Engine**           | [Media3 ExoPlayer](https://developer.android.com/media/media3)                    |
| **UI Framework**           | Jetpack Compose + Android Views            |
| **Architecture**           | MVVM + Repository Pattern                  |
| **Dependency Injection**   | [Koin](https://insert-koin.io/)                                |
| **Persistence**            | Room Database                              |
| **Async**                  | Kotlin Coroutines & Flow                   |
| 🖼️ Image Loading          | [Coil](https://coil-kt.github.io/coil/)     |

---

<div align="center">
  <sub>For any technical inquiries, contact: mardous.contact@gmail.com</sub>
</div>
