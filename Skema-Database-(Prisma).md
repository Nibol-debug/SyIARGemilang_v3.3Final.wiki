# 📊 Skema Basis Data

Sistem didukung oleh **45+ Model/Tabel** database relasional di MySQL yang dikelola via Prisma ORM.

### 🗃️ Entitas Utama Relasi:
* **User & Peran:** `User`, `Role`, `Permission`, `UserPermission` (Mendukung fleksibilitas penambahan hak akses dinamis).
* **Akademik & Kelas:** `Major` (Jurusan), `Batch` (Angkatan), `Class`, `Subject` (Mapel), `Schedule` (Jadwal).
* **Kesiswaan:** `Student` (Siswa), `Parent` (Orang Tua), `Attendance` (Presensi Siswa).
* **CBT:** `Exam` (Ujian), `Question` (Bank Soal), `StudentExam` (Hasil Ujian), `ExamViolation` (Log Pelanggaran).
* **HRM:** `Employee` (Pegawai), `Payroll` (Gaji), `Leave` (Pengajuan Cuti), `PerformanceEvaluation` (PKG).
* **Sarpras:** `Asset` (Inventaris), `AssetLoan` (Peminjaman).

> 📌 **Catatan Sinkronisasi:** Struktur tabel selalu disinkronkan menggunakan perintah `npx prisma db push` untuk menjaga integritas skema tanpa merusak data pengembangan yang ada.