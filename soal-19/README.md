# 📝 Soal 19 - Subquery dalam JOIN

## 📖 Konteks Cerita Database

**Bagian penjualan** toko online ingin membuat laporan **best seller** untuk mengetahui produk mana yang paling laris terjual. Laporan harus menampilkan **nama produk** dan **total jumlah terjual**.

Data ini membantu untuk inventory planning, prioritas restocking, dan strategi promosi.

---

## 🗄️ Setup Database

Gunakan database `toko_online_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel PRODUK

| id_produk | nama_produk | id_kategori | harga | stok |
|---|---|---|---|---|
| 1 | Laptop Gaming | 1 | 15000000.00 | 5 |
| 2 | Mouse Wireless | 1 | 250000.00 | 20 |
| 3 | Kaos Polos | 2 | 75000.00 | 50 |
| 4 | Celana Jeans | 2 | 350000.00 | 30 |
| 5 | Kopi Arabica 250gr | 3 | 85000.00 | 100 |
| 6 | Buku SQL Dasar | 4 | 120000.00 | 15 |
| 7 | Headphone Bluetooth | 1 | 450000.00 | 0 |
| 8 | Tas Ransel | 2 | 275000.00 | 12 |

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

---

## ❓ Soal

**Tampilkan produk yang pernah dipesan (`id_produk` ada di `DETAIL_PESANAN`) beserta total jumlah terjual (`SUM(jumlah)`). Gunakan `INNER JOIN` antara PRODUK dan DETAIL_PESANAN, dengan `GROUP BY` dan agregat, atau gunakan subquery.**

### Petunjuk Query
- Gunakan `INNER JOIN` antara PRODUK dan DETAIL_PESANAN
- Gunakan `SUM(jumlah)` untuk total terjual
- Gunakan `GROUP BY id_produk` dan `nama_produk`
- Filter hanya produk yang ada di DETAIL_PESANAN (INNER JOIN sudah menghandle ini)
- Hasil: 6 baris (produk yang pernah dipesan)

---

## ✅ Contoh Output yang Diharapkan

| nama_produk | total_terjual |
|---|---|
| Laptop Gaming | 1 |
| Mouse Wireless | 1 |
| Celana Jeans | 2 |
| Kaos Polos | 1 |
| Kopi Arabica 250gr | 1 |
| Buku SQL Dasar | 1 |

**Penjelasan:**
- Laptop Gaming: 1 unit (detail_id = 1)
- Mouse Wireless: 1 unit (detail_id = 2)
- Celana Jeans: 2 unit (detail_id = 3 dan 7)
- Kaos Polos: 1 unit (detail_id = 4)
- Kopi Arabica: 1 unit (detail_id = 5)
- Buku SQL Dasar: 1 unit (detail_id = 6)

---

## 📚 Penjelasan JOIN + GROUP BY + Agregat untuk Sales Analysis

**Opsi 1: JOIN + GROUP BY + SUM**
```sql
SELECT P.nama_produk, SUM(DP.jumlah) AS total_terjual
FROM PRODUK P
INNER JOIN DETAIL_PESANAN DP ON P.id_produk = DP.id_produk
GROUP BY P.id_produk, P.nama_produk
ORDER BY total_terjual DESC;
```

**Opsi 2: Menggunakan Subquery (alternatif)**
```sql
SELECT P.nama_produk,
       (SELECT SUM(jumlah) FROM DETAIL_PESANAN WHERE id_produk = P.id_produk) AS total_terjual
FROM PRODUK P
WHERE id_produk IN (SELECT DISTINCT id_produk FROM DETAIL_PESANAN);
```

**Kedua metode menghasilkan output yang sama.**

**Produk yang TIDAK Muncul:**
- Headphone Bluetooth (id=7): Tidak ada dalam DETAIL_PESANAN
- Tas Ransel (id=8): Tidak ada dalam DETAIL_PESANAN

Produk ini tidak muncul karena INNER JOIN hanya menampilkan produk yang ada di DETAIL_PESANAN.
