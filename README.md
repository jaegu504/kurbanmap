# Kurbanmap

Editor Peta Turki & Dasbor Finansial — satu file `index.html` (React via CDN, D3, GeoJSON Turki).

Klik provinsi untuk mewarnai dan memberi label, multi-select, export PNG/SVG. Tiap provinsi dihitung 2.000 TL, target 200.000 TL.

## Jalankan

Buka `index.html` di browser, atau serve statis apa pun. Tidak ada build.

## Simpan data

Data tersimpan lokal dulu (`localStorage`, kunci `turkey-map-v3`), jadi tetap jalan tanpa cloud.

### Cloud sync (Cloudflare Worker + KV)

Sync lintas device lewat Worker `kurbanmap-sync`:

- Worker: https://kurbanmap-sync.jaegu108.workers.dev
- KV namespace: `kurbanmap` (id `2ef1225e72d6431999ada246670f70bc`)
- Endpoint: POST `/create`, GET `/load?id=...`, POST `/save` — tanpa API key, Sync ID saja yang mengidentifikasi data (model berbagi yang sama seperti dulu).

Di aplikasi: pakai **Buat ID Baru** / **Muat Data** seperti biasa, dan **Salin Link** untuk membagikan Sync ID ke device lain.

### Export / Import JSON (offline, tanpa cloud)

Di samping tombol PNG/SVG ada **Export JSON** (unduh `kurbanmap-data.json` berisi semua data peta + dana) dan **Import JSON** (pilih file JSON itu lagi untuk memulihkan data di browser ini).

## Keamanan

Tidak ada API key / master key / secret di repo ini. JSONBin sudah dihapus total dari aplikasi (Langkah 2). Key JSONBin lama yang sempat ter-commit di history tetap wajib di-rotate/revoke di dashboard JSONBin.
