# LinkAja Berkah · Prototipe Interaktif

Prototipe klik (HTML statis) untuk konsep **LinkAja Berkah (M.O.V.E.)** oleh **Tim Follibrium**, BINUS University @Semarang, untuk **JBCC 2026** (Jakarta Business Case Competition).

> Ini prototipe konsep, **bukan aplikasi resmi LinkAja**. Semua nama, saldo, mitra amil, produk, dan status adalah **data contoh**. Tidak ada transaksi, kamera, atau pembayaran yang diproses.

## Cara pakai
- Buka `index.html` di browser (bisa langsung dari file, tanpa server), atau lewat GitHub Pages.
- Klik tombol dan menu di dalam layar HP. `Esc` / `←` = kembali, `H` = tampilkan area klik.
- Panel kiri berisi daftar 26 layar, dikelompokkan menurut pilar M.O.V.E., untuk lompat langsung ke layar tertentu.
- Di layar kecil (HP), prototipe tampil penuh tanpa bingkai.
- Link langsung ke layar tertentu: `index.html#cek`, `#berkah`, `#jejak`, dst.

## Alur utama
| Pilar | Alur |
|---|---|
| Moment Hub | Beranda → Berkah → Cek Halal → Hasil · Infaq → Bukti → Jejak Amal → Laporan · ZISWAF · Qibla · Al-Qur'an · Jadwal sholat |
| Open Circles | Berkah → Langkah Berbagi → Mulai Berjalan → Selesai → Jejak Amal · Circles · Berkah Circles |
| Value Loop | Beranda (kartu AKHLAK Poin) → AKHLAK Poin → Tukar poin → Promo Syariah → Momen Berkah |
| Emotional Story | Berkah → Serial Langkah Berkah (pemutar video tidak tersedia di prototipe) |

## Deploy ke GitHub Pages
1. Buat repo baru, unggah seluruh isi folder ini (`index.html`, `assets/`, `README.md`, `.nojekyll`).
2. Di repo: **Settings → Pages → Build and deployment → Deploy from a branch**, pilih `main` dan `/ (root)`.
3. Tunggu sebentar; alamatnya `https://<username>.github.io/<nama-repo>/`.

## Struktur
```
index.html        # seluruh logika (HTML + CSS + JS, tanpa library)
assets/*.webp     # 26 layar (786 x 1704 px)
.nojekyll
```
Tombol dan area klik didefinisikan di objek `S` di dalam `index.html` (koordinat dalam satuan layar 393 x 852). Untuk menambah tautan, tambahkan entri `[x, y, lebar, tinggi, tujuan, label]`.

## Catatan hak cipta
Beberapa layar memuat logo dan nama **LinkAja** serta foto pada layar "Serial Langkah Berkah". Pastikan penggunaannya sudah sesuai izin dan aturan kompetisi sebelum repo dibuat publik.
