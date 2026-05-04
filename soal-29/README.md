# 📝 Soal 29 - AVG + WHERE + HAVING

## 📖 Konteks Cerita Database

**Bagian project management & budgeting** ingin membuat analisis **anggaran rata-rata proyek per status** untuk:
- Perencanaan budget project tahun depan
- Benchmarking project size berdasarkan status
- Identifikasi high-value projects

Kriteria:
- Exclude proyek yang dibatalkan (status != 'Dibatalkan')
- Hanya menampilkan status dengan rata-rata anggaran > 150 juta

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel PROYEK

| id_proyek | nama_proyek | id_dept | anggaran | status |
|---|---|---|---|---|
| 1 | Sistem ERP | 1 | 500000000.00 | Berjalan |
| 2 | Website Redesign | 1 | 150000000.00 | Selesai |
| 3 | Kampanye Q1 | 2 | 200000000.00 | Selesai |
| 4 | Rekrutmen Massal | 3 | 50000000.00 | **Dibatalkan** |
| 5 | Audit Tahunan | 4 | 100000000.00 | Berjalan |

*Proyek Dibatalkan di-exclude dari query*

---

## ❓ Soal

**Tampilkan `status` proyek dan rata-rata anggaran (`avg_anggaran`) untuk proyek yang statusnya **bukan `'Dibatalkan'`**. Hanya tampilkan jika rata-rata anggaran **> 150.000.000**. Gunakan `AVG()`, `WHERE`, `GROUP BY`, `HAVING`, dan `ROUND()`.**

### Petunjuk Query
- Gunakan `SELECT status, ROUND(AVG(anggaran), 2) AS avg_anggaran`
- Gunakan `WHERE status != 'Dibatalkan'` untuk exclude proyek dibatalkan
- Gunakan `GROUP BY status`
- Gunakan `HAVING AVG(anggaran) > 150000000`
- Hasil: 2 status (Berjalan dan Selesai)

---

## ✅ Contoh Output yang Diharapkan

| status | avg_anggaran |
|---|---|
| Berjalan | 300000000.00 |
| Selesai | 175000000.00 |

**Penjelasan:**
- **Berjalan**: (500M + 100M) / 2 = 300M > 150M ✓
- **Selesai**: (150M + 200M) / 2 = 175M > 150M ✓
- **Dibatalkan**: Excluded oleh WHERE

---

## 📚 Penjelasan WHERE + HAVING

**Penting:** Dalam query ini, WHERE dan HAVING memiliki tujuan berbeda:

| Klausa | Fungsi | Waktu Eksekusi |
|---|---|---|
| WHERE | Filter individual baris (exclude Dibatalkan) | Sebelum GROUP BY |
| HAVING | Filter grup (rata-rata > 150M) | Setelah GROUP BY |

```sql
SELECT status, AVG(anggaran) AS avg_anggaran
FROM PROYEK
WHERE status != 'Dibatalkan'    -- Filter baris: exclude Dibatalkan
GROUP BY status
HAVING AVG(anggaran) > 150000000;  -- Filter grup: rata-rata > 150M
```

**Tanpa WHERE**, query akan menghitung rata-rata yang termasuk Dibatalkan juga:
- Berjalan: (500M + 100M) / 2 = 300M ✓
- Selesai: (150M + 200M) / 2 = 175M ✓
- Dibatalkan: 50M (hanya 1) < 150M ✗

Dengan WHERE, Dibatalkan tidak masuk perhitungan.

---

## 📌 Kombinasi WHERE + HAVING + Agregat

Pola ini sangat berguna untuk:
- Exclude noise atau invalid data (dengan WHERE)
- Filter hasil agregat meaningful (dengan HAVING)
- Contoh: Total penjualan > 100M di kategori aktif (exclude discontinued)
