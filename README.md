# Stempel Foto KTP

Aplikasi web satu file untuk menambahkan watermark berulang pada foto dokumen sebelum dibagikan. Seluruh pemrosesan gambar dilakukan di browser pada perangkat pengguna.

## Fitur

- Memilih gambar dari galeri/perangkat.
- Mengisi keperluan, penerima, dan tanggal (otomatis, bisa diubah).
- Mengatur kepekatan dan ukuran tulisan watermark.
- Menampilkan pratinjau langsung menggunakan HTML Canvas.
- Mengunduh hasil sebagai JPEG.
- Membatasi sisi terpanjang gambar menjadi maksimal 2400 piksel untuk membantu mengurangi penggunaan memori.

## Privasi

- Tidak memakai server atau layanan upload.
- Content Security Policy membatasi koneksi jaringan halaman dengan `connect-src 'none'`.
- Gambar diproses secara lokal menggunakan Canvas.
- Hasil diekspor ulang sebagai JPEG baru; metadata seperti EXIF dari file sumber tidak disalin ke hasil ekspor.

**Catatan:** watermark adalah pengingat/pelabelan visual, bukan perlindungan keamanan atau redaksi permanen. Jangan membagikan foto KTP atau dokumen pribadi kecuali benar-benar diperlukan dan kepada penerima tepercaya. Simpan file asli dengan aman.

## Cara menggunakan

1. Unduh atau clone repository ini.
2. Buka `index.html` di browser modern.
3. Pilih foto.
4. Isi keperluan, penerima, dan tanggal.
5. Sesuaikan kepekatan serta ukuran tulisan.
6. Tekan **Download Hasil**.

Aplikasi tidak memerlukan instalasi dependency, backend, atau koneksi internet setelah file tersedia.

## Teknologi

- HTML
- CSS
- JavaScript
- HTML Canvas API

## Lisensi

MIT. Lihat file [LICENSE](LICENSE).
