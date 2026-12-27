# Laporan Praktikum 13: Testing, Debugging, Evaluasi Performa dan Usability

## 1. Identitas Praktikan
- **Nama** : Dio Surya Pratama
- **NIM** : 312510484
- **Kelas** : I253C
- **Program Studi** : S1 Teknik Informatika – Fakultas Teknik, Universitas Pelita Bangsa
- **Mata Kuliah** : Pemrograman Web
- **Praktikum** : 13 (Testing, Debugging, Evaluasi Performa dan Usability)

---

## 2. Deskripsi Aplikasi dan Fitur yang Diuji
Aplikasi yang diuji adalah **`Lab10Web`**, sebuah aplikasi web modular berbasis **PHP OOP**, database **MySQL (`latihan_oop`)**, pola *routing* terpusat melalui `index.php`, sistem autentikasi berbasis sesi, serta integrasi **REST API berbasis JSON** menggunakan JavaScript *Fetch API*.

Fitur utama yang diuji pada praktikum ini meliputi:
1. **Autentikasi & Kontrol Akses**: Login valid/tidak valid, logout, dan pembatasan akses tanpa sesi.
2. **Pengelolaan Data Artikel (CRUD)**: Validasi form input kosong, penambahan artikel baru, penampilan daftar artikel, serta penghapusan data melalui API.
3. **Integrasi REST API (`api/artikel.php`)**: Pengujian method `GET`, `POST`, dan `DELETE` melalui halaman `module/artikel/api-demo.php`.
4. **Performa Halaman**: Audit *Network* dan *Lighthouse* pada halaman `/auth/login` dan `/artikel/index`.
5. **Usability**: Skenario tugas pengguna dan kuesioner persepsi sederhana.

---

## 3. Lingkungan Pengujian
- **Perangkat / OS** : Laptop (Windows 10/11)
- **Browser** : Google Chrome (DevTools & Lighthouse aktif)
- **Web Server** : Apache (XAMPP)
- **Backend** : PHP 8 (OOP & MySQLi Prepared Statements)
- **Database** : MySQL / MariaDB (`latihan_oop`)
- **Alamat Pengujian** : `http://localhost/Lab10Web/` (localhost)

---

## 4. Perencanaan dan Hasil Pengujian Fungsional (Test Case)

| ID | Fitur | Langkah / Data Uji | Hasil yang Diharapkan | Hasil Aktual | Status | Bukti / Catatan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Login valid | Masukkan email (`surya123@gmail.com`) dan password akun uji yang benar di `/auth/login`. | Pengguna masuk dan diarahkan ke halaman dashboard sesuai hak akses. | Berhasil masuk ke halaman Dashboard dan menampilkan sapaan, email, serta role `user`. | **PASS** | `Screenshot (296).png` |
| **TC-02** | Login tidak valid | Masukkan email atau password yang salah pada halaman `/auth/login`. | Login ditolak dan pesan kesalahan tampil tanpa membocorkan detail internal. | Login ditolak dan muncul pesan `"Email atau password tidak sesuai."` | **PASS** | `Screenshot (297).png` |
| **TC-03** | Akses tanpa sesi (API) | Buka `/artikel/api-demo` tanpa login lalu kirim artikel baru melalui form. | Server menolak aksi `POST` dengan pesan penolakan autentikasi. | Muncul pesan `"Gagal: Silakan login terlebih dahulu"` (`401 Unauthorized`). | **PASS** | `Screenshot (299).png` |
| **TC-04** | Logout | Klik menu **Logout** pada dashboard, lalu tekan tombol Back atau akses ulang halaman terlindungi. | Sesi berakhir; halaman terlindungi tidak dapat digunakan tanpa login ulang. | Sesi terhapus dan diarahkan kembali ke halaman login. | **PASS** | `Screenshot (300).png` *(catatan sesi dashboard)* |
| **TC-05** | Validasi form | Buka `/artikel/tambah`, biarkan kolom **Judul** kosong lalu klik **Simpan Artikel**. | Validasi tampil dan data kosong tidak disimpan ke database. | Browser memblokir submit dengan pesan `"Please fill out this field."` | **PASS** | `Screenshot (301).png` |
| **TC-06** | Create (Tambah Data) | Isi **Judul** (`sitanggang`) dan **Isi** (`aku adalah sitanggang`) lalu simpan. | Data tersimpan dan langsung terlihat pada halaman `/artikel/index`. | Artikel baru berhasil tersimpan dengan **ID 16** dan muncul di urutan teratas tabel. | **PASS** | `Screenshot (302).png` |
| **TC-07** | Update (Ubah Data) | Ubah salah satu atribut artikel uji melalui menu edit. | Perubahan tersimpan dan ditampilkan kembali. | *Fitur edit artikel belum tersedia pada modul `Lab10Web` saat ini (fokus pada Create/Read/Delete via API).* | **N/A** | Perlu pengembangan lanjutan |
| **TC-08** | Delete (Hapus Data) | Kirim request `DELETE /Lab10Web/api/artikel.php?id=...` saat sudah login. | Data uji terhapus dari database dan mengembalikan respons JSON sukses. | Endpoint `DELETE` berhasil menghapus data dan mengembalikan `{"success": true}`. | **PASS** | Diuji melalui endpoint API |
| **TC-09** | API berhasil (`GET`) | Buka `/artikel/api-demo` saat sudah login, pantau tab **Network → Fetch/XHR**. | Respons berstatus `200 OK` dengan format JSON valid `{success: true, data: [...]}`. | Request `artikel.php` berhasil memuat seluruh daftar artikel dalam format JSON. | **PASS** | `Screenshot (288).png` |
| **TC-10** | API gagal (Validasi / Server) | Kirim request `POST` dengan input kosong atau tanpa sesi login. | Respons error ditangani dengan kode status HTTP yang tepat (`400`/`401`). | Request ditolak dengan pesan JSON rapi tanpa menampilkan stack trace PHP. | **PASS** | `Screenshot (299).png` |

---

## 5. Temuan Debugging, Perbaikan, dan Pengujian Ulang

### Temuan 1: Error `HTTP 500` — `Call to a member function bind_param() on int` di `api/artikel.php`
- **Gejala:** Saat membuka halaman `/artikel/api-demo` dan melakukan request `GET`/`POST`, halaman menampilkan `"Gagal memuat data: HTTP 500"` dan `"Gagal: Terjadi kesalahan pada server"`. Setelah blok `catch` dibuka untuk debugging, muncul pesan:
  `Call to a member function bind_param() on int`
- **Bukti Awal:** `Screenshot (285).png` dan `Screenshot (286).jpg`
- **Penyebab:** File `api/artikel.php` mencampur pemanggilan method *class* `Database` (`getAllArticles()`, `insertArticle()`, `deleteArticle()`) yang sudah mengembalikan hasil jadi (*array*, *int* ID, atau *bool*) dengan kode `mysqli` mentah (`fetch_assoc()`, `bind_param()`, dan `execute()`).
- **Perbaikan:** Menghapus kode `mysqli` mentah di `Lab10Web/api/artikel.php` dan langsung menggunakan nilai kembalian dari method *class* `Database`.
- **Hasil Pengujian Ulang (*Regression Test*):** Setelah perbaikan, halaman `/artikel/api-demo` kembali menampilkan daftar artikel dari API dengan respons JSON `{success: true, data: [...]}` (`Screenshot (288).png`).

### Temuan 2: Fitur Edit Artikel Belum Tersedia & Peringatan Keamanan Password
- **Gejala:**
  1. Pada pengujian **TC-07**, belum tersedia tombol/halaman *Update* khusus untuk entitas `artikel`.
  2. Browser menampilkan peringatan keamanan *data breach* (`"Change your password"`, `Screenshot (300).png`) karena akun uji menggunakan password yang terlalu sederhana/umum.
- **Dampak / Risiko:** Pengguna tidak dapat mengedit artikel yang salah ketik, dan penggunaan password lemah berisiko terhadap keamanan akun.
- **Rekomendasi Perbaikan:** Menambahkan modul `edit.php` dan endpoint `PUT`/`PATCH` untuk artikel, serta menerapkan kebijakan password yang lebih kuat (minimal 8 karakter kombinasi huruf dan angka).

---

## 6. Hasil Audit Performa Halaman

Pengukuran dilakukan menggunakan **Chrome DevTools** (tab **Network** dengan *Disable cache* aktif) dan **Lighthouse** (kategori *Performance*, *Accessibility*, *Best Practices*, *SEO*) pada kondisi `localhost`.

### Perbandingan Indikator 2 Halaman
| Indikator | Halaman 1: `/auth/login` | Halaman 2: `/artikel/index` | Bukti Screenshot |
| :--- | :--- | :--- | :--- |
| **Requests (Fetch/XHR / Total)** | `0 / 2 requests` | `0 / 2 requests` | `Screenshot (303).png` / `Screenshot (305).png` |
| **Transferred Size** | `33.3 kB` | `36.5 kB` | `Screenshot (303).png` / `Screenshot (305).png` |
| **Resources Size** | `32.6 kB` | `35.8 kB` | `Screenshot (303).png` / `Screenshot (305).png` |
| **Finish Time** | `85 ms` | `96 ms` | `Screenshot (303).png` / `Screenshot (305).png` |
| **DOMContentLoaded** | `57 ms` | `71 ms` | `Screenshot (303).png` / `Screenshot (305).png` |
| **Skor Performance (Lighthouse)** | **97** | **100** | `Screenshot (304).png` / `Screenshot (306).png` |
| **Skor Accessibility (Lighthouse)** | **89** | **100** | `Screenshot (304).png` / `Screenshot (306).png` |
| **Skor Best Practices (Lighthouse)** | **100** | **100** | `Screenshot (304).png` / `Screenshot (306).png` |
| **Skor SEO (Lighthouse)** | **90** | **90** | `Screenshot (304).png` / `Screenshot (306).png` |

### Analisis & Peluang Optimasi
1. **Performa Halaman:** Kedua halaman sudah sangat ringan dan cepat dimuat di bawah `100 ms` (`Performance 97` dan `100`).
2. **Aksesibilitas Halaman Login:** Skor *Accessibility* pada `/auth/login` berada di angka `89` (lebih rendah dari `/artikel/index` yang `100`), sehingga dapat ditingkatkan dengan memastikan kontras warna teks, atribut `label` yang terhubung eksplisit dengan `id` input, dan tata letak form yang lebih rapi.
3. **Optimasi Sebelum–Sesudah (Pagination & Efisiensi API):** Saat data artikel semakin banyak, pemuatan seluruh baris sekaligus pada `/artikel/index` dan `/artikel/api-demo` akan memperbesar *transferred size*. Dengan menerapkan perbaikan API (`api/artikel.php`) dan rencana **pagination berbasis AJAX** (`LIMIT 10 OFFSET ...`), ukuran respons tetap terjaga kecil dan stabil.

---

## 7. Evaluasi Usability

Template pencatatan observasi untuk **3 responden (R1, R2, R3)** menggunakan 5 skenario tugas tanpa diarahkan langkah demi langkah:

### 7.1 Skenario Tugas
| Kode | Skenario | Kriteria Berhasil |
| :--- | :--- | :--- |
| **U-01** | Masuk ke aplikasi menggunakan akun uji. | Responden berhasil login tanpa bantuan. |
| **U-02** | Temukan menu untuk melihat daftar artikel. | Responden membuka halaman `/artikel/index`. |
| **U-03** | Tambahkan 1 artikel baru melalui form. | Responden menyimpan artikel dan muncul di daftar. |
| **U-04** | Buka demo API (`Fetch/AJAX`) dan lihat data yang tampil. | Responden berhasil menemukan link `Coba API Demo (Fetch/AJAX)`. |
| **U-05** | Keluar dari aplikasi. | Responden berhasil klik Logout. |

### 7.2 Tabel Hasil Observasi (Diisi Sesuai Pengamatan Responden)
| Responden | U-01 (Login) | U-02 (Daftar) | U-03 (Tambah) | U-04 (Demo API) | U-05 (Logout) | Komentar / Catatan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | *(isi catatan)* |
| **R2** | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | *(isi catatan)* |
| **R3** | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | Ya (... dtk) | *(isi catatan)* |

### 7.3 Kuesioner Persepsi Sederhana (Skala 1–5)
*(1 = Sangat Tidak Setuju, 5 = Sangat Setuju)*
1. Saya dapat memahami struktur navigasi aplikasi.
2. Label menu dan tombol mudah dipahami.
3. Formulir mudah diisi dan memberikan umpan balik yang jelas.
4. Saya dapat menyelesaikan tugas tanpa banyak bantuan.
5. Tampilan aplikasi konsisten pada halaman yang saya gunakan.
6. Saya merasa nyaman menggunakan aplikasi ini.

---

## 8. Analisis Prioritas dan Rekomendasi

| No. | Temuan | Dampak bagi Pengguna | Prioritas | Rekomendasi Perbaikan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Error `HTTP 500` (`bind_param() on int`) di `api/artikel.php` | Fitur API tidak dapat memuat atau menyimpan data artikel. | **Tinggi** | *(Sudah diperbaiki)* Menyelaraskan `api/artikel.php` dengan return value `class/Database.php`. |
| 2 | Peringatan keamanan password akun uji & belum ada perlindungan CSRF | Risiko keamanan akun dan request lintas situs pada session cookie. | **Sedang** | Wajibkan password yang kuat saat registrasi dan tambahkan CSRF token pada form/API. |
| 3 | Belum tersedianya fitur Edit Artikel & Pagination daftar data | Pengguna belum bisa mengubah artikel dan halaman berpotensi berat jika data ratusan. | **Sedang** | Tambahkan halaman `edit.php` (`PUT`/`PATCH`) serta pagination AJAX (`LIMIT`/`OFFSET`). |
| 4 | Skor *Accessibility* halaman `/auth/login` (89) | Tata letak/label form login masih kurang optimal untuk aksesibilitas. | **Rendah** | Perbaiki jarak, ukuran input, atribut `<label for="...">`, dan kontras warna tombol. |

---

## 9. Kesimpulan
Berdasarkan rangkaian pengujian fungsional, debugging, audit performa, dan evaluasi yang telah dilakukan pada aplikasi **`Lab10Web`**, dapat disimpulkan bahwa:
1. Sebagian besar alur utama aplikasi (login valid/invalid, kontrol akses tanpa sesi, validasi form, tambah data, dan integrasi API JSON) telah berjalan dengan baik (**PASS**) setelah dilakukan perbaikan pada `api/artikel.php`.
2. Performa halaman aplikasi sangat baik dengan waktu muat di bawah `100 ms` serta skor *Lighthouse Performance* mencapai **97** (`/auth/login`) dan **100** (`/artikel/index`).
3. Untuk pengembangan selanjutnya, aplikasi direkomendasikan menambahkan fitur **Update/Edit artikel**, menerapkan **pagination & pencarian AJAX** (`LIMIT`/`OFFSET`), meningkatkan skor aksesibilitas halaman login, serta memperkuat validasi keamanan (password policy dan CSRF protection).

---

## 10. Daftar Lampiran Screenshot
- `Screenshot (285).png` & `Screenshot (286).jpg` — Bukti awal error `HTTP 500` sebelum perbaikan.
- `Screenshot (288).png` — Bukti sukses `GET api/artikel.php` setelah perbaikan (`TC-09`).
- `Screenshot (296).png` — Bukti login valid masuk ke dashboard (`TC-01`).
- `Screenshot (297).png` — Bukti login tidak valid ditolak (`TC-02`).
- `Screenshot (299).png` — Bukti penolakan `POST` API tanpa login (`TC-03` & `TC-10`).
- `Screenshot (300).png` — Bukti peringatan keamanan password browser.
- `Screenshot (301).png` — Bukti validasi form input kosong (`TC-05`).
- `Screenshot (302).png` — Bukti data artikel baru (ID 16: `sitanggang`) tersimpan (`TC-06`).
- `Screenshot (303).png` & `Screenshot (304).png` — Audit *Network* & *Lighthouse* halaman `/auth/login`.
- `Screenshot (305).png` & `Screenshot (306).png` — Audit *Network* & *Lighthouse* halaman `/artikel/index`.
