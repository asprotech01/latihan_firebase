# Trial Firebase - Flutter

Project percobaan implementasi Firebase pada aplikasi Flutter dengan menggunakan Firebase Authentication dan Firebase Cloud Messaging (FCM).

Project ini dibuat untuk mempelajari proses autentikasi pengguna, pengelolaan FCM Token, serta pengiriman push notification melalui Postman dan Web Admin.

## Identitas Mahasiswa

| Keterangan    | Data                 |
| ------------- | -------------------- |
| Nama          | Achmad Sofyan        |
| NIM           | 1124160171           |
| Program Studi | Software Engineering |

---

# Pertemuan 8 - Firebase Authentication dan Firebase Cloud Messaging

## Fitur Aplikasi

- Autentikasi pengguna menggunakan Firebase Authentication.
- Menampilkan informasi dan foto profil pengguna.
- Mendapatkan FCM Token dari perangkat.
- Menyalin FCM Token.
- Menerima push notification dari Firebase Cloud Messaging.
- Pengiriman notifikasi menggunakan Postman.
- Pengiriman notifikasi menggunakan Backend PHP.

## Teknologi yang Digunakan

- Flutter
- Dart
- Firebase Authentication
- Firebase Cloud Messaging (FCM)
- Postman
- PHP
- Firebase Cloud Messaging HTTP v1 API

## Alur Pengiriman Notifikasi

1. Pengguna melakukan login pada aplikasi Flutter.
2. Aplikasi mendapatkan FCM Token dari perangkat.
3. FCM Token digunakan sebagai tujuan pengiriman notifikasi.
4. Postman atau Backend PHP mengirimkan request ke Firebase.
5. Firebase meneruskan notifikasi ke perangkat pengguna.
6. Notifikasi diterima dan ditampilkan pada perangkat Android.

## Hasil Pengujian

### 1. Pengiriman Notifikasi Menggunakan Postman

Pengujian pengiriman push notification dilakukan menggunakan Postman melalui Firebase Cloud Messaging API.

**Request pengiriman notifikasi:**

<p align="center"> <img src="lib/screenshots/1.png" width="750"> </p>

**Hasil notifikasi pada aplikasi:**

<p align="center"> <img src="lib/screenshots/1_1.jpeg" width="280"> </p>

### 2. Pengiriman Notifikasi Menggunakan Backend PHP

Pengiriman notifikasi dilakukan melalui halaman Backend PHP yang terintegrasi dengan Firebase Cloud Messaging.

**Tampilan Backend PHP:**

<p align="center"> <img src="lib/screenshots/2.png" width="450"> </p>

**Hasil notifikasi pada aplikasi:**

<p align="center"> <img src="lib/screenshots/2_2.jpeg" width="280"> </p>

### 3. Notifikasi pada Notification Panel

Notifikasi yang dikirim melalui Postman dan Backend PHP ditampilkan pada notification panel perangkat Android.

<p align="center"> <img src="lib/screenshots/3.jpeg" width="280"> </p>

## Kesimpulan Pertemuan 8

Berdasarkan hasil pengujian, Firebase Authentication dan Firebase Cloud Messaging berhasil diimplementasikan pada aplikasi Flutter.

Pengiriman push notification dapat dilakukan melalui Postman maupun Backend PHP dan diterima oleh perangkat Android yang terdaftar menggunakan FCM Token.

---

# Pertemuan 9 - Pengembangan Web Admin dan Notifikasi Dinamis

Pada pertemuan ini, project dikembangkan dengan menambahkan sistem Web Admin untuk mengelola dan mengirim push notification melalui Firebase Cloud Messaging.

Pengembangan juga dilakukan pada halaman detail notifikasi Flutter agar notifikasi dapat menampilkan informasi yang lebih lengkap, termasuk poster, deskripsi panjang, kategori, pengirim, dan tombol aksi.

## Fitur Pengembangan

### 1. Web Admin

- Dashboard statistik jumlah user, device, notifikasi, dan notifikasi yang belum dibaca.
- Menampilkan daftar pengguna yang terdaftar.
- Mengirim notifikasi kepada satu user.
- Mengirim notifikasi kepada semua user.
- Mengirim notifikasi menggunakan FCM Topic.
- Mengisi judul dan deskripsi notifikasi.
- Menambahkan URL poster atau gambar pengumuman.
- Menambahkan metadata notifikasi menggunakan format `key=value`.
- Menampilkan hasil request dan response pengiriman notifikasi.

### 2. Notifikasi dengan Konten Dinamis

Notifikasi dikembangkan agar dapat memuat informasi yang lebih lengkap dan tidak terbatas pada judul serta pesan singkat.

Informasi yang dapat dikirim meliputi:

| Data           | Fungsi                     |
| -------------- | -------------------------- |
| `title`        | Judul notifikasi           |
| `body`         | Isi caption atau deskripsi |
| `image_url`    | URL poster atau gambar     |
| `kategori`     | Kategori pengumuman        |
| `sender`       | Nama pengirim informasi    |
| `action_label` | Teks tombol aksi           |
| `action_url`   | Link tujuan tombol aksi    |

### 3. Halaman Detail Notifikasi Flutter

Halaman detail notifikasi diperbarui dengan tampilan yang lebih informatif dan modern.

Fitur yang dikembangkan:

- Menampilkan kategori notifikasi secara dinamis.
- Menampilkan judul pengumuman.
- Menampilkan nama pengirim.
- Menampilkan poster atau gambar pengumuman.
- Memperbesar gambar menggunakan fitur Interactive Viewer.
- Menampilkan caption atau deskripsi panjang.
- Menampilkan tombol aksi berdasarkan data yang dikirim.
- Membuka link eksternal melalui tombol aksi.
- Menggunakan satu halaman detail untuk berbagai jenis pengumuman.

### 4. Integrasi Web Admin, Backend, dan Firebase

Alur pengiriman notifikasi pada pengembangan ini:

1. Admin membuka halaman Web Admin.
2. Admin menentukan penerima notifikasi.
3. Admin mengisi judul, poster, caption, dan data tambahan.
4. Web Admin mengirimkan request ke API backend.
5. Backend memvalidasi dan menyimpan data notifikasi ke database.
6. Backend mengirimkan pesan melalui Firebase Cloud Messaging HTTP v1 API.
7. Firebase meneruskan notifikasi ke perangkat Flutter.
8. Pengguna membuka notifikasi untuk melihat halaman detail.
9. Aplikasi menampilkan konten berdasarkan data yang diterima.
10. Pengguna dapat menekan tombol aksi untuk membuka link tujuan.

## Teknologi yang Digunakan

- Flutter
- Dart
- Firebase Authentication
- Firebase Cloud Messaging (FCM)
- Python
- Flask
- MySQL
- Firebase Cloud Messaging HTTP v1 API
- Google Authentication
- HTTP Requests
- URL Launcher

## Struktur Konten Notifikasi

Contoh metadata yang digunakan untuk pengumuman karier:

```text
kategori=Karier
sender=Pusat Karier Global Institute
action_label=Daftar Sekarang
action_url=https://forms.gle/sTU8QJXiED8ScMUZ6
```

Dengan sistem ini, admin dapat mengirim berbagai jenis informasi tanpa harus membuat halaman detail baru untuk setiap jenis pengumuman.

## Hasil Pengembangan

Dokumentasi hasil pengujian Web Admin dan tampilan detail notifikasi dapat ditambahkan pada bagian berikut.

**1. Tampilan Web Admin dan Pengiriman Notifikasi**

<p align="center"> <img src="lib/screenshots/dashboard.png" width="750"> </p>

**2. Tampilan Daftar Users**

<p align="center"> <img src="lib/screenshots/users.png" width="750"> </p>

**3. Tampilan Daftar Devices**

<p align="center"> <img src="lib/screenshots/devices.png" width="750"> </p>

**4. Tampilan Riwayat Notifikasi**

<p align="center"> <img src="lib/screenshots/riwayat.png" width="750"> </p>

**5. Tampilan Panel Notifikasi**

<p align="center"> <img src="lib/screenshots/panel.jpeg" width="280"> </p>

**6. Tampilan Detail Notifikasi**

<p align="center"> <img src="lib/screenshots/detail1.jpeg" width="280"> </p>

**7. Tombol Aksi dan Deskripsi Pengumuman**

<p align="center"> <img src="lib/screenshots/detail2.jpeg" width="280"> </p>

## Kesimpulan Pertemuan 9

Pada pertemuan ini, aplikasi dikembangkan dengan menambahkan Web Admin yang terintegrasi dengan backend Python Flask dan Firebase Cloud Messaging.

Sistem notifikasi kini mendukung konten yang lebih dinamis, seperti poster, caption panjang, kategori, informasi pengirim, serta tombol aksi yang dapat mengarahkan pengguna ke halaman eksternal.

Pengembangan ini membuat sistem notifikasi lebih fleksibel karena admin dapat mengirim berbagai jenis pengumuman melalui Web Admin, sedangkan aplikasi Flutter menampilkan kontennya secara otomatis berdasarkan data yang diterima.

---

---

# Pertemuan 10- Pengembangan Profil Pengguna, Manajemen Device, dan Pengujian Push Notification

Pada pertemuan ini, aplikasi Flutter dan Web Admin dikembangkan lebih lanjut dengan menambahkan pengelolaan profil pengguna, pemantauan perangkat yang terdaftar, serta pengujian alur push notification secara menyeluruh.

Pengembangan ini menghubungkan data pengguna pada aplikasi Flutter dengan informasi yang ditampilkan pada Web Admin. Pengujian juga dilakukan untuk memastikan proses pengiriman, penerimaan, penyimpanan, dan pembacaan notifikasi berjalan sesuai fungsi.

## Fitur dan Pengembangan

### 1. Profil Pengguna

Pengguna dapat melengkapi dan memperbarui informasi profil melalui aplikasi Flutter.

Data profil yang diuji meliputi:

- NIM.
- Program studi.
- Angkatan.

Setelah data disimpan, aplikasi kembali ke Dashboard dan informasi profil ditampilkan pada aplikasi. Data yang sama juga dapat dilihat melalui halaman Data User pada Web Admin.

**Tampilan Dashboard sebelum profil dilengkapi**

<p align="center">
  <img src="lib/screenshots/pertemuan11/1.jpeg" width="280" alt="Dashboard sebelum profil dilengkapi">
</p>

**Tampilan profil setelah dilengkapi**

<p align="center">
  <img src="lib/screenshots/pertemuan11/4.jpeg" width="280" alt="Profil pengguna setelah dilengkapi">
</p>

### 2. Manajemen Data User pada Web Admin

Web Admin menyediakan halaman Data User untuk melihat daftar pengguna yang terdaftar pada aplikasi.

Informasi pengguna yang ditampilkan digunakan untuk memeriksa apakah data profil yang disimpan melalui aplikasi Flutter telah tersinkronisasi dengan backend.

<p align="center">
  <img src="lib/screenshots/pertemuan11/2.png" width="750" alt="Halaman Data User">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/5.png" width="750" alt="Data User setelah profil diperbarui">
</p>

### 3. Manajemen dan Pemantauan Device

Web Admin menyediakan halaman Device untuk melihat perangkat yang terdaftar dan terhubung dengan akun pengguna.

Informasi perangkat digunakan untuk memastikan perangkat Android telah terdaftar sehingga dapat menjadi target pengiriman push notification.

<p align="center">
  <img src="lib/screenshots/pertemuan11/3.png" width="750" alt="Daftar device">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/13.png" width="750" alt="Tampilan pengelolaan device">
</p>

### 4. Pengiriman Push Notification melalui Web Admin

Admin dapat memilih pengguna tujuan dan mengirim notifikasi melalui halaman Web Admin. Pengujian dilakukan untuk memastikan backend memproses permintaan dan mengirimkan notifikasi kepada perangkat yang sesuai.

<p align="center">
  <img src="lib/screenshots/pertemuan11/6.png" width="750" alt="Form pengiriman notifikasi">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/10.png" width="750" alt="Halaman pengiriman atau daftar penerima notifikasi">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/12.png" width="750" alt="Hasil pengujian pengiriman notifikasi">
</p>

### 5. Penerimaan Notifikasi pada Aplikasi Flutter

Pengujian penerimaan notifikasi dilakukan ketika aplikasi berada dalam beberapa kondisi, yaitu foreground, background, dan terminated.

Pada kondisi foreground, notifikasi ditampilkan ketika aplikasi sedang terbuka. Pada kondisi background atau terminated, notifikasi dapat diterima melalui notification panel perangkat Android.

<p align="center">
  <img src="lib/screenshots/pertemuan11/7.jpeg" width="280" alt="Aplikasi saat menerima notifikasi">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/8.jpeg" width="280" alt="Notifikasi pada notification panel">
</p>

### 6. Kotak Masuk dan Detail Notifikasi

Aplikasi menyediakan halaman Kotak Masuk untuk menampilkan notifikasi yang telah diterima. Notifikasi yang belum dibaca ditampilkan dengan penanda visual yang berbeda.

Pengguna dapat membuka salah satu notifikasi untuk melihat halaman Detail Notifikasi beserta informasi yang dikirim oleh admin.

<p align="center">
  <img src="lib/screenshots/pertemuan11/9.jpeg" width="280" alt="Halaman Kotak Masuk">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/8_1.jpeg" width="280" alt="Halaman Detail Notifikasi">
</p>

### 7. Validasi Profil dan Penanganan Kondisi Sistem

Pengujian juga mencakup validasi NIM agar satu NIM tidak dapat digunakan oleh lebih dari satu pengguna. Jika NIM telah terdaftar, sistem diharapkan menampilkan pesan kesalahan dengan status HTTP 409.

Selain itu, dilakukan pemeriksaan ketika backend tidak tersedia. Aplikasi diharapkan menampilkan kondisi error dan menyediakan tindakan untuk mencoba kembali setelah server aktif.

Dokumentasi proses pengujian dan pemeriksaan kode:

<p align="center">
  <img src="lib/screenshots/pertemuan11/11.png" width="750" alt="Pengujian validasi data pengguna">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/13_1.png" width="750" alt="Pemeriksaan kode dan hasil pengujian">
</p>

<p align="center">
  <img src="lib/screenshots/pertemuan11/14.png" width="750" alt="Form dan hasil pengujian Web Admin">
</p>

## Checklist Pengujian

Pengujian dilakukan berdasarkan skenario berikut untuk memastikan integrasi aplikasi Flutter, backend, database, Web Admin, dan Firebase Cloud Messaging berjalan dengan baik.

| No. | Langkah Pengujian                                                                                    | Hasil yang Diharapkan                                                                                                          |
| --- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Login di aplikasi                                                                                    | Dashboard tampil dan kartu oranye **"Lengkapi profil Anda"** muncul.                                                           |
| 2   | Web → **Data User**                                                                                  | User yang sedang login muncul dengan 1 device.                                                                                 |
| 3   | Web → **Device**                                                                                     | Device pengguna muncul dengan platform `android`.                                                                              |
| 4   | Aplikasi → Ubah profil → isi NIM, prodi, dan angkatan → Simpan                                       | Kembali ke Dashboard dan data profil terisi.                                                                                   |
| 5   | Web → **Data User** → refresh                                                                        | NIM dan prodi terlihat pada Web Admin.                                                                                         |
| 6   | Web → **Kirim Notifikasi** → pilih user → Kirim                                                      | Hasil menampilkan **"Push berhasil: 1"**.                                                                                      |
| 7   | Aplikasi dalam kondisi **foreground**                                                                | Notifikasi pop-up tampil dan badge lonceng bertambah.                                                                          |
| 8   | Ulangi pengiriman pada langkah 6 saat aplikasi dalam kondisi **background**, kemudian **terminated** | Notifikasi muncul di status bar; ketika diklik, aplikasi membuka halaman Detail.                                               |
| 9   | Aplikasi → ikon lonceng → **Kotak Masuk**                                                            | Semua notifikasi tersedia; notifikasi yang belum dibaca tampil tebal.                                                          |
| 10  | Buka satu notifikasi, lalu Web → **Riwayat** → Refresh → klik baris notifikasi                       | Status penerima berubah menjadi **"dibaca <waktu>"**.                                                                          |
| 11  | Isi profil menggunakan NIM yang sama dengan user lain (contoh `2301001` dari `seed.sql`)             | Error **"NIM sudah terdaftar"** muncul di bawah kolom NIM dengan status HTTP 409.                                              |
| 12  | Matikan backend (`Ctrl+C`) → tarik refresh Kotak Masuk                                               | Layar error dan tombol **"Coba lagi"** muncul. Setelah server dinyalakan kembali, tombol **"Coba lagi"** berhasil memuat data. |
| 13  | Logout dari aplikasi → Web → **Device**                                                              | Device pengguna yang logout sudah tidak muncul.                                                                                |
| 14  | Web → kirim notifikasi kepada user yang sudah logout                                                 | Push tidak sampai ke HP, tetapi notifikasi tetap tersimpan di Kotak Masuk dan terlihat setelah login kembali.                  |

## Hasil Pengujian

Checklist di atas digunakan sebagai acuan pengujian fungsional. Kolom checklist pada lembar pengujian dapat ditandai setelah setiap skenario benar-benar dijalankan dan hasil aktualnya sesuai dengan hasil yang diharapkan.

## Kesimpulan Pertemuan 10

Pada pertemuan ini, aplikasi dikembangkan dengan menambahkan pengelolaan profil pengguna dan integrasi data pengguna dengan Web Admin. Admin dapat memantau pengguna serta perangkat yang terdaftar, kemudian mengirim push notification kepada pengguna yang dipilih.

Pengujian dilakukan pada berbagai kondisi aplikasi, termasuk foreground, background, dan terminated. Selain itu, pengujian mencakup Kotak Masuk, status baca notifikasi, validasi NIM, penanganan ketika backend tidak tersedia, serta perilaku notifikasi setelah pengguna logout.

Pengembangan ini memperkuat integrasi antara Flutter, backend, database, Web Admin, dan Firebase Cloud Messaging sehingga alur pengelolaan pengguna dan notifikasi dapat diuji secara menyeluruh.

## Cara Menjalankan Project

Pastikan Flutter SDK dan konfigurasi Firebase sudah tersedia.

Install dependencies:

```bash
flutter pub get
```

Jalankan aplikasi:

```bash
flutter run
```

## Kesimpulan Project

Project ini menunjukkan implementasi Firebase Authentication dan Firebase Cloud Messaging pada aplikasi Flutter, mulai dari autentikasi pengguna, pengelolaan FCM Token, hingga pengembangan sistem pengiriman notifikasi terintegrasi.

Melalui pengembangan pada Pertemuan 8, Pertemuan 9, dan Pertemuan 10, sitem mencakup autentikasi, pengelolaan profil dan perangkat, pengiriman notifikasi dinamis, serta pengujian alur notifikasi dari Web Admin hingga aplikasi Flutter.
