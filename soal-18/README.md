# 📝 Soal 18 - FULL OUTER JOIN Simulasi

## 📖 Konteks Cerita Database

**Bagian customer relationship management (CRM)** toko online ingin membuat laporan **master pelanggan dan pesanan mereka**. Laporan harus menampilkan:
- Pelanggan yang sudah memesan (beserta data pesanannya)
- Pelanggan yang belum pernah memesan (dengan id_pesanan = NULL)
- Pesanan tanpa pelanggan (jika ada, dengan nama_pelanggan = NULL)

MySQL tidak memiliki `FULL OUTER JOIN` bawaan, jadi harus disimulasikan dengan `UNION` dari `LEFT JOIN` dan `RIGHT JOIN`.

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
| **5** | **Eko Saputra** | **eko@email.com** | **NULL** |

### Tabel PESANAN

| id_pesanan | id_pelanggan | tanggal_pesanan | status | total_bayar |
|---|---|---|---|---|
| 1 | 1 | 2026-04-01 | Selesai | 15250000.00 |
| 2 | 2 | 2026-04-02 | Dikirim | 425000.00 |
| 3 | 3 | 2026-04-03 | Pending | 85000.00 |
| 4 | 1 | 2026-04-04 | Selesai | 120000.00 |
| 5 | 4 | 2026-04-05 | Dibatalkan | 350000.00 |

*Eko Saputra (id=5) tidak memiliki pesanan*

---

## ❓ Soal

**Tampilkan semua pelanggan dan semua pesanan mereka. Pelanggan yang belum pernah memesan tetap muncul dengan `id_pesanan` NULL. Pesanan tanpa pelanggan (jika ada) juga muncul. Gunakan `UNION` dari `LEFT JOIN` dan `RIGHT JOIN` untuk simulasi `FULL OUTER JOIN`.**

### Petunjuk Query
- Buat 2 query terpisah:
  - Query 1: `LEFT JOIN` (semua pelanggan + pesanan yang cocok)
  - Query 2: `RIGHT JOIN` (semua pesanan + pelanggan yang cocok)
- Gunakan `UNION` untuk menggabungkan kedua hasil
- Duplikat akan otomatis dihilangkan oleh UNION
- Hasil: 6 baris (5 pelanggan + 1 pesanan, dengan Eko Saputra yang NULL pesanannya)

---

## ✅ Contoh Output yang Diharapkan

| nama_pelanggan | id_pesanan | total_bayar |
|---|---|---|
| Andi Pratama | 1 | 15250000.00 |
| Andi Pratama | 4 | 120000.00 |
| Budi Santoso | 2 | 425000.00 |
| Citra Dewi | 3 | 85000.00 |
| Dina Marlina | 5 | 350000.00 |
| Eko Saputra | NULL | NULL |

---

## 📚 Penjelasan FULL OUTER JOIN Simulasi

**MySQL tidak support FULL OUTER JOIN, jadi kita simulasikan:**

```sql
-- Query 1: LEFT JOIN (semua pelanggan)
SELECT P.nama_pelanggan, PS.id_pesanan, PS.total_bayar
FROM PELANGGAN P
LEFT JOIN PESANAN PS ON P.id_pelanggan = PS.id_pelanggan

UNION

-- Query 2: RIGHT JOIN (semua pesanan, termasuk yang tidak punya pelanggan)
SELECT P.nama_pelanggan, PS.id_pesanan, PS.total_bayar
FROM PELANGGAN P
RIGHT JOIN PESANAN PS ON P.id_pelanggan = PS.id_pelanggan;
```

**Penjelasan:**
- **LEFT JOIN**: Semua baris dari PELANGGAN + pesanan yang cocok
- **RIGHT JOIN**: Semua baris dari PESANAN + pelanggan yang cocok
- **UNION**: Menggabungkan dan menghilangkan duplikat
- Hasil: Semua kombinasi pelanggan-pesanan, termasuk yang NULL

**Diagram:**
```
PELANGGAN (kiri)      PESANAN (kanan)
┌──────────┐          ┌──────────┐
│ 1        │  ←→  ←→  │ 1        │
│ 2        │  ←→      │ 2        │
│ 3        │  ←→      │ 3        │
│ 4        │  ←→      │ 4        │
│ 5        │  (NULL)  │ 5        │
└──────────┘          └──────────┘
   (NULL dari kanan)     (NULL dari kiri = tidak ada)
```

**LEFT JOIN + RIGHT JOIN = FULL OUTER JOIN**

---

## 🔗 Bonus: FULL OUTER JOIN Simulasi dengan Format CONCAT()

**Soal Bonus:**

Tampilkan master pelanggan dan pesanan dalam format `'Pelanggan: XXXX | Pesanan ID: YY | Total: Rp ZZZ'` menggunakan `CONCAT()` dan `UNION`.

### Petunjuk:
- Buat 2 query terpisah dengan LEFT JOIN dan RIGHT JOIN
- Gunakan `UNION` untuk menggabungkan hasil
- Gunakan `IFNULL()` untuk handle NULL values
- Gunakan `CONCAT()` dan `FORMAT()` untuk format output
- Urutkan hasil akhir
- Buat alias kolom dengan nama `Master_Pelanggan_Pesanan`

### ✅ Output yang Diharapkan:

| Master_Pelanggan_Pesanan |
|---|
| Pelanggan: Andi Pratama \| Pesanan ID: 1 \| Total: Rp 15,250,000 |
| Pelanggan: Andi Pratama \| Pesanan ID: 4 \| Total: Rp 120,000 |
| Pelanggan: Budi Santoso \| Pesanan ID: 2 \| Total: Rp 425,000 |
| Pelanggan: Citra Dewi \| Pesanan ID: 3 \| Total: Rp 85,000 |
| Pelanggan: Dina Marlina \| Pesanan ID: 5 \| Total: Rp 350,000 |
| Pelanggan: Eko Saputra \| Pesanan ID: Belum Ada \| Total: Rp - |
