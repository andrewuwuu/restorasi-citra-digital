# Folder Dataset Citra (10 Citra Akuisisi)

Letakkan **10 file citra** hasil akuisisi Anda (`.jpg`, `.jpeg`, `.png`, `.bmp`, `.webp`, atau `.tif`) di dalam folder ini.

- Jika folder ini **masih kosong** (atau berisi kurang dari 10 citra), notebook [`../restorasi_citra_noise_filter.ipynb`](../restorasi_citra_noise_filter.ipynb) dalam mode `SUMBER_CITRA = "auto"` akan melengkapinya secara otomatis menggunakan citra bawaan `scikit-image` agar tetap bisa langsung dijalankan sebagai demo.
- Jika menjalankan di **Google Colab**, Anda dapat:
  1. Mengunggah citra langsung lewat sel upload (`SUMBER_CITRA = "colab_upload"`), atau
  2. Menyimpan 10 citra di Google Drive lalu mengatur `SUMBER_CITRA = "gdrive"` dan `GDRIVE_DIR`.
