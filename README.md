Myta Watermark Studio

Myta Watermark Studio adalah aplikasi web ringan berbasis client-side untuk menambahkan logo watermark serta stiker/badge produk ke satu maupun banyak foto sekaligus (batch processing), lalu mengekspornya ke format PNG Lossless tanpa mengurangi ukuran maupun kualitas resolusi asli foto.

🌐 Live Demo: https://hsasmerta.github.io/mytawatermarkstudio/

✨ Fitur Utama

100% Resolusi Asli Terjaga (Lossless PNG): Merender hasil akhir pada dimensi piksel asli foto (naturalWidth × naturalHeight) tanpa kompresi ulang atau pemotongan dimensi.

Batch Upload & Ekspor ZIP: Unggah puluhan foto sekaligus dan unduh seluruh hasil akhir dalam satu arsip .zip secara instan.

Kunci & Simpan Logo Permanen: Simpan logo watermark beserta pengaturan posisi dan ukuran langsung di penyimpanan lokal perangkat (IndexedDB & LocalStorage) sehingga tidak perlu mengunggah logo berulang kali, dilengkapi cadangan ekspor/impor file preset .json.

Watermark Gambar & Teks Cepat: Mendukung file logo transparan (PNG, SVG, WEBP) maupun pembuatan watermark teks instan langsung dari aplikasi.

Stiker & Badge Siap Pakai: Dilengkapi koleksi badge produk siap pakai (Best Seller, Promo, New Arrival, 100% Original, Free Ongkir, Limited Edition, Sold Out, BTS World Tour Arirang) serta dukungan unggah stiker PNG kustom.

Kontrol Interaktif & Mode Pola:

Geser (drag) posisi watermark dan stiker langsung di atas kanvas pratinjau.

Grid posisi cepat 9 titik, pengaturan skala proporsional, transparansi (opacity), margin tepi, dan rotasi sudut.

Mode Pola (Tiled) untuk mengulang watermark memenuhi seluruh bidang foto.

Tombol Asli (tahan untuk membandingkan foto sebelum dan sesudah diberi watermark).

Responsif untuk Desktop & Mobile/WebView: Antarmuka adaptif dengan sistem navigasi tab bawah yang ramah jempol serta bilah unduh cepat pada layar smartphone.

Privasi Terjamin (100% Client-Side): Seluruh pemrosesan gambar berjalan langsung di browser pengguna; tidak ada foto yang diunggah ke server eksternal.

🚀 Cara Menggunakan

Unggah Foto Sumber: Pilih satu atau banyak foto (JPG, PNG, WEBP) dari galeri atau tarik & lepas ke area unggah.

Pasang Watermark: Unggah logo watermark Anda atau buat watermark teks cepat. Klik Kunci Logo jika ingin menyimpannya untuk pemakaian berikutnya.

Tambahkan Stiker (Opsional): Pilih badge siap pakai atau unggah stiker PNG sendiri, lalu geser langsung di atas foto.

Atur Posisi & Ukuran: Sesuaikan skala, transparansi, margin, rotasi, atau aktifkan Mode Pola.

Unduh Hasil: Klik Unduh Foto Ini (PNG) untuk menyimpan satu foto atau Unduh Semua (ZIP) untuk mengunduh seluruh foto sekaligus.

🛠️ Teknologi yang Digunakan

HTML5 Canvas API – Pemrosesan komposisi gambar beresolusi penuh (offscreen rendering).

Tailwind CSS – Antarmuka responsif dengan dukungan Dark Mode & Light Mode.

JSZip – Pengemasan banyak file PNG ke dalam arsip .zip langsung di browser.

Lucide Icons – Ikon antarmuka modern.

IndexedDB & Web Storage API – Penyimpanan konfigurasi dan logo watermark secara lokal.

📄 Lisensi

Dikembangkan untuk Myta Watermark Studio. Bebas digunakan untuk kebutuhan personal maupun katalog produk.
