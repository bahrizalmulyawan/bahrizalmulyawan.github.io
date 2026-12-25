# SciCalc

**By: Bahrizal Helmi Mulyawan**

SciCalc adalah kalkulator berbasis web dengan fitur scientific (Natural Textbook), matriks, grafik 2D/3D, finansial, konversi basis bilangan, konversi satuan, konstanta fisika, pemrograman TI-BASIC, riwayat, dan gerbang logika.

## Isi repository

- `index.html` — aplikasi utama.
- `icon-192.png` dan `icon-512.png` — ikon aplikasi.
- `manifest.webmanifest` — metadata instalasi aplikasi web (PWA).

## Cara menjalankan secara lokal

1. Unduh atau clone repository ini.
2. Buka folder hasil unduhan.
3. Jalankan `index.html` melalui browser modern.
4. Pastikan koneksi internet tersedia karena library Math.js, MathLive, Plotly, dan MathJax dimuat dari CDN.

> Untuk pengalaman instalasi aplikasi (Add to Home Screen / Install), jalankan melalui server lokal atau hosting HTTPS. Membuka file langsung (`file://`) tidak mendukung seluruh kemampuan instalasi PWA.

### Menjalankan dengan Python (opsional)

Di dalam folder project, jalankan:

```bash
python -m http.server 8000
```

Kemudian buka <http://localhost:8000> di browser.

## Cara memasang di GitHub Pages

1. Login ke GitHub dan buat repository baru, misalnya `scicalc`.
2. Ekstrak ZIP project ini.
3. Upload `index.html`, `manifest.webmanifest`, `icon-192.png`, dan `icon-512.png` ke direktori utama (root) repository.
4. Buka **Settings → Pages** pada repository.
5. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu proses deployment selesai. Buka URL GitHub Pages yang ditampilkan pada halaman Pages.
8. Pada browser yang mendukung, gunakan menu **Install app** atau **Add to Home Screen** untuk memasang SciCalc.

## Catatan

- Perhitungan dilakukan di browser pengguna.
- Riwayat kalkulator disimpan di penyimpanan lokal browser perangkat tersebut.
- Beberapa library dan fitur membutuhkan koneksi internet.
- Verifikasi hasil penting sebelum digunakan untuk keputusan teknis atau keuangan.

---

**SciCalc**  
By: **Bahrizal Helmi Mulyawan**
