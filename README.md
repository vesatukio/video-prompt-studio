# Video Prompt Studio

Aplikasi web sederhana untuk menyusun prompt video AI dari ide cerita.

## Menjalankan
Buka `index.html` di browser atau aktifkan GitHub Pages:
1. Buka **Settings** repositori.
2. Pilih **Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch **main** dan folder **/(root)**, lalu klik **Save**.
5. Tunggu proses deployment selesai. URL biasanya `https://vesatukio.github.io/video-prompt-studio/`.

## Fitur versi awal
- Input ide cerita tunggal.
- Pilihan gaya visual, durasi, rasio, jumlah adegan, dan bahasa dialog.
- Character Studio dengan 20 karakter bawaan dan karakter buatan sendiri.
- Prompt per adegan dengan instruksi konsistensi karakter dan kesinambungan antaradegan.
- Salin prompt, unduh TXT, simpan riwayat, ekspor/impor JSON.
- Penyimpanan karakter dan riwayat menggunakan localStorage browser.

## Catatan penting
Versi ini adalah generator prompt berbasis template/pola, bukan model AI yang memahami cerita secara penuh. Dialog dan alur adegan masih berupa kerangka umum. Analisis ide yang lebih cerdas, dialog yang benar-benar sesuai konteks, pembuatan karakter dari gambar, sinkronisasi antarperangkat, dan penguncian referensi visual otomatis memerlukan integrasi AI/backend. Data localStorage hanya ada di browser/perangkat yang digunakan; ekspor JSON untuk membuat cadangan.
