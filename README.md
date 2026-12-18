# Pixora

Web app untuk menyiapkan foto dan video agar status WhatsApp tetap jernih (HD).

WhatsApp selalu mengompres ulang status, jadi Pixora tidak bisa memaksa kualitas asli. Pixora menyiapkan file supaya hasil kompresinya sebaik mungkin.

## Fitur
- Foto: skala ke 1080×1920 (9:16), pertajam, kurangi noise, ekspor JPEG.
- Video: dipotong per 30 detik, dirender 1080×1920 dengan bitrate sesuai preset (MP4 bila browser mendukung, selain itu WebM).
- Preset: Status Standar, Maksimal, Hemat Kuota.
- Masuk dengan nomor: menerima `08…`, `62…`, dan `+62…`, lalu membuat tautan masuk yang bisa dikirim lewat WhatsApp.
- Semua pemrosesan terjadi di browser. File tidak diunggah ke server.

## Menjalankan
Buka `index.html` di browser, atau gunakan GitHub Pages.

## Catatan
- Login ini berjalan sepenuhnya di sisi klien (tanpa server), jadi hanya berfungsi sebagai gerbang masuk dan bukan keamanan sungguhan. Verifikasi nomor yang aman butuh backend dan WhatsApp Business Cloud API.
- Memproses video berjalan real-time: video 60 detik butuh sekitar 60 detik. Tajamkan video butuh Chrome/Firefox terbaru (Safari belum mendukung filter canvas).
