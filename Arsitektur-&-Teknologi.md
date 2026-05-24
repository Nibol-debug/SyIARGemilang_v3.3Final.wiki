# 🛠️ Arsitektur & Tech Stack Sistem

Aplikasi ini menggunakan pendekatan **Decoupled Architecture** (memisahkan Backend API dan Frontend UI) untuk memastikan performa tinggi, kemudahan maintenance, dan skalabilitas.

### 🧠 Backend (API Server)
* **Framework:** NestJS (TypeScript) dengan arsitektur modular (*Controller-Service-Repository pattern*).
* **ORM:** Prisma ORM sebagai lapisan abstraksi query ke database.
* **Database:** MySQL 8 (`syiar_gemilang`) untuk penyimpanan data relasional.
* **Keamanan Endpoint:** * `@nestjs/throttler` (Rate Limiter): Global (10 req/60s), Login (5 req/60s).
  * CORS protection, Security Headers.

### 🎨 Frontend (Client UI)
* **Framework:** Next.js 16 (React 19) menggunakan **App Router** untuk performa routing yang optimal.
* **Styling:** Tailwind CSS untuk antarmuka yang responsif (Mobile & Desktop).
* **Maps & Geolocation:** Leaflet JS + LocationIQ API untuk validasi radius koordinat presensi pegawai/instruktur.
* **Render Optimization:** Custom hooks dan komponen `AnimatedCounter` berbasis *Ref* untuk meminimalisir re-render pada data dashboard statistik.