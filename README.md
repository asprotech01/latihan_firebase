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

\<p align="center"> \<img src="lib/screenshots/1.png" width="750"> \</p>

**Hasil notifikasi pada aplikasi:**

\<p align="center"> \<img src="lib/screenshots/1_1.jpeg" width="280"> \</p>

### 2. Pengiriman Notifikasi Menggunakan Backend PHP

Pengiriman notifikasi dilakukan melalui halaman Backend PHP yang terintegrasi dengan Firebase Cloud Messaging.

**Tampilan Backend PHP:**

\<p align="center"> \<img src="lib/screenshots/2.png" width="450"> \</p>

**Hasil notifikasi pada aplikasi:**

\<p align="center"> \<img src="lib/screenshots/2_2.jpeg" width="280"> \</p>

### 3. Notifikasi pada Notification Panel

Notifikasi yang dikirim melalui Postman dan Backend PHP ditampilkan pada notification panel perangkat Android.

\<p align="center"> \<img src="lib/screenshots/3.jpeg" width="280"> \</p>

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

\<p align="center"> \<img src="lib/screenshots/dashboard.png" width="280"> \</p>

**2. Tampilan Daftar Users**

\<p align="center"> \<img src="lib/screenshots/users.png" width="280"> \</p>

**3. Tampilan Daftar Devices**

\<p align="center"> \<img src="lib/screenshots/devices.png" width="280"> \</p>

**4. Tampilan Riwayat Notifikasi**

\<p align="center"> \<img src="lib/screenshots/riwayat.png" width="280"> \</p>

**5. Tampilan Panel Notifikasi**

\<p align="center"> \<img src="lib/screenshots/panel.jpeg" width="280"> \</p>

**6. Tampilan Detail Notifikasi**

\<p align="center"> \<img src="lib/screenshots/detail1.jpeg" width="280"> \</p>

**7. Tombol Aksi dan Deskripsi Pengumuman**

\<p align="center"> \<img src="lib/screenshots/detail2.jpeg" width="280"> \</p>

## Kesimpulan Pertemuan 9

Pada pertemuan ini, aplikasi dikembangkan dengan menambahkan Web Admin yang terintegrasi dengan backend Python Flask dan Firebase Cloud Messaging.

Sistem notifikasi kini mendukung konten yang lebih dinamis, seperti poster, caption panjang, kategori, informasi pengirim, serta tombol aksi yang dapat mengarahkan pengguna ke halaman eksternal.

Pengembangan ini membuat sistem notifikasi lebih fleksibel karena admin dapat mengirim berbagai jenis pengumuman melalui Web Admin, sedangkan aplikasi Flutter menampilkan kontennya secara otomatis berdasarkan data yang diterima.

---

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

Melalui pengembangan pada Pertemuan 8 dan Pertemuan 9, sistem notifikasi tidak hanya menampilkan pesan singkat, tetapi juga mampu menyampaikan informasi yang lebih lengkap dan interaktif melalui poster, deskripsi, serta tombol aksi.
