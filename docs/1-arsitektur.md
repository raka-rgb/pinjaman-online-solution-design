# 1. High level architecture

![Arsitektur aplikasi](../diagrams/1-arsitektur.png)

Aplikasi mobile berkomunikasi dengan backend lewat API gateway. Backend dibagi tiga modul:

- User untuk registrasi dan login
- Loan untuk pinjaman dan cicilan
- Notification untuk email dan SMS

Penilaian pinjaman dan pengiriman pesan memakai layanan pihak ketiga. Foto user dan KTP disimpan di file storage, database hanya menyimpan alamat filenya.
