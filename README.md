# Task Week 11 — Aplikasi Terhubung ke Notification API

Tugas Pertemuan 11 Pemrograman Mobile (KB1185). Aplikasi Flutter dari
pertemuan sebelumnya sekarang disambungkan ke backend Notification API
(Task Week 10), jadi data user dan notifikasi tidak hanya ada di
Firebase, tapi juga tercatat di database backend.

Login tetap pakai Firebase Auth. Setelah login, aplikasi mengirim token
ke backend untuk mencatat user, mendaftarkan token FCM perangkat, lalu
menampilkan dashboard berisi profil dan jumlah notifikasi yang belum
dibaca. Notifikasi yang masuk bisa dilihat di Kotak Masuk, dibuka
detailnya, dan ditandai sudah dibaca.

## Identitas Mahasiswa

- Nama: Rico Adi Pratama
- NIM: 1124160054
- Program Studi: Teknik Informatika
- Kelas: Software Engineering 2

## Fitur

- Login dengan Firebase Auth, setelah login langsung masuk dashboard.
- Dashboard menampilkan nama, email, dan badge jumlah notifikasi belum
  dibaca. Badge ikut diperbarui saat ada notifikasi masuk.
- Profil bisa dilengkapi dan diubah: nama lengkap, NIM, program studi,
  angkatan, dan nomor HP. Daftar program studi diambil dari backend.
- Kotak Masuk berisi daftar notifikasi dari backend, bisa difilter
  hanya yang belum dibaca, dan bisa ditandai semua sudah dibaca.
- Detail notifikasi terbuka saat item di Kotak Masuk diketuk atau saat
  notifikasi push diklik, dan statusnya otomatis berubah jadi dibaca.
- Token FCM perangkat didaftarkan ke backend setelah login dan dihapus
  lagi saat logout, supaya perangkat tidak menerima notifikasi user
  lain.

## Struktur kode

| File | Isi |
| --- | --- |
| `lib/main.dart` | Inisialisasi Firebase, handler notifikasi background, dan penentu layar awal berdasarkan status login. |
| `lib/api/api_config.dart` | Alamat backend API, bisa diganti lewat `--dart-define`. |
| `lib/api/api_service.dart` | Semua panggilan ke backend: login, profil, perangkat, dan notifikasi. |
| `lib/screens/login_page.dart` | Halaman login Firebase. |
| `lib/screens/dashboard_screen.dart` | Dashboard setelah login, sinkronisasi ke backend, dan badge belum dibaca. |
| `lib/screens/inbox_screen.dart` | Kotak Masuk notifikasi. |
| `lib/screens/profile_screen.dart` | Form ubah profil. |
| `lib/notification_detail_screen.dart` | Detail notifikasi. |
| `lib/notification_service.dart` | Izin, token, dan listener notifikasi FCM. |
| `lib/models/` | Model data notifikasi dan profil user. |

## Teknologi

- Flutter dan Dart, dengan package `http` untuk request ke backend dan
  `flutter_local_notifications` untuk menampilkan notifikasi masuk.
- Firebase Authentication untuk login dan Firebase Cloud Messaging
  untuk push notification.
- Backend Notification API dari Task Week 10 (Flask dan MySQL).

## Cara menjalankan

Backend Notification API dari Task Week 10 harus jalan dulu, lalu:

```bash
flutter pub get
flutter run
```

Secara bawaan aplikasi menghubungi `http://10.0.2.2:5000/api`, yaitu
alamat backend di laptop kalau aplikasi dijalankan di emulator Android.
Kalau dijalankan di HP fisik, HP dan laptop harus satu WiFi dan alamat
backend diganti dengan IP laptop:

```bash
flutter run --dart-define=API_BASE_URL=http://192.168.1.10:5000/api
```

Alamat IP pada contoh di atas diganti dengan IP laptop yang menjalankan
backend.

## Hasil Pengujian

1. Dashboard setelah login. Profil tampil sesuai data di backend
   (nama, NIM, program studi, angkatan, nomor HP, dan role), dan ada
   1 notifikasi yang belum dibaca, terlihat dari badge di ikon lonceng
   dan keterangan di menu Kotak Masuk.

   ![Dashboard](screenshot/1_app_dashboard.png)

2. Detail notifikasi. Notifikasi berjudul "Pengumpulan Tugas Week 11"
   terbuka lengkap dengan isi pesan dan data tambahannya. Membuka
   halaman ini sekaligus menandai notifikasi tersebut sudah dibaca di
   backend.

   ![Detail notifikasi](screenshot/2_app_detail_notifikasi.png)

3. Daftar perangkat di web backend. Perangkat yang sudah login dan
   mendaftarkan token FCM tercatat di halaman device.

   ![Perangkat terdaftar](screenshot/3_web_device.png)

4. Riwayat notifikasi sebelum dibaca. Notifikasi yang baru dikirim
   tercatat di riwayat dengan status belum dibaca.

   ![Riwayat sebelum dibaca](screenshot/4_web_riwayat_sebelum_dibaca.png)

5. Riwayat notifikasi sesudah dibaca. Setelah notifikasi dibuka di
   aplikasi, status di riwayat berubah menjadi sudah dibaca.

   ![Riwayat sesudah dibaca](screenshot/5_web_riwayat_sesudah_dibaca.png)

6. Kirim notifikasi dari web backend. Notifikasi dikirim dari form di
   web, lalu masuk ke aplikasi sebagai push notification dan tercatat
   di Kotak Masuk.

   ![Kirim notifikasi](screenshot/6_web_kirim_notifikasi.png)
