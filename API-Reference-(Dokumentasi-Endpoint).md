# 🗺️ Dokumentasi Endpoint API (REST API Reference)

Seluruh request API wajib menyertakan header `Accept: application/json`. Untuk endpoint terproteksi, sertakan token JWT pada header authorization: `Authorization: Bearer <JWT_TOKEN>`.

### 🔐 Modul Autentikasi (`/api/v1/auth`)

| Method | Endpoint | Akses | Deskripsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/login` | Publik | Autentikasi user. Mengembalikan JWT token dan data role. (Rate limit: 5 req/60s) |
| `GET` | `/auth/profile` | Terproteksi | Mengambil data profil user yang sedang login berbasis payload JWT. |

### 📝 Modul CBT / Ujian (`/api/v1/cbt`)

| Method | Endpoint | Akses | Deskripsi |
| :--- | :--- | :--- | :--- |
| `GET` | `/cbt/exams` | Siswa, Instruktur | Mengambil daftar ujian yang tersedia berdasarkan kelas/jurusan. |
| `POST` | `/cbt/exams/start` | Siswa | Memulai sesi ujian, mengunci status token, dan mengaktifkan monitoring anti-cheat. |
| `POST` | `/cbt/exams/violation`| Siswa | Mencatat log pelanggaran (pindah tab/keluar fullscreen) ke database secara real-time. |
| `POST` | `/cbt/exams/submit` | Siswa | Melakukan finalisasi pengerjaan soal ujian (atau dipaksa oleh sistem jika melanggar). |

### 👥 Modul Siswa & Akademik (`/api/v1/students`)

| Method | Endpoint | Akses | Deskripsi |
| :--- | :--- | :--- | :--- |
| `GET` | `/students` | Admin, Kapsek | Mengambil semua data induk siswa (Mendukung query filter & pagination). |
| `POST` | `/students/import` | Admin | Bulk-insert data siswa berskala besar menggunakan parsing file Excel. |
| `PUT` | `/students/promote`| Admin | Melakukan mutasi kenaikan tingkat/kelas massal (*Bulk Promote*). |

---

### 🛡️ Format Response Global (Standard JSON)

Sistem menggunakan format response yang seragam untuk mempermudah integrasi dengan Next.js:

#### Response Sukses (200/201):
```json
{
  "success": true,
  "message": "Data berhasil diambil",
  "data": { ... }
}