# 📝 Soal 22 - SUM & GROUP BY

## 📖 Konteks Cerita Database

**Bagian sales** perusahaan ingin membuat laporan **performa penjualan per karyawan** untuk identifikasi top performer dan strategi kompensasi/bonus. Laporan harus menampilkan **total penjualan yang dicapai oleh setiap karyawan** yang sudah melakukan penjualan.

Data ini penting untuk:
- Evaluasi performa karyawan
- Perhitungan bonus
- Identifikasi top seller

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

### Tabel KARYAWAN (Relevan)

| id_karyawan | nama | id_dept | jabatan |
|---|---|---|---|
| 3 | Citra Dewi | 2 | Sales |
| 4 | Dina Marlina | 2 | Sales Lead |
| 10 | Joko Susilo | 2 | Intern |

---

## ❓ Soal

**Tampilkan `nama` karyawan dan total penjualan (`SUM(total_penjualan)`) mereka. Hanya tampilkan karyawan yang pernah melakukan penjualan, urutkan dari total penjualan terbesar.**

### Petunjuk Query
- Gunakan `SELECT nama, SUM(total_penjualan) AS total_penjualan`
- Gunakan `INNER JOIN` antara KARYAWAN dan PENJUALAN
- Gunakan `GROUP BY id_karyawan, nama` atau `GROUP BY id_karyawan` (jika ada ONLY_FULL_GROUP_BY)
- Gunakan `ORDER BY total_penjualan DESC`
- Hasil: 3 baris (karyawan yang pernah berjualan)

---

## ✅ Contoh Output yang Diharapkan

| nama | total_penjualan |
|---|---|
| Citra Dewi | 135000000.00 |
| Dina Marlina | 165000000.00 |
| Joko Susilo | 15000000.00 |

**Penjelasan:**
- Citra Dewi: 45M + 60M + 30M = 135M
- Dina Marlina: 75M + 90M = 165M
- Joko Susilo: 15M (hanya 1 transaksi)

---

## 📚 Penjelasan SUM & GROUP BY

**SUM()** menjumlahkan nilai kolom untuk setiap grup.

```sql
SELECT KARYAWAN.nama, SUM(PENJUALAN.total_penjualan) AS total_penjualan
FROM KARYAWAN
INNER JOIN PENJUALAN ON KARYAWAN.id_karyawan = PENJUALAN.id_karyawan
GROUP BY KARYAWAN.id_karyawan, KARYAWAN.nama
ORDER BY total_penjualan DESC;
```

**Catatan:** INNER JOIN memastikan hanya karyawan yang ada di PENJUALAN yang ditampilkan. Karyawan tanpa penjualan (seperti Andi, Budi, Eko, Fani, Gita, Hendra, Ika) tidak muncul.

---

## 📌 Fungsi Agregat Umum

| Fungsi | Arti | Contoh |
|---|---|---|
| COUNT(*) | Jumlah baris | COUNT(*) → 10 |
| SUM(kolom) | Total nilai | SUM(gaji) → 150M |
| AVG(kolom) | Rata-rata | AVG(gaji) → 15M |
| MIN(kolom) | Nilai minimum | MIN(gaji) → 5M |
| MAX(kolom) | Nilai maksimum | MAX(gaji) → 25M |
