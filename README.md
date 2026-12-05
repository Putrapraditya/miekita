# MieKita

Prototipe UI pelanggan untuk pemesanan makanan UMKM dengan pengambilan di kedai.

## Menjalankan

Buka `index.html` langsung di browser, atau gunakan Node.js tanpa instalasi dependency:

```sh
node serve.cjs
```

Buka http://127.0.0.1:4173.

## Interaksi

- Filter kategori dan pencarian menu.
- Pilihan level pedas, topping, jumlah, dan catatan.
- Keranjang dengan perhitungan harga otomatis.
- Checkout tanpa akun pelanggan.
- Bayar di kasir atau simulasi QRIS.
- Pelacakan pesanan dengan tombol simulasi perubahan status dari kedai.
- Pembatalan sebelum konfirmasi dan cetak struk setelah selesai.
- Tampilan responsif untuk desktop dan ponsel.

## Batas prototipe

Semua pesanan, pembayaran, dan informasi kedai adalah simulasi. Belum ada backend, dashboard owner, atau payment gateway. Keranjang dan pesanan terakhir disimpan di localStorage pada browser yang digunakan; pesanan baru mengganti pelacakan sebelumnya. Gunakan data kontak contoh saat mencoba checkout.

Foto ilustrasi menggunakan Unsplash, font menggunakan Google Fonts; keduanya memerlukan koneksi internet. UI tetap menggunakan font cadangan jika font eksternal tidak tersedia.

## Struktur

- `index.html`: halaman katalog dan dialog checkout.
- `style.css`: tampilan dan responsive layout.
- `app.js`: interaksi pelanggan dan data demo.
- `serve.cjs`: server statis lokal tanpa dependency.

## Validasi

```sh
node --check app.js
node --check serve.cjs
```

Alur pemilihan topping, total keranjang, checkout bayar di kasir, perubahan status hingga selesai, dan buka/tutup keranjang ponsel telah dicoba melalui browser pada prototipe asal.
