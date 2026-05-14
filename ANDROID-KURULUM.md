# Android (APK) nasıl üretilir?

Oyun dosyaları **`www/`** klasöründe. Capacitor, bu klasörü Android uygulamasının içine gömer.

## Gerekenler

1. [Node.js](https://nodejs.org/) (LTS) kurulu olsun.
2. [Android Studio](https://developer.android.com/studio) — APK derlemek için şart.

## Bir kez kurulum

Proje kökünde (bu klasörde) PowerShell veya Terminal:

```bash
npm install
npx cap add android
```

`android` klasörü oluşur.

## Her `www` değişikliğinden sonra

```bash
npx cap sync
npx cap open android
```

Android Studio açılınca:

1. Üstte **Run** (yeşil üçgen) ile emülatör veya USB ile bağlı telefonda dene.
2. APK almak için: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.  
   Çıktı yolu genelde: `android/app/build/outputs/apk/debug/app-debug.apk`

İlk kurulumda Android Studio SDK bileşenlerini indirmeni isteyebilir; ekrandaki sihirbazı tamamla.

## İmza (Play Store dışı yükleme)

Debug APK çoğu telefonda “bilinmeyen kaynak” izniyle yüklenir. Mağaza yayını için **release** imzalama gerekir (Android Studio: Build → Generate Signed Bundle).
