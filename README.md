# Video Prompt Studio

Aplikasi web untuk mengembangkan satu ide cerita menjadi storyboard dan prompt video AI per adegan.

## Menjalankan
Buka `index.html` di browser atau aktifkan GitHub Pages:
1. Buka **Settings** repositori.
2. Pilih **Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch **main** dan folder **/(root)**, lalu klik **Save**.
5. Tunggu proses deployment selesai. URL biasanya `https://vesatukio.github.io/video-prompt-studio/`.

## Menggunakan AI Gemini
1. Buat API Key di [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Buka aplikasi Video Prompt Studio.
3. Tempel API Key pada kolom **Gemini API Key**.
4. Tulis satu ide cerita, atur jumlah scene, durasi, rasio, dan pilih karakter.
5. Tekan **GENERATE OTOMATIS**. AI akan membuat premis, alur scene, dialog Indonesia, aksi, kamera, pencahayaan, audio, dan ending frame.

API Key hanya disimpan sementara di `sessionStorage` pada tab browser dan tidak dikomit ke repositori. Hapus/akhiri sesi browser untuk menghilangkan kunci dari sesi tersebut.

**Penting tentang keamanan:** versi ini memanggil Gemini langsung dari browser. Jangan membagikan perangkat atau sesi browser yang berisi API Key. Untuk aplikasi publik multiuser atau penggunaan komersial, pindahkan pemanggilan AI ke backend/proxy yang menyimpan API Key sebagai secret server, bukan di browser.

## Standar storyboard
- Setiap scene mempunyai kejadian dan aksi spesifik; tidak mengulang ide cerita yang sama.
- Dialog singkat, natural, berbahasa Indonesia dan jelas pembicaranya.
- Character Design Lock menjaga wajah, usia, proporsi, pakaian, aksesori, dan suara.
- Scene Continuity Lock menjaga posisi karakter, properti, lokasi, arah layar, dan pencahayaan.
- Ending frame setiap scene menjadi acuan visual untuk scene selanjutnya.
- Prompt teknis ditulis dalam bahasa Inggris; dialog tetap bahasa Indonesia.

## Fitur
- Input satu ide cerita dan generator AI Gemini.
- Pilihan gaya visual, durasi, rasio, jumlah adegan, dan mode dialog.
- Character Studio dengan 20 karakter bawaan dan karakter buatan sendiri.
- Prompt per scene siap disalin ke Flow.
- Riwayat prompt, unduh TXT, ekspor/impor JSON.
- Data karakter dan riwayat disimpan lokal di browser perangkat.

## Batasan versi ini
- AI menghasilkan deskripsi ending frame dalam teks. Untuk konsistensi visual yang lebih kuat, unggah/sediakan gambar frame terakhir sebagai referensi di Flow secara manual.
- Riwayat browser tidak otomatis tersinkron antarperangkat; gunakan ekspor/impor JSON.
- Pembuatan gambar karakter dan frame secara langsung belum tersedia.
