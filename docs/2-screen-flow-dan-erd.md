# 2. *Screen Flow* dan ERD

## 2.1. Screen Flow

Di Beranda, user yang pinjamannya masih dalam proses atau belum lunas tidak dapat membuka form pengajuan.

![Screen flow](../diagrams/2-screen-flow.png)

***Gambar 2. Screen Flow***

## 2.2. ERD

Status di `loans` ada empat:

1. `PROCESSING`
2. `ACTIVE`
3. `REJECTED`
4. `PAID_OFF`

Cicilan dibuat saat pinjaman diterima. Sisa utang adalah jumlah cicilan yang belum dibayar.

![ERD](../diagrams/3-erd.png)

***Gambar 3.*** **ERD**
