# 📝 Soal 23 - AVG & HAVING

## 📖 Konteks Cerita Database

**Bagian compensation & benefits** ingin membuat analisis **departemen mana saja yang memiliki rata-rata gaji tinggi** (di atas 15 juta). Data ini digunakan untuk:
- Perencanaan budget payroll
- Analisis komposisi gaji per departemen
- Benchmarking kompetitif dengan industri

Hanya departemen dengan rata-rata gaji > 15M yang ditampilkan untuk fokus on high-cost departments.

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel KARYAWAN

| id_karyawan | nama | id_dept | jabatan | gaji |
|---|---|---|---|---|
| 1 | Andi Pratama | 1 | Developer | 15000000.00 |
| 2 | Budi Santoso | 1 | Manager | 25000000.00 |
| 3 | Citra Dewi | 2 | Sales | 12000000.00 |
| 4 | Dina Marlina | 2 | Sales Lead | 18000000.00 |
| 5 | Eko Saputra | 3 | Staff | 9000000.00 |
| 6 | Fani Rahmawati | 3 | Manager | 22000000.00 |
| 7 | Gita Nirmala | 4 | Accountant | 14000000.00 |
| 8 | Hendra Gunawan | 4 | Auditor | 16000000.00 |
| 9 | Ika Puspita | 1 | Developer | 14500000.00 |
| 10 | Joko Susilo | 2 | Intern | 5000000.00 |

### Tabel DEPARTEMEN

| id_dept | nama_dept | lokasi |
|---|---|---|
| 1 | IT | Jakarta |
| 2 | Marketing | Surabaya |
| 3 | HRD | Jakarta |
| 4 | Finance | Bandung |

---

## ❓ Soal

**Tampilkan departemen yang rata-rata gaji karyawannya **lebih dari 15.000.000**. Tampilkan `nama_dept` dan `rata_rata_gaji` (bulatkan 2 desimal). Gunakan `AVG()`, `GROUP BY`, dan `HAVING`.**

### Petunjuk Query
- Gunakan `SELECT nama_dept, ROUND(AVG(gaji), 2) AS rata_rata_gaji`
- Gunakan `GROUP BY id_dept` atau `GROUP BY nama_dept`
- Gunakan `HAVING AVG(gaji) > 15000000` untuk filter post-grouping
- JOIN antara DEPARTEMEN dan KARYAWAN
- Hasil: 2 departemen (IT dan HRD)

---

## ✅ Contoh Output yang Diharapkan

| nama_dept | rata_rata_gaji |
|---|---|
| IT | 18166666.67 |
| HRD | 15500000.00 |

**Penjelasan:**
- IT: (15M + 25M + 14.5M) / 3 = 54.5M / 3 = 18.166.666,67 ✓ (> 15M)
- Marketing: (12M + 18M + 5M) / 3 = 35M / 3 = 11.666.666,67 ✗ (< 15M)
- HRD: (9M + 22M) / 2 = 31M / 2 = 15.500.000 ✓ (> 15M)
- Finance: (14M + 16M) / 2 = 30M / 2 = 15.000.000 ✗ (= 15M, bukan > 15M)

---

## 📚 Penjelasan AVG & HAVING

**AVG()** menghitung rata-rata nilai dalam setiap grup.  
**HAVING** adalah filter yang diterapkan **setelah** GROUP BY (berbeda dengan WHERE yang diterapkan sebelum GROUP BY).

Struktur:
```sql
SELECT kolom_grup, AVG(kolom_nilai) AS rata_rata
FROM TABEL
GROUP BY kolom_grup
HAVING AVG(kolom_nilai) > nilai_threshold;
```

**Urutan Eksekusi:**
1. FROM → Ambil tabel
2. WHERE → Filter baris (sebelum grouping)
3. GROUP BY → Kelompokkan
4. **HAVING** → Filter grup (setelah grouping) ← Perbedaan dengan WHERE
5. SELECT → Tampilkan kolom
6. ORDER BY → Urutkan

**Perbedaan WHERE vs HAVING:**

| Klausa | Digunakan Untuk | Filter Pada |
|---|---|---|
| WHERE | Filter baris individual | Sebelum GROUP BY |
| HAVING | Filter hasil agregat | Setelah GROUP BY |

Contoh: `WHERE gaji > 10000000` filter baris sebelum grouping, sedangkan `HAVING AVG(gaji) > 15000000` filter group hasil.
