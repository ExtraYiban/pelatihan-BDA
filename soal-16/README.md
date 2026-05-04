# 📝 Soal 16 - JOIN + Agregat + GROUP BY

## 📖 Konteks Cerita Database

**Bagian analisis data** toko online ingin membuat laporan **top customer berdasarkan total belanja** untuk identifikasi pelanggan setia dan strategi retention. Laporan harus menampilkan **total belanja per pelanggan**, diurutkan dari yang terbesar agar mudah diidentifikasi.

Data ini berguna untuk program loyalty, personalized marketing, dan customer segmentation.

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
| 1 | 1 | 2026-04-01 | Selesai | 15250000.00 |
| 2 | 2 | 2026-04-02 | Dikirim | 425000.00 |
| 3 | 3 | 2026-04-03 | Pending | 85000.00 |
| 4 | 1 | 2026-04-04 | Selesai | 120000.00 |
| 5 | 4 | 2026-04-05 | Dibatalkan | 350000.00 |

---

## ❓ Soal

**Hitung total belanja (`SUM(total_bayar)`) per pelanggan yang sudah pernah memesan. Tampilkan `nama_pelanggan` dan `total_belanja`, urutkan dari yang terbesar. Gunakan `INNER JOIN`, `SUM()`, dan `GROUP BY`.**

### Petunjuk Query
- Gunakan `INNER JOIN` antara PELANGGAN dan PESANAN
- Gunakan `SUM(total_bayar)` untuk menghitung total per pelanggan
- Gunakan `GROUP BY nama_pelanggan` atau `GROUP BY id_pelanggan`
- Gunakan `ORDER BY total_belanja DESC` untuk urutan terbesar
- Hasil: 4 baris (pelanggan yang pernah memesan, tanpa Eko Saputra karena tidak ada pesanan)

---

## ✅ Contoh Output yang Diharapkan

| nama_pelanggan | total_belanja |
|---|---|
| Andi Pratama | 15370000.00 |
| Budi Santoso | 425000.00 |
| Dina Marlina | 350000.00 |
| Citra Dewi | 85000.00 |

**Penjelasan:**
- Andi Pratama: 15250000 + 120000 = 15370000
- Budi Santoso: 425000
- Dina Marlina: 350000
- Citra Dewi: 85000

---

## 📚 Penjelasan JOIN + GROUP BY + Agregat

Urutan eksekusi:
1. **FROM + JOIN** → Gabungkan tabel
2. **WHERE** → Filter baris (optional)
3. **GROUP BY** → Kelompokkan berdasarkan kolom
4. **HAVING** → Filter grup (optional)
5. **SELECT + Agregat** → Tampilkan hasil dengan fungsi agregat
6. **ORDER BY** → Urutkan hasil

```sql
SELECT PELANGGAN.nama_pelanggan, SUM(PESANAN.total_bayar) AS total_belanja
FROM PELANGGAN
INNER JOIN PESANAN ON PELANGGAN.id_pelanggan = PESANAN.id_pelanggan
GROUP BY PELANGGAN.id_pelanggan, PELANGGAN.nama_pelanggan
ORDER BY total_belanja DESC;
```

**Fungsi Agregat Umum:**
- `SUM()` → Total
- `COUNT()` → Jumlah baris
- `AVG()` → Rata-rata
- `MAX()` → Nilai maksimal
- `MIN()` → Nilai minimal
