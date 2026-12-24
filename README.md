# Collegetivity

Collegetivity adalah website workspace untuk mahasiswa yang dibuat dengan Laravel 8. Jadwal kuliah, catatan, tugas, bookmark, foto dan file kamu tersimpan di satu tempat. Tampilannya berbahasa Indonesia.

![Halaman utama Collegetivity](https://user-images.githubusercontent.com/46257169/171705042-12da6cff-6118-45f9-9349-04d9704ca12a.png)

## Status

Desember 2026: repo ini disimpan online sebagai referensi, tidak dikembangkan secara aktif, dan mungkin dikerjakan ulang nanti. Kodenya ditulis pada Oktober dan November 2021. Setelah itu, yang berubah hanya README, lisensi dan beberapa file kecil di repo.

**Jangan pasang aplikasi ini online apa adanya.** Beberapa pengecekan akses belum ada, belum semua input dari pengguna dibersihkan, dan Laravel 8 sudah tidak mendapat update keamanan sejak Januari 2023. Pakai di komputer kamu sendiri untuk belajar.

## Fitur

Tersimpan per akun:

- Jadwal Pelajaran: tambah, edit dan hapus mata kuliah lengkap dengan dosen, hari, waktu, kelas dan SKS
- Catatan: tulis catatan di text editor, bisa ditambah gambar
- To-do list: tambah tugas dan tandai sebagai selesai. Tugas yang selesai langsung terhapus dari daftar
- Bookmark: simpan link dengan judul dan deskripsi
- Galeri Foto: upload, lihat, download dan hapus foto
- File Manager: upload gambar, PDF dan file teks, di folder kamu sendiri atau di folder bersama yang dipakai semua akun

Yang juga ada di aplikasi:

- Halaman publik, pendaftaran akun, login dan dashboard yang menampilkan jadwal, catatan dan tugas kamu
- Halaman kalender yang hanya menampilkan tanggal
- Dua halaman berisi link ke website jurnal dan e-book
- Halaman whiteboard, audio relaxation, pomodoro timer dan virtual meeting. Isinya website milik orang lain yang ditampilkan di dalam frame, bukan fitur dari kode ini

## Dibuat dengan

- PHP dan Laravel 8.73.0, dengan Laravel Breeze 1.4.3 untuk login
- MySQL
- UniSharp Laravel Filemanager 2.3.0 dan Intervention Image 2.7.0
- Bootstrap 4.5 dan 4.6, dari template Cuba dan Landio di `public/`

## Cara install dan menjalankan di local

Yang kamu butuhkan:

- PHP 8.0 atau 8.1. Versi package yang dikunci di project ini tidak bisa di-install di PHP 8.2 atau yang lebih baru
- Ekstensi PHP `exif`, `fileinfo`, `gd`, `imagick` dan `pdo_mysql`. Di XAMPP, mungkin kamu perlu mengaktifkan `gd` di `php.ini`
- Composer 2 dan MySQL (boleh pakai XAMPP atau Laragon)
- Koneksi internet, karena beberapa font dan script dimuat dari website lain

Node.js tidak diperlukan. File CSS dan JavaScript-nya sudah ada di repo.

1. Clone kodenya dan install package-nya.

```bash
git clone https://github.com/syauqi/collegetivity.git
cd collegetivity
composer install
```

Kalau `imagick` tidak bisa di-install, pakai command di bawah ini. Aplikasi ini membuat thumbnail dengan `gd`.

```bash
composer install --ignore-platform-req=ext-imagick
```

Di macOS dan Windows, `composer install` bisa berhenti dengan error di bagian paling akhir, karena script terakhirnya memakai command Linux. Saat itu semua package sudah ter-install, jadi kamu bisa lanjut.

2. Buat file pengaturan dan app key. Di CMD Windows, ketik `copy` sebagai pengganti `cp`.

```bash
cp .env.example .env
php artisan key:generate
```

3. Buat database MySQL kosong bernama `collegetivity`. Lalu buka `.env`, ubah `APP_URL` dan cek baris database-nya. File manager memakai `APP_URL` untuk membuat link.

```ini
APP_URL=http://127.0.0.1:8000
DB_DATABASE=collegetivity
DB_USERNAME=root
DB_PASSWORD=
```

4. Buat tabelnya dan hubungkan folder upload. Di Linux, link ini mungkin sudah dibuat oleh Composer. Kalau muncul pesan bahwa link sudah ada, tidak masalah.

```bash
php artisan migrate
php artisan storage:link
```

5. Jalankan aplikasinya.

```bash
php artisan serve
```

Buka http://127.0.0.1:8000/register dan buat akun baru. Tidak ada akun contoh.

## Keterbatasan

- File yang di-upload masuk ke folder publik. Jangan simpan dokumen pribadi di aplikasi ini.
- Tugas, bookmark dan foto bisa ditambah dan dihapus, tetapi tidak bisa diedit.
- Link bookmark maksimal 42 karakter.
- Gambar default untuk catatan tidak ada di repo. Taruh gambar kamu sendiri di `storage/app/public/images/thumbnail-default.jpg`. Kalau kamu mengedit catatan tanpa memilih gambar lagi, gambarnya kembali ke default.
- Website yang ditampilkan di dalam frame bisa berhenti berfungsi kapan saja. Pada Desember 2026, website Moodly sedang mati, dan LifeAt tidak mengizinkan website lain menampilkannya di dalam frame.
- Beberapa foto profil diambil dari layanan luar yang tidak merespons pada Desember 2026. Beberapa link jurnal juga sudah mati.

## Kredit

- Template Cuba Admin oleh Pixelstrap, untuk dashboard
- Template Landio oleh WebTend, untuk halaman publik
- [Laravel Filemanager](https://github.com/UniSharp/laravel-filemanager) oleh UniSharp
- Website yang ditampilkan di dalam frame: Witeboard, Pomofocus, LifeAt, Moodly, Shhhnoise, Poolsuite dan SkyOffice
- Dibuat oleh Syauqizaidan Khairan Khalaf

## Dukungan

Kalau project ini membantu kamu, kamu bisa mendukung saya di Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## Lisensi

Kode buatan saya sendiri memakai [lisensi MIT](LICENSE).

Lisensi MIT tidak mencakup template Cuba dan Landio, termasuk gambar, font dan library bawaannya. Semuanya tetap mengikuti lisensinya masing-masing. Kalau kamu ingin memakai ulang project ini, urus sendiri lisensi template-nya atau ganti dengan template lain.
