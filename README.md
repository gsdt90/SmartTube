# SmartTube (Fork Pribadi)

Fork dari [SmartTube](https://github.com/yuliskov/SmartTube) karya yuliskov, klien media open source untuk Android TV dan TV box. Fork ini untuk pemakaian pribadi dan bukan rilis resmi.

## Unduh

APK ada di halaman [Releases](https://github.com/gsdt90/SmartTube/releases).

- `arm64-v8a`: perangkat 64-bit
- `armeabi-v7a`: perangkat 32-bit
- `universal`: pilih ini jika ragu

Update di dalam aplikasi diambil dari `update.json` pada rilis terbaru fork ini.

## Build di komputer

Butuh JDK 17 dan Android Studio (Android SDK).

```bash
git clone --recursive https://github.com/gsdt90/SmartTube.git
cd SmartTube
./gradlew clean assembleStstableRelease
```

Di Windows, gunakan `gradlew.bat`. Hasil build ada di `smarttubetv/build/outputs/apk/`.

## Build otomatis

Workflow `.github/workflows/build.yml` berjalan setiap push ke `master` (kecuali perubahan file `.md`) atau dijalankan manual, lalu mengunggah APK bertanda tangan ke Releases.

Secrets yang dibutuhkan:

- `KEYSTORE_BASE64`
- `KEYSTORE_PASSWORD`
- `KEY_PASSWORD`

## Lisensi

Mengikuti lisensi proyek asli (MIT), lihat [LICENSE](LICENSE). Hak cipta kode asli milik yuliskov dan para kontributor.
