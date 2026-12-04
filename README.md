# Tugas Akhir Aplikasi Komputer — Euler Math Toolbox (EMT)

Repositori ini berisi seluruh laporan tugas akhir mata kuliah **Aplikasi Komputer**.

| | |
|---|---|
| **Nama** | Raisya Luthfiatunisa |
| **NIM** | 25030630111 |
| **GitHub** | [@raisyaluthfiatunisa](https://github.com/raisyaluthfiatunisa) |
| **Perangkat lunak** | Euler Math Toolbox (EMT), XeLaTeX / Overleaf |

Setiap tugas disajikan dalam empat bentuk: **PDF** (laporan jadi), **notebook EMT** (`.en`), **LaTeX** (`.tex`), dan **Markdown** (`.md`), lengkap dengan gambar hasil plot yang dipisah per tugas.

## Daftar Tugas

| No | Topik | PDF | Notebook EMT | LaTeX | Markdown | Gambar |
|---|---|---|---|---|---|---|
| 1 | Pengenalan EMT | [20 hlm](TugasAplikom2Raisya25030630111.pdf) | [.en](TugasAplikom2Raisya25030630111.en) | [.tex](TugasAplikom2Raisya25030630111.tex) | [.md](TugasAplikom2Raisya25030630111.md) | [folder](Images/TugasAplikom2Raisya25030630111) |
| 2 | Perhitungan Aljabar | [73 hlm](TugasAplikom3-4Raisya25030630111.pdf) | [.en](TugasAplikom3-4Raisya25030630111.en) | [.tex](TugasAplikom3-4Raisya25030630111.tex) | [.md](TugasAplikom3-4Raisya25030630111.md) | [folder](Images/TugasAplikom3-4Raisya25030630111) |
| 3 | Grafik 2D | [83 hlm](TugasAplikom5-6Raisya25030630111.pdf) | [.en](TugasAplikom5-6Raisya25030630111.en) | [.tex](TugasAplikom5-6Raisya25030630111.tex) | [.md](TugasAplikom5-6Raisya25030630111.md) | [folder](Images/TugasAplikom5-6Raisya25030630111) |
| 4 | Menggambar Kurva dan Plot 3D | [7 hlm](TugasAplikom7-8Raisya25030630111.pdf) | [.en](TugasAplikom7-8Raisya25030630111.en) | [.tex](TugasAplikom7-8Raisya25030630111.tex) | [.md](TugasAplikom7-8Raisya25030630111.md) | [folder](Images/TugasAplikom7-8Raisya25030630111) |
| 5 | Kalkulus | [73 hlm](TugasAplikom9-10Raisya25030630111.pdf) | [.en](TugasAplikom9-10Raisya25030630111.en) | [.tex](TugasAplikom9-10Raisya25030630111.tex) | [.md](TugasAplikom9-10Raisya25030630111.md) | [folder](Images/TugasAplikom9-10Raisya25030630111) |
| 6 | Perhitungan Geometri | [41 hlm](TugasAplikom11-12Raisya25030630111.pdf) | [.en](TugasAplikom11-12Raisya25030630111.en) | [.tex](TugasAplikom11-12Raisya25030630111.tex) | [.md](TugasAplikom11-12Raisya25030630111.md) | [folder](Images/TugasAplikom11-12Raisya25030630111) |
| 7 | Statistika | [62 hlm](TugasAplikom13-14Raisya25030630111.pdf) | [.en](TugasAplikom13-14Raisya25030630111.en) | [.tex](TugasAplikom13-14Raisya25030630111.tex) | [.md](TugasAplikom13-14Raisya25030630111.md) | [folder](Images/TugasAplikom13-14Raisya25030630111) |


## Struktur Berkas

Semua berkas laporan berada langsung di folder utama repositori, dengan pola nama `TugasAplikom<nomor>Raisya25030630111` + ekstensi (`.pdf`, `.en`, `.tex`, `.md`).

```
TUGAS-APLIKOM-RAISYA/
├── README.md
├── TugasAplikom2Raisya25030630111.{pdf,en,tex,md}
├── TugasAplikom3-4Raisya25030630111.{pdf,en,tex,md}
├── ...
├── TugasAplikom13-14Raisya25030630111.{pdf,en,tex,md}
└── Images/   gambar, satu subfolder per tugas (perlu diunggah, lihat catatan)
```

> **Catatan:** berkas `.tex` dan `.md` memanggil gambar dari `Images/<nama-tugas>/`. Agar gambar tampil di GitHub dan LaTeX dapat dikompilasi, unggah folder `Images` (dan berkas data pada tabel di bawah) ke repositori ini.

## Cara Membuka Berkas

**PDF** — buka langsung dari repositori dengan pembaca PDF apa pun.

**Notebook EMT (`.en`)** — pasang Euler Math Toolbox, lalu pilih *File → Open* dan buka berkas `.en`. Jalankan tiap perintah dengan menekan `Enter` pada barisnya. Untuk tugas Statistika, pastikan berkas data di tabel berikut berada **satu folder** dengan notebook-nya.

**LaTeX (`.tex`)** — kompilasi dengan **XeLaTeX** (bukan pdfLaTeX), dua kali agar daftar isi dan referensi lengkap:

```
xelatex TugasAplikom2Raisya25030630111.tex
xelatex TugasAplikom2Raisya25030630111.tex
```

Di Overleaf, ubah *Compiler* ke **XeLaTeX** pada menu proyek. Folder gambar harus diunggah dengan struktur `Images/<nama-tugas>/` agar `\includegraphics` menemukannya.

**Markdown (`.md`)** — dapat dibaca langsung di GitHub; gambar dirujuk relatif ke folder `Images/`.

## Berkas Data Pendamping (Statistika)

Letakkan di folder yang sama dengan notebook dan dipakai oleh `TugasAplikom13-14Raisya25030630111.en`.

| Berkas | Keterangan |
|---|---|
| `test.e` | skrip EMT contoh untuk membaca data |
| `test.dat` | data teks sederhana untuk latihan baca/tulis |
| `table.dat`, `table1.dat` | tabel data numerik untuk statistik deskriptif |
| `test.csv`, `sample.csv` | contoh data CSV |
| `GOOG.csv` | data harga saham untuk analisis deret waktu |
| `excel-data.csv` | data hasil ekspor Excel untuk latihan impor |

## Rujukan Perangkat Lunak

- Euler Math Toolbox: <https://euler-math-toolbox.de> dan <https://eumat.sourceforge.net>
- Dokumentasi EMT: <https://euler-math-toolbox.de/docs/>
- XeLaTeX / Overleaf: <https://www.overleaf.com>

---
Disusun oleh **Raisya (25030630111)** untuk memenuhi tugas akhir mata kuliah Aplikasi Komputer.
