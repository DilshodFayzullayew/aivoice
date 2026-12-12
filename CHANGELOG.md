# O'zgarishlar tarixi

Versiyalar [Semantic Versioning](https://semver.org/) bo'yicha yuritiladi: `MAJOR.MINOR.PATCH`.

- **PATCH** (1.0.**1**): xato tuzatish, kichik o'zgarish.
- **MINOR** (1.**1**.0): yangi funksiya.
- **MAJOR** (**2**.0.0): katta, mos kelmaydigan o'zgarish.

Bu versiya foydalanuvchiga do'konda va Profil ekranida ko'rinadi (`app.json` → `expo.version`). Do'kondagi build raqamlarini (Android `versionCode`, iOS `buildNumber`) EAS har production build'da o'zi oshiradi.

## [1.2.1] — 2026-12-12

### O'zgartirildi
- Server manzili yangilandi: **`https://aiassist.zoomaiplus.uz`**. Eski `https://83-69-136-154.sslip.io` server endi ishlamaydi. Manzil `eas.json` (preview va production), `.env.example` va README'da almashtirildi.
- Maxfiylik siyosati sahifasining yangi manzili: `https://aiassist.zoomaiplus.uz/privacy.html`. Uni App Store Connect va Play Console'da ham yangilash kerak.

## [1.2.0] — 2026-11-11

### O'zgartirildi
- Expo SDK 57 dan **SDK 58** ga o'tkazildi: `expo` 58.0.23, React Native 0.88.1, React 19.3.0, `react-native-webview` 14.0.1. Qolgan Expo paketlari ham `npx expo install --fix` bilan SDK 58 ga moslandi. Endi ilovani Expo Go'ning yangi versiyasida (SDK 58) ochsa bo'ladi.
- RN 0.88 da `ScrollView`, `TextInput` va `WebView` ref turlari o'zgargani uchun kirish, Ovoz va O'rganish (hujjat) ekranlaridagi ref turlari yangilandi. Ilovaning ishlashi o'zgarmadi.

### Tekshirildi
- TypeScript, `npx expo install --check`, Android va iOS bundle, EAS'dagi Android APK build (SDK 58) xatosiz o'tdi.

## [1.1.0] — 2026-11-11

### Qo'shildi
- Profil bo'limida "Oylik maosh" kartasi qaytdi. Kartada oxirgi oyning qo'lga tegadigan summasi, hisoblangan summa va o'tgan oyga nisbatan o'zgarish foizi ko'rinadi. "Oylik hisobi va batafsil tahlil" tugmasi oyma-oy batafsil hisob ekranini ochadi. Ma'lumot `GET /api/me/salary/` dan, foydalanuvchining tabel raqami bo'yicha olinadi. Tabel raqami biriktirilmagan bo'lsa, karta shuni aytadi.
- Karta yozuvlarining ruscha tarjimasi.

## [1.0.3] — 2026-11-02

### Tuzatildi
- Ovoz bo'limi: AI javobining ovozi tugagandan keyin qayta-qayta chalinib ketmaydi. Ovoz faqat ▶ bosilganda chalinadi, tugasa to'xtaydi, qayta bosilganda boshidan eshitiladi. Ilgari tugagan ovoz `seekTo(0)` bilan boshiga qaytarilardi, ba'zi telefonlarda esa bu ovozni yana boshlab yuborardi.
- Buzilish bo'limida yozilgan ovozni tinglash ham xuddi shunday tuzatildi.

## [1.0.2] — 2026-10-20

### Tuzatildi
- Sarlavha endi sahifa bilan birga aylanib ketmaydi, ekran yuqorisida qotib turadi. Tuzatilgan ekranlar: Ovoz, Umumiy, Buzilish va O'rganish bosh sahifasi. Ilgari sarlavha `ScrollView` ichida edi. Endi u alohida, kontent esa uning ostida aylanadi. O'rganish ichki sahifalarida sarlavha avvaldan qotirilgan edi.

## [1.0.1] — 2026-10-20

### Tuzatildi
- Ilova ikonkasi (`assets/icon.png`) alfa-kanalsiz (RGB) qilindi. App Store 1024×1024 ikonkada alfa-kanalni qabul qilmaydi. Logo aniqroq chiqadi.

### Qo'shildi
- `store/` papkasi, do'kon sahifasi uchun:
  - `app-store-icon-1024.png` — App Store ikonkasi (1024×1024, RGB);
  - `play-store-icon-512.png` — Google Play ikonkasi (512×512);
  - `play-feature-graphic-1024x500.png` — Google Play banneri (Feature graphic).

## [1.0.0] — 2026-10-19

Birinchi versiya: do'konlarga chiqarish uchun tayyor.

- Ovozli va matnli savol-javob (texnik bilimlar bazasi). Seriyasi aniq bo'lmagan savolda lokomotiv seriyasi so'raladi.
- Javobni ovozda o'qish (ovoz ▶ bosilganda yaratiladi).
- Nosozlik xabarlari: ovoz, rasm va video bilan.
- O'rganish bo'limi: testlar, ВЛ80с kitobi va taqdimoti, КЛУБ-У, ПТЭ/ИДП/ИСИ hujjatlari.
- PIN-kod qulfi, yorug' va qorong'i mavzu, o'zbek va rus tilidagi interfeys.
- Profil ekranida ilova versiyasi ko'rsatiladi (`app.json` dan olinadi).
- Server: `https://83-69-136-154.sslip.io`.
