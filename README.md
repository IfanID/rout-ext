# Rout Ext — repo ekstensi

Repo ekstensi Komikku/Mihon untuk 7 sumber Indonesia: **BacaKomik**, **Kiryuu**, **Komikcast**,
**Komiku**, **Shinigami**, **Soul Scans**, dan **VoraToon**.

Kiryuu dan Komikcast ditandai `ContentWarning.MIXED`, jadi keduanya hanya tampil bila opsi
menampilkan sumber NSFW diaktifkan di pengaturan aplikasi.

## Tambah di Komikku/Mihon

Jelajahi → Ekstensi → tombol tambah toko/repo → masukkan URL repo ini:

```
https://ifanid.github.io/rout-ext/index.json
```

## Isi

- `index.json` — daftar ekstensi (nama, paket, versi, sumber, URL APK/ikon).
- `apk/` — APK ekstensi.
- `icon/` — ikon ekstensi.

Semua berkas di sini dihasilkan oleh task `publishRepo` dari repo sumber
[IfanID/rout-ext-source](https://github.com/IfanID/rout-ext-source). Jangan disunting manual.
