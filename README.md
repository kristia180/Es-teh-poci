# Aplikasi Penjualan Es Teh Poci

Aplikasi kasir responsif untuk mengelola menu, stok, transaksi, struk, dan laporan penjualan. Data aplikasi disimpan di `localStorage` browser, sehingga tetap ada saat halaman dimuat ulang pada browser dan perangkat yang sama.

## Menjalankan aplikasi web

```powershell
flutter pub get
flutter run -d chrome
```

Untuk membuat hasil build web:

```powershell
flutter build web
```

## Login demo

- Username: `admin`
- Password: `poci123`

Pilih **Admin** untuk mengelola menu, stok, transaksi, dan laporan. Pilih **Pembeli** untuk masuk dengan nama saja, memilih menu, lalu memilih metode pembayaran. Pesanan QRIS menggunakan kode statis merchant yang ditampilkan di halaman pembeli; pembeli perlu memasukkan nominal total secara manual dan memeriksa nama penerima **Araa, Sembako**. Pesanan tunai maupun QRIS berstatus belum dibayar sampai admin mengonfirmasi pembayaran di halaman Riwayat Transaksi, dan belum masuk ke pendapatan sebelum dikonfirmasi.

Data menu dan transaksi mulai kosong. Admin perlu menambahkan menu sebelum pembeli dapat memesan. Stok berkurang saat pesanan dibuat. Data tersimpan di browser; gunakan ekspor CSV pada halaman laporan untuk menyimpan salinan laporan.
