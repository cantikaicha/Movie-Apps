# canmovie

A new Flutter project.
# Aplikasi Movie Discovery (Flutter)

Ini adalah aplikasi Film lintas platform (iOS & Android) yang dibuat menggunakan Flutter. Aplikasi ini memungkinkan pengguna untuk menemukan film, serial TV, dan tontonan yang akan datang, melihat detail lengkap, dan menyimpan tontonan favorit mereka secara lokal.

Aplikasi ini dibangun untuk mendemonstrasikan arsitektur Flutter yang modular, integrasi API, dan persistensi data lokal menggunakan SQLite.

### OUTPUT :
![alt text](./asset/halaman_utama.png)
![alt text](./asset/halaman_menu.png)
---

## 🚀 Fitur Utama

-   **Navigasi Berbasis Tab:** Antarmuka yang bersih dengan *tab* untuk "TV Series", "Movies", dan "Upcoming".
-   **Penemuan Konten:** *Carousel* "Trending" di halaman utama dan daftar "Popular Now" horizontal.
-   **Layar Detail:** Tampilan detail untuk setiap film dan serial TV (`MovieDetails.dart`, `TvSeriesDetail.dart`).
-   **Data Real-time:** Terhubung ke API film eksternal (TMDB) untuk mendapatkan data terbaru.
-   **Favorit Lokal:** Fungsionalitas "Favorite" yang menyimpan film pilihan pengguna secara lokal di perangkat menggunakan database **SQLite** (`SqlLiteLocalstorage`).
-   **Arsitektur Modular:** Kode diorganisir ke dalam folder terpisah untuk UI (`SectionHomeUi`), fungsi berulang (`RepeatedFunction`), dan layanan (`SqlLiteLocalstorage`).
-   **Desain Modern:** Antarmuka *Dark Mode* yang elegan dan fokus pada visual.

## 🛠️ Arsitektur & Teknologi

-   **Framework:** Flutter
-   **Bahasa:** Dart
-   **Database Lokal:** `sqflite` (untuk menyimpan favorit)
-   **Konektivitas API:** `http` atau `dio` (untuk mengambil data dari API)
-   **Manajemen State:** (`setState` atau `Provider`, berdasarkan struktur)
-   **Komponen UI:** `TabBar`/`TabBarView`, `Drawer`, `ListView.builder`, `CarouselSlider` (diasumsikan dari `sliderList.dart`).

## 🏁 Memulai Proyek

Berikut adalah langkah-langkah untuk menjalankan proyek ini.

### 1. Prasyarat

-   Pastikan Anda telah menginstal [Flutter SDK](https://flutter.dev/docs/get-started/install).
-   Sebuah *code editor* seperti VS Code atau Android Studio.
-   Perangkat fisik atau emulator/simulator.

### 2. Instalasi

1.  **Clone repositori ini:**
    ```sh
    git clone [https://github.com/URL-ANDA/NAMA-PROYEK-ANDA.git](https://github.com/URL-ANDA/NAMA-PROYEK-ANDA.git)
    cd NAMA-PROYEK-ANDA
    ```

2.  **Instal *dependencies*:**
    ```sh
    flutter pub get
    ```

### 3. Konfigurasi Kunci API (Langkah Penting!)

Aplikasi ini membutuhkan kunci API dari layanan data film (seperti [The Movie Database (TMDB)](https://www.themoviedb.org/)) untuk berfungsi.

1.  Buka *file* `lib/apikey/apikey.dart`.
2.  Jika *file* tersebut belum ada, buatlah.
3.  Tambahkan variabel `apikey` Anda ke dalam *file* tersebut, seperti contoh di bawah ini:

    ```dart
    // lib/apikey/apikey.dart
    
    const String apikey = '2bfdcbe066d83eab69ec5963dedea162';
    ```

### 4. Jalankan Aplikasi

Setelah *dependencies* terinstal dan kunci API dikonfigurasi, jalankan aplikasi:

```sh
flutter run
## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
