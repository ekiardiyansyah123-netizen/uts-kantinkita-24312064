# Kebutuhan Nonfungsional KantinKita

Dokumen ini menetapkan ukuran kualitas dan batasan teknis yang harus dipenuhi KantinKita. Pengukuran dilakukan pada lingkungan pengujian yang stabil dan menggunakan data uji, bukan data pribadi.

| ID | Kebutuhan | Kriteria pengukuran dan penerimaan |
|---|---|---|
| KNF-01 | Waktu respons halaman utama | Pada lingkungan staging dengan dataset uji, lakukan pengujian 100 permintaan halaman utama dari 20 pengguna virtual secara bersamaan. Persentil ke-95 waktu respons harus maksimal 3 detik. |
| KNF-02 | Kapasitas pengguna bersamaan | Sistem harus melayani sedikitnya 20 pengguna virtual secara bersamaan selama 10 menit. Minimal 99% permintaan valid harus berhasil tanpa kegagalan server. |
| KNF-03 | Perlindungan kata sandi | Kata sandi tidak boleh disimpan sebagai teks biasa. Pemeriksaan penyimpanan harus menunjukkan nilai hash kata sandi menggunakan algoritma hashing kata sandi yang sesuai, seperti Argon2id atau bcrypt. |
| KNF-04 | Validasi data sebelum penyimpanan | Data masukan harus diperiksa berdasarkan tipe, format, nilai wajib, dan batasan yang berlaku sebelum disimpan. Pengujian masukan tidak valid harus menghasilkan penolakan yang jelas dan tidak mengubah data tersimpan. |

Pengujian KNF-01 dan KNF-02 dilakukan di lingkungan staging dengan konfigurasi dan dataset yang dicatat agar hasilnya dapat diulang. Kebutuhan ini menjadi target penerimaan saat aplikasi diimplementasikan; repository saat ini masih berfokus pada dokumentasi.
