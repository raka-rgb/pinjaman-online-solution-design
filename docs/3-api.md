# 3. Detail *Design API*

| Method | Endpoint | Fungsi | Layar |
| --- | --- | --- | --- |
| POST | `/register` | Simpan data diri, foto, dan KTP | S2, S3 |
| POST | `/login` | Login dengan kata sandi | S1 |
| POST | `/token/refresh` | Login dengan biometrik | S1 |
| GET | `/home` | Sisa utang, tagihan bulan ini, dan bunga | S4 |
| POST | `/loans` | Ajukan pinjaman | S6 |
| GET | `/loans/{id}` | Status pinjaman dan daftar cicilan | S7, S8 |

## 3.1. Registrasi dan Login

![Sequence registrasi dan login](../diagrams/4-seq-akun.png)

***Gambar 4. Sequence*** **Registrasi dan Login**

Biometrik dicocokkan oleh HP, jadi data sidik jari atau wajah tidak dikirim ke *server*. Kalau cocok, aplikasi memakai *token* yang tersimpan di HP.

## 3.2. Pengajuan Pinjaman

Satu user hanya bisa punya satu pinjaman berstatus `PROCESSING` atau `ACTIVE`. Aturan ini dicek di *backend* dan dikunci dengan *unique index* di *database*. Jika *credit scoring* tidak merespons, *backend* mencoba lagi secara berkala dan status tetap `PROCESSING`.

![Sequence pengajuan pinjaman](../diagrams/5-seq-pinjaman.png)

***Gambar 5. Sequence*** **Pengajuan Pinjaman**

![Flowchart pengecekan pinjaman](../diagrams/6-flow-pinjaman.png)

***Gambar 6. Flowchart*** **Pengecekan Pinjaman**

## 3.3. Contoh *Request* dan *Response*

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
