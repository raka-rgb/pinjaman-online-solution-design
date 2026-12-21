# 4. Detail screen behavior

## S1 Login

<!-- FIGMA:S1 -->

- Isi email dan kata sandi. Kalau salah, muncul "Email atau kata sandi salah".
- Tombol biometrik hanya muncul kalau HP mendukung dan user sudah pernah login di HP itu.
- Belum punya akun: ke S2.

## S2 Registrasi

<!-- FIGMA:S2 -->

- Isi nama, NIK, tanggal lahir, alamat, email, nomor telepon, dan kata sandi.
- Tombol Lanjut aktif setelah semua terisi benar.
- Kalau email atau nomor telepon sudah terdaftar, muncul ajakan login.

## S3 Upload foto dan KTP

<!-- FIGMA:S3 -->

- User mengambil foto diri dan foto KTP lewat kamera, lalu melihat hasilnya sebelum dikirim.
- Kalau foto buram, user bisa mengulang.
- Setelah berhasil, kembali ke S1.

## S4 Beranda

<!-- FIGMA:S4 -->

- Belum ada pinjaman: tampil tombol Ajukan pinjaman.
- Masih diproses: tampil kartu status, ketuk untuk ke S7.
- Belum lunas: tampil sisa utang, tagihan bulan ini, dan jatuh tempo. Ketuk untuk ke S8. Tombol Ajukan pinjaman tidak tampil.

## S5 Ajukan pinjaman

<!-- FIGMA:S5 -->

- Pilih nominal, maksimal Rp12.000.000. Kalau lebih, muncul pesan di bawah kolom dan tombol Lanjut mati.
- Pilih tenor 1 sampai 12 bulan.
- Cicilan per bulan langsung terhitung saat nominal atau tenor diubah.

## S6 Konfirmasi

<!-- FIGMA:S6 -->

- Tampil nominal, tenor, cicilan per bulan, dan total bayar.
- Tombol Kirim aktif setelah user menyetujui syarat pinjaman. Setelah ditekan, tombol mati supaya tidak terkirim dua kali.

## S7 Status pengajuan

<!-- FIGMA:S7 -->

- Diproses: tampil info bahwa pengajuan sedang diperiksa. User boleh menutup aplikasi.
- Diterima: tampil tombol ke S8.
- Ditolak: tampil pesan penolakan dan tombol kembali ke Beranda.

## S8 Detail tagihan

<!-- FIGMA:S8 -->

- Tampil sisa utang dan daftar cicilan per bulan dengan status belum dibayar atau lunas.
- Kalau semua cicilan lunas, user bisa mengajukan pinjaman lagi dari Beranda.
