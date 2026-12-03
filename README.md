# 🏙️ MISI EKONOMI: Petualangan Menaklukkan Pasar

Game pembelajaran interaktif **Ekonomi SMA Kelas X (Fase E)** dengan materi **Permintaan dan Penawaran Barang**. Dimainkan individu, durasi sekitar 30–40 menit, langsung di browser tanpa instalasi.

## 🎯 Tujuan Pembelajaran

Setelah bermain, murid mampu:

1. Menjelaskan pengertian permintaan dan penawaran.
2. Mengidentifikasi faktor yang memengaruhi permintaan dan penawaran.
3. Menjelaskan hukum permintaan dan hukum penawaran.
4. Menganalisis hubungan harga dengan jumlah yang diminta dan ditawarkan.
5. Membedakan gerak sepanjang kurva dan pergeseran kurva.
6. Menyusun fungsi permintaan dan penawaran sederhana.
7. Menghitung harga dan jumlah keseimbangan pasar.
8. Menganalisis perubahan keseimbangan akibat peristiwa ekonomi sehari-hari.

## 🕹️ Level Permainan

| Level | Nama | Isi |
|---|---|---|
| 1 | Detektif Permintaan | Skenario pasar cabai, telur, faktor permintaan |
| 2 | Pengendali Penawaran | Produksi minyak goreng, biaya, teknologi, jumlah penjual |
| 3 | Pertarungan Hukum Ekonomi | Slider harga, Qd dan Qs berubah otomatis |
| 4 | Laboratorium Kurva Pasar | Grafik P–Q interaktif, geser kurva D dan S |
| 5 | Ahli Hitung Keseimbangan | Hitung P* dan Q*, susun fungsi, kalkulator |
| 6 | CEO Pasar Kota Ekonomi | Simulasi lima peristiwa ekonomi |

Contoh utama: Qd = 100 − 2P dan Qs = 20 + 2P, sehingga P* = 20 dan Q* = 60.

## 🧮 Sistem Skor

- Jawaban benar: **+100**
- Sebagian benar: **+25**
- Misi selesai: **+200**
- Level tanpa kesalahan: bonus **+100**
- Skor maksimum: **4.000**

| Persentase | Peringkat |
|---|---|
| 90–100 | MASTER EKONOMI |
| 80–89 | AHLI PASAR |
| 70–79 | ANALIS EKONOMI |
| 60–69 | CALON PENGUSAHA |
| di bawah 60 | PERLU LATIHAN LAGI |

## ▶️ Cara Menjalankan

**Lokal:** unduh repositori ini, lalu buka `index.html` dengan Chrome, Edge, Firefox, atau Safari.

**Online lewat GitHub Pages:**

1. Buat repositori baru di GitHub, misalnya `misi-ekonomi`.
2. Unggah `index.html` dan `README.md` ke cabang `main` (tombol **Add file → Upload files**).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, cabang **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1–2 menit. Game bisa dibuka di `https://USERNAME.github.io/misi-ekonomi/`.

Bagikan tautan itu ke murid. Tampilan responsif untuk laptop, tablet, dan HP.

## ⚙️ Teknis

- Satu file `index.html` (HTML, CSS, dan JavaScript sekaligus), tanpa library atau server.
- Progres tersimpan otomatis di `localStorage` browser masing-masing murid.
- Efek suara memakai Web Audio API dan bisa dimatikan.
- Navigasi: klik peta, atau panah ◀ ▶ lalu Enter.

## 🛠️ Kustomisasi

Semua soal ada pada array `LV` di dalam tag `<script>` pada `index.html`. Guru dapat mengubah teks soal, pilihan jawaban (`[teks, poin]`), dan penjelasan tanpa mengubah logika game.

## 📄 Lisensi

Silakan gunakan dan modifikasi untuk keperluan pembelajaran. Tambahkan file `LICENSE` jika ingin menentukan lisensi tertentu.
