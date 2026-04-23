# ❓ Frequently Asked Questions

Find answers to common questions about Booming Music's library, playback, and customization.

---

# 🎵 Library

## Why can't I see some songs in the library?

By default, Booming Music ignores songs shorter than 60 seconds. You can change this in **Settings > Library**.

If the songs still aren't appearing:
1. Go to any page in the library.
2. Tap the **three-dot menu** in the upper right corner.
3. Select **"Scan media"**.

> [!TIP]
> If they still don't appear after a scan, try restarting your device. If the problem persists, the file might be corrupted or in an unsupported format. See [Supported Formats](Advanced-Info#-supported-formats).

## Why do some songs show the wrong or repeated album artwork?

By default, Booming Music pulls album covers from the Android MediaStore to save resources. This means all tracks from the same album share the same image.

> [!NOTE]
> If you prefer to see artwork embedded inside each audio file, go to **Settings > Library** and enable **“Ignore MediaStore covers”**, then restart the app.

## Why is the year not showing on some albums/songs, but it is showing in the tag editor?

Android's MediaStore has limited support for **ID3v2.4** tags. **ID3v2.3** tags are fully supported.

> [!IMPORTANT]
> Check our [conversion guide](Miscellaneous#-converting-id3v24-to-id3v23) if you need to fix your tags.

---

# 🎧 Playback

## Why aren't some songs playing?

Most playback errors are caused by corrupted files or incompatible formats. Booming Music uses **Media3**.

> [!TIP]
> You can check the [official Media3 documentation](https://developer.android.com/media/media3/exoplayer/supported-formats) for a full list of supported codecs.

---

# 📜 Lyrics

## Why aren’t the visual effects working in the lyrics view?

Advanced visual effects only work in the **full-screen lyrics view**. They may also be disabled due to:

- **Battery Saver**: Booming automatically reduces effects to save power.
- **Device Incompatibility**: Some effects require specific hardware/software capabilities.

## Aren't lyrics supposed to be downloaded automatically?

Yes, but this feature is variant-specific:
- **Standard (GitHub)**: Supports automatic metadata and lyrics download.
- **F-Droid**: Limited functionality to comply with FOSS policies.

> [!NOTE]
> To enable this, go to **Settings > Library > Metadata** and switch on **'Auto download metadata'**.

---

# 🎛️ Equalizer

## Why do some external DSPs not work or only work partially?

If you use an external DSP (like Wavelet or Viper4Android), make sure to **disable Booming Music's built-in equalizer** to avoid processing conflicts.

## Why does the audio cut out when using BassBoost?

On some devices (e.g., certain Motorola models), the system's audio implementation may conflict with Bass Boost.

> [!TIP]
> If this happens, change the engine: **Equalizer > Three-dots > Set EQ engine > Legacy Engine**.
