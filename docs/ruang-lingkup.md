# Ruang Lingkup Proyek KantinKita

## 1. Fitur dalam Lingkup (In Scope)

Fitur berikut termasuk dalam ruang lingkup pengembangan KantinKita:

1. **Pengelolaan Menu**
   - Pengguna dapat melihat daftar menu dan harga.
   - Pengguna dapat mencari menu berdasarkan nama.
   - Pemilik stan dapat menambah dan memperbarui menu.

2. **Pemesanan dan Preorder**
   - Mahasiswa dapat memilih menu dan jumlah pesanan.
   - Mahasiswa dapat membuat preorder.
   - Mahasiswa dapat menentukan waktu pengambilan pesanan.
   - Mahasiswa dapat melihat status pesanan.

3. **Transaksi dan Pembayaran**
   - Kasir dapat mencatat transaksi.
   - Sistem menghitung total transaksi secara otomatis.
   - Kasir dapat mencatat metode pembayaran.
   - Sistem menyediakan bukti transaksi.

4. **Pengelolaan Stok**
   - Pemilik stan dapat memperbarui stok menu.
   - Menu dengan stok habis tidak dapat dipesan.

5. **Laporan Penjualan**
   - Pengelola dapat melihat laporan penjualan harian.
   - Pengelola dapat menyaring laporan berdasarkan tanggal.

## 2. Fitur di Luar Lingkup (Out of Scope)

Fitur berikut tidak termasuk dalam ruang lingkup pengembangan awal KantinKita:

1. **Pembayaran melalui payment gateway**
   - Sistem tidak mengintegrasikan pembayaran otomatis melalui layanan pihak ketiga.
   - Pencatatan metode pembayaran dilakukan oleh kasir.
   - **Alasan tidak dikembangkan pada tahap awal:** Integrasi payment gateway memerlukan kerja sama dan konfigurasi layanan eksternal serta penanganan keamanan pembayaran. Tahap awal difokuskan pada pencatatan transaksi dan metode pembayaran oleh kasir.

2. **Layanan pengantaran makanan**
   - Sistem tidak menyediakan layanan kurir atau pelacakan pengantaran.
   - Pesanan dilakukan untuk transaksi dan pengambilan di kantin.
   - **Alasan tidak dikembangkan pada tahap awal:** Pengantaran membutuhkan pengelolaan kurir, proses distribusi, dan pelacakan yang berada di luar alur pemesanan serta pengambilan langsung di kantin. Fokus awal adalah memastikan proses pemesanan dan pengambilan di lokasi berjalan sesuai kebutuhan.

## 3. Batasan Proyek

- KantinKita berfokus pada kegiatan pemesanan dan pengelolaan kantin kampus.
- Pengembangan awal berfokus pada fitur utama yang mendukung mahasiswa, kasir, pemilik stan, dan pengelola.
- Fitur tambahan di luar kebutuhan utama dapat dipertimbangkan pada pengembangan berikutnya.
