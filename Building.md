# 🛠️ Build Instructions

This guide provides step-by-step instructions on how to compile Booming Music from source.

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed on your system:

- **JDK 21**: Recommended for modern Android development.
- **Android Studio**: The latest stable version (Panda 4 or newer).
- **Android SDK**: Ensure you have the SDK platforms and tools for the target API level.
- **Git**: To clone the repository.

---

## 📥 Getting the Source Code

Clone the repository:

```bash
git clone https://github.com/mardous/BoomingMusic.git
cd BoomingMusic
```

---

## 🔐 Configuration (API keys & Signing)

The project requires specific configuration files for full functionality and signing.

### 1. Signing (Keystore)
The project uses keystore.properties for release builds. If missing, it falls back to debug signing. Create this file in the root directory:

```properties
keyAlias=your_alias
keyPassword=your_password
storePassword=your_store_password
storeFile=/path/to/your/keystore.jks
```

### 2. Last.fm Integration (Normal Variant)
The *normal* flavor requires Last.fm API credentials to enable scrobbling features. You can provide these in your local.properties file (located in the root directory):

```properties
LASTFM_API_KEY=your_api_key_here
LASTFM_SECRET=your_secret_here
```

> [!IMPORTANT]
> Never commit your `keystore.properties`, `local.properties` or `.jks` files to a public repository. They are already included in the `.gitignore`.

---

## 🏗️ Compiling

You can build the project using the command line or Android Studio.

### Using the Command Line (Gradle)

1. **Clean the project:**
   ```bash
   ./gradlew clean
   ```

2. **Build a Debug APK:**
   ```bash
   ./gradlew assembleDebug
   ```

3. **Build a Release APK:**
   ```bash
   ./gradlew assembleRelease
   ```

The generated APKs will be located in `app/build/outputs/apk/`.

### Using Android Studio

1. Open Android Studio and select **Open**.
2. Navigate to the `BoomingMusic` folder and click **OK**.
3. Wait for Gradle to sync.
4. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

---

## 🚀 Build Variants

Booming Music features different variants. You can switch between them in Android Studio via the **Build Variants** tab:

- **normalDebug / normalRelease**: The full-featured version (includes OTA updater and full network features).
- **fdroidDebug / fdroidRelease**: The version compatible with F-Droid policies (FOSS).

---
