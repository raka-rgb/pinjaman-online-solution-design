# 4. Detail *Screen Behavior*

## 4.1. Screen 1 (S1) - Login

![Screen 1 (S1) - Login](../screens/S1-login.png)

- Isi email dan kata sandi. Kalau salah, muncul "Email atau kata sandi salah".
- Tombol biometrik hanya muncul kalau HP mendukung dan user sudah pernah login di HP itu.
- Belum punya akun: ke S2.

## 4.2. Screen 2 (S2) - Registrasi

![Screen 2 (S2) - Registrasi](../screens/S2-registrasi.png)

- Isi nama, NIK, tanggal lahir, alamat, email, nomor telepon, dan kata sandi.
- Tombol Lanjut aktif setelah semua terisi benar.
- Data dicek saat dikirim di S3. Kalau NIK, email, atau nomor telepon sudah terdaftar, user kembali ke S2 dan muncul ajakan login.

## 4.3. Screen 3 (S3) - Upload foto dan KTP

![Screen 3 (S3) - Upload foto dan KTP](../screens/S3-upload-foto-dan-ktp.png)

- User mengambil foto diri dan foto KTP lewat kamera, lalu melihat hasilnya sebelum dikirim.
- Kalau foto buram, user bisa mengulang.
- Setelah berhasil, kembali ke S1.

## 4.4. Screen 4 (S4) - Beranda

![Screen 4 (S4) - Beranda](../screens/S4-beranda.png)

- Belum ada pinjaman: tampil tombol Ajukan pinjaman dan contoh cicilan. Ketuk salah satu contoh untuk mengisi form di S5.
- Masih diproses: tampil kartu status, ketuk untuk ke S7.
- Belum lunas: tampil sisa utang, tagihan bulan ini, dan jatuh tempo. Ketuk untuk ke S8. Tombol Ajukan pinjaman tidak tampil.

## 4.5. Screen 5 (S5) - Ajukan pinjaman

![Screen 5 (S5) - Ajukan pinjaman](../screens/S5-ajukan-pinjaman.png)

- Pilih nominal, maksimal Rp12.000.000. Kalau lebih, muncul pesan di bawah kolom dan tombol Lanjut mati.
- Pilih tenor 1 sampai 12 bulan dari dropdown. Tiap pilihan menampilkan cicilan per bulannya.
- Cicilan per bulan langsung terhitung saat nominal atau tenor diubah. Bunganya dari *backend*, dan cicilan dihitung ulang di *backend* saat pengajuan dikirim.

## 4.6. Screen 6 (S6) - Konfirmasi

![Screen 6 (S6) - Konfirmasi](../screens/S6-konfirmasi.png)

- Tampil nominal, tenor, cicilan per bulan, dan total bayar.
- Tombol Kirim aktif setelah user menyetujui syarat & ketentuan pinjaman. Setelah ditekan, tombol mati supaya tidak terkirim dua kali.

## 4.7. Screen 7 (S7) - Status pengajuan

![Screen 7 (S7) - Status pengajuan](../screens/S7-status-pengajuan.png)

- Diproses: tampil info bahwa pengajuan sedang diperiksa. User boleh menutup aplikasi.
- Diterima: tampil tombol ke S8.
- Ditolak: tampil pesan penolakan dan tombol kembali ke Beranda.

## 4.8. Screen 8 (S8) - Detail tagihan

![Screen 8 (S8) - Detail tagihan](../screens/S8-detail-tagihan.png)

- Tampil sisa utang dan daftar cicilan per bulan dengan status belum dibayar atau lunas.
- Kalau semua cicilan lunas, user bisa mengajukan pinjaman lagi dari Beranda.
