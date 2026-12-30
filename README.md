[readme-jiwoo-ai.md](https://github.com/user-attachments/files/37013938/readme-jiwoo-ai.md)
<div align="center">

# 🧠 Jiwoo AI

**Teman Curhat & Konseling Virtual Berbasis AI dengan Pendekatan CBT**

[![React](https://img.shields.io/badge/React-19.x-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/) [![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/) [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) [![Supabase](https://img.shields.io/badge/Supabase-Auth-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/) [![Gemini AI](https://img.shields.io/badge/Google_Gemini-AI-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/) [![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

*Ruang aman, empatik, dan responsif untuk bercerita kapan saja tanpa rasa sungkan.*

</div>

---

## ✨ Tentang Proyek

**Jiwoo AI** adalah aplikasi web *single-page* (SPA) yang dirancang sebagai layanan teman curhat dan konseling awal virtual berbasis kecerdasan buatan (*Artificial Intelligence*) dengan pendekatan *Cognitive Behavioral Therapy* (CBT). Proyek ini dikembangkan sebagai solusi aksesibilitas awal bagi mahasiswa maupun masyarakat umum yang membutuhkan ruang bercerita sebelum berkonsultasi ke tenaga profesional.

> **Disclaimer:** *Jiwoo AI adalah alat bantu refleksi dan dukungan awal berbasis AI, **bukan pengganti psikolog klinis, psikiater, atau layanan medis profesional**.*

---

## 🚀 Fitur Utama

* **💬 Percakapan AI Empatik:** Didukung oleh Google Generative AI SDK untuk memberikan respons yang terstruktur dan relevan.
* **🔊 Dukungan Suara (Text-to-Speech):** Integrasi `msedge-tts` agar respons percakapan terasa lebih hidup dan interaktif.
* **🎭 Animasi Interaktif:** Menggunakan `@rive-app/react-canvas` untuk menghadirkan pengalaman visual yang lebih hangat.
* **🔐 Autentikasi Pengguna:** Terintegrasi dengan **Supabase Auth** (dukungan login email & Google).
* **📱 Responsif Desktop & Mobile:** Antarmuka modern dan adaptif dibangun dengan **Tailwind CSS v4** dan ikon dari **Lucide React**.

---

## 🛠️ Tech Stack

| Kategori | Teknologi |
| :--- | :--- |
| **Frontend** | React 19, React DOM, React Router DOM v7 |
| **Build Tool** | Vite 8 (`@vitejs/plugin-react`) |
| **Styling** | Tailwind CSS v4 (`@tailwindcss/vite`), Lucide React |
| **AI & Interaksi** | Google Generative AI SDK (`@google/generative-ai`), `msedge-tts`, Rive Canvas |
| **Backend & Auth** | Supabase (`@supabase/supabase-js`) |
| **Code Quality** | ESLint 10 (React Hooks & React Refresh plugins) |
| **Deployment** | Vercel (mendukung *serverless function* pada folder `api/`) |

---

## 📂 Struktur Direktori

```text
jiwoo/
├── api/                 # Serverless API endpoints (Vercel)
├── public/              # Aset statis publik
├── src/                 # Source code utama React (komponen, halaman, utilitas)
├── .env                 # Variabel lingkungan rahasia (tidak di-commit ke Git)
├── .gitignore           # Daftar file/folder yang diabaikan Git
├── eslint.config.js     # Konfigurasi linter ESLint
├── index.html           # Titik masuk (entry point) HTML utama
├── package.json         # Metadata, skrip, dan daftar dependensi
├── package-lock.json    # Pengunci versi eksak dependensi
└── vite.config.js       # Konfigurasi Vite & plugin
```

---

## ⚙️ Instalasi & Menjalankan di Lokal

Pastikan Anda sudah memasang **Node.js** (disarankan versi LTS terbaru) dan **npm**.

1. **Clone repositori**

   ```bash
   git clone <url-repositori-anda>
   cd jiwoo
   ```

2. **Install semua dependensi**

   ```bash
   npm install
   ```

3. **Konfigurasi Environment Variables** Buat file `.env` di *root* folder proyek, lalu isi variabel yang dibutuhkan sesuai konfigurasi Supabase dan Google Gemini Anda (jangan pernah meng-upload file `.env` ke GitHub):

   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   VITE_GEMINI_API_KEY=your_gemini_api_key
   ```

   *(Sesuaikan nama variabel dengan yang dipanggil di kode `src/` atau `api/` Anda.)*

4. **Jalankan server pengembangan**

   ```bash
   npm run dev
   ```

   Buka URL lokal yang muncul di terminal (biasanya `http://localhost:5173`).

---

## 📜 Skrip yang Tersedia

| Perintah | Deskripsi |
| :--- | :--- |
| `npm run dev` | Menjalankan *development server* dengan Vite |
| `npm run build` | Mem-build aplikasi untuk produksi ke folder `dist/` |
| `npm run preview` | Menjalankan pratinjau hasil *build* produksi secara lokal |
| `npm run lint` | Memeriksa kualitas dan konsistensi kode dengan ESLint |

---

## 👥 Tim Pengembang

**Program Studi Teknik Informatika**\
**Fakultas Sains dan Teknologi — Universitas Darussalam Gontor**

* **Muhammad Shahan Syah Naufal Abdullah** — `452024611028`
* **Muhammad Ibnu Nafis** — `452024611057`
* **Ramah Hidayah** — `452024611012`

---

<div align="center"> Dibuat dengan ❤️ oleh Tim Jiwoo AI — 2026 </div>
