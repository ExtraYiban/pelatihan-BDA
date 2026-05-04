# 📝 Soal 37 - INSERT INTO ... SELECT

## 📖 Konteks Cerita Database

**Bagian archive** perpustakaan ingin membuat backup otomatis dari peminjaman yang akan berakhir atau sudah selesai pada tahun 2026 ke dalam tabel archive untuk keperluan historical analysis dan compliance. Query ini menggunakan `INSERT INTO ... SELECT` untuk bulk copy data.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db`. Pertama, buat tabel archive:

```sql
-- Buat tabel archive
CREATE TABLE PEMINJAMAN_ARCHIVE (
    id_peminjaman INT,
    id_anggota INT,
    id_buku INT,
    tanggal_pinjam DATE,
    tanggal_kembali DATE,
    tanggal_pengembalian DATE,
    status ENUM('Dipinjam', 'Selesai', 'Terlambat'),
    archive_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 📊 Tabel Data yang Relevan

### Tabel PEMINJAMAN (Data 2026)
| id_peminjaman | id_anggota | id_buku | tanggal_pinjam | tanggal_kembali | tanggal_pengembalian | status |
|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 2026-04-01 | 2026-04-15 | 2026-04-14 | Selesai |
| 2 | 1 | 5 | 2026-04-10 | 2026-04-24 | NULL | Dipinjam |
| 3 | 3 | 3 | 2026-04-05 | 2026-04-19 | 2026-04-25 | Terlambat |
| 4 | 2 | 6 | 2026-04-12 | 2026-04-26 | NULL | Dipinjam |
| 5 | 4 | 2 | 2026-04-08 | 2026-04-22 | 2026-04-20 | Selesai |
| 6 | 3 | 4 | 2026-04-15 | 2026-04-29 | NULL | Dipinjam |
| 7 | 5 | 1 | 2026-04-02 | 2026-04-16 | NULL | Terlambat |

---

## ❓ Soal

**Salin semua data peminjaman dari tahun 2026 ke dalam tabel `PEMINJAMAN_ARCHIVE`. Gunakan `INSERT INTO ... SELECT` untuk melakukan bulk copy dalam satu query. Pastikan hanya peminjaman dengan `tanggal_pinjam` di tahun 2026 yang di-copy.**

### Petunjuk Query
- Gunakan `INSERT INTO PEMINJAMAN_ARCHIVE (kolom1, kolom2, ...) SELECT ...`
- Filter dengan `WHERE YEAR(tanggal_pinjam) = 2026`
- Jangan include kolom `archive_date` (auto generated)
- Hasil: 7 baris ter-insert ke PEMINJAMAN_ARCHIVE

---

## ✅ Contoh Output yang Diharapkan

### PEMINJAMAN_ARCHIVE setelah INSERT
| id_peminjaman | id_anggota | id_buku | tanggal_pinjam | status |
|---|---|---|---|---|
| 1 | 1 | 1 | 2026-04-01 | Selesai |
| 2 | 1 | 5 | 2026-04-10 | Dipinjam |
| 3 | 3 | 3 | 2026-04-05 | Terlambat |
| 4 | 2 | 6 | 2026-04-12 | Dipinjam |
| 5 | 4 | 2 | 2026-04-08 | Selesai |
| 6 | 3 | 4 | 2026-04-15 | Dipinjam |
| 7 | 5 | 1 | 2026-04-02 | Terlambat |

Verifikasi dengan: `SELECT COUNT(*) FROM PEMINJAMAN_ARCHIVE;` → Hasil: 7

---

## 📚 Penjelasan INSERT INTO ... SELECT

**INSERT INTO ... SELECT** digunakan untuk memasukkan data dari hasil query SELECT ke dalam tabel lain.

Struktur:
```sql
INSERT INTO tabel_tujuan (kolom1, kolom2, ...)
SELECT kolom1, kolom2, ...
FROM tabel_sumber
WHERE kondisi;
```

Keuntungan:
- Bulk copy dalam satu query
- Lebih cepat daripada insert satu-satu
- Atomicity: semua baris ter-insert atau semua gagal

```sql
INSERT INTO PEMINJAMAN_ARCHIVE (id_peminjaman, id_anggota, id_buku, tanggal_pinjam, tanggal_kembali, tanggal_pengembalian, status)
SELECT id_peminjaman, id_anggota, id_buku, tanggal_pinjam, tanggal_kembali, tanggal_pengembalian, status
FROM PEMINJAMAN
WHERE YEAR(tanggal_pinjam) = 2026;
```

---

## 📌 Use Cases INSERT INTO ... SELECT

| Kasus | Contoh |
|---|---|
| Backup data | Copy tabel lama ke archive sebelum delete |
| ETL operations | Transform data saat memasukkan ke DW |
| Data consolidation | Merge multiple tables |
| Reporting | Copy filtered data ke reporting table |
