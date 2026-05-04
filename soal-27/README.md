# 📝 Soal 27 - GROUP BY DATE + ORDER BY

## 📖 Konteks Cerita Database

**Bagian finance/controller** ingin membuat laporan **penjualan per bulan** untuk cash flow planning dan revenue forecasting. Laporan harus menampilkan:
- Ringkasan penjualan untuk setiap bulan
- Format tanggal: YYYY-MM untuk kemudahan analisis trend
- Urutan dari bulan terbaru ke terlama

---

## 🗄️ Setup Database

Gunakan database `perusahaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel PENJUALAN

| id_penjualan | id_karyawan | tanggal | jumlah_produk | total_penjualan |
|---|---|---|---|---|
| 1 | 3 | 2026-01-10 | 15 | 45000000.00 |
| 2 | 3 | 2026-02-15 | 20 | 60000000.00 |
| 3 | 4 | 2026-01-05 | 25 | 75000000.00 |
| 4 | 4 | 2026-03-10 | 30 | 90000000.00 |
| 5 | 3 | 2026-03-20 | 10 | 30000000.00 |
| 6 | 10 | 2026-04-01 | 5 | 15000000.00 |

---

## ❓ Soal

**Hitung total penjualan per bulan dari tabel `PENJUALAN`. Tampilkan `bulan` (format `YYYY-MM`) dan `total_penjualan`, urutkan dari bulan terbaru ke terlama.**

### Petunjuk Query
- Gunakan `DATE_FORMAT(tanggal, '%Y-%m') AS bulan` atau `LEFT(tanggal, 7)` untuk format bulan
- Gunakan `SUM(total_penjualan) AS total_penjualan`
- Gunakan `GROUP BY DATE_FORMAT(tanggal, '%Y-%m')` atau `GROUP BY bulan` (jika menggunakan alias)
- Gunakan `ORDER BY bulan DESC` untuk urutan terbaru ke terlama
- Hasil: 4 baris (4 bulan unik)

---

## ✅ Contoh Output yang Diharapkan

| bulan | total_penjualan |
|---|---|
| 2026-04 | 15000000.00 |
| 2026-03 | 120000000.00 |
| 2026-02 | 60000000.00 |
| 2026-01 | 120000000.00 |

**Penjelasan:**
- 2026-04: 15M (1 transaksi)
- 2026-03: 90M + 30M = 120M (2 transaksi)
- 2026-02: 60M (1 transaksi)
- 2026-01: 45M + 75M = 120M (2 transaksi)

---

## 📚 Penjelasan DATE Function & GROUP BY

**DATE_FORMAT()** mengubah format tanggal untuk grouping dan display:

```sql
-- Format YYYY-MM (Tahun-Bulan)
DATE_FORMAT(tanggal, '%Y-%m') → '2026-03'

-- Format Lainnya:
DATE_FORMAT(tanggal, '%Y-%m-%d') → '2026-03-10' (default)
DATE_FORMAT(tanggal, '%Y') → '2026' (tahun saja)
DATE_FORMAT(tanggal, '%B %Y') → 'March 2026' (format panjang)
```

**Alternatif:** Gunakan `LEFT(tanggal, 7)` atau `YEAR_MONTH(tanggal)` untuk hasil serupa.

---

## 📌 Kegunaan GROUP BY Tanggal

Grouping berdasarkan tanggal/bulan/tahun berguna untuk:
- Trend analysis (penjualan naik/turun per bulan?)
- Seasonal pattern (bulan apa paling tinggi?)
- Cash flow planning (kapan ada dana masuk?)
- KPI tracking (target vs realisasi per bulan)

---

## 📊 Contoh Analisis Trend

Dari data di atas:
- Q1 2026: 120M + 60M + 120M = 300M (rata-rata 100M/bulan)
- April 2026: 15M (trend turun → butuh investigasi?)

Laporan ini membantu untuk quick insight tentang business performance.
