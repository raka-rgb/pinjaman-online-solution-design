# 2. Screen flow dan ERD

## Screen flow

![Screen flow](../diagrams/2-screen-flow.png)

Di Beranda, user yang pinjamannya masih diproses atau belum lunas tidak bisa membuka form pengajuan.

## ERD

![ERD](../diagrams/3-erd.png)

Status di `loans` ada empat: `PROCESSING`, `ACTIVE`, `REJECTED`, dan `PAID_OFF`. Cicilan dibuat saat pinjaman diterima. Sisa utang adalah jumlah cicilan yang belum dibayar.
