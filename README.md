# PinkPad 3D Prototype

Prototipe 3D interaktif mesin vending *emergency menstrual kit* **PinkPad** yang diletakkan di dekat toilet wanita di mal.
Dibuat untuk tugas Design Thinking (MVP) · Kelompok 11.

**Demo:** `https://USERNAME.github.io/pinkpad-3d-prototype/` (ganti USERNAME dengan username GitHub kamu)

> Interactive 3D prototype of the PinkPad emergency menstrual kit vending machine placed beside a women's restroom in a mall corridor. Orbit the scene, switch camera views, inspect parts, toggle placement overlays, switch exterior designs and run a simulated QRIS purchase. Single-file, no build step.

## Fitur
- Lorong mal 3D + pintu toilet wanita, mesin PinkPad, bangku, tempat sampah
- 6 sudut pandang: Overall, Front, Side, Restroom entrance, User view, Floor plan
- Klik bagian mesin untuk melihat deskripsi (layar, QRIS, etalase, dispenser, dll.)
- Overlay: dimensi, area berdiri, zona clearance, jalur sirkulasi, label ruang
- 3 desain eksterior (Blush Classic, Plum Edition, Dusty Rose Silver)
- Simulasi pembelian 6 langkah (pilih kit, konfirmasi, QRIS, dispensing, selesai)

## Struktur file
```
index.html            <- seluruh aplikasi (HTML + CSS + JavaScript)
assets/PinkPad_logo.png   <- logo asli (cadangan; logo di index.html sudah tertanam)
README.md
LICENSE
```

## Cara menjalankan
- **Online:** aktifkan GitHub Pages (Settings -> Pages -> Branch `main` -> `/ (root)`).
- **Lokal:** buka `index.html` di browser (perlu internet untuk memuat Three.js dan font dari CDN).

## Cara mengedit (semua di `index.html`)
Nomor baris perkiraan, bisa bergeser sedikit setelah kamu mengedit.

| Yang ingin diubah | Cari / baris |
|---|---|
| Judul, deskripsi, badge halaman | baris ~131-134 |
| Warna tampilan web (ungu tua, pink) | `:root` baris ~10-11 |
| Nomor helpline, jumlah stok, maks. beli | `CONFIG` baris ~242, ~251 |
| Nama kit, **harga**, isi kit, warna kemasan | `kits: [` baris ~252-262 |
| Desain eksterior / warna mesin | `variants: [` baris ~263-270 |
| Deskripsi komponen yang muncul saat diklik | `parts: {` baris ~271+ |
| Jarak mesin ke pintu toilet, ukuran lorong | `placement: {` baris ~244-250 |
| Posisi kamera tiap tombol view | `const VIEWS` baris ~753 |
| Teks langkah simulasi | `const STEPS` baris ~843 |
| Teks tabel dimensi (layar 136 cm, jendela 86x54) | cari `Touchscreen centre height` |
| Teks kalimat di layar sentuh | fungsi `draw()` di bagian "kiosk" |

Catatan: mengubah `machine: { w, h, d }` hanya mengubah label dan hitungan jarak, bentuk model mesin ditulis tetap di bagian "the PinkPad machine".

## Lisensi dan logo
Kode: MIT (lihat `LICENSE`). Logo dan nama PinkPad adalah milik Kelompok 11; tulis di sini jika kamu ingin membatasi pemakaian ulang logo.
Produk, harga, nomor helpline, dan pembayaran QRIS hanya ilustrasi (tidak terhubung ke layanan nyata).
