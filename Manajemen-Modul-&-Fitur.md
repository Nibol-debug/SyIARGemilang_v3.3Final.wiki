# ⚙️ Spesifikasi Modul Inti Aplikasi

### 1. Computer Based Test (CBT) Engine
* **Anti-Cheat:** Integrasi Web API untuk mendeteksi *Tab Switching* (pindah tab), mendeteksi pemaksaan keluar dari mode *Fullscreen*, serta menonaktifkan fungsi klik kanan dan *Copy-Paste*.
* **Sanksi Otomatis:** Sistem memberikan peringatan bertingkat. Jika batas pelanggaran (misal: 3x pindah tab) terlampaui, sistem otomatis melakukan *Force Submit* pada lembar ujian siswa.
* **Real-time Monitoring:** Sinkronisasi status pengerjaan, sisa waktu, dan log pelanggaran langsung ke dashboard pengawas ujian.

### 2. Manajemen Akademik & Penilaian
* **Jurnal Mengajar Digital:** Instruktur wajib mengisi progres materi, kendala kelas, dan tindak lanjut pasca-sesi sebagai akreditasi internal.
* **Kalkulasi Rapor Otomatis:** Menggabungkan bobot nilai Harian, Tugas, UTS, dan UAS menjadi nilai akhir secara otomatis berbasis skema Kurikulum Merdeka, lalu diexport menjadi file PDF siap cetak.

### 3. Logistik & Sarpras (QR-Code)
* **Automated QR Generator:** Setiap aset baru yang diinput ke database otomatis menghasilkan kode QR unik.
* **Mobile Stock Opname:** Staf Sarpras dapat memperbarui kondisi fisik barang (baik/rusak) secara berkala cukup dengan melakukan scan QR via kamera perangkat.