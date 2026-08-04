# Alat pemeriksaan layar (Monitor Check)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · **Bahasa Indonesia**

Alat HTML satu berkas untuk memeriksa monitor PC, ponsel, dan tablet **sebelum batas pengembalian berakhir**. Tidak perlu instalasi, akun, atau permintaan eksternal; hasil hanya disimpan di browser saat ini.

**▶ [Buka Monitor Check](https://euuuuuuan.github.io/monitor-check/)**

## Mode pemeriksaan

Ganti layar yang diperiksa di bagian atas halaman. Kemajuan dan tanggal setiap mode disimpan terpisah.

- **Monitor PC — 14 langkah:** piksel mati, kebocoran cahaya, RGB dan warna campuran, keseragaman abu-abu, gradien, kisi, teks, dan gerakan
- **Ponsel — 15 langkah:** pola umum ditambah OLED 5% hampir hitam, panduan tepi/notch, dan kisi sentuh 12×18 yang dapat diwarnai
- **Enam pemeriksaan manual per mode:** kabel, port, USB-C PD, bagian luar, panas, garansi, multisentuh, kecerahan, refresh variabel, rotasi, pelindung, dan kebijakan burn-in

Saat pertama dibuka, catatan PC `monitor-check-v2` otomatis dipindahkan ke mode PC `monitor-check-v3`.

## Bahasa

Aplikasi dan README tersedia dalam 13 bahasa. Aplikasi mengingat bahasa pilihan. Jika bahasa utama browser tidak didukung, bahasa pertama yang didukung dalam daftar preferensi akan dipilih. Bahasa Arab dan Urdu mengubah seluruh halaman menjadi kanan-ke-kiri.

## Yang dapat dan tidak dapat diperiksa browser

Browser dapat mengukur atau membantu memeriksa ukuran layar × `devicePixelRatio`, API layar penuh, orientasi, perkiraan refresh rate dan variasi waktu frame melalui `requestAnimationFrame`, serta peristiwa penunjuk yang mencapai 216 sel kisi sentuh. Pada perangkat berpenunjuk kasar, langkah otomatis ditandai baik saat semua sel merespons.

Halaman web pada perangkat yang sama **tidak dapat memotret atau membaca panel fisik**. Piksel mati, kebocoran cahaya, OLED mura, burn-in, perbedaan warna, dan ghosting nyata tetap memerlukan mata atau kamera/pengukur eksternal yang dikalibrasi. Sel sentuh kosong juga mungkin terlewat; sapu kisi lagi sebelum menyatakan kerusakan.

## Cara menggunakan

1. Pilih **Monitor PC** atau **Ponsel**, lalu pilih bahasa.
2. Bersihkan layar dan matikan kecerahan otomatis, HDR, True Tone, Night Shift, dan pemrosesan serupa.
3. Hangatkan monitor sekitar 20 menit dan atur zoom browser ke 100%.
4. Mulai **pemeriksaan layar penuh** dan tandai setiap pola sebagai baik atau bermasalah.
5. Di ponsel, warnai semua sel sentuh dan periksa kembali celahnya.
6. Selesaikan enam pemeriksaan manual, masukkan tanggal pengembalian, lalu salin laporan.

| Tombol | Tindakan |
|---|---|
| <kbd>→</kbd> / <kbd>Space</kbd> | Layar berikutnya |
| <kbd>←</kbd> | Layar sebelumnya |
| <kbd>P</kbd> / <kbd>1</kbd> | Catat baik dan lanjutkan |
| <kbd>F</kbd> / <kbd>2</kbd> | Catat masalah dan lanjutkan |
| <kbd>H</kbd> | Tampilkan/sembunyikan petunjuk |
| <kbd>Esc</kbd> | Akhiri pemeriksaan |

Panel petunjuk tersembunyi setelah empat detik agar tidak menutupi pola. Pilih layar untuk menampilkannya lagi.

## Fitur utama

- Hasil, pemeriksaan manual, dan tanggal terpisah untuk PC dan ponsel
- Status baik / masalah / tidak berlaku dan lanjut dari langkah yang belum selesai
- Tanggal keputusan aman antara penerimaan dan batas yang dikonfirmasi penjual
- Kartu keputusan dan laporan yang dapat disalin dalam bahasa saat ini
- Kontrol keyboard dan sentuh, tata letak responsif, serta pengganti layar penuh
- Tanpa dependensi, analitik, font eksternal, atau pengiriman ke server

## Data dan penggunaan offline

Bahasa, mode, hasil, dan tanggal hanya berada di `localStorage` browser saat ini. Unduh repositori dan buka `index.html` secara langsung untuk penggunaan offline.

```bash
python3 -m http.server 4173
```

## Lisensi

MIT
