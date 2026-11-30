# Kuliah Tracker

Aplikasi perencana studi dan rundown harian offline berbasis Flutter.

## Build APK

1. Pasang Flutter stable dan Android SDK.
2. Jalankan `flutter pub get` lalu `flutter run` atau `flutter build apk --release`.
3. GitHub Actions membangun APK pada setiap push/PR dan mengunggahnya sebagai artifact `kuliah-tracker-apk`.

Data aplikasi tersimpan lokal pada perangkat. Lampiran foto disalin ke direktori aplikasi. Tidak ada login atau layanan backend.

## Format impor cepat

Satu baris per item, dipisahkan tanda `|`:

`07:30 | Kalkulus | Kuliah | 09:00 | Catatan bab turunan`

Kolom: jam mulai, judul, kategori (Kuliah/Tugas/Kegiatan), jam selesai opsional, deadline `YYYY-MM-DD` opsional, lalu catatan opsional. Baris tugas tanpa jam bisa memakai `- | Nama tugas | Tugas | - | 2026-12-05 | catatan`.
