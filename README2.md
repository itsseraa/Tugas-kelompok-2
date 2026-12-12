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
