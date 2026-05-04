# 📝 Soal 24 - MIN & MAX + GROUP BY

## 📖 Konteks Cerita Database

**Bagian HR dan Compensation** ingin membuat analisis **range gaji per jabatan** untuk:
- Perencanaan struktur gaji (salary band)
- Identifikasi gap gaji untuk posisi yang sama
- Benchmark gaji untuk rekrutmen

Laporan harus menampilkan gaji terendah dan tertinggi untuk setiap jabatan agar terlihat variasi gaji dalam posisi yang sama.

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel KARYAWAN

| id_karyawan | nama | jabatan | gaji |
|---|---|---|---|
| 1 | Andi Pratama | Developer | 15000000.00 |
| 2 | Budi Santoso | Manager | 25000000.00 |
| 3 | Citra Dewi | Sales | 12000000.00 |
| 4 | Dina Marlina | Sales Lead | 18000000.00 |
| 5 | Eko Saputra | Staff | 9000000.00 |
| 6 | Fani Rahmawati | Manager | 22000000.00 |
| 7 | Gita Nirmala | Accountant | 14000000.00 |
| 8 | Hendra Gunawan | Auditor | 16000000.00 |
| 9 | Ika Puspita | Developer | 14500000.00 |
| 10 | Joko Susilo | Intern | 5000000.00 |

---

## ❓ Soal

**Tampilkan `jabatan`, gaji terendah (`min_gaji`), dan gaji tertinggi (`max_gaji`) untuk setiap jabatan. Gunakan `MIN()`, `MAX()`, dan `GROUP BY`, urutkan berdasarkan `jabatan` ascending.**

### Petunjuk Query
- Gunakan `SELECT jabatan, MIN(gaji) AS min_gaji, MAX(gaji) AS max_gaji`
- Gunakan `GROUP BY jabatan`
- Gunakan `ORDER BY jabatan ASC`
- Hasil: 8 baris (8 jabatan unik)

---

## ✅ Contoh Output yang Diharapkan

| jabatan | min_gaji | max_gaji |
|---|---|---|
| Accountant | 14000000.00 | 14000000.00 |
| Auditor | 16000000.00 | 16000000.00 |
| Developer | 14500000.00 | 15000000.00 |
| Intern | 5000000.00 | 5000000.00 |
| Manager | 22000000.00 | 25000000.00 |
| Sales | 12000000.00 | 12000000.00 |
| Sales Lead | 18000000.00 | 18000000.00 |
| Staff | 9000000.00 | 9000000.00 |

**Penjelasan:**
- Accountant: Hanya 1 orang (Gita) → min = max = 14M
- Developer: 2 orang (Andi 15M, Ika 14.5M) → min = 14.5M, max = 15M
- Manager: 2 orang (Budi 25M, Fani 22M) → min = 22M, max = 25M
- Intern, Sales, Sales Lead, Staff, Auditor: Hanya 1 orang masing-masing

---

## 📚 Penjelasan MIN & MAX

**MIN()** mengambil nilai terkecil dalam setiap grup.  
**MAX()** mengambil nilai terbesar dalam setiap grup.

```sql
SELECT jabatan, 
       MIN(gaji) AS min_gaji, 
       MAX(gaji) AS max_gaji
FROM KARYAWAN
GROUP BY jabatan
ORDER BY jabatan ASC;
```

**Kegunaan Praktis:**
- Identifikasi range gaji per posisi
- Deteksi gap gaji yang tidak wajar (misalnya Developer dengan gap 500K)
- Perencanaan salary band untuk rekrutmen
- Identifikasi karyawan yang gaji terlalu rendah atau terlalu tinggi untuk posisinya

---

## 📌 Contoh Analisis Gap Gaji

Dari hasil di atas, Manager memiliki gap gaji 3 juta (25M - 22M), yang mungkin perlu di-review apakah ada perbedaan responsibility yang significant atau review kenaikan gaji diperlukan.
