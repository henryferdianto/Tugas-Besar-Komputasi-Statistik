# Eksplorasi Karakteristik Harga, Rating, dan Persebaran Penginapan Airbnb di Provinsi Lampung

### Melalui Pendekatan Visualisasi Statistik dan Data Munging

> *Exploring the Characteristics of Price, Rating, and Distribution of Airbnb Accommodations in Lampung Province through Statistical Visualization and Data Munging*

**Tugas Besar Komputasi Statistik — Kelompok 2**

---

## Daftar Isi / Table of Contents

- [Ringkasan / Overview](#ringkasan--overview)
- [Anggota Kelompok / Team Members](#anggota-kelompok--team-members)
- [Struktur Repository / Repository Structure](#struktur-repository--repository-structure)
- [Dataset](#dataset)
- [Kebutuhan / Requirements](#kebutuhan--requirements)
- [Cara Menjalankan / How to Run](#cara-menjalankan--how-to-run)
- [Tahapan Analisis / Analysis Pipeline](#tahapan-analisis--analysis-pipeline)
- [Dokumen & Media / Documents & Media](#dokumen--media--documents--media)

---

## Ringkasan / Overview

Repository ini berisi kode dan luaran Tugas Besar mata kuliah **Komputasi Statistik**. Analisis dilakukan untuk mengeksplorasi karakteristik **harga**, **rating**, dan **persebaran penginapan Airbnb di Provinsi Lampung** menggunakan pendekatan visualisasi statistik dan *data munging*. Seluruh proses ditulis dalam satu berkas R Markdown (`codeR_2_RB.Rmd`) yang mencakup pembersihan data, rekayasa fitur, serta visualisasi dasar, lanjutan, dan 3 dimensi.

*This repository contains the code and outputs for a **Statistical Computing** capstone project. It explores the **price**, **rating**, and **spatial distribution** of Airbnb accommodations in **Lampung Province, Indonesia**, using statistical visualization and data munging. The entire workflow lives in a single R Markdown file (`codeR_2_RB.Rmd`) covering data cleaning, feature engineering, and basic, advanced, and 3D visualizations.*

---

## Anggota Kelompok / Team Members

| No. | Nama | NIM |
|:---:|------|-----|
| 1 | Fadya Izzatul 'Aini | 124450062 |
| 2 | Najla Nursyifa | 124450051 |
| 3 | Bryan Paskah Telaumbanua | 124450003 |
| 4 | Rifky Henry Ferdianto | 124450115 |

---

## Struktur Repository / Repository Structure

```text
Tugas-Besar-Komputasi-Statistik/
├── Dataset AirBnB_Lampung.csv   # Dataset mentah hasil pencarian Airbnb Lampung
├── codeR_2_RB.Rmd               # Kode analisis (import, munging, visualisasi)
├── Laporan_2_RB.docx            # Laporan lengkap
├── PPT_2_RB.pdf                 # Materi presentasi (PDF)
├── PPT_2_RB.pptx                # Materi presentasi (PowerPoint)
├── Poster_2_RB.png              # Poster ringkasan hasil
├── Video_2_RB.mp4               # Video presentasi
└── README.md                    # Dokumentasi repository
```

---

## Dataset

**Berkas:** [`Dataset AirBnB_Lampung.csv`](Dataset%20AirBnB_Lampung.csv)

Dataset berisi hasil pencarian penginapan Airbnb di Provinsi Lampung.

| Keterangan | Nilai |
|------------|-------|
| Jumlah observasi (hasil pencarian) | 832 baris |
| Jumlah properti unik (deduplikasi berdasarkan `link`) | 306 properti |
| Jumlah wilayah (Kabupaten/Kota) | 12 wilayah |

### Kamus Kolom / Column Dictionary

| Kolom | Tipe | Deskripsi |
|-------|------|-----------|
| `nama` | Teks | Nama listing; memuat tipe properti, kawasan, dan nama unit |
| `harga` | Teks | Harga sewa per malam dalam format `"Rp 1,957,119"` |
| `rating` | Teks/Angka | Skor rating (mis. `4.94`) atau `"New"` untuk listing baru |
| `jumlah_review` | Angka | Jumlah ulasan yang dimiliki listing |
| `link` | Teks | URL listing Airbnb; dipakai sebagai kunci deduplikasi |
| `wilayah` | Teks | Kabupaten/Kota lokasi penginapan di Provinsi Lampung |

> Sebagian besar listing terkonsentrasi di Kabupaten Lampung Selatan, Kabupaten Pesawaran, dan Kota Bandar Lampung.

---

## Kebutuhan / Requirements

- **R** (disarankan >= 4.0) dan **RStudio**
- Paket R berikut:

```r
install.packages(c("readxl", "dplyr", "ggplot2", "lattice", "MASS"))
```

| Paket | Kegunaan |
|-------|----------|
| `readxl` | Membaca berkas Excel (jika diperlukan) |
| `dplyr` | Data munging / wrangling |
| `ggplot2` | Visualisasi modern |
| `lattice` | Scatterplot 3D (`cloud`) |
| `MASS` | Estimasi kepadatan bivariat (`kde2d`) |

---

## Cara Menjalankan / How to Run

1. Clone repository ini dan buka foldernya.

   ```bash
   git clone https://github.com/henryferdianto/Tugas-Besar-Komputasi-Statistik.git
   ```

2. Buka `codeR_2_RB.Rmd` di RStudio.

3. **Penting — sesuaikan path.** Chunk import dan output pada Rmd saat ini masih memakai path absolut Windows (`D:/downloads/...`). Ubah agar menunjuk ke dataset di repository, misalnya:

   ```r
   # Import data
   df_raw <- read.csv("Dataset AirBnB_Lampung.csv") %>% as.data.frame()

   # Simpan hasil pembersihan (buat folder tujuan bila perlu)
   write.csv(df_clean, "AirBnB_Lampung_Clean.csv", row.names = FALSE)
   write.csv(df_unik,  "AirBnB_Lampung_Unik.csv",  row.names = FALSE)
   ```

4. Klik **Knit** untuk menghasilkan dokumen HTML berisi seluruh analisis dan visualisasi.

> **Known limitation:** karena path pada Rmd masih absolut, berkas perlu disesuaikan terlebih dahulu sebelum di-knit pada mesin lain. *(The Rmd still uses absolute paths, so adjust them before knitting on another machine.)*

---

## Tahapan Analisis / Analysis Pipeline

1. **Persiapan & Import** — memuat library dan membaca dataset mentah.
2. **Data Munging / Wrangling**
   - Membersihkan `harga` (`"Rp 1,957,119"` → numerik) dan membuat `log_harga` (log10).
   - Mengubah `rating` menjadi numerik; menangani nilai `"New"` sebagai `NA`.
   - Membuat `status_rating` (*Ber-rating*, *Baru (New)*, *Tanpa Rating*).
   - Mengekstrak `tipe_properti` dan `kecamatan_kawasan` dari kolom `nama`.
   - Membuat `wilayah_singkat` dan melakukan deduplikasi berdasarkan `link`.
3. **Visualisasi Dasar** — histogram + kurva density, horizontal barplot per wilayah, pie chart tipe properti, dan boxplot multi-grup.
4. **Visualisasi `ggplot2`** — density multi-grup, boxplot berisi nilai rata-rata, dan scatterplot harga vs jumlah ulasan.
5. **Visualisasi Lanjut & 3D** — matriks scatterplot dengan kurva density, permukaan kepadatan bivariat (`persp`, `filled.contour`), dan scatterplot 3D (`lattice::cloud`).

---

## Dokumen & Media / Documents & Media

| Berkas | Deskripsi |
|--------|-----------|
| [`Laporan_2_RB.docx`](Laporan_2_RB.docx) | Laporan lengkap |
| [`PPT_2_RB.pdf`](PPT_2_RB.pdf) | Materi presentasi (PDF) |
| [`PPT_2_RB.pptx`](PPT_2_RB.pptx) | Materi presentasi (PowerPoint) |
| [`Poster_2_RB.png`](Poster_2_RB.png) | Poster ringkasan hasil |
| [`Video_2_RB.mp4`](Video_2_RB.mp4) | Video presentasi (±61 MB) |

---

## Catatan / Notes

- Dataset digunakan untuk keperluan akademik.
- Analisis utama dilakukan pada **306 properti unik** setelah deduplikasi berdasarkan kolom `link`, sementara statistik sebaran per wilayah memakai seluruh observasi hasil pencarian (832 baris).
