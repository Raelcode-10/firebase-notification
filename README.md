# Tugas Firebase Cloud Messaging — Flutter

Implementasi Push Notification menggunakan Firebase Cloud Messaging (HTTP v1 API) dan `flutter_local_notifications` pada aplikasi `login_firebase`.

## Fitur yang Diimplementasikan
- Autentikasi pengguna dengan Firebase Authentication (Email & Password).
- Penanganan notifikasi pada 3 kondisi aplikasi: **Foreground**, **Background**, dan **Terminated**.
- Navigasi otomatis ke `NotificationDetailScreen` saat notifikasi diklik, lengkap dengan ikon khusus (`Icons.shopping_cart`) untuk kategori `promo`.
- Fitur salin FCM Token serta tombol **Subscribe / Unsubscribe** untuk topic `kelas`.
- Sinkronisasi FCM Token otomatis ke Cloud Firestore (`users/{uid}`).

## Cara Menjalankan & Pengujian Postman
1. Jalankan `flutter pub get` lalu `flutter run` pada perangkat Android.
2. Login ke aplikasi, izinkan notifikasi, lalu salin **FCM Token** dari halaman Dashboard.
3. Dapatkan OAuth 2.0 Access Token dengan scope `https://www.googleapis.com/auth/firebase.messaging` melalui Google OAuth 2.0 Playground.
4. Import `FCM_Postman_Collection.json` ke Postman, atur variabel `project_id`, `access_token`, dan `fcm_token`, lalu kirim request pengujian.