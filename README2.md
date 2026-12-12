# SIFIN — Sistem Informasi Inventori

**SIFIN (Sistem Informasi Inventori)** adalah aplikasi berbasis web yang dikembangkan menggunakan arsitektur **Model-View-Controller (MVC)** dengan bahasa pemrograman **PHP** dan database **MySQL** untuk membantu pengelolaan persediaan barang, pencatatan transaksi inventori, pengelolaan data peminjam, serta penyajian laporan inventori secara terstruktur.

Aplikasi ini disusun dan dipelihara dalam rangka memenuhi tugas mata kuliah **Rekayasa Perangkat Lunak (RPL)** pada **Program Studi D3 Manajemen Informatika (Pelalawan), Politeknik Negeri Padang (2026)**.

---

## Gambaran Umum Aplikasi

SIFIN digunakan untuk mengelola data barang, kategori, supplier, lokasi, pengguna, peminjam, serta transaksi inventori seperti barang masuk, barang keluar, peminjaman, dan pengembalian.

### Fitur Utama & Pengembangan
* **Fitur Awal / Utama:** Login, dashboard, data barang, kategori, supplier, lokasi, pengguna, transaksi barang masuk, transaksi barang keluar, peminjaman, dan pengembalian.
* **Fitur Laporan Inventori:** Menampilkan rekapitulasi data inventori yang meliputi:
  * Laporan barang
  * Laporan kategori
  * Laporan supplier
  * Laporan lokasi
  * Laporan pengguna
  * Laporan peminjam
  * Laporan barang masuk
  * Laporan barang keluar
  * Laporan peminjaman
  * Ekspor laporan dalam format **PDF** untuk memudahkan penyimpanan dan pencetakan.
* **Fitur Pengelolaan Data Peminjam:** Mencatat, menambahkan, mengubah, dan mengelola informasi peminjam barang yang terhubung dengan proses transaksi peminjaman.
* **Rencana Fitur Notifikasi (Dashboard):** Direncanakan melalui ikon lonceng (*bell notification*) pada dashboard untuk menampilkan pemberitahuan stok barang menipis (di bawah batas minimum), stok barang habis (bernilai nol), serta informasi transaksi barang masuk, barang keluar, peminjaman, dan pengembalian.

---

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
| :--- | :--- |
| **PHP** | Menangani proses aplikasi pada sisi server |
| **MySQL** | Menyimpan dan mengelola data aplikasi |
| **HTML** | Mengatur struktur halaman web |
| **CSS** | Mengatur tampilan halaman |
| **JavaScript** | Menambahkan interaksi pada halaman |
| **AdminLTE** | Template antarmuka dashboard |
| **Laragon** | Menjalankan server lokal dan database selama pengembangan |
| **Visual Studio Code** | Editor untuk menulis dan mengelola kode program |
| **phpMyAdmin** | Antarmuka untuk mengelola database MySQL |
| **GitHub** | Penyimpanan dan dokumentasi proyek |

---

## Klasifikasi Pemeliharaan & Semantic Versioning

Pengembangan dan pemeliharaan SIFIN mengacu pada jenis pemeliharaan perangkat lunak (*Perfective Maintenance*, *Corrective Maintenance*, dan *Adaptive Maintenance*) serta penomoran **Semantic Versioning (`MAJOR.MINOR.PATCH`)**:

* **`v1.0.0`** — Versi awal SIFIN: Aplikasi dengan fitur inventori utama.
* **`v1.1.0`** — Penambahan fitur laporan: Menambahkan menu laporan untuk menampilkan rekapitulasi data.
* **`v1.2.0`** *(09 Desember 2026)* — Penambahan fitur pengelolaan data peminjam pada transaksi peminjaman serta fitur laporan inventori dan ekspor laporan ke format PDF.
* **`v1.3.0`** *(Direncanakan)* — Penambahan fitur notifikasi melalui ikon lonceng pada dashboard (notifikasi stok menipis dan barang habis).
* **`v1.3.1`** *(Direncanakan)* — Perbaikan bug / kesalahan yang ditemukan setelah pengembangan fitur.

---

## Change Request Management (Ringkasan)

| ID | Permintaan Perubahan | Jenis Pemeliharaan | Status |
| :--- | :--- | :--- | :--- |
| **CR-01** | Penambahan fitur laporan inventori | Perfective | Sudah dilakukan |
| **CR-02** | Penambahan fitur pengelolaan data peminjam | Perfective | Sudah dilakukan |
| **CR-03** | Penambahan notifikasi stok barang menipis | Perfective | Direncanakan |
| **CR-04** | Penambahan notifikasi barang habis | Perfective | Direncanakan |

---
## 1. Change Request Form (CRF) — Formulir Resmi

### Contoh CRF Terisi — CR-03 (Notifikasi Stok Menipis)

| Field | Isi |
| :--- | :--- |
| **Nomor CR** | `CR-2026-003` |
| **Tanggal Pengajuan** | `10/12/2026` |
| **Nama Pemohon** | Irawati (Unit Gudang / Tim Pengembang) |
| **Judul Perubahan** | Penambahan fitur notifikasi stok barang menipis pada dashboard |
| **Jenis Perubahan** | `[x] Perfective` &nbsp; `[ ] Corrective` &nbsp; `[ ] Adaptive` &nbsp; `[ ] Preventive` |
| **Deskripsi Perubahan** | Menambahkan ikon lonceng (*bell notification*) pada dashboard yang menampilkan pemberitahuan otomatis ketika stok barang berada di bawah batas minimum yang ditentukan. Tujuan: pengelola gudang dapat segera melakukan pengadaan sebelum stok habis. |
| **Analisis Dampak** | **Teknis:** penambahan *query* pengecekan stok minimum, modul notifikasi, dan komponen UI pada *dashboard* (AdminLTE). **Biaya:** tidak ada biaya lisensi tambahan (*open source*). **Waktu:** estimasi 5 hari kerja. **Risiko:** rendah — tidak mengubah modul transaksi yang sudah berjalan; perlu uji regresi pada *dashboard*. |
| **Prioritas** | `[x] Tinggi` &nbsp; `[ ] Sedang` &nbsp; `[ ] Rendah` |
| **Keputusan CAB** | `[x] Diterima` &nbsp; `[ ] Ditolak` &nbsp; `[ ] Ditunda` |
| **Catatan CAB** | Disetujui untuk dirilis pada `v1.3.0`. Fitur notifikasi barang habis (`CR-04`) digabung dalam satu rilis agar efisien. |

### Contoh CRF Terisi — CR-04 (Notifikasi Barang Habis)

| Field | Isi |
| :--- | :--- |
| **Nomor CR** | `CR-2026-004` |
| **Tanggal Pengajuan** | `10/12/2026` |
| **Nama Pemohon** | Irawati (Unit Gudang / Tim Pengembang) |
| **Judul Perubahan** | Penambahan notifikasi stok barang habis (nilai nol) |
| **Jenis Perubahan** | `[x] Perfective` &nbsp; `[ ] Corrective` &nbsp; `[ ] Adaptive` &nbsp; `[ ] Preventive` |
| **Deskripsi Perubahan** | Menampilkan pemberitahuan pada ikon lonceng ketika stok barang bernilai nol, sehingga pengelola dapat menandai barang yang perlu segera dipesan ulang. |
| **Analisis Dampak** | **Teknis:** *query* kondisi stok = 0, integrasi dengan komponen notifikasi `CR-03`. **Biaya:** nihil. **Waktu:** 2 hari kerja (setelah `CR-03`). **Risiko:** rendah — bergantung pada `CR-03`; jika `CR-03` gagal, `CR-04` ditunda. |
| **Prioritas** | `[x] Tinggi` &nbsp; `[ ] Sedang` &nbsp; `[ ] Rendah` |
| **Keputusan CAB** | `[x] Diterima` &nbsp; `[ ] Ditolak` &nbsp; `[ ] Ditunda` |
| **Catatan CAB** | Digabung dalam rilis `v1.3.0` bersama `CR-03`. |

> **Catatan Arsip:** `CR-01` dan `CR-02` (laporan inventori & pengelolaan peminjam) sudah dilakukan pada `v1.1.0` dan `v1.2.0`; CRF-nya dapat dilampirkan sebagai arsip dengan status **"Diterima — Selesai"**.
## Rencana Pelepasan & Pengujian (Release v1.2.0)

Tahapan pelepasan aplikasi mencakup:
1. Persiapan aplikasi (memastikan seluruh file aplikasi SIFIN tersedia dan tersusun dengan baik).
2. Persiapan database (memastikan database SIFIN tersedia dan dapat diakses).
3. Pemeriksaan fitur (login, barang, kategori, transaksi, peminjam, dan laporan).
4. Pengujian aplikasi (pengujian fungsional CRUD data peminjam serta tampilan, pemilihan jenis, dan ekspor PDF laporan inventori).
5. Pelepasan aplikasi pada lingkungan penerapan.
6. Evaluasi setelah penerapan dan pencatatan kendala.

---

## Tim Penyusun (Kelompok 2)

**Program Studi D3 Manajemen Informatika (Pelalawan)**  
**Politeknik Negeri Padang — 2026**

* **Dosen Pembimbing:** Fajar Sidqi S.Kom., M.Kom
* **Anggota:**
  * Auly Bunga Fitrah (`2501143003`)
  * Irawati (`2501141003`)
  * M. Farma Chaniago (`2401143002`)
  * Zaskya Raika Rahma (`2501143005`)
