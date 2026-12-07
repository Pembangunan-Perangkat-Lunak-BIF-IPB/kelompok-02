# Jiwasku Frontend (React + TypeScript + Vite)

Antarmuka web untuk platform GWAS **Jiwasku**, dibangun menggunakan **React 19**, **TypeScript**, **Vite**, dan **Tailwind CSS v4**.

---

## 1. Prasyarat

* **Node.js** `>= 20` (teruji pada `v24.16.0`)
* **npm** (`11.13.0` atau setara, menggunakan `package-lock.json`)

---

## 2. Konfigurasi Environment (`.env`)

Salin berkas `.env.example` menjadi `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Jika `VITE_API_BASE_URL` tidak diatur, `src/api/client.ts` otomatis menggunakan fallback `http://localhost:8000`.

---

## 3. Halaman & Rute Aplikasi

* `/` — Halaman utama (pengenalan singkat alur kerja dan pencarian riwayat `Result ID`).
* `/pipeline` — Halaman unggah data genotipe (`.vcf`/`.vcf.gz` atau `.bed`/`.bim`/`.fam`), data fenotipe (`.csv`), pemilihan kolom target, dan pengaturan parameter QC/PCA.
* `/status/:jobId` — Pemantauan progres 5 tahap secara berkala dan log backend.
* `/result/:jobId` — Tampilan hasil Manhattan Plot, QQ Plot, tabel Top 10 SNP, dan tombol unduh laporan PDF/CSV/TSV/Log.

---

## 4. Instalasi & Perintah

Jalankan perintah berikut dari direktori `frontend/`:

```powershell
cd frontend
npm ci
Copy-Item .env.example .env         # Windows PowerShell
# cp .env.example .env              # Linux / macOS / WSL2
npm run dev
```

Daftar skrip `npm` yang tersedia:
* `npm run dev` — Menjalankan server pengembangan Vite di `http://localhost:5173`.
* `npm run build` — Menjalankan pengecekan tipe TypeScript (`tsc -b`) dan mem-build bundle produksi ke `frontend/dist/`.
* `npm run lint` — Menjalankan pengecekan kode dengan ESLint (`eslint .`).
* `npm run preview` — Menjalankan preview lokal dari hasil build `dist/`.
