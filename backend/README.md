# Jiwasku Backend (FastAPI & PLINK 2.0)

Backend REST API untuk menjalankan pipeline GWAS pada platform Jiwasku menggunakan **FastAPI**, **SQLAlchemy + Alembic (PostgreSQL)**, dan **PLINK 2.0**.

---

## 1. Prasyarat

| Komponen | Versi / Catatan | Fungsi |
| :--- | :--- | :--- |
| **Python** | `3.13` atau `3.14` (teruji pada `3.14.0`) | Menjalankan FastAPI dan service pemrosesan |
| **PostgreSQL** | `>= 14` | Database utama untuk status job dan hasil GWAS |
| **PLINK 2.0** | Binary `plink2` / `plink2.exe` | Eksekusi QC, LD pruning, PCA, dan regresi `--glm` |

---

## 2. Konfigurasi Environment (`.env`)

Salin berkas `.env.example` menjadi `backend/.env`:

```env
DATABASE_URL=postgresql+psycopg://jiwasku:jiwasku@localhost:5432/jiwasku
UPLOAD_DIR=storage/uploads
RESULT_DIR=storage/results
MAX_UPLOAD_MB=700
PLINK2_PATH=C:\plink2\plink2.exe
```

* `DATABASE_URL`: String koneksi PostgreSQL untuk SQLAlchemy (`app/database.py`) dan Alembic (`alembic/env.py`).
* `PLINK2_PATH`: Lokasi executable PLINK 2.0. Jika tidak diisi, sistem mencari `plink2` dari `PATH`.
* `UPLOAD_DIR`, `RESULT_DIR`, `MAX_UPLOAD_MB`: Pengaturan direktori kerja per `result_id` di `storage/uploads/<result_id>/` dan batas unggahan.

Server FastAPI pada `app/main.py` mengizinkan CORS dari `http://localhost:5173` dan `http://127.0.0.1:5173`.

---

## 3. Instalasi & Menjalankan Server

Jalankan seluruh perintah dari direktori `backend/`:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # Windows PowerShell
# source .venv/bin/activate         # Linux / macOS / WSL2

pip install --upgrade pip
pip install -r requirements.txt

Copy-Item .env.example .env         # Windows PowerShell
# cp .env.example .env              # Linux / macOS / WSL2

# Jalankan migrasi database PostgreSQL (wajib sebelum menjalankan server)
alembic upgrade head

# Jalankan server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Dokumentasi API dapat diakses di `http://localhost:8000/docs` (Swagger) atau `http://localhost:8000/redoc`.

---

## 4. Ringkasan Endpoint API (`/api/v1`)

| Method | Path | Fungsi |
| :--- | :--- | :--- |
| `POST` | `/api/v1/upload` | Mengunggah berkas genotipe (`.vcf`/`.vcf.gz` atau triplet `.bed`/`.bim`/`.fam`) + fenotipe `.csv`, lalu memulai pipeline di background. |
| `GET` | `/api/v1/jobs/{result_id}/status` | Mengambil progres keseluruhan, status 5 tahapan, parameter, dan pesan error (jika gagal). |
| `GET` | `/api/v1/jobs/{result_id}/log` | Mengambil isi log eksekusi (`pipeline.log`) dalam format teks. |
| `GET` | `/api/v1/jobs/{result_id}/results` | Mengambil ringkasan Top SNP, ambang batas dinamis (`m_eff`, `sig_threshold`, `suggestive_threshold`), dan tautan unduhan. |
| `GET` | `/api/v1/jobs/{result_id}/download/{file_type}` | Mengunduh berkas hasil: `summary_csv`, `raw_tsv`, `manhattan_png`, `qq_png`, `report_pdf`, atau `pipeline_log`. |

---

## 5. Struktur Direktori Backend

```text
backend/
├── alembic/                 # Skrip migrasi database PostgreSQL
│   └── versions/
├── app/
│   ├── main.py              # Entrypoint FastAPI & konfigurasi CORS
│   ├── database.py          # Koneksi engine SQLAlchemy & SessionLocal
│   ├── models/              # Model ORM (Analysis, AnalysisStage, Accession, SNPGenotype, dll.)
│   ├── routers/             # Router endpoint REST (/api/v1/...)
│   ├── schemas/             # Skema validasi Pydantic
│   └── services/            # Pipeline service (upload, matching, qc, pca, association, rendering, db_store, logger)
├── storage/                 # Direktori kerja sementara per result_id (diabaikan git)
├── .env.example             # Template konfigurasi environment
├── alembic.ini              # Konfigurasi Alembic
├── requirements.txt         # Daftar package Python
└── README.md                # Dokumentasi backend
```
