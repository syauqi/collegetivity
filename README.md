# Collegetivity

Collegetivity is a web workspace for university students, built with Laravel 8. It keeps a class schedule, notes, tasks, bookmarks, photos and files in one place. The interface is in Indonesian.

![Collegetivity home page](https://user-images.githubusercontent.com/46257169/171705042-12da6cff-6118-45f9-9349-04d9704ca12a.png)

## Status

December 2026: this repo is kept online as a reference. It is not actively developed, and it may be reworked later. The code was written in October and November 2021. After that, only the README, the licence and small repo files changed.

**Do not put this app online as it is.** Some access checks are missing, user input is not cleaned everywhere, and Laravel 8 stopped getting security updates in January 2023. Use it on your own computer to learn from.

## What it does

Saved per account:

- Class schedule: add, edit and delete courses with lecturer, day, time, class group and credits (SKS)
- Notes: write notes in a text editor, with an optional picture
- To-do list: add tasks and mark them as done, which removes them
- Bookmarks: save links with a title and a description
- Photo gallery: upload, view, download and delete photos
- File manager: upload images, PDF and text files, in your own folder or in a folder that all accounts share

Also in the app:

- Public pages, sign-up, login and a dashboard that shows your schedule, notes and tasks
- A calendar page that shows dates only
- Two pages with links to journal and e-book websites
- Whiteboard, relaxing audio, pomodoro timer and virtual meeting pages. These are other people's websites shown inside a frame, not features of this code

## Built with

- PHP and Laravel 8.73.0, with Laravel Breeze 1.4.3 for login
- MySQL
- UniSharp Laravel Filemanager 2.3.0 and Intervention Image 2.7.0
- Bootstrap 4.5 and 4.6, from the Cuba and Landio templates in `public/`

## Run it locally

You need:

- PHP 8.0 or 8.1. The locked packages do not install on PHP 8.2 or newer
- The PHP extensions `exif`, `fileinfo`, `gd`, `imagick` and `pdo_mysql`. In XAMPP you may have to turn on `gd` in `php.ini`
- Composer 2 and MySQL (XAMPP or Laragon is fine)
- An internet connection, because some fonts and scripts load from other sites

You do not need Node.js. The CSS and JavaScript files are already in the repo.

1. Get the code and install the packages.

```bash
git clone https://github.com/syauqi/collegetivity.git
cd collegetivity
composer install
```

If you cannot install `imagick`, use the command below. The app makes its thumbnails with `gd`.

```bash
composer install --ignore-platform-req=ext-imagick
```

On macOS and Windows, `composer install` can stop with an error at the very end. The last script uses Linux commands. The packages are already installed at that point, so you can go on.

2. Create the settings file and the app key. In Windows CMD, type `copy` in place of `cp`.

```bash
cp .env.example .env
php artisan key:generate
```

3. Create an empty MySQL database named `collegetivity`. Then open `.env`, change `APP_URL` and check the database lines. The file manager uses `APP_URL` to build its links.

```ini
APP_URL=http://127.0.0.1:8000
DB_DATABASE=collegetivity
DB_USERNAME=root
DB_PASSWORD=
```

4. Create the tables and link the upload folder. On Linux, Composer may have made the link already. A message that the link exists is fine.

```bash
php artisan migrate
php artisan storage:link
```

5. Start the app.

```bash
php artisan serve
```

Open http://127.0.0.1:8000/register and create an account. There are no sample accounts.

## Known limits

- Uploaded files go to a public folder. Do not store private documents in the app.
- Tasks, bookmarks and photos can be added and deleted, but not edited.
- A bookmark link can have 42 characters at most.
- The default picture for notes is not in the repo. Put your own at `storage/app/public/images/thumbnail-default.jpg`. If you edit a note without choosing a picture again, it goes back to the default.
- Embedded sites can stop working at any time. In December 2026 the Moodly site was down, and LifeAt does not allow other sites to show it in a frame.
- Some profile pictures come from an outside service that did not answer in December 2026. Some journal links are dead too.

## Credits

- Cuba Admin template by Pixelstrap, for the dashboard
- Landio template by WebTend, for the public pages
- [Laravel Filemanager](https://github.com/UniSharp/laravel-filemanager) by UniSharp
- Embedded sites: Witeboard, Pomofocus, LifeAt, Moodly, Shhhnoise, Poolsuite and SkyOffice
- Made by Syauqizaidan Khairan Khalaf

## Support

If this project helped you, you can support the author on Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Support on Trakteer"></a>

## License

The author's own code is under the [MIT licence](LICENSE).

The MIT licence does not cover the Cuba and Landio templates, or the images, fonts and libraries that come with them. They keep their own licences. If you want to reuse this project, get your own licence for the templates or replace them.

## Ringkasan (Bahasa Indonesia)

Collegetivity adalah workspace untuk mahasiswa yang dibuat dengan Laravel 8. Isinya jadwal kuliah, catatan, to-do list, bookmark, galeri foto dan file manager.

**Status (Desember 2026):** repo ini tetap online sebagai referensi. Repo ini tidak dikembangkan secara aktif dan mungkin akan dikerjakan ulang nanti. Jangan dipasang di server publik, karena pengecekan aksesnya belum lengkap dan versi Laravel-nya sudah lama. Pakai di komputer sendiri untuk belajar.

**Cara menjalankan:**

1. Siapkan PHP 8.0 atau 8.1 (ekstensi `exif`, `fileinfo`, `gd`, `imagick`, `pdo_mysql`), Composer 2 dan MySQL.
2. Clone repo ini, lalu jalankan `composer install`. Kalau `imagick` tidak bisa dipasang, tambahkan `--ignore-platform-req=ext-imagick`. Di Windows dan macOS, error di akhir perintah ini bisa muncul, tetapi paketnya sudah terpasang.
3. Salin `.env.example` menjadi `.env`, lalu jalankan `php artisan key:generate`.
4. Buat database `collegetivity`, lalu isi `DB_USERNAME`, `DB_PASSWORD` dan `APP_URL=http://127.0.0.1:8000` di `.env`.
5. Jalankan `php artisan migrate`, `php artisan storage:link`, lalu `php artisan serve`.
6. Buka http://127.0.0.1:8000/register dan buat akun baru.

Template Cuba dan Landio tidak termasuk lisensi MIT.
