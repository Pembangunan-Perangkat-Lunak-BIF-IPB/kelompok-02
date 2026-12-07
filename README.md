# Jiwasku

Jiwasku adalah aplikasi web untuk menjalankan analisis **GWAS (Genome-Wide Association Study)** secara otomatis. Secara sederhana, aplikasi ini mencocokkan data DNA (genotipe) dengan data sifat atau ciri fisik (fenotipe) untuk menemukan variasi genetik (SNP) yang paling berkaitan dengan sifat tersebut.

Setelah data diunggah, sistem akan menjalankan penyaringan kualitas data, menghitung koreksi struktur populasi (PCA), melakukan uji statistik asosiasi menggunakan PLINK 2.0, lalu menyajikan hasilnya dalam bentuk grafik Manhattan Plot, QQ Plot, tabel SNP teratas, serta laporan PDF siap unduh.

---

## Alur Penggunaan Aplikasi

1. **Siapkan dua jenis data**: berkas data genetik (`.vcf`/`.vcf.gz` atau `.bed` + `.bim` + `.fam`) dan berkas tabel sifat/fenotipe (`.csv`).
2. **Unggah & atur parameter** di halaman `/pipeline`: pilih kolom sifat yang ingin dianalisis, lalu sesuaikan parameter penyaringan (MAF, Call Rate SNP, Call Rate Individu, dan jumlah PC) atau gunakan nilai bawaan.
3. **Pantau progres** di halaman `/status/:jobId`: setiap analisis mendapat kode unik `Result ID` (contoh: `GWAS-20261207-A1B2C3`). Anda bisa melihat status 5 tahapan proses dan catatan log secara langsung.
4. **Lihat & unduh hasil** di halaman `/result/:jobId`: tinjau Manhattan Plot, QQ Plot, daftar 10 SNP paling signifikan, serta unduh laporan PDF, ringkasan CSV, hasil mentah TSV, atau log proses.

---

## Format Data yang Didukung

### 1. Data Genotipe (pilih salah satu)
* **VCF**: satu berkas `.vcf` atau `.vcf.gz` (wajib memiliki header `#CHROM`).
* **PLINK Biner**: tiga berkas sekaligus dengan awalan nama yang sama, yaitu `.bed`, `.bim`, dan `.fam`.

### 2. Data Fenotipe (`.csv`)
Berkas tabel `.csv` yang berisi kolom identitas sampel dan satu atau lebih kolom nilai sifat (angka). Kolom identitas sampel akan dikenali otomatis jika bernama `Sample_ID`, `IID`, `Taxa`, `Sample`, `ID`, `Individual_ID`, `Accession`, atau `Accession_ID`.

Contoh isi `fenotipe.csv`:
```csv
Sample_ID,Tinggi_Tanaman,Bobot_Biji
SAMP01,112.4,24.8
SAMP02,98.1,19.3
SAMP03,120.5,27.1
```

Pastikan nama sampel di berkas `.csv` sama persis dengan ID sampel di berkas genotipe Anda.

---

## Prasyarat Sistem

Sebelum menjalankan aplikasi di komputer lokal, pastikan perangkat lunak berikut sudah terpasang:

* **Python** `3.13` atau `3.14`
* **Node.js** `>= 20` dan **npm**
* **PostgreSQL** `>= 14` (buat satu database kosong bernama `jiwasku`)
* **PLINK 2.0** (`plink2` tersedia di `PATH` sistem, atau simpan di `C:\plink2\plink2.exe` untuk Windows)

---

## Cara Menjalankan di Komputer Lokal

Anda perlu membuka **dua terminal**: satu untuk server Backend dan satu untuk server Frontend.

### Terminal 1 — Backend (`http://localhost:8000`)

```powershell
cd backend

# Buat dan aktifkan virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # Windows PowerShell
# source .venv/bin/activate         # Linux / macOS / WSL2

# Pasang library Python
pip install -r requirements.txt

# Salin konfigurasi environment dan sesuaikan DATABASE_URL & PLINK2_PATH
Copy-Item .env.example .env         # Windows PowerShell
# cp .env.example .env              # Linux / macOS / WSL2

# Jalankan migrasi tabel database PostgreSQL
alembic upgrade head

# Jalankan server API
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Terminal 2 — Frontend (`http://localhost:5173`)

```powershell
cd frontend

# Pasang dependensi JavaScript
npm ci

# Salin konfigurasi environment
Copy-Item .env.example .env         # Windows PowerShell
# cp .env.example .env              # Linux / macOS / WSL2

# Jalankan aplikasi web
npm run dev
```

Setelah kedua terminal berjalan tanpa error, buka peramban dan akses `http://localhost:5173`. Dokumentasi interaktif API backend juga tersedia di `http://localhost:8000/docs`.

---

## Struktur Proyek

```text
JiwaskuProject/
├── backend/         # REST API FastAPI, model database SQLAlchemy/Alembic, & service PLINK 2.0
├── frontend/        # Aplikasi web React, TypeScript, Vite, dan Tailwind CSS
├── sample_data/     # Direktori contoh dataset uji
├── tests/           # Direktori skrip pengujian
├── .vscode/         # Pengaturan editor VS Code
└── README.md        # Panduan utama proyek ini
```

Panduan teknis lebih rinci tersedia di [`backend/README.md`](backend/README.md) dan [`frontend/README.md`](frontend/README.md).

---

## Pemecahan Masalah Umum

* **Error `plink2` tidak ditemukan**: Pastikan PLINK 2.0 sudah terunduh dan path-nya ditulis dengan benar pada `PLINK2_PATH` di `backend/.env` (contoh di Windows: `PLINK2_PATH=C:\plink2\plink2.exe`).
* **Gagal terhubung ke PostgreSQL**: Pastikan layanan PostgreSQL aktif, database `jiwasku` sudah dibuat, dan username/password pada `DATABASE_URL` di `backend/.env` sudah sesuai, lalu jalankan `alembic upgrade head`.
* **Frontend tidak bisa menghubungi Backend**: Pastikan backend berjalan di port `8000` dan `frontend/.env` berisi `VITE_API_BASE_URL=http://localhost:8000`.
* **Uji asosiasi gagal karena sampel terlalu sedikit**: Jumlah sampel yang cocok antara genotipe dan CSV minimal 4 sampel, dan jumlah `PC` harus lebih kecil dari jumlah sampel (`PC <= jumlah_sampel - 3`; sistem otomatis menyesuaikan bila berlebih).
