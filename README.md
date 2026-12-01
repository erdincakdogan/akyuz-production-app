# Akyüz Üretim — Tersine Kapasite MVP

Expo (React Native / TypeScript) uygulaması: bisküvi üretim hatları için Excel v4 tersine kapasite modeli.

## Ürünler & hatlar

- **Ürünler:** Choco Biss, Choco Buns, Choco Stiks (ayrı parametre setleri)
- **Varsayılanlar:** yalnızca **Choco Buns** (Excel v4 P-01…P-16)
- **Hatlar:** Fırın, Paketleme

## Ekranlar (Türkçe)

| Sekme | İçerik |
|-------|--------|
| **Özet** | Hedef kalıp RPM (H-05), pişme durumu, net kg/saat, ton / 8 saat |
| **Parametreler** | P-01…P-16 elle düzenleme (P-03 türetilir) |
| **Hız Kartı** | SNR-01…08 senaryoları; dokunarak P-10/P-13 uygula |
| **Stiks OEE** | Choco Stiks hat kapasitesi + günlük performans (kutulama 60 kutu/dk) |
| **Notlar** | Serbest metin, AsyncStorage |

Manuel giriş; backend yok. Choco Buns formülleri Excel v4 özeti ile aynıdır. Stiks OEE ayrı modeldir (tray = kutu). Tek çalışma günü (8 saat); UI’da vardiya alanı yok.

## Başlatma

```bash
npm install
npx expo start
```

Ardından Expo Go ile QR kodu tarayın, veya `a` (Android) / `i` (iOS simülatör).

## Doğrulama

```bash
npm run sanity
```

- Choco Buns (1B+1D) hedef RPM ≈ **10,51**
- Choco Stiks: aktif delik **51**, çubuk/dk **1938**; 7 saatte teorik kutu **25.200** (60×60×7)

```bash
npm run sanity:stiks   # yalnız Stiks
npm run typecheck
```

## İç dağıtım (EAS — preview)

Mağaza dışı APK / iOS ad-hoc için `eas.json` içinde `preview` profili (`distribution: internal`) tanımlı.

```bash
npm install
npm install -g eas-cli   # veya: npx eas-cli@latest …
eas login
eas build:configure      # Expo projesi bağlar; app.json’a projectId yazar
eas build --profile preview --platform android
# iOS (Apple Developer + cihaz UDID gerekir):
eas device:create        # bir kez; test cihazı kaydı
eas build --profile preview --platform ios
```

Build bitince Expo CLI / dashboard kurulum linki verir. CI için `EXPO_TOKEN` (Expo account token) gerekir; bu ortamda token yoksa build çalıştırılmaz.

Ayrıntılı adımlar: proje store `docs/eas-internal-distribution.md`.

## Kaynak

Excel: `Biskuvi_Uretim_Tersine_Kapasite_Modeli-v4.xlsx` (tersine kapasite / operatör hız kartı).
