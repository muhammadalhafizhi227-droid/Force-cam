# FORCE CAM — Professional Android Camera Application

**Package Name:** `com.forcecam.camera`  
**Minimum SDK:** Android 8.0 (API 26)  
**Target SDK:** Android 15 (API 35)  
**Tech Stack:** Kotlin, Jetpack Compose (Material 3), CameraX 1.4.0, Camera2 Interop, MediaStore, ExifInterface, DataStore Preferences, Coil, Coroutines.

---

## Arsitektur & Fitur Utama

1. **Identitas & UI Flagship (`#080A0F` / `#287BFF`)**
   - Logo vektor kustom (`ic_force_cam_logo.xml`), Adaptive App Icon, dan Animated Splash Screen.
   - Dukungan Dark Mode, Light Mode, dan Auto Theme.
2. **Main Camera Interface**
   - Full-screen `PreviewView` dengan *Pinch-to-Zoom*, *Tap-to-Focus* reticle, dan indikator real-time (Baterai, Suhu, Penyimpanan, Resolusi, FPS, Zoom).
   - 14 Mode Kamera nyata: `Photo`, `Video`, `Portrait`, `Night`, `Pro`, `Panorama`, `Macro`, `Slow Motion`, `Time Lapse`, `HDR`, `Document Scanner`, `Square`, `Long Exposure`, `Burst`.
3. **Pro Manual Controls (Camera2 Interop)**
   - Manual ISO, Shutter Speed, EV Compensation, Manual Focus Distance, Focus Lock, White Balance (Auto, Preset, Manual Kelvin), Metering Mode, serta **Save & Load Pro Presets**.
4. **Computational Photography & On-Device AI (100% Lokal)**
   - `PhotoProcessingEngine`, `AiEnhancementEngine`, `PortraitProcessor`, `PanoramaProcessor`, `DocumentScannerProcessor`, `WatermarkRenderer`.
   - Tidak ada foto yang dikirim ke server eksternal.
5. **Professional Video Recording**
   - Deteksi hardware otomatis untuk resolusi (`720p`, `1080p`, `1440p`, `4K`), FPS (`24`, `30`, `60`, `120`, `240`), codec (`H.264` / `HEVC`), bitrate kustom, OIS/EIS stabilization, audio/mic eksternal, Pause & Resume, serta estimasi ukuran file real-time.
6. **Built-in Gallery & Non-Destructive Photo Editor**
   - Galeri MediaStore (Albums, Favorites, Recent, Search, Sort, Multi-select, Share, Rename, Delete, dan Detail EXIF).
   - Photo Editor dengan 10 Filter, Crop, Rotate, Flip, 13 slider penyesuaian (Brightness, Contrast, Saturation, Exposure, Highlights, Shadows, Temp, Tint, Sharpness, Clarity, Vignette, Grain, Blur), Before/After hold, Reset, dan Save Copy.
7. **Device Hardware Detection & Extra Features**
   - Halaman `Device Camera Information` untuk memeriksa semua kamera, panjang fokal, ISO range, Shutter range, RAW/DNG, OIS/EIS, dan Camera2 Hardware Level (`LEGACY`/`LIMITED`/`FULL`/`LEVEL_3`).
   - Home Screen Widget (`ForceCamWidgetProvider`) untuk Quick Launch ke mode Photo, Video, Pro, atau Night.
   - Ekspor & Impor Pengaturan dalam format JSON.

---

## Cara Instalasi & Build APK di Android Studio

> **Catatan Lingkungan:** Lingkungan sandbox tidak memiliki Android SDK / koneksi internet untuk mengompilasi `.apk` secara langsung, sehingga seluruh source code project Android Studio telah disiapkan lengkap dan siap build.

1. Ekstrak file `FORCE_CAM_Android_Studio_Project.zip`.
2. Buka **Android Studio** (versi Ladybug / 2024.2 atau lebih baru).
3. Pilih **File → Open** dan arahkan ke folder `ForceCamProject`.
4. Tunggu proses **Gradle Sync** selesai (Android Studio akan otomatis mengunduh dependensi dari `gradle/libs.versions.toml`).
5. Hubungkan perangkat Android (Android 8.0+) dengan **USB Debugging** aktif.
6. Untuk menjalankan versi debug: klik **Run (`Shift + F10`)**.
7. Untuk membuat **APK Release**:
   - Pilih menu **Build → Generate Signed Bundle / APK...**
   - Pilih **APK** → buat/pilih Keystore → pilih build variant **release** → **Finish**.
   - Atau jalankan di terminal Android Studio:
     ```bash
     ./gradlew assembleRelease
     ```
   - File APK akan tersedia di `app/build/outputs/apk/release/app-release.apk`.

---

## Catatan Kompatibilitas Hardware (Fallback)

- **RAW/DNG & Manual ISO/Shutter:** Memerlukan perangkat dengan Camera2 `FULL` atau `LEVEL_3` (`REQUEST_AVAILABLE_CAPABILITIES_MANUAL_SENSOR` / `RAW`). Pada perangkat `LIMITED` atau `LEGACY`, FORCE CAM otomatis menjaga stabilitas dengan fallback ke kontrol AE/AF standar dan menampilkan status `Unsupported` di halaman *Device Camera Information*.
- **Ultrawide (0.5x) / Telephoto (2x–5x) / Macro:** Tombol lensa hanya ditampilkan jika `HardwareDetector` mendeteksi rentang zoom/fokus yang sesuai pada perangkat.
- **4K / 1440p / 60–240 FPS / HEVC:** Opsi resolusi, FPS, dan codec di *Video Settings* disaring langsung berdasarkan `CamcorderProfile` dan `MediaCodecList` perangkat.
