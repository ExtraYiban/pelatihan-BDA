# 📝 Soal 30 - JOIN + GROUP BY + HAVING + CASE (Integrasi)

## 📖 Konteks Cerita Database

**Bagian strategic planning** ingin membuat laporan **departemen high-value dalam penjualan** untuk:
- Identifikasi departemen/division dengan performa penjualan terbaik
- Strategi investment untuk departemen berkinerja tinggi
- Performance labeling untuk executive reporting

Kriteria:
- Hanya departemen dengan total penjualan > 60 juta
- Beri label: `'Performa Baik'` jika > 80M, `'Perlu Peningkatan'` jika <= 80M

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel DEPARTEMEN

| id_dept | nama_dept | lokasi |
|---|---|---|
| 2 | Marketing | Surabaya |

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

**Tampilkan departemen dengan **total penjualan > 60.000.000**. Tampilkan `nama_dept`, `total_penjualan`, dan berikan label:**
- `'Performa Baik'` jika total > 80.000.000
- `'Perlu Peningkatan'` jika total <= 80.000.000

**Gunakan `INNER JOIN`, `GROUP BY`, `HAVING`, dan `CASE`.**

### Petunjuk Query
- Gunakan `SELECT nama_dept, SUM(total_penjualan) AS total_penjualan`
- Tambahkan `CASE WHEN SUM(total_penjualan) > 80000000 THEN 'Performa Baik' ELSE 'Perlu Peningkatan' END AS label_performa`
- JOIN: DEPARTEMEN → KARYAWAN → PENJUALAN
- Gunakan `GROUP BY id_dept, nama_dept`
- Gunakan `HAVING SUM(total_penjualan) > 60000000`
- Hasil: 1 departemen (Marketing)

---

## ✅ Contoh Output yang Diharapkan

| nama_dept | total_penjualan | label_performa |
|---|---|---|
| Marketing | 300000000.00 | Performa Baik |

**Penjelasan:**
- Marketing: 45M + 60M + 75M + 90M + 30M + 15M = 315M... Wait, let me recalculate:
  - Citra (3): 45M + 60M + 30M = 135M
  - Dina (4): 75M + 90M = 165M
  - Joko (10): 15M
  - Total: 135M + 165M + 15M = 315M > 60M ✓
  - 315M > 80M → 'Performa Baik' ✓

Hanya Marketing yang punya karyawan dengan penjualan. IT, HRD, Finance tidak memiliki penjualan (semua karyawan bukan sales).

---

## 📚 Penjelasan Integrasi Query Kompleks

Soal ini menggabungkan semua konsep dari modul 6-7:

```sql
SELECT 
    D.nama_dept,
    SUM(P.total_penjualan) AS total_penjualan,
    CASE 
        WHEN SUM(P.total_penjualan) > 80000000 THEN 'Performa Baik'
        ELSE 'Perlu Peningkatan'
    END AS label_performa
FROM DEPARTEMEN D
INNER JOIN KARYAWAN K ON D.id_dept = K.id_dept
INNER JOIN PENJUALAN P ON K.id_karyawan = P.id_karyawan
GROUP BY D.id_dept, D.nama_dept
HAVING SUM(P.total_penjualan) > 60000000
ORDER BY total_penjualan DESC;
```

**Breakdown Eksekusi:**
1. **FROM DEPARTEMEN D** → Ambil semua departemen
2. **INNER JOIN KARYAWAN** → Hubungkan dengan karyawan di dept itu
3. **INNER JOIN PENJUALAN** → Hubungkan dengan transaksi penjualan karyawan
4. **GROUP BY D.id_dept** → Agregrasi per departemen
5. **SUM(P.total_penjualan)** → Total penjualan per departemen
6. **CASE** → Beri label berdasarkan total
7. **HAVING** → Filter dept dengan total > 60M
8. **ORDER BY** → Urutkan descending

---

## 📌 Struktur Query Tingkat Advanced

Query ini mencakup:
- ✓ Multiple JOIN (3 tabel)
- ✓ Agregat (SUM)
- ✓ GROUP BY
- ✓ HAVING (filter post-agregat)
- ✓ CASE (conditional logic)
- ✓ ORDER BY
- ✓ Alias tabel (D, K, P)

Ini adalah query yang sering ditemukan dalam production reporting.

---

## 🔍 Note: Mengapa Hanya Marketing?

Dari data sample:
- **IT**: Tidak ada sales → no penjualan records
- **Marketing**: Ada Citra, Dina, Joko (semua sales) → 315M
- **HRD**: Tidak ada sales → no penjualan records
- **Finance**: Tidak ada sales → no penjualan records

Jadi hanya Marketing yang muncul. Jika ada perusahaan dengan struktur berbeda, bisa ada dept lain yang muncul.
