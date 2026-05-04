# 📝 Soal 25 - CASE + GROUP BY

## 📖 Konteks Cerita Database

**Bagian compensation strategy** ingin membuat analisis **segmentasi karyawan berdasarkan level gaji** untuk:
- Perencanaan struktur organisasi
- Strategi benefits dan compensation
- Workforce planning

Karyawan dikelompokkan menjadi 3 kategori:
- **Rendah** (< 10 juta): Entry level, intern
- **Sedang** (10-20 juta): Mid-level, specialist
- **Tinggi** (> 20 juta): Senior, manager, expert

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel KARYAWAN

| id_karyawan | nama | jabatan | gaji | kategori |
|---|---|---|---|---|
| 1 | Andi Pratama | Developer | 15000000.00 | Sedang |
| 2 | Budi Santoso | Manager | 25000000.00 | **Tinggi** |
| 3 | Citra Dewi | Sales | 12000000.00 | Sedang |
| 4 | Dina Marlina | Sales Lead | 18000000.00 | Sedang |
| 5 | Eko Saputra | Staff | 9000000.00 | **Rendah** |
| 6 | Fani Rahmawati | Manager | 22000000.00 | **Tinggi** |
| 7 | Gita Nirmala | Accountant | 14000000.00 | Sedang |
| 8 | Hendra Gunawan | Auditor | 16000000.00 | Sedang |
| 9 | Ika Puspita | Developer | 14500000.00 | Sedang |
| 10 | Joko Susilo | Intern | 5000000.00 | **Rendah** |

---

## ❓ Soal

**Kelompokkan karyawan berdasarkan kategori gaji:**
- `'Rendah'` jika gaji `< 10.000.000`
- `'Sedang'` jika gaji `>= 10.000.000` dan `<= 20.000.000`
- `'Tinggi'` jika gaji `> 20.000.000`

**Tampilkan `kategori_gaji` dan jumlah karyawan di setiap kategori. Gunakan `CASE` dan `GROUP BY`.**

### Petunjuk Query
- Gunakan `CASE WHEN` untuk membuat kondisional kategori
- Gunakan alias untuk kategori: `CASE WHEN gaji < 10000000 THEN 'Rendah' ... END AS kategori_gaji`
- Gunakan `COUNT(*) AS jumlah_karyawan`
- Gunakan `GROUP BY kategori_gaji` atau `GROUP BY 1` (grup by kolom pertama di SELECT)
- Hasil: 3 baris (3 kategori)

---

## ✅ Contoh Output yang Diharapkan

| kategori_gaji | jumlah_karyawan |
|---|---|
| Rendah | 2 |
| Sedang | 6 |
| Tinggi | 2 |

**Penjelasan:**
- Rendah (< 10M): Eko (9M), Joko (5M) = 2 orang
- Sedang (10M-20M): Andi (15M), Citra (12M), Dina (18M), Gita (14M), Hendra (16M), Ika (14.5M) = 6 orang
- Tinggi (> 20M): Budi (25M), Fani (22M) = 2 orang

---

## 📚 Penjelasan CASE + GROUP BY

**CASE** memungkinkan logika kondisional untuk membuat kategori baru.

```sql
SELECT 
    CASE 
        WHEN gaji < 10000000 THEN 'Rendah'
        WHEN gaji >= 10000000 AND gaji <= 20000000 THEN 'Sedang'
        WHEN gaji > 20000000 THEN 'Tinggi'
        ELSE 'Unknown'
    END AS kategori_gaji,
    COUNT(*) AS jumlah_karyawan
FROM KARYAWAN
GROUP BY kategori_gaji;
```

**Catatan:** Ketika menggunakan CASE di GROUP BY, beberapa database memerlukan GROUP BY dengan full CASE statement, atau bisa menggunakan `GROUP BY 1` untuk group by kolom pertama di SELECT.

**Alternatif Syntaks:**
```sql
GROUP BY 
    CASE 
        WHEN gaji < 10000000 THEN 'Rendah'
        WHEN gaji >= 10000000 AND gaji <= 20000000 THEN 'Sedang'
        ELSE 'Tinggi'
    END;
```

---

## 📌 Kegunaan CASE dalam Agregasi

CASE + GROUP BY berguna untuk:
- Segmentasi data (kategori gaji, risk level, performance tier)
- Custom labeling pada hasil agregat
- Conditional counting (COUNT dengan filter berbeda per grup)
- Classification pada data untuk analisis lebih dalam
