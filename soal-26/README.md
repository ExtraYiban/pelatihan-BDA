# 📝 Soal 26 - LEFT JOIN + COUNT + WHERE + HAVING

## 📖 Konteks Cerita Database

**Bagian project management** ingin membuat laporan **proyek aktif per departemen** untuk memahami beban kerja dan alokasi resource. Laporan harus menampilkan:
- Hanya departemen yang memiliki **minimal 1 proyek aktif**
- Proyek aktif = status `'Berjalan'` ATAU `'Selesai'`
- Proyek dibatalkan tidak dihitung

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel DEPARTEMEN

| id_dept | nama_dept | lokasi |
|---|---|---|
| 1 | IT | Jakarta |
| 2 | Marketing | Surabaya |
| 3 | HRD | Jakarta |
| 4 | Finance | Bandung |

### Tabel PROYEK

| id_proyek | nama_proyek | id_dept | anggaran | status |
|---|---|---|---|---|
| 1 | Sistem ERP | 1 | 500000000.00 | Berjalan |
| 2 | Website Redesign | 1 | 150000000.00 | Selesai |
| 3 | Kampanye Q1 | 2 | 200000000.00 | Selesai |
| 4 | Rekrutmen Massal | 3 | 50000000.00 | **Dibatalkan** |
| 5 | Audit Tahunan | 4 | 100000000.00 | Berjalan |

*Proyek dengan status Dibatalkan tidak dihitung*

---

## ❓ Soal

**Tampilkan `nama_dept` dan jumlah proyek yang statusnya `'Berjalan'` atau `'Selesai'`. Hanya tampilkan departemen yang memiliki **minimal 1 proyek aktif**. Gunakan `LEFT JOIN`, `COUNT()`, `WHERE`, `GROUP BY`, dan `HAVING`.**

### Petunjuk Query
- Gunakan `SELECT nama_dept, COUNT(id_proyek) AS jumlah_proyek_aktif`
- Gunakan `LEFT JOIN` dari DEPARTEMEN ke PROYEK
- Gunakan `WHERE status IN ('Berjalan', 'Selesai')` untuk filter proyek aktif
- Gunakan `GROUP BY id_dept, nama_dept`
- Gunakan `HAVING COUNT(id_proyek) >= 1` untuk filter departemen dengan minimal 1 proyek
- Hasil: 3 departemen (IT, Marketing, Finance memiliki proyek aktif, HRD tidak)

---

## ✅ Contoh Output yang Diharapkan

| nama_dept | jumlah_proyek_aktif |
|---|---|
| IT | 2 |
| Marketing | 1 |
| Finance | 1 |

**Penjelasan:**
- IT: Sistem ERP (Berjalan) + Website Redesign (Selesai) = 2 proyek ✓
- Marketing: Kampanye Q1 (Selesai) = 1 proyek ✓
- Finance: Audit Tahunan (Berjalan) = 1 proyek ✓
- HRD: Rekrutmen Massal (Dibatalkan) = 0 proyek (tidak ditampilkan karena < 1) ✗

---

## 📚 Penjelasan WHERE + GROUP BY + HAVING

**Urutan Eksekusi:**
1. FROM + JOIN → Gabungkan tabel
2. **WHERE** → Filter baris sebelum grouping
3. **GROUP BY** → Kelompokkan berdasarkan kolom
4. **HAVING** → Filter grup setelah agregat
5. SELECT → Pilih kolom hasil
6. ORDER BY → Urutkan hasil

**Perbedaan WHERE vs HAVING dalam konteks ini:**

```sql
-- WHERE: Filter proyek sebelum grouping
WHERE status IN ('Berjalan', 'Selesai')

-- HAVING: Filter grup hasil agregat
HAVING COUNT(id_proyek) >= 1
```

WHERE memastikan hanya proyek aktif yang dihitung, sedangkan HAVING memastikan hanya grup dengan minimal 1 proyek yang ditampilkan.

---

## 📌 LEFT JOIN vs INNER JOIN

Dalam soal ini, **LEFT JOIN** lebih tepat daripada INNER JOIN jika ingin **melihat departemen tanpa proyek** (HRD akan muncul dengan count = 0). Namun, karena HAVING `>= 1`, hasilnya sama saja untuk soal ini.

Jika menggunakan INNER JOIN, departemen tanpa proyek tidak akan muncul sejak awal.
