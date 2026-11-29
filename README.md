# ksign-build

Build `Ksign.ipa` (unsigned) dari source [Nyasami/Ksign](https://github.com/Nyasami/Ksign) melalui GitHub Actions.

1. Buka tab **Actions** → **Build Ksign IPA** → **Run workflow**.
2. Isi `ref` bila ingin branch, tag, atau commit tertentu (bawaan `main`).
3. Unduh IPA dari release `build-<nomor>` atau dari artifact run.

IPA belum ditandatangani. Pasang dengan sertifikat sendiri melalui Ksign, Feather, Sideloadly, atau AltStore. Masa berlaku aplikasi terpasang ditentukan oleh sertifikat penanda tangan; Apple ID gratis berlaku 7 hari.

Perubahan pada source dapat ditaruh sebagai berkas `*.patch` di folder `patches/`; berkas itu diterapkan berurutan sebelum build.

Patch yang terpasang:

- `0001-mode-idevice-bawaan.patch`: metode instalasi bawaan menjadi idevice (pairing file dan LocalDevVPN), tanpa server lokal dan sertifikat SSL.
- `0002-lewati-sertifikat-backloop-rusak.patch`: sertifikat `*.backloop.dev` hanya ikut dikemas bila berkasnya valid dan belum kedaluwarsa.
- `0003-semi-local-benar-benar-bawaan.patch`: server instalasi benar-benar memakai Semi Local (http ke alamat lokal, manifest dari palera.in) sesuai pilihan yang tampil di Pengaturan, bukan Fully Local yang memerlukan sertifikat `*.backloop.dev`.

Ksign berlisensi GPL-3.0.
