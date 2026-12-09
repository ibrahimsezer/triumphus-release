<p align="center">
  <img src="assets/icons/logo.png" alt="Triumphus Logo" width="240" height="240"/>
</p>

# Triumphus Music Player 🎵

![Version](https://img.shields.io/badge/version-v1.0.0-brightgreen?style=flat-square)
![Flutter](https://img.shields.io/badge/Flutter-3.x-blue?style=flat-square&logo=flutter)
![Platform](https://img.shields.io/badge/platform-Android-lightgrey?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-orange?style=flat-square)

**Triumphus** is a free, ad-free, privacy-first Flutter music player focused on local audio playback, built with a modern **Glassmorphism** UI and a Deep Matte / Lava Orange / Cyan Teal dark theme.

[Türkçe Versiyonu (Turkish Version)](README.tr.md) | [Privacy Policy](PRIVACY_POLICY.md)

---

## 🎉 v1.0.0 — Google Play MVP Features

- 🎵 **Complete Local Library & Dynamic Folders:** Scans all device audio via `on_audio_query`, dynamically discovers folders, supports instant search, case-insensitive sorting, pull-to-refresh, and Favorites.
- ▶️ **Full Audio Engine & Background Playback:** Powered by `just_audio` (`setAudioSources`) and `audio_service` with MediaSession queue publishing, real Android MediaStore lock screen artwork, shuffle/repeat sync, and clean service teardown.
- 🎚️ **5-Band Equalizer (Free & Persistent):** Native `AndroidEqualizer` with SQLite-persisted enabled state & band gains, `Hz`/`kHz` & `dB` readouts, and one-tap reset.
- 📋 **Playlists & `.m3u` Import / Export:** SQLite-backed custom playlists (`PRAGMA foreign_keys = ON`, live `COUNT(*)`), 1-tap playlist playback, smart shortcuts (*Recently Added* & *Favorites*), and Unicode/Turkish-safe `.m3u` / `.m3u8` import & export.
- 🏷️ **Scoped Storage Tag & Lyrics Editor:** Edit audio metadata and embedded lyrics via `audiotags` using Google Play–compliant Android 11+ `MediaStore.createWriteRequest()` (no `MANAGE_EXTERNAL_STORAGE`), safe temp-file commits, and automatic `MediaScanner` refresh.
- 🎤 **Synchronized LRC Lyrics:** Parses `[mm:ss.xx]`, `[mm:ss.xxx]`, `[mm:ss]`, and multi-timestamp LRC lines, auto-updates on track change, and supports tap-to-seek.
- 🌙 **Doze-Safe Sleep Timer:** Wall-clock anchored countdown timer supporting 5–90 min durations without Android Doze drift.
- 🧭 **Thumb-First Navigation:** Persistent glassmorphic `MiniPlayerBar` across Library, Playlists, and Playlist Detail screens, bottom glass navigation bar, smooth slide-up player transition, swipe-down to dismiss, and 1-tap player utility bar (*Lyrics*, *Equalizer*, *Add to Playlist*, *Queue*).
- 🌍 **Localization:** Full **English** and **Turkish** support with runtime language switching.
- 🛡️ **Privacy-First:** Offline-first local playback, zero ads or third-party trackers, in-app Privacy Policy viewer, and **opt-in** Firebase Crashlytics (disabled by default, configurable in Settings).

---

## 🚀 Tech Stack & Dependencies

| Package | Version | Purpose |
|---|---|---|
| **[Flutter SDK](https://flutter.dev/)** | `^3.8.1` | Core cross-platform UI framework |
| **[just_audio](https://pub.dev/packages/just_audio)** | `^0.10.5` | Audio playback engine & Android equalizer |
| **[audio_service](https://pub.dev/packages/audio_service)** | `^0.18.18` | Background playback, MediaSession & notifications |
| **[on_audio_query](https://pub.dev/packages/on_audio_query)** | `^2.9.0` | Device MediaStore audio & artwork queries |
| **[sqflite](https://pub.dev/packages/sqflite)** | `^2.4.2` | Local SQLite storage (playlists, favorites, settings) |
| **[audiotags](https://pub.dev/packages/audiotags)** | `^1.4.5` | Reading & writing ID3/audio tags and embedded lyrics |
| **[permission_handler](https://pub.dev/packages/permission_handler)** | `^12.0.1` | API-aware Android media/storage & notification permissions |
| **[file_picker](https://pub.dev/packages/file_picker)** & **[share_plus](https://pub.dev/packages/share_plus)** | `^8.1.7` / `^10.1.4` | `.m3u` / `.m3u8` playlist import & OS share export |
| **[firebase_core](https://pub.dev/packages/firebase_core)** & **[firebase_crashlytics](https://pub.dev/packages/firebase_crashlytics)** | `^3.13.0` / `^4.3.0` | Opt-in anonymous crash reporting |

---

## 🏗️ Project Structure

```text
lib/
├── l10n/                                  # EN/TR ARB localization files & generated delegates
├── models/
│   └── playlist_model.dart                # Playlist data model
├── presentation/
│   └── screens/
│       ├── equalizer_screen.dart          # 5-band Equalizer UI with reset & persistence
│       ├── lyrics_screen.dart             # Synced LRC / plain lyrics viewer with tap-to-seek
│       ├── playlist_detail_screen.dart    # Playlist tracks, Play All, .m3u export & mini-player
│       ├── playlists_screen.dart          # Smart shortcuts, custom playlists, .m3u import/create
│       ├── privacy_policy_screen.dart     # Localized in-app Privacy Policy viewer
│       ├── settings_screen.dart           # Audio, Language, opt-in Crash Reporting & Legal
│       └── tag_editor_screen.dart         # Scoped Storage audio tag & lyrics editor
├── screens/
│   ├── splash_screen.dart                 # Dark-themed animated launch screen
│   ├── song_list_screen.dart              # Home shell (Library + Playlists nav & MiniPlayerBar)
│   └── music_player_screen.dart           # Responsive player, interactive waveform, Queue & utilities
├── services/
│   ├── audio_handler.dart                 # audio_service BaseAudioHandler + just_audio pipeline
│   ├── audio_manager.dart                 # Playback, queue cache, favorites & permission lifecycle
│   ├── crash_reporting_service.dart       # Privacy-first opt-in Crashlytics wrapper
│   ├── database_service.dart              # SQLite DB (foreign keys enabled, live counts)
│   ├── equalizer_service.dart             # AndroidEqualizer wrapper with SQLite persistence
│   ├── localization_service.dart          # Persisted locale switcher (en / tr)
│   ├── media_store_service.dart           # Platform channel for Android MediaStore write requests
│   ├── playlist_export_service.dart       # Unicode-safe .m3u generator & share sheet
│   ├── playlist_import_service.dart       # .m3u / .m3u8 parser & device track matcher
│   └── sleep_timer_service.dart           # Wall-clock anchored sleep timer
├── theme/
│   └── design_system.dart                 # Triumphus Design System (TDS) colors, gradients & styles
├── widgets/
│   └── mini_player_bar.dart               # Shared glass Mini-Player & slide-up route transition
└── main.dart                              # App entry point, Firebase & localization bootstrap
```

Native Android Scoped Storage bridge lives in `android/app/src/main/kotlin/com/sezermind/triumphus/MainActivity.kt` (`com.sezermind.triumphus/media_store`).

---

## 🛠️ Setup, Testing & Release Builds

1. **Install dependencies & generate localizations:**
   ```bash
   flutter pub get
   flutter gen-l10n
   ```

2. **Firebase & Release Signing (gitignored):**
   - Configure Firebase (`lib/firebase_options.dart` and `android/app/google-services.json`).
   - Copy `android/key.properties.example` to `android/key.properties` and point `storeFile=app/upload-keystore.jks` with your keystore credentials.

3. **Run in Debug Mode:**
   ```bash
   flutter run
   ```

4. **Run Static Analysis & Automated Tests:**
   ```bash
   flutter analyze
   flutter test
   ```

5. **Build Release Artifacts:**
   ```bash
   # Release APK (for direct device testing)
   flutter build apk --release

   # Release App Bundle (for Google Play Console)
   flutter build appbundle --release
   ```

---

Welcome to the Triumphus codebase! 🎉 When contributing, please preserve the service architecture (`lib/services/`), design tokens (`lib/theme/design_system.dart`), and privacy-first principles.
