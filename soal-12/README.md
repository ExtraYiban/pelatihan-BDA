# 📝 Soal 12 - INNER JOIN 3 Tabel

## 📖 Konteks Cerita Database

**Bagian Customer Service** toko online ingin membuat laporan detail pesanan pelanggan. Laporan ini harus menampilkan **siapa yang memesan**, **produk apa yang dipesan**, **berapa jumlahnya**, dan **berapa harganya per item**.

Data ini diperlukan untuk verifikasi invoice, konfirmasi pesanan, dan tracking kepuasan pelanggan.

---

## 🗄️ Setup Database

Gunakan database `toko_online_db` yang telah dibuat sebelumnya. Pastikan semua tabel sudah ada dan berisi data awal.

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
| 1 | 1 | 2026-04-01 | Selesai | 15250000.00 |
| 2 | 2 | 2026-04-02 | Dikirim | 425000.00 |
| 3 | 3 | 2026-04-03 | Pending | 85000.00 |
| 4 | 1 | 2026-04-04 | Selesai | 120000.00 |
| 5 | 4 | 2026-04-05 | Dibatalkan | 350000.00 |

### Tabel DETAIL_PESANAN

| id_detail | id_pesanan | id_produk | jumlah | subtotal |
|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 15000000.00 |
| 2 | 1 | 2 | 1 | 250000.00 |
| 3 | 2 | 4 | 1 | 350000.00 |
| 4 | 2 | 3 | 1 | 75000.00 |
| 5 | 3 | 5 | 1 | 85000.00 |
| 6 | 4 | 6 | 1 | 120000.00 |
| 7 | 5 | 4 | 1 | 350000.00 |

### Tabel PRODUK

| id_produk | nama_produk | id_kategori | harga | stok |
|---|---|---|---|---|
| 1 | Laptop Gaming | 1 | 15000000.00 | 5 |
| 2 | Mouse Wireless | 1 | 250000.00 | 20 |
| 3 | Kaos Polos | 2 | 75000.00 | 50 |
| 4 | Celana Jeans | 2 | 350000.00 | 30 |
| 5 | Kopi Arabica 250gr | 3 | 85000.00 | 100 |
| 6 | Buku SQL Dasar | 4 | 120000.00 | 15 |

---

## ❓ Soal

**Tampilkan `nama_pelanggan`, `nama_produk`, `jumlah`, dan `subtotal` untuk setiap detail pesanan. Gabungkan tabel `PELANGGAN` → `PESANAN` → `DETAIL_PESANAN` → `PRODUK`.**

### Petunjuk Query
- Gunakan 4 tabel: PELANGGAN, PESANAN, DETAIL_PESANAN, PRODUK
- Gunakan `INNER JOIN` 3 kali:
  - PELANGGAN ↔ PESANAN (ON id_pelanggan)
  - PESANAN ↔ DETAIL_PESANAN (ON id_pesanan)
  - DETAIL_PESANAN ↔ PRODUK (ON id_produk)
- Hasil: 7 baris (semua detail pesanan dengan nama pelanggan dan nama produk)

---

## ✅ Contoh Output yang Diharapkan

| nama_pelanggan | nama_produk | jumlah | subtotal |
|---|---|---|---|
| Andi Pratama | Laptop Gaming | 1 | 15000000.00 |
| Andi Pratama | Mouse Wireless | 1 | 250000.00 |
| Budi Santoso | Celana Jeans | 1 | 350000.00 |
| Budi Santoso | Kaos Polos | 1 | 75000.00 |
| Citra Dewi | Kopi Arabica 250gr | 1 | 85000.00 |
| Andi Pratama | Buku SQL Dasar | 1 | 120000.00 |
| Dina Marlina | Celana Jeans | 1 | 350000.00 |

---

## 📚 Penjelasan Multi-Table JOIN

**Menggabungkan lebih dari 2 tabel dengan INNER JOIN:**

```sql
SELECT kolom1, kolom2, ...
FROM TABEL_A
INNER JOIN TABEL_B ON TABEL_A.id = TABEL_B.id_a
INNER JOIN TABEL_C ON TABEL_B.id = TABEL_C.id_b
INNER JOIN TABEL_D ON TABEL_C.id = TABEL_D.id_c
```

**Urutan JOIN Penting:** Harus mengikuti foreign key relationship untuk mendapatkan hasil yang benar.

---

## 🔗 Bonus: Multi-Table JOIN dengan Format CONCAT()

**Soal Bonus:**

Tampilkan detail pesanan dalam format `'Pelanggan: XXXX | Produk: YYYY | Qty: ZZ | Subtotal: Rp WWWW'` menggunakan `CONCAT()`.

### Petunjuk:
- Gunakan 4 tabel: PELANGGAN, PESANAN, DETAIL_PESANAN, PRODUK
- Gunakan `INNER JOIN` untuk menggabungkan semua tabel
- Gunakan `CONCAT()` untuk menggabungkan data dengan pemisah
- Gunakan `FORMAT()` untuk format harga
- Urutkan dengan `ORDER BY PESANAN.id_pesanan, PRODUK.nama_produk`
- Buat alias kolom dengan nama `Detail_Pesanan_Lengkap`

### ✅ Output yang Diharapkan:

| Detail_Pesanan_Lengkap |
|---|
| Pelanggan: Andi Pratama \| Produk: Laptop Gaming \| Qty: 1 \| Subtotal: Rp 15,000,000 |
| Pelanggan: Andi Pratama \| Produk: Mouse Wireless \| Qty: 1 \| Subtotal: Rp 250,000 |
| Pelanggan: Budi Santoso \| Produk: Celana Jeans \| Qty: 1 \| Subtotal: Rp 350,000 |
| Pelanggan: Budi Santoso \| Produk: Kaos Polos \| Qty: 1 \| Subtotal: Rp 75,000 |
| Pelanggan: Citra Dewi \| Produk: Kopi Arabica 250gr \| Qty: 1 \| Subtotal: Rp 85,000 |
| Pelanggan: Andi Pratama \| Produk: Buku SQL Dasar \| Qty: 1 \| Subtotal: Rp 120,000 |
| Pelanggan: Dina Marlina \| Produk: Celana Jeans \| Qty: 1 \| Subtotal: Rp 350,000 |
