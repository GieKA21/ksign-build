# ksign-build

Build `Ksign.ipa` (unsigned) dari source [Nyasami/Ksign](https://github.com/Nyasami/Ksign) melalui GitHub Actions.

1. Buka tab **Actions** → **Build Ksign IPA** → **Run workflow**.
2. Isi `ref` bila ingin branch, tag, atau commit tertentu (bawaan `main`).
3. Unduh IPA dari release `build-<nomor>` atau dari artifact run.

IPA belum ditandatangani. Pasang dengan sertifikat sendiri melalui Ksign, Feather, Sideloadly, atau AltStore. Masa berlaku aplikasi terpasang ditentukan oleh sertifikat penanda tangan; Apple ID gratis berlaku 7 hari.

Perubahan pada source dapat ditaruh sebagai berkas `*.patch` di folder `patches/`; berkas itu diterapkan berurutan sebelum build.

Ksign berlisensi GPL-3.0.
