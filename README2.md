# Proyek Kunjungan Wisata Bali

Pipeline data end-to-end untuk dataset kunjungan wisata Bali: mulai dari data mentah (beserta provenance), pembersihan, transformasi, pembentukan dataset final berversi, penyimpanan ke basis data relasional (SQLite), hingga representasi NoSQL (JSON).

## Identitas

| | |
|---|---|
| **Nama** | Kadek Satya Giri Sardhula |
| **NIM** | 2501010088 |
| **Mata Kuliah** | _[isi nama mata kuliah]_ |

## Tujuan

- Mendokumentasikan asal-usul data mentah (*provenance*) agar dapat ditelusuri.
- Membersihkan data transaksi wisata dan mencatat setiap perubahan pada *cleaning log*.
- Mentransformasi data (pemetaan kategori, penskalaan, perubahan bentuk *wide* dan *long*).
- Menghasilkan dataset final berversi beserta kamus data dan metadata.
- Memuat dataset ke SQLite, menguji *constraint*, dan menjalankan query analitik.
- Merepresentasikan data destinasi dan ulasan dalam format NoSQL (JSON).

## Alur Pipeline

```
data/raw  →  08_cleaning  →  data/interim  →  09_transformasi  →  data/processed
                                                                        │
              data/final  ←  10_dataset_final  ←────────────────────────┘
                  │
                  ├──→ 11_sqlite   (kunjungan_wisata.db + src/*.sql)
                  └──→ 12_nosql_json
```

| Notebook | Fungsi |
|---|---|
| `08_cleaning` | Membersihkan data mentah transaksi, menghasilkan `transaksi_bersih.csv` dan `cleaning_log.csv` |
| `09_transformasi` | Transformasi dan pemetaan data, menghasilkan `transaksi_transformed` (CSV/Parquet) serta tabel *wide* dan *long* |
| `10_dataset_final` | Menyusun dataset final berversi (`v1.0.0`, `v1.0.1`) dengan kamus data dan metadata |
| `11_sqlite` | Membangun basis data SQLite, memuat data, uji *constraint*, dan query analitik |
| `12_nosql_json` | Representasi data destinasi dan ulasan dalam format JSON (NoSQL) |

## Struktur Proyek

```
proyek_kunjungan_wisata_bali/
├── data/
│   ├── raw/          # Data mentah, READ-ONLY
│   │   ├── transaksi_wisata_raw_2026-12-11.csv (+ .provenance.json)
│   │   ├── destinasi.json, destinasi_contoh.xml (+ .provenance.json)
│   │   └── event_budaya_latihan.csv
│   ├── interim/      # Hasil pembersihan
│   │   ├── transaksi_bersih.csv
│   │   └── destinasi_kerja.json, destinasi_ref.json, ulasan_ref.json
│   ├── processed/    # Hasil transformasi
│   │   ├── transaksi_transformed.csv / .parquet
│   │   └── kunjungan_destinasi_wide.csv, kunjungan_destinasi_long.csv
│   └── final/        # Dataset final berversi dan basis data
│       ├── dataset_kunjungan_wisata_v1.0.0.csv, v1.0.1.csv
│       └── kunjungan_wisata.db
├── docs/             # Dokumentasi dan artefak pendukung
│   ├── cleaning_log.csv, data_dictionary.csv, metadata.json
│   ├── CHANGELOG.md, catatan_transformasi.json, mapping_kategori.json
│   ├── scaler_params.json, peta_nama_kolom.json
│   ├── hasil_uji_constraint.csv, ringkasan_rating_destinasi.csv
│   └── ringkasan_hibrida.csv, erd_contoh.png
├── src/              # Skrip SQL
│   ├── 01_skema.sql
│   ├── 02_muat_data.sql
│   ├── 03_uji_constraint.sql
│   └── 04_query_analitik.sql
├── notebooks/        # 08_cleaning → 09_transformasi → 10_dataset_final
│                     #   → 11_sqlite → 12_nosql_json
├── reports/
│   └── figures/
│       └── tren_pengunjung_ma7.png
├── logs/
│   └── pipeline_2026-12-11.log
└── README.md
```

## Dataset Final

| Versi | Berkas | Keterangan |
|---|---|---|
| v1.0.0 | `dataset_kunjungan_wisata_v1.0.0.csv` | Rilis pertama |
| v1.0.1 | `dataset_kunjungan_wisata_v1.0.1.csv` | Revisi, lihat `docs/CHANGELOG.md` |

Kamus data tersedia di `docs/data_dictionary.csv` dan metadata di `docs/metadata.json`.

## Visualisasi

Hasil visualisasi disimpan di `reports/figures/`.

![Tren pengunjung (rata-rata bergerak 7 periode)](reports/figures/tren_pengunjung_ma7.png)

## Basis Data (SQLite)

Basis data `data/final/kunjungan_wisata.db` dibangun dengan urutan skrip berikut:

1. `01_skema.sql` : definisi tabel dan *constraint*
2. `02_muat_data.sql` : memuat data dari dataset final
3. `03_uji_constraint.sql` : menguji *constraint* (hasil di `docs/hasil_uji_constraint.csv`)
4. `04_query_analitik.sql` : query analitik

Contoh diagram ERD tersedia di `docs/erd_contoh.png`.

## Teknologi

- Python 3 dan Jupyter Notebook
- Pandas (pengolahan data), Parquet (penyimpanan kolumnar)
- SQLite dan SQL
- JSON dan XML (data semi-terstruktur)

_Sesuaikan daftar library dengan `import` pada notebook._

## Cara Menjalankan

1. Clone repositori:
   ```bash
   git clone https://github.com/<username>/<nama-repo>.git
   cd proyek_kunjungan_wisata_bali
   ```
2. Pasang dependensi (sesuaikan):
   ```bash
   pip install pandas pyarrow jupyter
   ```
3. Jalankan notebook secara berurutan dari folder `notebooks/`: `08_cleaning` → `09_transformasi` → `10_dataset_final` → `11_sqlite` → `12_nosql_json`.
4. Hasil tiap tahap tersimpan di `data/interim/`, `data/processed/`, dan `data/final/`. Log eksekusi ada di `logs/`.

> Folder `data/raw/` bersifat *read-only*: data mentah tidak boleh diubah.

## Catatan

Proyek ini dibuat sebagai tugas perkuliahan. Seluruh perubahan versi dataset dicatat di `docs/CHANGELOG.md`.
