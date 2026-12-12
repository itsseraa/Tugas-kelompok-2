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
    
**LINK LAPORAN :** https://itsseraa.github.io/Tugas-kelompok-2/Laporan_RPL_Kelompok2_CRF.pdf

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
## Change Request Form (CRF) — Formulir Resmi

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

**LINK CRF :** https://itsseraa.github.io/Tugas-kelompok-2/

## Alur Pengelolaan Change Request pada SIFIN (6 Tahap)

> **Catatan:** Bagian ini merupakan tambahan baru yang belum ada di dokumen SIFIN sebelumnya.

| Tahap | Aktivitas pada SIFIN | Pelaku |
| :--- | :--- | :--- |
| **1. Pengajuan** | Pengguna/unit gudang mengisi CRF (apa, mengapa, dampak) — contoh: `CR-03` & `CR-04` notifikasi stok. | Pemohon (Irawati) |
| **2. Analisis Dampak** | Tim menilai dampak teknis (*query*, UI AdminLTE), biaya (nihil), waktu (5+2 hari), risiko (rendah). Hasil dicatat di *Impact Analysis Document*. | Tim Pengembang |
| **3. Persetujuan** | CAB (dosen pembimbing + ketua tim) memutuskan diterima/ditolak/ditunda. `CR-03` & `CR-04` diterima untuk `v1.3.0`. | CAB |
| **4. Implementasi** | Perubahan dikerjakan di *branch* terpisah (`feature/notifikasi`), diuji fungsional (notifikasi muncul saat stok < minimum dan = 0). | Anggota tim (Auly, Zaskya) |
| **5. Pelepasan** | Fitur dirilis sebagai `v1.3.0` (MINOR — fitur baru, kompatibel) dengan *Release Notes* & `CHANGELOG`. | Tim QA |
| **6. Penutupan** | `CR-03` & `CR-04` ditutup, dicatat di *Maintenance Log* dan `CHANGELOG`. | Tim |

## Peran CAB (*Change Advisory Board*) pada SIFIN

> **Catatan:** Bagian ini merupakan tambahan baru; dokumen PDF menekankan CAB, sedangkan SIFIN belum menyebutnya.

### Struktur CAB SIFIN (Kelompok 2)

| Peran | Anggota | Tugas |
| :--- | :--- | :--- |
| **Ketua CAB** | Fajar Sidqi S.Kom., M.Kom (Dosen Pembimbing) | Menyetujui/menolak/menunda CR, menilai kelayakan akademik & teknis |
| **Anggota** | M. Farma Chaniago (Ketua Tim) | Menilai dampak teknis & jadwal |
| **Anggota** | Auly Bunga Fitrah | Menilai dampak UI/UX & pengujian |
| **Anggota** | Irawati | Menyusun CRF & analisis dampak |
| **Anggota** | Zaskya Raika Rahma | Verifikasi implementasi & dokumentasi |

**Keputusan CAB untuk siklus `v1.3.0`:**
* `CR-03` (notifikasi stok menipis) → **Diterima**
* `CR-04` (notifikasi barang habis) → **Diterima**
* Keduanya digabung dalam satu rilis `v1.3.0`.

## *Impact Analysis Document* — Ringkasan

> **Catatan:** Bagian ini merupakan tambahan baru; dokumen PDF menyebut dokumen ini, sedangkan SIFIN belum memilikinya.

### Impact Analysis — CR-03 & CR-04 (Rilis `v1.3.0`)

| Aspek | Dampak |
| :--- | :--- |
| **Teknis** | Penambahan *query* `SELECT ... WHERE stok < minimum` dan `WHERE stok = 0`; komponen notifikasi pada *dashboard* AdminLTE; tidak mengubah skema tabel transaksi. |
| **Biaya** | Nihil (seluruh teknologi *open source*: PHP, MySQL, AdminLTE). |
| **Waktu** | 7 hari kerja total (5 hari `CR-03` + 2 hari `CR-04`). |
| **Risiko** | Rendah — fitur aditif, tidak *breaking change*; perlu uji regresi *dashboard* & *login*. |
| **Kompatibilitas** | Tidak ada perubahan yang merusak; pengguna tidak perlu mengubah data. Versi naik MINOR: `v1.2.0` → `v1.3.0`. |

## *Maintenance Log* SIFIN

> **Catatan:** Bagian ini merupakan tambahan baru; dokumen PDF mencontohkan *Maintenance Log*, sedangkan SIFIN belum memilikinya.

### Maintenance Log — SIFIN (Kelompok 2)

| Tanggal | Jenis | Deskripsi | Pelaku | Versi |
| :--- | :--- | :--- | :--- | :--- |
| `2026-11-xx` | Perfective | Rilis awal: *login*, *dashboard*, data barang, kategori, supplier, lokasi, pengguna, transaksi masuk/keluar, peminjaman, pengembalian | Tim | `v1.0.0` |
| `2026-11-xx` | Perfective | Penambahan menu laporan inventori (barang, kategori, supplier, lokasi, pengguna, peminjam, barang masuk/keluar, peminjaman) | Tim | `v1.1.0` |
| `2026-12-09` | Perfective | Penambahan fitur pengelolaan data peminjam + ekspor laporan PDF | Tim | `v1.2.0` |
| `2026-12-10` | Perfective | Pengajuan `CR-03` & `CR-04` (notifikasi stok menipis & habis) — disetujui CAB | Irawati | — |
| `2026-12-xx` *(rencana)* | Perfective | Implementasi notifikasi lonceng *dashboard* | Tim | `v1.3.0` |
| `2026-xx-xx` *(rencana)* | Corrective | Perbaikan *bug* pasca-fitur notifikasi | Tim | `v1.3.1` |

> **Manfaat:** Menjadi dasar analisis tren (mayoritas pemeliharaan SIFIN bersifat *perfective*), bahan evaluasi, dan bukti audit perubahan sistem.

## *Deployment Checklist* — Rilis `v1.2.0` (Yang Sudah Dilakukan)

> **Catatan:** Bagian ini merupakan tambahan baru; dokumen PDF mencontohkan *checklist*, sedangkan SIFIN hanya punya narasi *"Rencana Pelepasan"*.

### Deployment Checklist — SIFIN `v1.2.0`

| No | Langkah | PIC | Status |
| :---: | :--- | :--- | :---: |
| 1 | *Backup* database & kode produksi | M. Farma Chaniago | `[x]` |
| 2 | *Freeze* kode di *branch* `main` | M. Farma Chaniago | `[x]` |
| 3 | Jalankan migrasi database (jika ada) | M. Farma Chaniago | `[x]` |
| 4 | *Deploy* kode ke server (Laragon lokal) | Auly Bunga Fitrah | `[x]` |
| 5 | Verifikasi halaman utama & *login* | Zaskya Raika Rahma | `[x]` |
| 6 | Uji alur peminjaman, data peminjam & laporan PDF | Zaskya Raika Rahma | `[x]` |
| 7 | Pantau *log error* 24 jam | Auly Bunga Fitrah | `[x]` |

## *Rollback Plan* — Rilis `v1.2.0`

> **Catatan:** Bagian ini merupakan tambahan baru; dokumen PDF menekankan *rollback plan*, sedangkan SIFIN belum memilikinya.

### Rollback Plan — SIFIN `v1.2.0`

| Aspek | Ketentuan |
| :--- | :--- |
| **Pemicu *Rollback*** | *Error* kritis > 5% pengguna, data korup, atau kegagalan verifikasi *login*/laporan. |
| **Langkah** | (1) Hentikan layanan; (2) Pulihkan *backup* database; (3) *Deploy* ulang kode `v1.1.0`; (4) Verifikasi *login* & laporan; (5) Umumkan ke pengguna. |
| **Batas Waktu** | Maksimal 30 menit sejak pemicu terdeteksi. |
| **Catatan Teknis** | Karena SIFIN berjalan di Laragon lokal, *rollback* dilakukan dengan *restore* folder proyek + *import backup* `.sql`. |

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
