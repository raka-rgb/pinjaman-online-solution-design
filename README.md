# Rancangan Aplikasi Pinjaman Online - Talang

Jawaban test Solution Analyst, Rakandamaesa Ammarputra.

***Case Study***: PT. XYZ ingin membuat aplikasi pinjaman online. User mendaftar menggunakan KTP, dapat mengajukan pinjaman *max*. Rp12.000.000 dengan tenor s.d. 1 Tahun (12 Bulan), serta memantau sisa utang dan tagihan bulanannya.

## 1. *High Level Architecture*

![Arsitektur aplikasi](diagrams/1-arsitektur.png)

***Gambar 1. Application Architecture***

Aplikasi mobile berkomunikasi dengan backend melalui *API gateway*. *Backend* ini saya bagi menjadi 3 modul:

- User untuk Registrasi dan Login
- Loan untuk Pinjaman dan Cicilan
- Notification untuk Email dan SMS

Penilaian pinjaman dan pengiriman pesan menggunakan *third-party*. Foto user dan KTP disimpan di *file storage* pada *server*, sedangkan *database* hanya menyimpan alamat filenya.

Foto KTP dan NIK termasuk data pribadi, jadi aksesnya saya batasi:

- File foto dan KTP tidak bisa dibuka lewat link publik, hanya lewat *backend*.
- NIK disimpan terenkripsi di *database* dan di aplikasi hanya tampil sebagian. Untuk mengecek NIK ganda, *backend* memakai kolom `nik_hash` yang unik.
- Semua komunikasi dari aplikasi ke *backend* memakai HTTPS.

## 2. *Screen Flow* dan ERD

### 2.1. Screen Flow

Di Beranda, user yang pinjamannya masih dalam proses atau belum lunas tidak dapat membuka form pengajuan.

![Screen flow](diagrams/2-screen-flow.png)

***Gambar 2. Screen Flow***

### 2.2. ERD

Status di `loans` ada empat:

1. `PROCESSING`
2. `ACTIVE`
3. `REJECTED`
4. `PAID_OFF`

Cicilan dibuat saat pinjaman diterima. Sisa utang adalah jumlah cicilan yang belum dibayar.

![ERD](diagrams/3-erd.png)

***Gambar 3.*** **ERD**

## 3. Detail *Design API*

| Method | Endpoint | Fungsi | Layar |
| --- | --- | --- | --- |
| POST | `/register` | Simpan data diri, foto, dan KTP | S2, S3 |
| POST | `/login` | Login dengan kata sandi | S1 |
| POST | `/token/refresh` | Login dengan biometrik | S1 |
| GET | `/home` | Utang, tagihan, dan bunga | S4 |
| POST | `/loans` | Ajukan pinjaman | S6 |
| GET | `/loans/{id}` | Status pinjaman dan daftar cicilan | S7, S8 |

### 3.1. Registrasi dan Login

![Sequence registrasi dan login](diagrams/4-seq-akun.png)

***Gambar 4. Sequence*** **Registrasi dan Login**

Biometrik dicocokkan oleh HP, jadi data sidik jari atau wajah tidak dikirim ke *server*. Kalau cocok, aplikasi memakai *token* yang tersimpan di HP.

### 3.2. Pengajuan Pinjaman

Satu user hanya bisa punya satu pinjaman berstatus `PROCESSING` atau `ACTIVE`. Aturan ini dicek di *backend* dan dikunci dengan *unique index* di *database*.

*Backend* menunggu jawaban *credit scoring* paling lama 10 detik. Kalau tidak ada jawaban, status tetap `PROCESSING` dan *backend* mencoba lagi setiap 5 menit, maksimal 12 kali. Kalau setelah 1 jam masih gagal, pengajuan masuk antrean untuk dicek manual oleh tim operasional. User tidak perlu mengajukan ulang.

Hasil pengajuan dikirim lewat email dan SMS secara terpisah, jadi kalau salah satu gagal, yang lain tetap terkirim. Pesan yang gagal dicoba lagi 3 kali, yaitu setelah 1, 5, dan 15 menit. Selama belum terkirim, `sent_at` di `notifications` tetap kosong. Kalau diterima, tagihannya juga langsung tampil di Beranda.

![Sequence pengajuan pinjaman](diagrams/5-seq-pinjaman.png)

***Gambar 5. Sequence*** **Pengajuan Pinjaman**

![Flowchart pengecekan pinjaman](diagrams/6-flow-pinjaman.png)

***Gambar 6. Flowchart*** **Pengecekan Pinjaman**

### 3.3. *Request* dan *Response*

| Endpoint | Request | Response | Error |
| --- | --- | --- | --- |
| `POST /register` | `full_name`, `nik`, `birth_date`, `address`, `email`, `phone`, `password`, file foto, file KTP | `id` | 409 `ALREADY_REGISTERED` |
| `POST /login` | `email`, `password` | `access_token`, `refresh_token` | 401 `INVALID_LOGIN` |
| `POST /token/refresh` | `refresh_token` | `access_token`, `refresh_token` | 401 `TOKEN_EXPIRED` |
| `GET /home` | - | `full_name`, `email`, `phone`, `interest_rate`, `loan`, `remaining_amount`, `installments` | - |
| `POST /loans` | `amount`, `tenor_month` | `id`, `status` | 409 `ACTIVE_LOAN_EXISTS`, 422 `LIMIT_EXCEEDED` |
| `GET /loans/{id}` | - | `amount`, `tenor_month`, `total_amount`, `status`, `created_at`, `decided_at`, `remaining_amount`, `installments` | 404 `LOAN_NOT_FOUND` |

Tiga endpoint terakhir membutuhkan `access_token`. Di `/home`, `loan` kosong kalau tidak ada pinjaman yang berjalan.

`GET /loans/{id}` hanya mengembalikan pinjaman milik user yang login. Kalau `id` milik user lain, backend tetap membalas 404, bukan 403, supaya keberadaan pinjaman orang lain tidak ketahuan.

Contoh pengajuan pinjaman:

```http
POST /loans
{
  "amount": 6000000,
  "tenor_month": 6
}

202 Accepted
{
  "id": "loan-001",
  "status": "PROCESSING"
}
```

Jika masih terdapat pinjaman:

```http
409 Conflict
{
  "code": "ACTIVE_LOAN_EXISTS",
  "message": "Anda masih memiliki pinjaman yang belum lunas."
}
```

## 4. Detail *Screen Behavior*

### 4.1. Screen 1 (S1) - Login

![Screen 1 (S1) - Login](screens/S1-login.png)

- Isi email dan kata sandi. Kalau salah, muncul "Email atau kata sandi salah".
- Tombol biometrik hanya muncul kalau HP mendukung dan user sudah pernah login di HP itu.
- Belum punya akun: ke S2.

### 4.2. Screen 2 (S2) - Registrasi

![Screen 2 (S2) - Registrasi](screens/S2-registrasi.png)

- Isi nama, NIK, tanggal lahir, alamat, email, nomor telepon, dan kata sandi.
- Tombol Lanjut aktif setelah semua terisi benar.
- Data dicek saat dikirim di S3. Kalau NIK, email, atau nomor telepon sudah terdaftar, user kembali ke S2 dan muncul ajakan login.

### 4.3. Screen 3 (S3) - Upload foto dan KTP

![Screen 3 (S3) - Upload foto dan KTP](screens/S3-upload-foto-dan-ktp.png)

- User mengambil foto diri dan foto KTP lewat kamera, lalu melihat hasilnya sebelum dikirim.
- Kalau foto buram, user bisa mengulang.
- Setelah berhasil, kembali ke S1.

### 4.4. Screen 4 (S4) - Beranda

![Screen 4 (S4) - Beranda](screens/S4-beranda.png)

- Belum ada pinjaman: tampil tombol Ajukan pinjaman dan contoh cicilan. Ketuk salah satu contoh untuk mengisi form di S5.
- Masih diproses: tampil kartu status, ketuk untuk ke S7.
- Belum lunas: tampil sisa utang, tagihan bulan ini, dan jatuh tempo. Ketuk untuk ke S8. Tombol Ajukan pinjaman tidak tampil.

### 4.5. Screen 5 (S5) - Ajukan pinjaman

![Screen 5 (S5) - Ajukan pinjaman](screens/S5-ajukan-pinjaman.png)

- Pilih nominal, maksimal Rp12.000.000. Kalau lebih, muncul pesan di bawah kolom dan tombol Lanjut mati.
- Pilih tenor 1 sampai 12 bulan dari dropdown. Tiap pilihan menampilkan cicilan per bulannya.
- Cicilan per bulan langsung terhitung saat nominal atau tenor diubah. Bunganya dari *backend*, dan cicilan dihitung ulang di *backend* saat pengajuan dikirim.

### 4.6. Screen 6 (S6) - Konfirmasi

![Screen 6 (S6) - Konfirmasi](screens/S6-konfirmasi.png)

- Tampil nominal, tenor, cicilan per bulan, dan total bayar.
- Tombol Kirim aktif setelah user menyetujui syarat & ketentuan pinjaman. Setelah ditekan, tombol mati supaya tidak terkirim dua kali.

### 4.7. Screen 7 (S7) - Status pengajuan

![Screen 7 (S7) - Status pengajuan](screens/S7-status-pengajuan.png)

- Diproses: tampil info bahwa pengajuan sedang diperiksa. User boleh menutup aplikasi.
- Diterima: tampil tombol ke S8.
- Ditolak: tampil pesan penolakan dan tombol kembali ke Beranda.

### 4.8. Screen 8 (S8) - Detail tagihan

![Screen 8 (S8) - Detail tagihan](screens/S8-detail-tagihan.png)

- Tampil sisa utang dan daftar cicilan per bulan dengan status belum dibayar atau lunas.
- Kalau semua cicilan lunas, user bisa mengajukan pinjaman lagi dari Beranda.

## 5. Pengembangan Lanjutan

Tiga hal ini di luar *user story* pada soal test *assessment*, tetapi menurut saya dibutuhkan jika aplikasinya ingin dirilis.

### 5.1. Verifikasi Nomor Telepon dan Email

Hasil pengajuan dikirim lewat email dan SMS, jadi keduanya harus dipastikan milik user.

![Verifikasi nomor telepon](screens/P1-verifikasi-otp.png)

- Setelah registrasi, kode 6 digit dikirim lewat SMS. Kode berlaku 5 menit dan maksimal 3 kali salah.
- Email diverifikasi lewat tautan yang dikirim ke email user.
- Tambahan: `POST /verify`, serta kolom `phone_verified_at` dan `email_verified_at` di `users`.

### 5.2. Rekening Pencairan

Pinjaman yang diterima dicairkan ke rekening milik user sendiri.

![Rekening pencairan](screens/P2-rekening-pencairan.png)

- Nama pemilik rekening dicek ke bank dan harus sama dengan KTP.
- Rekening tampil lagi di Konfirmasi sebelum pengajuan dikirim.
- Status pinjaman jadi `ACTIVE` setelah dana berhasil dicairkan.
- Tambahan: `POST /bank-accounts`, tabel `bank_accounts`, dan layanan transfer bank.

### 5.3. Pembayaran Cicilan

User membayar cicilan terdekat lewat *virtual account*.

![Bayar cicilan](screens/P3-bayar-cicilan.png)

- Tombol Bayar di S8 membuat nomor *virtual account* untuk cicilan tersebut.
- *Payment gateway* memberi tahu *backend* saat pembayaran masuk, lalu status cicilan jadi lunas.
- Kalau semua cicilan sudah lunas, status pinjaman jadi `PAID_OFF`.
- Tambahan: `POST /installments/{id}/pay`, `POST /payments/callback`, tabel `payments`, dan *payment gateway*.
