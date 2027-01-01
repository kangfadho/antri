# PRD ANTRI — Aplikasi Administrasi dan Notifikasi Terpadu Perizinan Santri

Versi 1.0 · Status: Draft · Platform: Web Application · Pengguna: Pengurus dan pengelola pondok pesantren

## 1. Ringkasan Produk

ANTRI adalah aplikasi berbasis web untuk membantu administrasi perizinan santri di lingkungan pondok pesantren. Aplikasi ini menggantikan atau mengurangi pencatatan manual agar data perizinan lebih terstruktur, mudah ditelusuri, dan dapat dipantau oleh pihak yang berwenang. Fokusnya pada pencatatan, pengelolaan, pemantauan, dan pelaporan perizinan santri.

## 2. Latar Belakang Masalah

Pencatatan perizinan secara manual berpotensi menimbulkan masalah berikut:

- Data perizinan sulit ditelusuri kembali.
- Riwayat perizinan santri tidak terdokumentasi secara terpusat.
- Pengurus membutuhkan waktu untuk merekap data.
- Pimpinan pondok membutuhkan informasi dan laporan perizinan.
- Pemantauan status perizinan kurang praktis.

## 3. Tujuan Produk

1. Mendigitalisasi proses administrasi perizinan santri.
2. Mempermudah Pengurus Keamanan dalam mencatat perizinan.
3. Menyimpan riwayat perizinan santri secara terstruktur.
4. Mempermudah pemantauan status perizinan.
5. Menyediakan laporan perizinan bagi Ketua Pondok.
6. Menerapkan hak akses berdasarkan peran pengguna.

## 4. Ruang Lingkup Produk

### 4.1 Fitur yang Termasuk

- Autentikasi dan login pengguna.
- Manajemen akun pengguna.
- Pengelolaan data santri.
- Pencatatan perizinan santri.
- Pengelolaan jenis perizinan.
- Pemantauan status perizinan.
- Riwayat perizinan santri.
- Laporan perizinan.
- Notifikasi terkait perizinan (mekanisme TBD).

### 4.2 Di Luar Ruang Lingkup

Sistem ini tidak ditujukan untuk menggantikan administrasi keuangan pondok maupun sistem akademik. ANTRI juga merupakan proyek terpisah dari SIMPONtren.

## 5. Aktor dan Hak Akses

| Aktor | Peran | Tanggung jawab |
| --- | --- | --- |
| Admin | Pengelolaan sistem | Login; mengelola akun pengguna; mengelola data master sesuai kewenangan; mengelola data santri (perlu dikonfirmasi); mengakses fitur administrasi sistem |
| Pengurus Keamanan | Aktor utama pencatatan perizinan | Login; melihat data santri; mencatat perizinan; memilih jenis perizinan; mengelola informasi perizinan; memperbarui status sesuai prosedur; melihat riwayat |
| Ketua Pondok | Pengawasan | Login; melihat data dan laporan perizinan; memantau aktivitas perizinan. Tidak melakukan pencatatan |

## 6. Jenis Perizinan

### 6.1 Izin Keluar Sementara

Izin meninggalkan lingkungan pondok dalam waktu sementara, misalnya membeli kebutuhan, potong rambut, atau keperluan lain yang diperbolehkan pondok.

- Santri hanya keluar sementara.
- Batas waktu kembali dapat fleksibel sesuai keperluan.
- Umumnya tidak memerlukan pencatatan nomor telepon atau konfirmasi orang tua.

### 6.2 Izin Pulang

Izin meninggalkan pondok dan pulang ke rumah dalam periode tertentu.

- Memiliki informasi tujuan atau alamat rumah.
- Memiliki tanggal dan waktu kepulangan.
- Memiliki tanggal atau waktu rencana kembali.
- Persyaratan dan konfirmasi wali masih perlu ditentukan.

## 7. Kebutuhan Fungsional

| ID | Kebutuhan |
| --- | --- |
| FR-01 | Sistem menyediakan fitur login dan autentikasi pengguna. |
| FR-02 | Sistem membedakan hak akses berdasarkan peran pengguna. |
| FR-03 | Admin dapat mengelola akun pengguna. |
| FR-04 | Sistem menyediakan pengelolaan data santri sesuai hak akses. |
| FR-05 | Pengurus Keamanan dapat mencatat perizinan santri. |
| FR-06 | Sistem dapat menyimpan jenis perizinan. |
| FR-07 | Sistem dapat menyimpan tanggal dan informasi perizinan. |
| FR-08 | Sistem dapat menyimpan status perizinan. |
| FR-09 | Sistem menyediakan riwayat perizinan santri. |
| FR-10 | Ketua Pondok dapat melihat laporan perizinan. |
| FR-11 | Sistem dapat menampilkan data perizinan berdasarkan kriteria tertentu. |
| FR-12 | Sistem mencatat pengguna yang melakukan pencatatan perizinan. |

## 8. Kebutuhan Nonfungsional

### 8.1 Keamanan

- Password disimpan dalam bentuk hash.
- Pengguna hanya dapat mengakses fitur sesuai hak aksesnya.
- Halaman tertentu dilindungi autentikasi.
- Data perizinan tidak dapat diubah oleh pengguna tanpa kewenangan.

### 8.2 Kemudahan Penggunaan

- Antarmuka mudah dipahami pengurus.
- Formulir pencatatan dibuat sederhana.
- Informasi perizinan ditampilkan secara terstruktur.

### 8.3 Kinerja

- Sistem menampilkan data perizinan secara efisien.
- Data tersimpan dalam basis data terpusat.

### 8.4 Kompatibilitas

- Aplikasi dapat diakses melalui browser.
- Tampilan mendukung perangkat desktop dan mobile.

## 9. Aturan Bisnis

1. Setiap pencatatan perizinan berkaitan dengan satu data santri.
2. Setiap perizinan dicatat oleh satu pengguna yang berwenang.
3. Satu santri dapat memiliki banyak riwayat perizinan.
4. Satu Pengurus Keamanan dapat mencatat banyak perizinan.
5. Ketua Pondok hanya berwenang melihat laporan.
6. Jenis perizinan dibedakan menjadi izin keluar sementara dan izin pulang.
7. Status perizinan harus dapat diketahui dari data yang tersimpan.

Aturan perubahan status, pembatalan izin, dan keterlambatan kembali masih perlu ditentukan.

## 10. Gambaran Data Utama

| Entitas | Fungsi | Atribut awal |
| --- | --- | --- |
| Users | Akun pengguna aplikasi | id, nama, username, password, role |
| Santri | Informasi santri | id, nis, nama, kelas |
| Perizinan | Catatan perizinan santri | id, santri\_id, user\_id, jenis\_izin, tanggal\_izin, status |

Ini rancangan awal, belum ERD final. Atribut tambahan ditentukan berdasarkan kebutuhan setiap jenis perizinan.

## 11. Alur Umum Sistem

1. Pengguna membuka aplikasi.
2. Pengguna login.
3. Sistem memverifikasi akun dan menentukan hak akses.
4. Pengguna masuk ke dashboard sesuai perannya.
5. Pengurus Keamanan memilih data santri.
6. Pengurus Keamanan mengisi formulir perizinan.
7. Sistem menyimpan data perizinan.
8. Data perizinan dilihat dan dipantau sesuai hak akses.
9. Ketua Pondok melihat laporan perizinan.

## 12. Teknologi Pengembangan

- Backend: Laravel (PHP)
- Database: MySQL
- Frontend: Blade dan teknologi frontend pendukung
- Platform: Web Application
- Development environment: Laragon

Versi teknologi dan library tambahan dapat disesuaikan selama pengembangan.

## 13. Hal yang Belum Diputuskan (TBD)

Poin berikut belum menjadi keputusan final.

1. Apakah Admin dapat mengelola data santri atau hanya akun pengguna?
2. Apakah izin pulang memerlukan persetujuan wali?
3. Apakah setiap jenis izin memiliki alur persetujuan berbeda?
4. Apa saja status perizinan yang digunakan?
5. Bagaimana mekanisme pencatatan santri yang sudah kembali?
6. Apakah sistem menyediakan notifikasi otomatis?
7. Bagaimana format dan periode laporan perizinan?
8. Apakah data santri dimasukkan manual atau melalui impor data?

## 14. Panduan untuk AI yang Membantu Pengembangan

1. Pahami ANTRI sebagai aplikasi administrasi perizinan santri, bukan aplikasi keuangan atau akademik.
2. Jangan mencampurkan kebutuhan ANTRI dengan proyek SIMPONtren.
3. Gunakan PRD ini sebagai konteks utama pengembangan.
4. Jangan membuat fitur baru tanpa alasan kebutuhan yang jelas.
5. Jangan menganggap bagian TBD sebagai keputusan final.
6. Jika ada informasi yang belum jelas, tanyakan dahulu kepada pemilik proyek.
7. Saat membantu membuat ERD, pastikan relasi dan foreign key sesuai aturan bisnis.
8. Saat membantu coding Laravel, jelaskan fungsi kode dan alasan penggunaannya.
9. Kembangkan secara bertahap, jangan langsung membuat seluruh aplikasi.
10. Jaga konsistensi antara PRD, use case diagram, activity diagram, ERD, dan implementasi.

Dokumen ini menjadi referensi awal pengembangan ANTRI. Perubahan kebutuhan harus dicatat dan disesuaikan pada rancangan berikutnya.
