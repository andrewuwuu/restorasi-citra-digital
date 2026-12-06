# Analisis Perbandingan Metode Filter Restorasi Citra Digital Menggunakan MSE

Repositori ini berisi seluruh berkas laporan (PDF dan sumber LaTeX), *notebook* eksperimen Python, 10 citra dataset asli, serta hasil eksperimen restorasi citra digital.

## Identitas Kelompok
1. **Mahathir Muhammad** (NPM: `2255061001`)
2. **Rio Andrew Permadi** (NPM: `2215061044`)

**Program Studi Teknik Informatika**  
Jurusan Teknik Elektro, Fakultas Teknik  
Universitas Lampung — 2026

## Ringkasan Konfigurasi Eksperimen
- **Dataset**: 10 foto tekstil/batik warna RGB 8-bit asli (`480 x 640 x 3` dan `481 x 640 x 3`) pada folder `dataset/`.
- **Random Seed**: `SEED = 144` (gabungan dua digit terakhir NPM `01` dan `44`).
- **Tipe Derau (3 level: Rendah, Sedang, Tinggi)**: `Gaussian`, `Salt & Pepper`, `Poisson`, dan `Speckle`.
- **Metode Filter (per kanal R, G, B)**: `Median`, `Maksimum`, `Minimum`, dan `Wiener` adaptif lokal.
- **Ukuran Jendela**: `3x3` dan `5x5` (maksimal 2 ukuran jendela).
- **Total Evaluasi**: 120 citra berderau dan 960 hasil restorasi yang dievaluasi dengan *Mean Squared Error* (MSE).

## Struktur Berkas
- `laporan_restorasi_citra.pdf` — Laporan akhir makalah (26 halaman, format Panduan Karya Ilmiah Unila 2020 & pustaka IEEE).
- `laporan_restorasi_citra.tex` — Berkas sumber LaTeX laporan beserta `logo_unila.png`.
- `restorasi_citra_noise_filter.ipynb` — *Notebook* Python (kompatibel lokal maupun Google Colab).
- `dataset/` — 10 foto asli (`citra_01.jpg`–`citra_10.jpg`).
- `hasil_restorasi/` — Seluruh 19 gambar perbandingan/grafik PNG serta 3 berkas CSV (`hasil_mse_lengkap.csv`, `ringkasan_mse.csv`, `ringkasan_mse_agregat.csv`).

## Cara Menjalankan Ulang
- **Notebook**: Jalankan seluruh sel di `restorasi_citra_noise_filter.ipynb` dengan `numpy`, `scipy`, `scikit-image`, `matplotlib`, dan `Pillow`.
- **Kompilasi LaTeX**:
  ```bash
  pdflatex laporan_restorasi_citra.tex
  pdflatex laporan_restorasi_citra.tex
  ```
