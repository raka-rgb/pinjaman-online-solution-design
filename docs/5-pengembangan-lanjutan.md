# 5. Pengembangan Lanjutan

Tiga hal ini di luar *user story* pada soal, tetapi dibutuhkan kalau aplikasinya dirilis.

## 5.1. Verifikasi Nomor Telepon dan Email

Hasil pengajuan dikirim lewat email dan SMS, jadi keduanya harus dipastikan milik user.

![Verifikasi nomor telepon](../screens/P1-verifikasi-otp.png)

- Setelah registrasi, kode 6 digit dikirim lewat SMS. Kode berlaku 5 menit dan maksimal 3 kali salah.
- Email diverifikasi lewat tautan yang dikirim ke email user.
- Tambahan: `POST /verify`, serta kolom `phone_verified_at` dan `email_verified_at` di `users`.

## 5.2. Rekening Pencairan

Pinjaman yang diterima dicairkan ke rekening milik user sendiri.

![Rekening pencairan](../screens/P2-rekening-pencairan.png)

- Nama pemilik rekening dicek ke bank dan harus sama dengan KTP.
- Rekening tampil lagi di Konfirmasi sebelum pengajuan dikirim.
- Status pinjaman jadi `ACTIVE` setelah dana berhasil dicairkan.
- Tambahan: `POST /bank-accounts`, tabel `bank_accounts`, dan layanan transfer bank.

## 5.3. Pembayaran Cicilan

User membayar cicilan terdekat lewat *virtual account*.

![Bayar cicilan](../screens/P3-bayar-cicilan.png)

- Tombol Bayar di S8 membuat nomor *virtual account* untuk cicilan tersebut.
- *Payment gateway* memberi tahu *backend* saat pembayaran masuk, lalu status cicilan jadi lunas.
- Kalau semua cicilan sudah lunas, status pinjaman jadi `PAID_OFF`.
- Tambahan: `POST /installments/{id}/pay`, `POST /payments/callback`, tabel `payments`, dan *payment gateway*.
