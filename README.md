WA Broadcaster - Serverless Client

Aplikasi web sederhana untuk mengirim pesan siaran (broadcast) WhatsApp secara semi-otomatis menggunakan file basis data CSV. Aplikasi ini berjalan 100% di browser Anda (serverless) tanpa backend database eksternal ataupun Google Apps Script, sehingga menjamin kerahasiaan nomor dan data pribadi kontak Anda.

Cara Deploy ke GitHub Pages (Gratis & Mudah)

Karena aplikasi ini sepenuhnya menggunakan HTML, CSS, dan JavaScript statis di sisi klien, Anda dapat meng-host-nya secara gratis di GitHub Pages hanya dengan hitungan menit. Ikuti panduan langkah demi langkah berikut:

Langkah 1: Buat Repositori Baru di GitHub

Masuk ke akun GitHub Anda.

Klik tombol New di pojok kiri atas (atau tombol + di pojok kanan atas -> New repository).

Beri nama repositori Anda, misalnya: wa-blast.

Pilih opsi Public.

Jangan centang "Add a README file" (kita akan mengunggahnya secara manual).

Klik Create repository.

Langkah 2: Unggah File ke Repositori

Pada halaman repositori baru yang terbuka, cari tautan bertuliskan "uploading an existing file" di baris instruksi.

Tarik (drag & drop) atau pilih file index.html dan README.md yang telah dibuat di atas.

Di bagian bawah halaman, isi pesan commit (misalnya: Initial commit).

Klik tombol hijau Commit changes.

Langkah 3: Aktifkan GitHub Pages

Di halaman repositori Anda, klik menu tab Settings (ikon roda gigi di bagian atas).

Di sidebar bagian kiri, pilih menu Pages (di bawah bagian Code and automation).

Di bawah judul Build and deployment:

Pada pilihan Source, pastikan terpilih Deploy from a branch.

Pada bagian Branch, ubah dari None menjadi main (atau master).

Biarkan folder di posisi / (root).

Klik tombol Save.

Langkah 4: Selesai! Akses Web Anda

Tunggu sekitar 1 - 2 menit agar GitHub memproses build deployment Anda.

Segarkan (refresh) halaman Settings -> Pages tersebut.

Anda akan melihat kotak notifikasi hijau di bagian atas halaman dengan pesan:

“Your site is live at https://

$$username-anda$$

.github.io/wa-blast/”

Klik tautan tersebut untuk mulai menggunakan aplikasi broadcast Anda di mana saja secara online!

Petunjuk Penggunaan Aplikasi

Siapkan Spreadsheet (CSV): Buat file Excel/Spreadsheet Anda. Pastikan baris pertama berisi nama kolom seperti Nama, WhatsApp, Informasi, dsb. Simpan file tersebut dengan format .csv (Comma Separated Values).

Unggah di Web: Jalankan aplikasi Anda di GitHub Pages, seret file CSV ke dropzone yang disediakan.

Pilih Kolom Nomor: Tentukan kolom mana yang berisi nomor WhatsApp (aplikasi akan mencoba mendeteksinya secara otomatis jika ada kata kunci "no", "phone", atau "hp").

Tulis Pesan: Gunakan format {Kolom} untuk menyisipkan variabel otomatis. Misalnya: Halo {Nama}, berikut adalah informasi terbaru mengenai {Informasi}.

Mulai Broadcast:

Pilih Mode Asisten untuk pengiriman beruntun. Cukup klik tombol Kirim & Lanjut, sistem otomatis akan mengarahkan Anda ke tab baru WhatsApp Web dengan draf pesan siap kirim, dan memajukan antrean ke kontak berikutnya di dashboard.

Atau klik Daftar Tabel untuk melihat seluruh baris data dan mengirim secara acak.
