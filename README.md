# Kurbanmap

Editor Peta Turki & Dasbor Finansial — satu file `index.html` (React via CDN, D3, GeoJSON Turki).

Klik provinsi untuk mewarnai dan memberi label, multi-select, export PNG/SVG. Tiap provinsi dihitung 2.000 TL, target 200.000 TL.

## Jalankan

Buka `index.html` di browser, atau serve statis apa pun. Tidak ada build.

## Cloud sync (JSONBin)

Data tersimpan lokal dulu (`localStorage`, kunci `turkey-map-v3`), jadi tetap jalan tanpa cloud.

Untuk sync lintas device:
1. Buat / ambil API key di dashboard JSONBin.
2. Paste key itu di kolom **API Key JSONBin** di bar biru atas aplikasi. Key hanya tersimpan di browser itu (`localStorage["kurban-api-key"]`).
3. Lalu pakai **Buat ID Baru** / **Muat Data** seperti biasa.

**Jangan pernah menulis API key / master key di repo ini.** Key lama yang sempat ter-commit di history wajib di-rotate/revoke di dashboard JSONBin — menghapusnya dari file saja tidak membatalkan key yang sudah publik.
