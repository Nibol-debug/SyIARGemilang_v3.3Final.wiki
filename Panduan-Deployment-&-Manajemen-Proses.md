# 🌐 Panduan Orkestrasi & Deployment Server

Halaman ini menjelaskan instruksi teknis untuk menjalankan **Syiar Gemilang** di lingkungan produksi menggunakan server Linux (Ubuntu/AlmaLinux) dengan bantuan **PM2 Process Manager**.

### 🏗️ Alur Topology Produksi
```text
  [ Client Browser ]
          │ (Port 80/443)
          ▼
   [ Nginx Reverse Proxy ]
          ├──► /api/* ──────► [ NestJS Backend API ] (Port 3001)
          └──► /* ──────► [ Next.js Frontend ]    (Port 3002)