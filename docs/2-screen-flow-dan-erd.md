# 2. Screen flow dan ERD

## 2.1. Screen flow

Di Beranda, user yang pinjamannya masih dalam proses atau belum lunas tidak dapat membuka form pengajuan.

![Screen flow](../diagrams/2-screen-flow.png)

## 2.2. ERD

Status di `loans` ada empat: `PROCESSING`, `ACTIVE`, `REJECTED`, dan `PAID_OFF`. Cicilan dibuat saat pinjaman diterima. Sisa utang adalah jumlah cicilan yang belum dibayar.

![ERD](../diagrams/3-erd.png)
