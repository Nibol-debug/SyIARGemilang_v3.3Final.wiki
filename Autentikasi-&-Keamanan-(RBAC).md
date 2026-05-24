# 🔐 Sistem Autentikasi & RBAC

Syiar Gemilang menerapkan keamanan berlapis menggunakan kombinasi **JSON Web Token (JWT)** dan **Role-Based Access Control (RBAC)** yang ketat.

### 🛡️ Mekanisme Sesi:
1. **Stateless Session:** Autentikasi menggunakan JWT Bearer Token yang disimpan aman di sisi client.
2. **Passport Guard:** Setiap request ke endpoint terproteksi wajib melewati `JwtAuthGuard` dan `RolesGuard`.

### 👥 Matrix Hak Akses Pengguna:
Sistem memisahkan fungsionalitas secara tegas untuk 8 peran (*Roles*) utama:
* **Admin Utama:** Hak akses penuh (*Full Access*) ke master data, pengaturan sistem, user management, dan audit log.
* **Kepala Sekolah / Manajemen:** Akses baca (*Read-Only*) untuk semua laporan grafik, performa HRM, dan keuangan.
* **Instruktur / Guru:** Mengelola mapel, jadwal, input absensi harian, jurnal kelas, bank soal CBT, dan input nilai.
* **Wali Kelas:** Memiliki akses instruktur ditambah otorisasi finalisasi nilai kelompok kelas binaannya dan cetak rapor.
* **Bendahara:** Mengelola invoice tagihan, mencatat pembayaran (tunai/transfer), dan membuat laporan keuangan.
* **Staf Sarpras:** Mengelola inventaris barang sekolah, generate QR-Code aset, dan validasi peminjaman logistik.
* **Siswa:** Mengakses jadwal, melihat riwayat presensi, mengerjakan ujian CBT, dan melihat nilai/rapor.
* **Orang Tua / Wali:** Memantau presensi anak, riwayat nilai, dan status tagihan keuangan sekolah.