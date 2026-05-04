# 📝 Soal 28 - JOIN + GROUP BY + HAVING

## 📖 Konteks Cerita Database

**Bagian HR & compensation** ingin mengidentifikasi **high performers (top sales)** untuk:
- Perhitungan bonus/insentif
- Promosi dan career development
- Retention strategy

Kriteria: Hanya karyawan dengan **total penjualan > 70 juta** yang termasuk high performer.

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel KARYAWAN

| id_karyawan | nama | id_dept | jabatan |
|---|---|---|---|
| 3 | Citra Dewi | 2 | Sales |
| 4 | Dina Marlina | 2 | Sales Lead |
| 10 | Joko Susilo | 2 | Intern |

### Tabel PENJUALAN

| id_penjualan | id_karyawan | tanggal | total_penjualan |
|---|---|---|---|
| 1 | 3 | 2026-01-10 | 45000000.00 |
| 2 | 3 | 2026-02-15 | 60000000.00 |
| 3 | 4 | 2026-01-05 | 75000000.00 |
| 4 | 4 | 2026-03-10 | 90000000.00 |
| 5 | 3 | 2026-03-20 | 30000000.00 |
| 6 | 10 | 2026-04-01 | 15000000.00 |

---

## ❓ Soal

**Tampilkan nama karyawan yang **total penjualannya melebihi 70.000.000**. Gunakan `INNER JOIN`, `GROUP BY`, dan `HAVING`. Urutkan dari total penjualan terbesar.**

### Petunjuk Query
- Gunakan `SELECT nama, SUM(total_penjualan) AS total_penjualan`
- Gunakan `INNER JOIN` antara KARYAWAN dan PENJUALAN
- Gunakan `GROUP BY id_karyawan, nama`
- Gunakan `HAVING SUM(total_penjualan) > 70000000`
- Gunakan `ORDER BY total_penjualan DESC`
- Hasil: 2 orang (Citra dan Dina)

---

## ✅ Contoh Output yang Diharapkan

| nama | total_penjualan |
|---|---|
| Dina Marlina | 165000000.00 |
| Citra Dewi | 135000000.00 |

**Penjelasan:**
- Dina Marlina: 75M + 90M = 165M > 70M ✓
- Citra Dewi: 45M + 60M + 30M = 135M > 70M ✓
- Joko Susilo: 15M < 70M ✗ (tidak ditampilkan)

---

## 📚 Penjelasan JOIN + GROUP BY + HAVING Stack

**Struktur lengkap:**

```sql
SELECT KARYAWAN.nama, SUM(PENJUALAN.total_penjualan) AS total_penjualan
FROM KARYAWAN
INNER JOIN PENJUALAN ON KARYAWAN.id_karyawan = PENJUALAN.id_karyawan
GROUP BY KARYAWAN.id_karyawan, KARYAWAN.nama
HAVING SUM(PENJUALAN.total_penjualan) > 70000000
ORDER BY total_penjualan DESC;
```

**Urutan Eksekusi:**
1. **FROM KARYAWAN** → Ambil tabel karyawan
2. **INNER JOIN PENJUALAN** → Join dengan penjualan (hanya yang cocok)
3. **GROUP BY** → Kelompokkan per karyawan
4. **HAVING** → Filter grup yang total penjualan > 70M
5. **SELECT** → Tampilkan nama dan total
6. **ORDER BY** → Urutkan descending

---

## 📌 Kombinasi Operasi

Soal ini menggabungkan:
- ✓ JOIN (menghubungkan 2 tabel)
- ✓ GROUP BY (agregrasi data)
- ✓ Fungsi agregat (SUM)
- ✓ Filter post-agregat (HAVING)
- ✓ Sorting (ORDER BY)

Ini adalah query tingkat menengah yang sering digunakan dalam reporting dan business intelligence.
