# Foxxa Lyrics — Android APK

Proyek ini memakai `index.html` sebagai aplikasi web di dalam Android WebView, dengan ikon `icon.png` dan workflow GitHub Actions untuk membuat APK debug.

## Cara membuat APK
1. Buat repository baru di GitHub.
2. Unggah seluruh isi folder ini ke repository (termasuk folder tersembunyi `.github/workflows`).
3. Buka tab **Actions** dan pilih **Build Foxxa Lyrics APK**.
4. Jika workflow belum berjalan otomatis, pilih **Run workflow**.
5. Setelah proses selesai dengan status hijau, buka hasil run dan unduh artifact **FoxxaLyrics-APK**.
6. Ekstrak ZIP artifact untuk memperoleh `FoxxaLyrics.apk`, lalu pindahkan ke HP Android dan instal. Jika diminta, izinkan instalasi aplikasi dari sumber tersebut.

Catatan: APK ini adalah build debug untuk penggunaan pribadi/pengujian, bukan APK rilis bertanda tangan untuk Play Store.
