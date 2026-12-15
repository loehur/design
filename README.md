# design

Kumpulan design (UI) dalam bentuk kode — HTML/CSS/JS yang bisa langsung dibuka di browser.
Dipakai sebagai referensi tampilan untuk berbagai project (mdl, printer_server, dll).

## Aturan isi

- Satu design = satu folder: `<nama-design>/` (huruf kecil, pakai tanda hubung), mis. `kasir-tabel-rapat/`
- Setiap folder wajib punya `index.html` yang bisa dibuka langsung dengan klik dua kali (file://)
- Tanpa build tool dan tanpa CDN: semua CSS/JS/gambar diletakkan di dalam folder design itu
  (`gaya.css`, `skrip.js`, `gambar/`) supaya bisa disalin utuh ke project lain
- Kalau ada lebih dari satu halaman, halaman awal tetap `index.html`

## Struktur contoh

```
design/
  kasir-tabel-rapat/
    index.html
    gaya.css
    skrip.js
    gambar/
  offcanvas-notif/
    index.html
```

## Menambah design baru

1. Buat folder baru dengan nama design
2. Isi `index.html` + asetnya
3. Catat satu baris di `daftar.md` (nama folder + keterangan singkat)
