# Capstone Data Wrangling — Kasus 17: Air Minum dan Sanitasi (Kelompok 17 / Nexora)

Repositori tim **Nexora (Kelompok 17)** untuk **Capstone Data Wrangling: Indikator SDG Indonesia dari Banyak Sumber** (Program Studi Sains Data ITERA, Data Science Workbench). Proyek ini membangun pipeline *end-to-end* yang dapat direproduksi dari data mentah (Bronze) hingga tabel Silver, panel Gold, basis data DuckDB, rekonsiliasi antarsumber, serta validasi otomatis untuk **Kasus 17: Air Minum, Sanitasi, dan Kebersihan (SDG 6.1.1 dan 6.2.1)**.

---

## Pertanyaan yang Dijawab

1. Bagaimana perkembangan akses air minum layak/aman, sanitasi layak/aman, serta fasilitas cuci tangan di **38 provinsi Indonesia** sepanjang periode **1993–2025** dengan tetap memisahkan perubahan definisi, pemekaran wilayah, dan daerah yang tidak dicacah?
2. Mengapa angka cakupan air minum dan sanitasi nasional dari **BPS** berbeda dengan estimasi internasional **WHO GHO** dan **World Bank (WDI)**, serta apakah perbedaan tersebut disebabkan oleh definisi (rumah tangga vs penduduk; layak vs *basic*), metode, atau *vintage* rilis data?
3. Bagaimana memastikan setiap angka di tabel akhir (Gold) dapat ditelusuri kembali ke berkas mentah asal (`_berkas_raw` dan `_sha256_raw`) serta terdokumentasi keputusannya di `log-keputusan.csv`?

---

## Sumber Data

Sebanyak **22 berkas mentah** (lapis Bronze) diunduh melalui `unduh_data.py --kasus 17` dan diverifikasi integritasnya menggunakan SHA-256 terhadap `data/raw/MANIFEST.csv`:

| Sumber | Snapshot | Format | Jumlah Berkas | Cakupan Seri |
|---|---|---|---:|---|
| **BPS** | 17 Oktober 2026 | JSON WebAPI berhalaman, CSV, `manifest_asal.json` | 13 | 6 seri utama tingkat provinsi + Indonesia (`var845`, `var2741`, `var847`, `var1273`, `var2179`, `var2749`) |
| **World Bank (WDI)** | 20 Oktober 2026 | JSON data & metadata | 4 | 2 seri pembanding nasional (`SH.H2O.SMDW.ZS`, `SH.H2O.BASW.ZS`) |
| **WHO GHO** | 20 Oktober 2026 | CSV observasi & JSON metadata/OData | 5 | 3 seri pembanding nasional (`WSH_WATER_SAFELY_MANAGED`, `WSH_HYGIENE_BASIC`, `SDGODAWS`) |

---

## Alur Pipeline: Bronze → Silver → Gold → SQL → Rekonsiliasi

Seluruh tahapan dijalankan secara berurutan dan otomatis melalui satu perintah `python pipeline.py`:

```text
Bronze (data/raw/)
  │  verifikasi SHA-256 terhadap MANIFEST.csv
  ▼
1. Ekstraksi (src/ekstraksi/)
  │  pembaca modular BPS JSON/CSV, WDI JSON, WHO GHO CSV/JSON -> 6.382 baris mentah
  ▼
2. Profil & Pembersihan -> Silver (src/silver/ -> data/silver/silver.parquet)
  │  3.242 baris, 11 seri, 39 wilayah (38 provinsi + Indonesia 9999), periode 1993–2025
  │  penandaan grid 38 provinsi, patahan definisi, pemekaran wilayah, dan calon anomali IQR
  ▼
3. Transformasi & Integrasi -> Gold (src/gold/)
  ├─ gold_provinsi.parquet (2.893 baris panjang berincian + flag anomali)
  ├─ panel_provinsi_tahunan.parquet (1.035 baris panel lebar provinsi × tahun × 5 konsep kanonik)
  ├─ gold_nasional.parquet / tabel_nasional.parquet (183 baris nasional 6 seri BPS + 5 pembanding)
  └─ rekonsiliasi.parquet (144 baris perbandingan BPS vs WHO/WDI + konteks pendanaan SDGODAWS)
  ▼
4. Penyimpanan SQL (src/gold/muat_sql.py -> data/gold/gudang.duckdb)
  │  DDL relasional silver.sql & gold.sql (PK, FK, CHECK); verifikasi jumlah baris SQL = Parquet
  ▼
5. Validasi & Dokumentasi (src/validasi/ & src/dokumen.py)
     15 aturan Pandera & khas kasus (14 lolos, 1 peringatan non-fatal, 0 gagal)
     pembaruan otomatis reports/validasi.md & docs/data-dictionary.md
```

---

## Temuan Utama

- **Koreksi Label Katalog (K-009):** Seri `var847` tercatat berkode SDG `11.1.1` di katalog awal, namun judul berkas mentahnya adalah *Sanitasi Layak* sehingga dikoreksi ke `6.2.1` dan dijaga oleh aturan validasi otomatis.
- **Pergeseran Definisi & Cakupan (K-017, K-018, K-019):** Lonjakan pada air layak (`var845`, 2010→2021), sanitasi layak (`var847`, 2019), dan cuci tangan (`var1273`, 2016 Susenas MKP vs 2017 KOR Maret) merupakan patahan definisi/instrumen resmi, bukan galat input. Pada grid lengkap 38 provinsi, sel kosong dibedakan menjadi `belum_ada` (413 sel), `batas_lama` (30 sel), `tidak_diterbitkan` (8 sel), dan `missing` murni (2 sel pada `var2749` Papua Pegunungan).
- **Pemilihan Seri Kanonik Gold (K-024, K-031):** Untuk konsep sanitasi aman di panel Gold, `var2179` dipilih sebagai seri kanonik karena memuat rincian perkotaan (`URBAN`), perdesaan (`RURAL`), serta gabungan (`total`) dengan cakupan 34 provinsi pada 2020–2023 dan 38 provinsi pada 2024–2025.
- **Rekonsiliasi Nasional (K-021, K-034):** Dari **144** baris rekonsiliasi, **53** baris berpasangan (median selisih bertanda **-0,0218 poin persentase**), **77** baris hanya terbit di satu sisi, dan **14** baris merupakan konteks pendanaan (`SDGODAWS`, satuan juta USD konstan 2024). Selisih BPS vs WHO/WDI terutama disebabkan perbedaan satuan analisis (rumah tangga vs penduduk) dan syarat waktu tempuh air pada tangga layanan *basic*.
- **Validasi Menyeluruh (K-023, K-035):** Seluruh **14 aturan keras** pada Silver dan Gold/rekonsiliasi berstatus **LOLOS**, dengan **1 aturan peringatan** (`kota_tidak_lebih_rendah` pada 4 observasi empiris `var2179`).

---

## Cara Menjalankan Ulang

Pastikan Python 3.10+ terpasang, lalu jalankan perintah berikut dari klon bersih repositori:

```bash
git clone https://github.com/viannarka/capstone-dw-kelompok-17.git && cd capstone-dw-kelompok-17
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 17
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

---

## Struktur Folder

```text
unduh_data.py              unduh paket kasus 17 dari Release & verifikasi SHA-256
pipeline.py                orkestrator satu perintah: ekstraksi -> silver -> gold -> validasi
src/common/                utilitas baku starter (manifest, skema Silver, pencatat metrik)
src/ekstraksi/             pembaca modular BPS (JSON/CSV), WDI (JSON), WHO GHO (CSV/JSON)
src/silver/                profil statistik, deteksi anomali IQR, grid 38 provinsi, tabel Silver
src/gold/                  panel provinsi, tabel nasional, rekonsiliasi, skema SQL & pemuat DuckDB
src/validasi/              aturan validasi Pandera Silver, khas kasus 17, dan Gold/rekonsiliasi
src/dokumen.py             generator otomatis docs/data-dictionary.md
data/silver/               keluaran tabel Silver (silver.parquet)
data/gold/                 keluaran panel Gold, tabel nasional, dan rekonsiliasi (Parquet/CSV)
docs/                      kamus data (data-dictionary.md) dan metadata seri (seri.csv)
reports/                   laporan tim, laporan individu, hasil validasi, grafik, dan profil
results/                   metrik hasil per anggota (results/<nim>/metrics.json) dan kunci
sprint/                    catatan kerja, standup, dan demo per sprint
log-keputusan.csv          log seluruh keputusan wrangling (K-001 s.d. K-035)
AI_LOG.md                  catatan penggunaan alat AI dan verifikasi tim
```

---

## Anggota Tim (Kelompok 17 — Nexora)

| Nama | NIM | Komponen Utama | Tugas Sampingan |
|---|---|---|---|
| **Favian Arkaanda** | `124450021` | Integrasi, Penyimpanan, dan Skala | Koordinator Tim |
| **Azzelya Thianandry** | `124450041` | Ekstraksi dan Lineage | Penjaga Data dan Evaluasi |
| **Ayu Andriani** | `124450058` | Ekstraksi dan Lineage | Penjaga Data dan Evaluasi |
| **Salavi Naharani** | `124450090` | Profil dan Pembersihan | Analisis Utama |
| **Asri Meilani** | `124450010` | Transformasi Data dan Pembentukan Panel | Integrator |
| **Abdul Hakim MT** | `124450057` | Validasi dan Dokumentasi | Reproduksi dan Demo |

---

## Tautan Laporan dan Dokumentasi

- [Laporan Tim](reports/tim.md)
- [Kamus Data Silver](docs/data-dictionary.md) & [Katalog Seri](docs/seri.csv)
- [Hasil Validasi Silver & Gold](reports/validasi.md)
- [Tabel Nasional & Pasangan Rekonsiliasi](reports/pasangan-rekonsiliasi.md)
- [Evaluasi Basis Data DuckDB](reports/basis-data.md)
- [Log Keputusan Wrangling](log-keputusan.csv)
- [Log Penggunaan AI](AI_LOG.md)
- Laporan Individu: [124450021](reports/individu/124450021.md) · [124450057](reports/individu/124450057.md) · [124450090](reports/individu/124450090.md)

---

## Lisensi

Kode starter menggunakan lisensi MIT ([LICENSE](LICENSE)). Data turunan mengikuti ketentuan lisensi masing-masing produsen data (BPS, World Bank WDI, WHO GHO) serta ODbL 1.0 (lihat `data/LISENSI.md` setelah menjalankan `unduh_data.py`).
