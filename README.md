# kasku

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
# Daftar Fitur KasKu

KasKu adalah aplikasi pencatat keuangan pribadi untuk mahasiswa (anak kos).

## A. Fitur yang sudah dibuat

### 1. Akun
- Halaman **Login** dan **Register** dengan validasi form (format email, password minimal 6 karakter, konfirmasi password)
- Tombol tampilkan/sembunyikan password
- Logout dari halaman Pengaturan

### 2. Dashboard
- **Saldo bulan ini**, total pemasukan, dan total pengeluaran
- **Pengeluaran per kategori** dengan bar proporsi
- **Banner peringatan merah** jika ada kategori yang melebihi anggaran
- **Kirim laporan bulanan** ke server (REST API POST) dengan status loading, error + "Coba lagi", dan berhasil
- Tarik ke bawah untuk memuat ulang

### 3. Transaksi
- **Daftar transaksi** per bulan, urut dari yang terbaru
- **Filter per bulan** (tombol ‹ › atau pilih bulan lewat kalender)
- **Tambah dan edit transaksi**: jenis (pemasukan/pengeluaran), nominal, mata uang, kategori, tanggal, catatan
- **Detail transaksi**: nominal asli, kurs yang dipakai, status sinkronisasi
- **Hapus transaksi** dengan geser ke kiri atau tombol hapus, disertai konfirmasi
- **SnackBar peringatan** saat transaksi baru membuat kategori melebihi anggaran

### 4. Konversi Mata Uang
- Input transaksi dalam **8 mata uang** (IDR, USD, EUR, SGD, MYR, JPY, SAR, AUD)
- **Kurs real-time** dari open.er-api.com, otomatis dikonversi ke IDR
- Menangani loading, error/timeout 10 detik (dengan tombol "Coba lagi"), dan kurs tidak tersedia
- Menyimpan nominal asli, mata uang, dan hasil konversi IDR

### 5. Anggaran
- Atur **batas pengeluaran per kategori** per bulan
- **Progress bar** pemakaian (oranye ≥ 80%, merah jika melebihi batas)
- Tampilan sisa atau kelebihan anggaran
- Ubah dan hapus anggaran

### 6. Kategori
- Pengeluaran: Makan, Transport, Kos, Kuliah, Hiburan, Lainnya
- Pemasukan: Kiriman, Beasiswa, Gaji
- Setiap kategori punya ikon sendiri

### 7. Pengeluaran Wajib *(fitur tambahan)*
- Catat **tagihan rutin kos**: bayar kos, token listrik, air, WiFi, laundry, galon
- **Template cepat** dan tanggal jatuh tempo bulanan (tanggal 1–28)
- **Status per bulan**: Lunas, Belum dibayar, Segera jatuh tempo (≤ 3 hari), Terlambat
- **Tombol Bayar** yang otomatis mencatat transaksi pengeluaran (nominal bisa diubah)
- Batalkan pembayaran atau lihat transaksi pembayarannya
- Nonaktifkan tagihan tanpa menghapus riwayat
- Kartu ringkasan di Dashboard dengan **"Saldo aman dipakai"** (saldo dikurangi tagihan yang belum dibayar)

### 8. Pengaturan & Tampilan
- **Tema** Sistem / Terang / Gelap
- **Mata uang default** untuk transaksi baru
- Tampilan responsif, tanpa overflow di layar kecil maupun saat keyboard muncul
