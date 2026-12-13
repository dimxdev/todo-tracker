[English](README.md) | **Bahasa Indonesia**

# Todo Tracker

Todo Tracker adalah aplikasi todo full-stack yang terdiri dari REST API dan frontend web yang memakainya. Pengguna dapat melihat daftar, menambah, menandai selesai, dan menghapus todo, dan setiap todo memiliki judul serta deskripsi opsional.

Aplikasi ini dibuat sebagai take-home test untuk posisi Software Engineer Intern di FOOM Lab Global. Tujuannya menunjukkan backend berlapis yang rapi dan frontend ber-tipe, dengan langkah pemasangan sesingkat mungkin agar penilai dapat menjalankannya dengan cepat.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/todo-tracker-1.webp" width="100%" alt="Todo Tracker" />
</p>
<p align="center">
  <img src="docs/screenshots/todo-tracker-2.webp" width="49%" alt="Todo Tracker" />
  <img src="docs/screenshots/todo-tracker-3.webp" width="49%" alt="Todo Tracker" />
</p>

## Fitur

- REST API untuk melihat daftar, membuat, mengubah, dan menghapus todo.
- Frontend untuk menambah todo (judul dan deskripsi opsional), menandainya selesai, dan menghapusnya.
- Tombol tema terang dan gelap, yang tersimpan di peramban.
- Tampilan status memuat, kosong, dan galat di antarmuka.
- Validasi input di API, dengan respons 400 dan 404 serta isi galat berformat JSON.
- Skema basis data dikelola dengan migrasi Sequelize.

## Teknologi

**Backend:** Node.js (ES modules), Express 5, Sequelize dengan SQLite, `cors`.

**Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4.

## Arsitektur

Backend disusun per fitur dan berlapis: **routes** memetakan URL ke controller, **controller** menangani urusan HTTP (validasi input, kode status, respons), **service** berisi logika bisnis dan akses data tanpa menyentuh `req` atau `res`, dan **model** mendefinisikan tabel lewat Sequelize. Semua galat melewati satu middleware terpusat. Frontend berkomunikasi dengan API melalui satu klien di `src/lib/api.ts`.

Keputusan desain:

- SQLite, agar penilai tidak perlu memasang server basis data. Karena Sequelize menjadi abstraksinya, pindah ke Postgres atau MySQL hanya perlu mengubah konfigurasi.
- Satu folder per fitur (`modules/todo/`), bukan folder global `models/`, `controllers/`, dan `routes/`.
- Lapisan service yang terpisah, sehingga logika bisnis dapat dipakai ulang dan diuji tanpa Express.
- Penanganan galat terpusat. Express 5 meneruskan galat dari handler async, sehingga controller tidak perlu `try/catch` berulang.

## REST API

Base URL: `http://localhost:4000`

| Method | Endpoint | Keterangan | Body |
|---|---|---|---|
| GET | `/todos` | Daftar semua todo (terbaru lebih dulu) | tidak ada |
| POST | `/todos` | Membuat todo | `{ "title", "description?", "completed?" }` |
| PUT | `/todos/:id` | Mengubah todo | `{ "title?", "description?", "completed?" }` |
| DELETE | `/todos/:id` | Menghapus todo | tidak ada |

Sebuah todo memiliki `id` (auto-increment), `title` (string, wajib), `description` (string, opsional), dan `completed` (boolean, bawaan `false`). `title` tidak boleh kosong.

```bash
curl -X POST http://localhost:4000/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Belajar Express"}'
```

## Struktur proyek

```
.
├── backend/
│   ├── config/config.cjs     # konfigurasi koneksi basis data
│   └── src/
│       ├── db/               # instance Sequelize
│       ├── modules/todo/     # model, service, controller, routes
│       ├── middleware/       # penanganan galat terpusat
│       ├── migrations/       # migrasi Sequelize
│       └── server.js         # titik masuk
└── frontend/
    └── src/
        ├── app/              # halaman dan layout (App Router)
        ├── features/         # komponen todo dan tombol tema
        ├── lib/api.ts        # klien HTTP ke backend
        └── types/todo.ts     # tipe TypeScript
```

## Memulai

Prasyarat: Node.js. Jalankan backend dan frontend di dua terminal terpisah.

Variabel lingkungan: backend memakai `PORT` (bawaan 4000) dan `CORS_ORIGIN` (bawaan `http://localhost:3000`). Frontend memakai `NEXT_PUBLIC_API_BASE_URL`. Kedua folder menyertakan `.env.example`.

**1. Backend**

```bash
cd backend
npm install
cp .env.example .env
npx sequelize-cli db:migrate   # membuat tabel di database.sqlite
npm run dev                    # http://localhost:4000
```

**2. Frontend**

```bash
cd frontend
npm install
cp .env.example .env           # mengatur base URL API
npm run dev                    # http://localhost:3000
```

Buka http://localhost:3000 di peramban.

## Kemungkinan pengembangan

Validasi input yang lebih kuat, paginasi dan filter pada `GET /todos`, pengujian otomatis, pembaruan UI optimistis, autentikasi pengguna, dan deployment.

## Konteks

Take-home test untuk posisi Software Engineer Intern di FOOM Lab Global.
