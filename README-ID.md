# Make It Better — Panduan pemasangan iPhone

Make It Better adalah PWA (Progressive Web App) statis untuk iPhone. Tidak perlu backend, login, atau database cloud. Data agenda, checklist, fitness, career, business, dan review disimpan di penyimpanan browser pada perangkat.

## Isi paket

- `index.html` — aplikasi utama.
- `manifest.webmanifest` — metadata agar bisa dipasang ke Home Screen.
- `sw.js` — service worker untuk cache/offline setelah kunjungan pertama.
- `icon-192.png`, `icon-512.png` — ikon aplikasi.
- `netlify.toml`, `_headers` — konfigurasi publikasi dan cache.

## Deploy yang disarankan: GitHub + Netlify

Cara ini nyaman untuk update berikutnya: setiap perubahan yang disimpan ke GitHub akan diterbitkan ulang oleh Netlify.

### A. Buat repository GitHub dari iPhone

1. Buka Safari dan kunjungi https://github.com/signup (kalau belum punya akun) atau https://github.com/login.
2. Login.
3. Buka https://github.com/new.
4. Isi **Repository name**: `make-it-better`.
5. Pilih **Public** atau **Private**. Keduanya bisa dipakai Netlify; pilih Private jika tidak ingin source code mudah dilihat publik.
6. Aktifkan **Add a README file** jika pilihan itu muncul.
7. Tekan **Create repository**.

### B. Upload file aplikasi ke repository

1. Di halaman repository `make-it-better`, tekan **Add file** → **Upload files**.
2. Buka pemilih file iPhone. Masuk ke **Browse** → **Downloads** (atau folder tempat ZIP disimpan).
3. Jika masih berupa ZIP: buka aplikasi **Files**, cari `make-it-better-iphone-pwa.zip`, ketuk sekali untuk mengekstrak. Akan muncul folder `make_it_better`.
4. Kembali ke Safari/GitHub. Masuk ke folder hasil ekstrak, pilih semua file di dalamnya. Pastikan yang diunggah adalah isi folder, bukan folder pembungkusnya.
5. File yang harus terlihat di root repository: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `netlify.toml`, `_headers`, dan `README-ID.md`.
6. Gulir ke bawah. Pada **Commit changes**, tulis `Add Make It Better PWA` lalu tekan **Commit changes**.
7. Pastikan `index.html` terlihat langsung di halaman utama repository, bukan di dalam subfolder.

> Jika pemilih file iOS tidak mengizinkan memilih banyak file sekaligus, upload satu per satu lewat **Add file → Upload files**. Jangan mengunggah ZIP sebagai pengganti file-file tersebut.

### C. Hubungkan repository ke Netlify

1. Buka https://app.netlify.com/signup atau https://app.netlify.com/login.
2. Daftar/login. Cara termudah adalah **Continue with GitHub** agar Netlify bisa membaca repository.
3. Setelah masuk, buka https://app.netlify.com/start.
4. Pilih **GitHub** sebagai penyedia repository.
5. Izinkan Netlify mengakses repository `make-it-better`. Jika repository tidak muncul, buka pengaturan izin GitHub yang ditawarkan Netlify dan berikan akses ke repository tersebut.
6. Pilih repository `make-it-better`.
7. Pada pengaturan deploy, untuk aplikasi ini gunakan:
   - **Branch to deploy**: `main`
   - **Build command**: kosongkan
   - **Publish directory**: `.`
8. Tekan **Deploy site**.
9. Tunggu hingga status deploy berhasil/Published. Netlify akan memberi alamat seperti `https://nama-acak.netlify.app`.
10. Buka alamat tersebut. Pastikan halaman Make It Better muncul. Tambahkan `/` saja, jangan membuka file ZIP.

### D. Pasang ke Home Screen iPhone

1. Buka alamat Netlify tadi di **Safari** (bukan browser dalam aplikasi ChatGPT atau browser lain).
2. Tekan tombol **Share**.
3. Gulir dan pilih **Add to Home Screen**. Jika tidak terlihat, pilih **Edit Actions** lalu tambahkan opsi tersebut.
4. Jika tersedia, aktifkan **Open as Web App**.
5. Nama ikon: `Make It Better`.
6. Tekan **Add**.
7. Buka ikon Make It Better dari Home Screen.

## Uji bahwa aplikasi bekerja

1. Tambahkan agenda percobaan.
2. Tutup aplikasi, lalu buka lagi dari ikon Home Screen. Agenda harus tetap ada.
3. Buka aplikasi sekali saat online agar service worker mengunduh file untuk cache.
4. Aktifkan Airplane Mode dan buka lagi aplikasi. Tampilan utama seharusnya tetap terbuka setelah cache pertama berhasil.
5. Buat backup dari tab 90-day tracker → **Ekspor backup**. Simpan file JSON di iCloud Drive atau lokasi aman.

## Reminder / Lock Screen

Aplikasi saat ini tidak menjadwalkan notifikasi iOS native secara langsung. Untuk reminder yang benar-benar berbunyi/terlihat di Lock Screen:

1. Tambahkan agenda di Make It Better.
2. Tandai agenda sebagai reminder saat membuatnya.
3. Di tab Agenda, tekan **Ekspor reminder (.ics)**.
4. Buka file `.ics` yang diunduh dengan Apple Calendar dan pilih **Add All** bila diminta.
5. Pastikan notifikasi Calendar diizinkan: **Settings → Notifications → Calendar → Allow Notifications**. Atur tampilan Lock Screen dan suara sesuai kebutuhan.

Waktu reminder diekspor sebagai waktu lokal yang dipilih pada agenda. Cek tanggal dan jam setelah impor.

## Privasi dan backup

- Data aplikasi disimpan lokal di browser/Web App pada iPhone. Tidak ada akun aplikasi atau sinkronisasi cloud.
- Menghapus data website/Safari, menghapus profil browser, atau mengganti perangkat dapat menghilangkan data lokal.
- Ekspor backup secara berkala. Untuk pindah perangkat, buka Make It Better di perangkat baru lalu gunakan **Pulihkan backup**.
- Jangan mengandalkan satu salinan data untuk catatan penting.

## Update aplikasi

1. Upload file revisi ke repository GitHub dengan nama dan lokasi yang sama.
2. Commit perubahan.
3. Netlify otomatis menjalankan deploy baru.
4. Tutup aplikasi Make It Better sepenuhnya lalu buka lagi dengan internet aktif. Jika masih melihat versi lama, refresh halaman di Safari, lalu buka ulang ikon Home Screen.

## Catatan batasan versi ini

- Ini PWA, bukan file IPA/App Store.
- Tidak memerlukan biaya Apple Developer.
- Tidak ada sinkronisasi lintas perangkat.
- Reminder memakai Apple Calendar sebagai jalur notifikasi yang lebih dapat diandalkan daripada timer web.
- Penyimpanan lokal bukan pengganti backup.
