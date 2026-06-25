# Daily Mood & Journal 📱

Aplikasi jurnal harian privat untuk mencatat perasaan dan aktivitas harian Anda. Dibangun menggunakan Ionic Framework (Angular) dan Capacitor.

## ✨ Fitur Utama
- **Mood Picker**: Pilih mood harian Anda (😊, 😐, 😢, 😡) dengan animasi menarik.
- **Journal Input**: Tulis catatan harian Anda secara privat.
- **Riwayat Jurnal**: Lihat daftar catatan masa lalu berdasarkan tanggal.
- **Detail View**: Baca kembali isi lengkap jurnal Anda.
- **Offline Storage**: Data tersimpan aman di perangkat Anda menggunakan Ionic Storage.

## 🚀 Cara Menjalankan Project

### 1. Persiapan
Pastikan Anda sudah menginstal Node.js dan Ionic CLI:
```bash
npm install -g @ionic/cli
```

### 2. Instalasi Dependensi
```bash
npm install
```

### 3. Jalankan di Browser (Development)
```bash
ionic serve
```

### 4. Jalankan di Android
Pastikan Android Studio sudah terinstal.
```bash
# Build project
ionic build

# Sync ke folder Android
npx cap sync android

# Buka di Android Studio
npx cap open android
```

## 📦 Cara Build APK / AAB

### Build APK (Debug)
1. Buka project di Android Studio: `npx cap open android`
2. Di menu atas, pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. APK akan tersedia di `android/app/build/outputs/apk/debug/app-debug.apk`.

### Build APK / AAB (Release/Production)
1. Di Android Studio, pilih **Build > Generate Signed Bundle / APK**.
2. Pilih **Android App Bundle** (untuk Play Store) atau **APK**.
3. Ikuti langkah untuk membuat keystore baru atau menggunakan yang sudah ada.
4. Pilih varian `release`.
5. File `.aab` atau `.apk` akan dihasilkan.

## 🎨 Desain & Teknologi
- **UI**: Modern pastel gradient (#E9B7CE to #D3F3F1) dengan rounded cards.
- **Framework**: Ionic Angular.
- **Native**: Capacitor.
- **Icons**: Ionicons.
- **Storage**: @ionic/storage-angular (IndexedDB / LocalStorage / SQLite).

---
Dibuat dengan ❤️ menggunakan Ionic Framework.
