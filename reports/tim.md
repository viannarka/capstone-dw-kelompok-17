# Laporan tim — Nexora, kasus 17 Air minum dan sanitasi

## Ringkasan

Tim Nexora menelusuri akses air minum, sanitasi, dan fasilitas cuci tangan di Indonesia selama 1993–2025. Silver memuat 3.242 observasi dari enam seri BPS, dua seri World Bank WDI, dan tiga seri WHO GHO. Temuan kualitas data yang menentukan pembentukan panel adalah kesamaan nilai dua seri sanitasi aman BPS pada wilayah dan tahun yang beririsan. Gold memakai `var2179` karena periode terbitnya lebih panjang dan rincian perkotaan serta perdesaannya tersedia (K-024).

## Data dan lineage

Sebanyak 22 berkas mentah digunakan:
- BPS snapshot 17 Oktober 2026: 6 CSV, 6 JSON berhalaman, 1 catatan unduhan `manifest_asal.json`.
- WDI snapshot 20 Oktober 2026: 1 data JSON dan 3 metadata JSON.
- WHO GHO snapshot 20 Oktober 2026: 3 CSV dan 2 metadata JSON.

Pembaca di `src/ekstraksi/` mengisi `_berkas_raw` dengan jalur berkas sumber relatif terhadap `data/raw/`. Fungsi `sha256_raw(jalur)` mengambil sidik SHA-256 untuk jalur itu dari `MANIFEST.csv` dan pembaca menyimpannya di `_sha256_raw`. Pipeline memeriksa isi berkas terhadap manifest. Saat membentuk observasi baku, Silver menyalin kedua kolom tersebut dari baris hasil ekstraksi.

Contohnya, observasi cuci tangan Aceh tahun 2016 (`var1273`, rincian total) bernilai 54,39%. Jalur sumbernya adalah `bps/2026-10-17/json/sdg6_cuci_tangan.json`. Pada halaman pertama JSON, kunci `1100127301160` dalam `datacontent` menyimpan nilai yang sama. Sidik SHA-256 lengkap dan penguraian kunci tersedia di [kamus data](../docs/data-dictionary.md#contoh-penelusuran-satu-baris).

### Penyimpanan Silver dan Gold (Sprint 2, tugas #24)

Pada lapis Bronze, respons JSON asli mempertahankan halaman, label, definisi indikator dan kunci dinamis dari sumber. Pada Silver dan Gold, DuckDB membaca Parquet langsung dan mendukung join antarseri, tipe kolom, kunci primer, dan kunci asing dalam satu berkas tanpa server.

`python pipeline.py` menjalankan DDL `src/gold/silver.sql` dan `src/gold/gold.sql`. Jumlah baris setiap tabel diperiksa terhadap Parquet sebelum gudang lokal `data/gold/gudang.duckdb` diterbitkan. Git mengabaikan berkas basis data ini.

| Tabel | Kunci primer | Baris SQL dan Parquet |
|---|---|---:|
| `silver` | sumber, seri, wilayah, periode, rincian, berkas mentah | 3.242 |
| `gold_provinsi` | wilayah, periode, konsep, rincian | 2.893 |
| `panel_provinsi_tahunan` | wilayah, periode | 1.035 |
| `gold_nasional` | seri, periode | 183 |
| `rekonsiliasi` | id perbandingan, periode | 144 |

Panel panjang membawa seri asal dan lineage. Penanda anomali hanya berlaku pada rincian yang diprofilkan. Tabel nasional juga tersedia melalui view `tabel_nasional`. Kolom seri utama dan pembanding merujuk ke katalog seri. Nilai asal dapat ditelusuri ke Gold nasional lewat kode seri dan periode. Setiap pembanding memakai gabungan tahun kedua seri. Tabel memuat 53 observasi berpasangan, 77 tanpa pasangan, dan 14 observasi konteks pendanaan P5. Median bertanda (utama dikurangi pembanding) adalah -0,0218 poin persentase untuk 53 baris berpasangan. P1 juga mencakup dua tahun tambahan yang hanya beririsan antara BPS dan WDI. Kategori beserta bukti metadata tersedia di `data/gold/rekonsiliasi.parquet`.

## Masalah data dan penanganannya

Jumlah berikut memakai satuan sesuai tahap pemeriksaan. Sel kosong dihitung pada grid wilayah dan tahun. Penanda anomali dihitung pada baris panel Gold panjang.

| Masalah | Jumlah dan bukti | Keputusan | Alternatif yang ditolak | ID log |
|---|---|---|---|---|
| Kode SDG sanitasi layak | 1.036 baris Silver untuk `var847` | Gunakan 6.2.1 sesuai judul dan isi tabel BPS | Mempertahankan kode katalog 11.1.1 | K-009 |
| Format kunci JSON BPS | 3.058 observasi BPS di Silver melewati pembaca JSON | Uraikan komponen kunci menggunakan panjang kode yang ada di kamus setiap halaman | Memotong pada posisi tetap | Belum ada ID khusus. Implementasi di [fungsi potong_kunci](../src/ekstraksi/bps.py) |
| Wilayah dan tahun kosong | 453 sel grid, termasuk 413 wilayah belum terbentuk, 30 pada batas wilayah lama, 8 tidak diterbitkan dan 2 missing | Pisahkan penyebab kekosongan. Pertahankan dua sel Papua Pegunungan yang kosong pada `var2749` tahun 2024–2025 | Menyamakan semua kekosongan atau menginterpolasi nilai Papua Pegunungan | K-017, K-018 |
| Cakupan dan patahan seri | Gold memuat 6 baris `cakupan_parsial`, 52 `patahan_seri` dan 8 `patahan_wilayah` | Pertahankan nilai beserta penanda agar perbandingan memperhitungkan perubahan cakupan, definisi atau wilayah | Mengubah lonjakan atau menghilangkan penanda ketika membentuk Gold | K-019, K-025 |
| Outlier dan perbedaan struktural | Gold memuat 264 baris `outlier` dan 69 `perbedaan_struktural` | Simpan nilai asli dan hasil klasifikasi IQR | Menghapus atau mengoreksi nilai hanya karena melewati batas IQR | K-002–K-007, K-019 |
| Dua seri sanitasi aman untuk konsep yang sama | 74 baris provinsi `var2749` tidak terpilih untuk Gold | Pakai `var2179` di panel dan pertahankan kedua seri di Silver | Memasukkan kedua seri ke sel panel atau memilih seri yang lebih pendek | K-024 |
| Kunci observasi ganda | 0 baris kembar pada kunci Silver yang diperiksa | Periksa keunikan kunci dan prioritaskan snapshot terbaru bila terdapat beberapa rilis | Menggabungkan baris sembarang atau membiarkan kunci kembar | K-020, K-023 |
| Satuan bantuan pembangunan | 14 baris Silver untuk `SDGODAWS` | Simpan dalam juta USD konstan 2024 dan tampilkan sebagai konteks pendanaan | Memperlakukan nilai sebagai persen akses layanan | K-014, K-028 |

Untuk memeriksa hitungan observasi, kelompokkan [Silver](../data/silver/silver.parquet) menurut `seri_kode` atau `sumber`. Untuk jumlah penanda, hitung frekuensi `flag_anomali` di [panel Gold panjang](../data/gold/gold_provinsi.parquet). Jumlah sel kosong dan baris seri yang tidak terpilih tercatat pada kolom `dampak_baris` di [log keputusan](../log-keputusan.csv).

## Integrasi dan rekonsiliasi

Rekonsiliasi nasional Gold (`data/gold/rekonsiliasi.parquet`, dibentuk oleh `src/gold/nasional.py`) membandingkan seri utama Indonesia (`9999`) terhadap pembanding internasional WDI dan WHO GHO menggunakan rincian `total` (K-026 s.d. K-030, K-032, K-034). Selisih bertanda dihitung sebagai **nilai utama dikurangi nilai pembanding** dalam satuan poin persentase (pp). Dari **144** baris tabel rekonsiliasi, terdapat **53** baris `berpasangan` (median selisih bertanda keseluruhan **-0,0218 pp**), **77** baris `tanpa pasangan` (periode yang hanya terbit di salah satu sumber tetap dipertahankan), dan **14** baris `konteks` pendanaan (P5).

| Pasangan | Seri utama | Pembanding | Berpasangan (n) | Tanpa pasangan | Periode berpasangan | Median selisih (pp) | Rentang selisih (pp) | Kategori & log |
|---|---|---|---:|---:|---|---:|---|---|
| **P1** (Air aman) | `var2741` (BPS) | `WSH_WATER_SAFELY_MANAGED` (WHO) | 3 | 23 | 2020–2022 | +13,8188 | +12,5961 s.d. +14,6738 | `definisi berbeda` (K-021, K-026, K-034) |
| **P1** (Air aman) | `var2741` (BPS) | `SH.H2O.SMDW.ZS` (WDI) | 5 | 21 | 2020–2024 | +13,7583 | +12,5392 s.d. +14,6098 | `definisi berbeda` (K-021, K-029, K-034) |
| **P2** (Air layak vs dasar) | `var845` (BPS) | `SH.H2O.BASW.ZS` (WDI) | 15 | 18 | 2000–2010, 2021–2024 | -31,0146 | -40,9762 s.d. +3,6312 | `definisi berbeda` (K-021, K-030, K-034) |
| **P3** (Cuci tangan) | `var1273` (BPS) | `WSH_HYGIENE_BASIC` (WHO) | 7 | 13 | 2016–2022 | -0,3224 | -11,4142 s.d. +0,7779 | `definisi berbeda` (K-021, K-027, K-034) |
| **P4** (Air aman JMP) | `WSH_WATER_SAFELY_MANAGED` (WHO) | `SH.H2O.SMDW.ZS` (WDI) | 23 | 2 | 2000–2022 | -0,0218 | -0,0640 s.d. +0,0281 | `vintage berbeda` (K-034) |
| **P5** (Konteks ODA) | `SDGODAWS` (WHO) | — | 0 (14 konteks) | 0 | 2010–2023 (konteks) | — | 104,9130 s.d. 266,2248 jt USD | `definisi berbeda: uang` (K-014, K-028, K-034) |

Penjelasan setiap kategori dan temuan antarperiode:
- **`definisi berbeda` (P1, P2, P3):** Selisih tidak diperlakukan sebagai galat (K-021). Pada **P1** dan **P3**, BPS mengukur persentase *rumah tangga*, sedangkan WHO (`DefinitionText`) dan WDI (`sourceNote`) mengukur persentase *penduduk* (disertai perbedaan metode estimasi model WHO/UNICEF JMP). Pada **P3**, selisih terbesar terjadi pada 2016 (**-11,4142 pp**) saat BPS masih memakai modul Susenas MKP (`var.note`, K-004), lalu menyempit pada 2018–2022 (-2,3458 s.d. +0,7779 pp) setelah memakai KOR Maret. Pada **P2**, WDI *at least basic* mensyaratkan waktu tempuh ambil air pulang-pergi $\le$ 30 menit (`sourceNote`), sedangkan `var845` BPS mengalami patahan rumus pada 2011 (`var.def d`): sebelum patahan (2000–2010, $n = 11$) median selisihnya **-33,8330 pp**, sedangkan sesudah patahan (2021–2024, $n = 4$) berbalik menjadi **+1,8690 pp**.
- **`vintage berbeda` (P4):** WHO `WSH_WATER_SAFELY_MANAGED` dan WDI `SH.H2O.SMDW.ZS` sama-sama bersumber dari WHO/UNICEF JMP, tetapi berasal dari edisi publikasi berbeda: metadata WHO `DataUpdateLast` bertanggal 10 Juli 2023, sedangkan `sourceOrganization` WDI mencatat rilis JMP 25 Agustus 2025. Selisihnya sangat kecil (median **-0,0218 pp**, rentang -0,0640 s.d. +0,0281 pp).
- **`definisi berbeda: uang, bukan cakupan layanan` (P5):** `SDGODAWS` bersatuan `juta_usd_konstan_2024` (`odata IndicatorName`, K-014, K-028) dengan nilai antara **104,9130** hingga **266,2248** juta USD konstan 2024 (median **170,0210** juta USD), sehingga disajikan sebagai konteks pendanaan tanpa selisih numerik terhadap persen cakupan.
- **Periode `tanpa pasangan` (77 baris):** Dipertahankan agar cakupan tiap sumber tetap utuh di Gold (K-034), termasuk tahun 2023–2024 pada P1-WHO saat hanya BPS tersedia (P1-WDI tetap berpasangan), serta tahun 2025 pada sisi BPS saat WDI/WHO belum terbit.

### Menarik ulang angka dari Gold

Dari 53 baris berpasangan, 30 berkategori `definisi berbeda` dan 23 berkategori `vintage berbeda`. Jumlah baris untuk `metode berbeda`, `cakupan berbeda`, dan `belum terjelaskan` masing-masing nol. Untuk melihat alasan dan metadata yang ditelusuri, pilih pasangan dan periode dalam [tabel rekonsiliasi Gold](../data/gold/rekonsiliasi.parquet), lalu baca kolom `kategori` dan `bukti`. Aturan pemilihan seri tercatat dalam [log keputusan](../log-keputusan.csv) pada ID yang tercantum di setiap baris tabel ringkasan.

Jalankan cuplikan Python ini dari direktori repo. Kunci `id_perbandingan` memisahkan kedua pembanding P1. Statistik P1 sampai P4 menggunakan selisih dalam poin persentase. Statistik P5 menggunakan nilai bantuan dalam juta USD konstan 2024.

```python
import pandas as pd

gold = pd.read_parquet("data/gold/rekonsiliasi.parquet")
paired = gold.loc[gold["status"].eq("berpasangan")]
delta = "selisih_poin_persen"
print(len(gold), gold["status"].value_counts())
print(gold.groupby(["id_perbandingan", "status"]).size())
print(paired["kategori"].value_counts(), paired[delta].median())
print(paired.groupby("id_perbandingan")[delta].agg(["size", "min", "median", "max"]))
print(paired.groupby("id_perbandingan")["periode"].agg(list))
konteks = gold.loc[gold["status"].eq("konteks")]
print(konteks["periode"].tolist(), konteks["nilai_utama"].agg(["min", "median", "max"]))

for pasangan, awal, akhir in [("P2", 2000, 2010), ("P2", 2021, 2024),
                              ("P3", 2016, 2016), ("P3", 2018, 2022)]:
    periode = paired["periode"].astype(int).between(awal, akhir)
    nilai = paired.loc[paired["pasangan"].eq(pasangan) & periode, delta]
    print(pasangan, awal, akhir, nilai.agg(["size", "min", "median", "max"]).to_dict())
```

## Validasi dan reproduksibilitas

Pipeline menjalankan 15 aturan. Keempat belas aturan keras lolos, termasuk pemeriksaan kunci panel, satuan per indikator, penelusuran Gold ke Silver dan kategori rekonsiliasi. Aturan `kota_tidak_lebih_rendah` memberi peringatan pada empat pasangan provinsi dan tahun. Pada keempat kasus itu, persentase sanitasi aman perkotaan berada di bawah perdesaan. Penelusuran menunjukkan nilai perkotaan, perdesaan dan total di Gold cocok dengan Silver. Tim mempertahankan nilai sumber sesuai K-023. [Hasil pemeriksaan per aturan](validasi.md)

### Cara menjalankan ulang

```bash
git clone https://github.com/viannarka/capstone-dw-kelompok-17.git && cd capstone-dw-kelompok-17
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 17
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

Pada uji klon bersih commit `e2e7a0c` di Windows dengan Python 3.13.7, perintah `python pipeline.py` selesai dalam 22,81 detik. Pemeriksaan skema Silver menghasilkan status **LOLOS** untuk 3.242 baris, 11 seri, 39 wilayah dan 10 berkas sumber observasi.

### Keterbatasan

Perbandingan nasional masih dipengaruhi perbedaan penyebut antara rumah tangga BPS dan penduduk WHO/WDI, serta perubahan definisi layanan. Tabel rekonsiliasi mempertahankan periode tanpa pasangan. Evaluasi vintage memakai snapshot yang tersedia untuk kasus ini. Laporan ini belum mengukur revisi sepanjang arsip rilis WDI maupun membandingkan kinerja pandas dan DuckDB.

## Pembagian kerja

| Anggota | NIM | Komponen | Tugas sampingan | Bagian laporan yang ditulis |
|---|---|---|---|---|
| Ayu Andriani | 124450058 | Ekstraksi dan lineage | Penjaga Data & Evaluasi | Data dan lineage, ekstraksi per berkas |
| Azzelya Thianandry | 124450041 | Ekstraksi dan lineage | Penjaga Data & Evaluasi | Lineage SHA-256, verifikasi manifest |
| Salavi Naharani | 124450090 | Profil dan pembersihan | Analis Utama | Masalah data, profiling IQR, anomali |
| Asri Meilani | 124450010 | Transformasi dan panel | Integrator | Skema Silver, penyeragaman satuan & SDG |
| Favian Arkaanda | 124450021 | Integrasi, penyimpanan, dan skala | Koordinator | Integrasi & rekonsiliasi, basis data DuckDB |
| Abdul Hakim MT | 124450057 | Validasi dan dokumentasi | Reproduksi & Demo | Validasi otomatis, data dictionary, demo |
