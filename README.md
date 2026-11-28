# SubKata Â· rilis publik

Repo ini **hanya** berisi installer yang sudah di-sign dan `version.json` untuk
cek update. Source aplikasi tetap di repo private `Rizqy666/subKata`.

## Isi

- `version.json` â€” versi terbaru, URL installer, ukuran, SHA256, catatan rilis.
  Dibaca aplikasi dari
  `https://raw.githubusercontent.com/Rizqy666/subkata-release/main/version.json`.
- GitHub Release â€” taruh installer `.exe` di sini dengan tag `v<versi>`.

## Cara rilis

Lihat `packaging/README.md` di repo private. Ringkasnya: build + sign `.exe`,
upload ke Release, lalu jalankan `scripts/make_release.py` untuk membuat
`version.json` dan commit file itu ke root repo ini. Jangan commit private key,
`worker/`, `scripts/keygen.py`, atau source `.py` ke sini.
