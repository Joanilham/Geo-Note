# Live Notes

Aplikasi catatan real-time yang dibangun dengan Flutter dan Firebase.

## Fitur

- **Sinkronisasi Real-time**: Catatan diperbarui secara instan di semua perangkat menggunakan Cloud Firestore.
- **Buat Catatan**: Tambahkan catatan baru dengan judul dan isi.
- **Baca Catatan**: Lihat daftar semua catatan, diurutkan berdasarkan waktu terbaru.
- **Hapus Catatan**: Hapus catatan yang tidak diinginkan dengan satu ketukan.

## Tech Stack

- **Frontend**: Flutter
- **Backend**: Firebase (Cloud Firestore)

## Memulai

### Prasyarat

- Flutter SDK
- Pengaturan Proyek Firebase

### Instalasi

1.  Clone repositori:
    ```bash
    git clone https://github.com/Joanilham/Geo-Note.git
    ```
2.  Masuk ke direktori proyek:
    ```bash
    cd live_notes
    ```
3.  Install dependencies:
    ```bash
    flutter pub get
    ```
4.  Jalankan aplikasi:
    ```bash
    flutter run
    ```

## Konfigurasi

Proyek ini menggunakan `flutterfire` untuk konfigurasi Firebase. Pastikan Anda telah membuat `firebase_options.dart` untuk proyek Firebase Anda.

```bash
flutterfire configure
```
