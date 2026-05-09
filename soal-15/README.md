# 📝 Soal 15 - INNER JOIN + WHERE

## 📖 Konteks Cerita Database

**Bagian finance** toko online ingin membuat laporan **pesanan yang selesai** untuk verifikasi pembayaran dan pengiriman. Laporan ini harus menampilkan **siapa yang memesan** dan **berapa total yang dibayarnya**, tetapi hanya untuk pesanan yang sudah `'Selesai'`.

Data ini diperlukan untuk laporan keuangan bulanan dan rekapitulasi revenue.

---

## 🗄️ Setup Database

Gunakan database `toko_online_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel PELANGGAN

| id_pelanggan | nama_pelanggan | email | kota |
|---|---|---|---|
| 1 | Andi Pratama | andi@email.com | Jakarta |
| 2 | Budi Santoso | budi@email.com | Surabaya |
| 3 | Citra Dewi | citra@email.com | Bandung |
| 4 | Dina Marlina | dina@email.com | Jakarta |
| 5 | Eko Saputra | eko@email.com | NULL |

### Tabel PESANAN

| id_pesanan | id_pelanggan | tanggal_pesanan | status | total_bayar |
|---|---|---|---|---|
| 1 | 1 | 2026-04-01 | **Selesai** | 15250000.00 |
| 2 | 2 | 2026-04-02 | Dikirim | 425000.00 |
| 3 | 3 | 2026-04-03 | Pending | 85000.00 |
| 4 | 1 | 2026-04-04 | **Selesai** | 120000.00 |
| 5 | 4 | 2026-04-05 | Dibatalkan | 350000.00 |

*Baris dengan status `'Selesai'` ditandai dengan bold*

---

## ❓ Soal

**Tampilkan `nama_pelanggan` dan `total_bayar` hanya untuk pesanan dengan status `'Selesai'`. Gabungkan tabel `PELANGGAN` dan `PESANAN` menggunakan `INNER JOIN` dan filter dengan `WHERE status = 'Selesai'`.**

### Petunjuk Query
- Gunakan `INNER JOIN` antara PELANGGAN dan PESANAN
- Gunakan `WHERE status = 'Selesai'` untuk filter
- Hasil: 2 baris (pesanan Andi Pratama yang selesai)

---

## ✅ Contoh Output yang Diharapkan

| nama_pelanggan | total_bayar |
|---|---|
| Andi Pratama | 15250000.00 |
| Andi Pratama | 120000.00 |

---

## 📚 Penjelasan JOIN + WHERE

Urutan eksekusi query:
1. **FROM** → Ambil tabel
2. **INNER JOIN** → Gabungkan tabel berdasarkan kondisi ON
3. **WHERE** → Filter hasil berdasarkan kondisi tambahan
4. **SELECT** → Pilih kolom yang ditampilkan

```sql
SELECT nama_pelanggan, total_bayar
FROM PELANGGAN
INNER JOIN PESANAN ON PELANGGAN.id_pelanggan = PESANAN.id_pelanggan
WHERE PESANAN.status = 'Selesai';
```

Filter dengan `WHERE` dilakukan **setelah** JOIN, bukan sebelumnya.

---

## 🔗 Bonus: Menggabungkan Kolom dengan CONCAT() pada JOIN

**Soal Bonus:**

Tampilkan informasi pelanggan dalam format `'Nama (Email)'` menggunakan `CONCAT()` dan hanya untuk pesanan yang selesai, dengan alias `Info_Pelanggan`.

### Petunjuk:
- Gunakan `INNER JOIN` untuk menggabungkan PELANGGAN dan PESANAN
- Gunakan `WHERE PESANAN.status = 'Selesai'` untuk filter pesanan yang selesai
- Gunakan `CONCAT()` untuk menggabungkan nama_pelanggan dan email dengan format `'Nama (Email)'`
- Tampilkan kolom Info_Pelanggan dan total_bayar
- Urutkan dengan `ORDER BY PESANAN.tanggal_pesanan`
- Buat alias kolom untuk hasil concatenate dengan nama `Info_Pelanggan`

### ✅ Output yang Diharapkan:

| Info_Pelanggan | total_bayar |
|---|---|
| Andi Pratama (andi@email.com) | 15250000.00 |
| Andi Pratama (andi@email.com) | 120000.00 |
