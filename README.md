# SIPILAH — Sistem Informasi Pilah Sampah Rumah Tangga

Portal layanan publik (prototipe penelitian) bergaya situs layanan pemerintahan untuk membantu warga memilah sampah rumah tangga.

**Buka situs:** https://indrisalp.github.io/sipilah-portal/

![Tampilan SIPILAH](tampilan.png)

## Layanan
- 🔍 **Deteksi AI** — memuat aplikasi [EcoSort AI](https://ecosort-sampah.streamlit.app) (YOLOv11, 9 jenis sampah) langsung di halaman
- 📘 **Panduan pilah** — 9 jenis sampah dengan filter organik / bisa didaur ulang / sulit didaur ulang
- 🎯 **Kuis interaktif** — 9 soal dengan skor
- 📅 **Jadwal pilah rumah** — jadwal mingguan tersimpan di perangkat (localStorage)
- 🏦 **Bank sampah** — langkah menabung + pencarian bank sampah terdekat (Google Maps)
- 📢 **Lapor & aspirasi** — formulir menyusun laporan bernomor tiket, dikirim sendiri lewat WhatsApp
- 📊 **Data** — kinerja model dan sumber data
- ♿ Aksesibilitas: ukuran huruf A−/A/A+, mode kontras tinggi, navigasi keyboard, responsif HP/tablet/laptop

Satu berkas `index.html` (HTML + CSS + JavaScript murni), tanpa server dan tanpa build.

> Prototipe penelitian skripsi, **bukan situs resmi pemerintah**. Laporan tidak dikirim ke server mana pun.

Indris Alpasela (202310715200) · Universitas Bhayangkara Jakarta Raya · 2026
