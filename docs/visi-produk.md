@'
# Visi Produk KantinKita

## Visi Produk
Menjadi sistem pendukung operasional kantin kampus yang cepat, tertib, dan transparan untuk mempermudah pencatatan transaksi kasir, pemesanan serta preorder mahasiswa, pengelolaan stok stan, dan pemantauan laporan penjualan oleh pengelola.

## Pengguna Sasaran
* **Kasir Kantin**: Petugas yang mencatat transaksi penjualan, metode pembayaran, dan memperbarui status pesanan.
* **Mahasiswa**: Pembeli di lingkungan kampus yang melihat menu, memesan makanan/preorder, memilih waktu pengambilan, dan memantau status pesanan.
* **Pemilik Stan**: Penyedia makanan dan minuman yang mengelola menu serta memperbarui stok.
* **Pengelola Kantin**: Pihak yang memantau laporan penjualan harian dan menyaring data penjualan berdasarkan tanggal.
'@ | Set-Content -Path docs/visi-produk.md -Encoding utf8

git status
git add docs/visi-produk.md
git commit -m "docs: tambahkan visi produk KantinKita"