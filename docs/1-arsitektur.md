# 1. *High Level Architecture*

![Arsitektur aplikasi](../diagrams/1-arsitektur.png)

***Gambar 1. Application Architecture***

Aplikasi mobile berkomunikasi dengan backend melalui *API gateway*. *Backend* ini saya bagi menjadi 3 modul:

- User untuk Registrasi dan Login
- Loan untuk Pinjaman dan Cicilan
- Notification untuk Email dan SMS

Penilaian pinjaman dan pengiriman pesan menggunakan *third-party*. Foto user dan KTP disimpan di *file storage* pada *server*, sedangkan *database* hanya menyimpan alamat filenya.
