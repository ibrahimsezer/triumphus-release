<p align="center">
  <img src="assets/icons/logo.png" alt="Triumphus Logo" width="240" height="240"/>
</p>

# Triumphus Müzik Çalar 🎵

![Sürüm](https://img.shields.io/badge/version-v1.0.0-brightgreen?style=flat-square)
![Flutter](https://img.shields.io/badge/Flutter-3.x-blue?style=flat-square&logo=flutter)
![Platform](https://img.shields.io/badge/platform-Android-lightgrey?style=flat-square)
![Lisans](https://img.shields.io/badge/license-MIT-orange?style=flat-square)

**Triumphus**, yalnızca yerel ses dosyalarını oynatmaya odaklanan, modern **Glassmorphism** arayüzüne ve Deep Matte / Lava Orange / Cyan Teal koyu temasına sahip, ücretsiz, reklamsız ve gizlilik odaklı bir Flutter müzik çalar uygulamasıdır.

[English Version (İngilizce Versiyonu)](README.md) | [Gizlilik Politikası](PRIVACY_POLICY.md)

---

## 🎉 v1.0.0 — Google Play MVP Özellikleri

- 🎵 **Tam Yerel Kitaplık ve Dinamik Klasörler:** `on_audio_query` ile cihazdaki tüm ses dosyalarını tarar, klasörleri dinamik olarak keşfeder; anlık arama, büyük/küçük harf duyarsız sıralama, aşağı çekip yenileme (pull-to-refresh) ve Favoriler desteği sunar.
- ▶️ **Gelişmiş Ses Motoru ve Arka Plan Oynatma:** `just_audio` (`setAudioSources`) ve `audio_service` ile MediaSession kuyruk yayını, gerçek Android MediaStore kilit ekranı albüm kapağı, karışık/tekrar senkronizasyonu ve temiz servis kapanışı.
- 🎚️ **5 Bantlı Ekolayzır (Ücretsiz ve Kalıcı):** Yerel `AndroidEqualizer` desteği; SQLite üzerinde kalıcı açık/kapalı ve bant ayarları, `Hz`/`kHz` & `dB` göstergeleri ve tek dokunuşla sıfırlama.
- 📋 **Çalma Listeleri ve `.m3u` İçe / Dışa Aktarma:** SQLite tabanlı özel listeler (`PRAGMA foreign_keys = ON`, canlı `COUNT(*)`), tek dokunuşla liste oynatma, akıllı kısayollar (*Son Eklenenler* ve *Favoriler*) ve Türkçe/Unicode uyumlu `.m3u` / `.m3u8` içe-dışa aktarma.
- 🏷️ **Scoped Storage Etiket ve Söz Editörü:** `audiotags` ile ses dosyası etiketlerini ve gömülü şarkı sözlerini düzenler; Google Play uyumlu Android 11+ `MediaStore.createWriteRequest()` (`MANAGE_EXTERNAL_STORAGE` olmadan), güvenli geçici dosya yazımı ve otomatik `MediaScanner` yenileme kullanır.
- 🎤 **Senkronize LRC Şarkı Sözleri:** `[mm:ss.xx]`, `[mm:ss.xxx]`, `[mm:ss]` ve çoklu zaman damgalı LRC satırlarını ayrıştırır, şarkı değiştikçe otomatik güncellenir ve satıra dokunarak o saniyeye atlamayı destekler.
- 🌙 **Doze Uyumlu Uyku Zamanlayıcısı:** Android Doze modunda kayma yapmayan, hedef saate dayalı 5–90 dakikalık geri sayım.
- 🧭 **Başparmak Odaklı Navigasyon:** Kitaplık, Listeler ve Liste Detayı ekranlarında sabit `MiniPlayerBar`, alt cam navigasyon çubuğu, aşağıdan yukarı akıcı oynatıcı geçişi, aşağı kaydırarak kapatma ve oynatıcı içinde tek dokunuşla araç çubuğu (*Sözler*, *Ekolayzır*, *Listeye Ekle*, *Sıra*).
- 🌍 **Çoklu Dil Desteği:** Uygulama içinden anında değiştirilebilen tam **Türkçe** ve **İngilizce** desteği.
- 🛡️ **Gizlilik Öncelikli:** Çevrimdışı yerel oynatma, sıfır reklam ve takipçi, uygulama içi Gizlilik Politikası ekranı ve Ayarlar'dan isteğe bağlı (**opt-in**, varsayılan kapalı) Firebase Crashlytics.

---

## 🚀 Teknoloji Yığını ve Bağımlılıklar

| Paket | Sürüm | Amaç |
|---|---|---|
| **[Flutter SDK](https://flutter.dev/)** | `^3.8.1` | Ana çapraz platform arayüz çatısı |
| **[just_audio](https://pub.dev/packages/just_audio)** | `^0.10.5` | Ses oynatma motoru ve Android ekolayzır |
| **[audio_service](https://pub.dev/packages/audio_service)** | `^0.18.18` | Arka plan oynatma, MediaSession ve bildirim kontrolleri |
| **[on_audio_query](https://pub.dev/packages/on_audio_query)** | `^2.9.0` | Cihaz MediaStore ses ve albüm kapağı sorguları |
| **[sqflite](https://pub.dev/packages/sqflite)** | `^2.4.2` | Yerel SQLite veritabanı (listeler, favoriler, ayarlar) |
| **[audiotags](https://pub.dev/packages/audiotags)** | `^1.4.5` | ID3/ses etiketleri ve gömülü sözleri okuma/yazma |
| **[permission_handler](https://pub.dev/packages/permission_handler)** | `^12.0.1` | Android API seviyesine duyarlı medya/depolama ve bildirim izinleri |
| **[file_picker](https://pub.dev/packages/file_picker)** & **[share_plus](https://pub.dev/packages/share_plus)** | `^8.1.7` / `^10.1.4` | `.m3u` / `.m3u8` liste içe aktarma ve paylaşım ekranı ile dışa aktarma |
| **[firebase_core](https://pub.dev/packages/firebase_core)** & **[firebase_crashlytics](https://pub.dev/packages/firebase_crashlytics)** | `^3.13.0` / `^4.3.0` | İsteğe bağlı (opt-in) anonim çökme raporlaması |

---

## 🏗️ Proje Yapısı

```text
lib/
├── l10n/                                  # TR/EN ARB yerelleştirme dosyaları ve üretilen delegeler
├── models/
│   └── playlist_model.dart                # Çalma listesi veri modeli
├── presentation/
│   └── screens/
│       ├── equalizer_screen.dart          # Sıfırlama ve kalıcı kayıtlı 5 bant Ekolayzır ekranı
│       ├── lyrics_screen.dart             # Dokunarak atlamalı senkronize LRC / düz söz ekranı
│       ├── playlist_detail_screen.dart    # Liste şarkıları, Tümünü Çal, .m3u dışa aktar & mini oynatıcı
│       ├── playlists_screen.dart          # Akıllı kısayollar, özel listeler, .m3u içe aktarma/oluşturma
│       ├── privacy_policy_screen.dart     # Yerelleştirilmiş uygulama içi Gizlilik Politikası ekranı
│       ├── settings_screen.dart           # Ses, Dil, opt-in Çökme Raporları ve Yasal ayarlar
│       └── tag_editor_screen.dart         # Scoped Storage uyumlu etiket ve söz editörü
├── screens/
│   ├── splash_screen.dart                 # Koyu temalı animasyonlu açılış ekranı
│   ├── song_list_screen.dart              # Ana kabuk (Kitaplık + Listeler navigasyonu & MiniPlayerBar)
│   └── music_player_screen.dart           # Responsive oynatıcı, etkileşimli waveform, Sıra ve araçlar
├── services/
│   ├── audio_handler.dart                 # audio_service BaseAudioHandler + just_audio ses hattı
│   ├── audio_manager.dart                 # Oynatma, kuyruk önbelleği, favoriler ve izin yaşam döngüsü
│   ├── crash_reporting_service.dart       # Gizlilik odaklı opt-in Crashlytics servisi
│   ├── database_service.dart              # SQLite veritabanı (foreign key aktif, canlı sayaçlar)
│   ├── equalizer_service.dart             # SQLite kalıcı kayıtlı AndroidEqualizer servisi
│   ├── localization_service.dart          # Kalıcı dil değiştirici (tr / en)
│   ├── media_store_service.dart           # Android MediaStore yazma izni platform kanalı
│   ├── playlist_export_service.dart       # Unicode uyumlu .m3u üretici ve paylaşım servisi
│   ├── playlist_import_service.dart       # .m3u / .m3u8 ayrıştırıcı ve cihaz şarkı eşleştirici
│   └── sleep_timer_service.dart           # Hedef saate dayalı uyku zamanlayıcısı
├── theme/
│   └── design_system.dart                 # Triumphus Design System (TDS) renk, gradyan ve stil tanımları
├── widgets/
│   └── mini_player_bar.dart               # Ortak cam Mini-Player ve aşağıdan yukarı geçiş yardımcısı
└── main.dart                              # Uygulama giriş noktası, Firebase ve yerelleştirme başlatıcısı
```

Yerel Android Scoped Storage köprüsü `android/app/src/main/kotlin/com/sezermind/triumphus/MainActivity.kt` (`com.sezermind.triumphus/media_store`) içinde yer alır.

---

## 🛠️ Kurulum, Test ve Release Derleme

1. **Bağımlılıkları yükle ve yerelleştirme dosyalarını üret:**
   ```bash
   flutter pub get
   flutter gen-l10n
   ```

2. **Firebase ve Release İmzalama (gitignore'da):**
   - Firebase yapılandırmasını ekle (`lib/firebase_options.dart` ve `android/app/google-services.json`).
   - `android/key.properties.example` dosyasını `android/key.properties` olarak kopyala ve `storeFile=app/upload-keystore.jks` ile kendi keystore bilgilerini gir.

3. **Debug Modunda Çalıştır:**
   ```bash
   flutter run
   ```

4. **Statik Analiz ve Otomatik Testleri Çalıştır:**
   ```bash
   flutter analyze
   flutter test
   ```

5. **Release Paketlerini Oluştur:**
   ```bash
   # Release APK (cihazda doğrudan test için)
   flutter build apk --release

   # Release App Bundle (Google Play Console yüklemesi için)
   flutter build appbundle --release
   ```

---

Triumphus kod tabanına hoş geldiniz! 🎉 Yeni özellik eklerken servis mimarisini (`lib/services/`), tasarım sistemini (`lib/theme/design_system.dart`) ve gizlilik odaklı ilkeleri korumaya özen gösterin.
