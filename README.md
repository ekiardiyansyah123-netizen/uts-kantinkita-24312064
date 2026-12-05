# KantinKita — Sistem Pemesanan dan Manajemen Kantin Kampus

KantinKita adalah proyek sistem kantin kampus berbasis web yang direncanakan untuk membantu mahasiswa memesan makanan serta membantu kasir dan pengelola kantin menangani transaksi, menu, stok, dan penjualan. Repository ini saat ini berfokus pada dokumentasi kebutuhan dan perencanaan proyek.

## Tujuan

KantinKita bertujuan mempermudah pemesanan makanan, pencatatan transaksi, pengelolaan stok, dan pemantauan penjualan kantin. Sistem diharapkan membantu mengurangi antrean, membuat pencatatan lebih teratur, dan memudahkan pengguna mengetahui informasi pesanan.

## Fitur Utama yang Direncanakan

- Kasir masuk ke sistem, melihat menu, mencatat transaksi, menghitung total, mencatat metode pembayaran, dan memberikan bukti transaksi.
- Mahasiswa mencari menu dan melihat harga, membuat preorder, menentukan waktu pengambilan, serta melihat status pesanan.
- Pemilik stan menambah menu dan memperbarui stok; menu yang habis tidak dapat dipesan.
- Pengelola melihat laporan penjualan harian dan menyaring laporan berdasarkan tanggal.
- Sistem mendukung riwayat transaksi atau pesanan, pembatalan sesuai aturan, serta pesan yang jelas jika koneksi terputus.

Ruang lingkup terperinci dan batasan fitur terdapat pada [dokumen ruang lingkup](docs/ruang-lingkup.md). Fitur di atas merupakan kebutuhan yang direncanakan, bukan fitur aplikasi yang sudah berjalan.

## Struktur Repository

```text
.
├── README.md
└── docs/
    ├── acceptance-criteria.md
    ├── kebutuhan-fungsional.md
    ├── kebutuhan-nonfungsional.md
    ├── pengguna.md
    ├── ruang-lingkup.md
    ├── user-stories.md
    └── visi-produk.md
```

GitHub Issues repository memuat backlog kebutuhan dan menjadi referensi untuk user stories serta acceptance criteria.

## Mendapatkan dan Membuka Repository

Pastikan Git telah tersedia, kemudian jalankan perintah berikut di terminal:

```powershell
git clone https://github.com/ekiardiyansyah123-netizen/uts-kantinkita-24312064.git
cd uts-kantinkita-24312064
code .
```

Perintah `code .` membuka folder repository di Visual Studio Code jika perintah tersebut tersedia. Sebagai alternatif, buka Visual Studio Code, pilih **File → Open Folder**, lalu pilih folder `uts-kantinkita-24312064`.

## Panduan Membaca Dokumentasi

Untuk memahami proyek secara berurutan, mulai dari dokumen berikut:

1. [Visi produk](docs/visi-produk.md) untuk tujuan dan nilai yang ditawarkan.
2. [Profil pengguna](docs/pengguna.md) untuk peran dan kebutuhan pengguna.
3. [Ruang lingkup](docs/ruang-lingkup.md) untuk fitur In Scope dan Out of Scope.
4. [Kebutuhan fungsional](docs/kebutuhan-fungsional.md) dan [kebutuhan nonfungsional](docs/kebutuhan-nonfungsional.md) untuk persyaratan sistem.
5. [User stories](docs/user-stories.md) dan [acceptance criteria](docs/acceptance-criteria.md) untuk kebutuhan yang ditautkan ke GitHub Issues dan kriteria penerimaannya.

## Status Proyek

Repository saat ini berisi dokumentasi proyek dan backlog GitHub Issues. Aplikasi KantinKita belum diimplementasikan di repository ini. Karena itu, belum tersedia perintah untuk menjalankan website; jangan menganggap kebutuhan yang didokumentasikan sebagai fitur yang sudah dapat digunakan.

## Teknologi

Dokumentasi ditulis dalam Markdown dan dikelola menggunakan GitHub. Teknologi implementasi aplikasi maupun database belum dapat ditetapkan dari berkas yang tersedia.

## Catatan Keamanan

Repository ini bersifat publik. Jangan menyimpan password, token, API key, atau data pribadi yang tidak diperlukan di dalam repository.
