# 📝 Soal 38 - DELETE Dengan Subquery

## 📖 Konteks Cerita Database

**Bagian administrasi** perpustakaan ingin menghapus semua **data denda untuk peminjaman yang sudah selesai dan sudah dikembalikan** (untuk membersihkan data obsolete dan merampingkan tabel denda). Query ini menggunakan DELETE dengan subquery untuk kondisi kompleks.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel DENDA (Sebelum DELETE)
| id_denda | id_peminjaman | status_bayar |
|---|---|---|
| 1 | 3 | Belum Lunas |
| 2 | 7 | Lunas |

### Tabel PEMINJAMAN
| id_peminjaman | status | tanggal_pengembalian |
|---|---|---|
| 3 | **Terlambat** | 2026-04-25 |
| 7 | **Terlambat** | NULL |

**Kriteria Delete:**
- Peminjaman dengan status = 'Selesai' (sudah dikembalikan/selesai)
- DAN tanggal_pengembalian NOT NULL (benar-benar dikembalikan)

Dalam data ini:
- Peminjaman 1: Status=Selesai, tanggal_pengembalian=2026-04-14 ✓ (HAPUS denda jika ada)
- Peminjaman 3: Status=Terlambat → ✗ (tidak dihapus)

---

## ❓ Soal

**Hapus semua data denda untuk peminjaman yang memiliki status `'Selesai'` dan sudah dikembalikan (`tanggal_pengembalian IS NOT NULL`). Gunakan `DELETE` dengan subquery `IN`.**

### Petunjuk Query
- Subquery: `SELECT id_peminjaman FROM PEMINJAMAN WHERE status = 'Selesai' AND tanggal_pengembalian IS NOT NULL`
- Main query: `DELETE FROM DENDA WHERE id_peminjaman IN (subquery)`
- Hasil: Berdasarkan data, cek berapa denda yang ter-delete

---

## ✅ Contoh Output yang Diharapkan

**Sebelum DELETE:**
| id_denda | id_peminjaman | status_bayar |
|---|---|---|
| 1 | 3 | Belum Lunas |
| 2 | 7 | Lunas |

**Sesudah DELETE:**
| id_denda | id_peminjaman | status_bayar |
|---|---|---|
| 1 | 3 | Belum Lunas |
| 2 | 7 | Lunas |

*Catatan: Dalam data ini, tidak ada denda untuk peminjaman berstatus 'Selesai' dengan tanggal_pengembalian NOT NULL, jadi tidak ada yang terhapus. Untuk test, buat data denda tambahan atau modifikasi status peminjaman.*

**Jika ada denda untuk Peminjaman 1 (Selesai):**

Sesudah DELETE:
| id_denda | id_peminjaman | status_bayar |
|---|---|---|
| 1 | 3 | Belum Lunas |

---

## 📚 Penjelasan DELETE Dengan Subquery

**DELETE** dengan subquery menghapus baris berdasarkan kondisi kompleks dari tabel lain.

Struktur:
```sql
DELETE FROM tabel
WHERE kolom IN (
    SELECT kolom FROM tabel_lain WHERE kondisi
);
```

```sql
DELETE FROM DENDA
WHERE id_peminjaman IN (
    SELECT id_peminjaman
    FROM PEMINJAMAN
    WHERE status = 'Selesai' 
    AND tanggal_pengembalian IS NOT NULL
);
```

**Catatan Penting:**
- Gunakan `IS NOT NULL` bukan `!= NULL` (NULL handling)
- Gunakan `IN` untuk subquery yang mengembalikan multiple rows
- Gunakan `=` untuk subquery yang mengembalikan 1 row saja

---

## 📌 DELETE Variations

| Syntax | Kegunaan |
|---|---|
| `DELETE FROM tabel WHERE kondisi` | Delete dengan kondisi sederhana |
| `DELETE FROM tabel WHERE col IN (SELECT ...)` | Delete berdasarkan subquery multiple |
| `DELETE FROM tabel WHERE col = (SELECT ...)` | Delete berdasarkan subquery single row |
| `DELETE t1 FROM t1 JOIN t2 ...` | Delete dengan JOIN (advanced) |

**Hati-hati:** DELETE tanpa WHERE akan menghapus semua baris!
```sql
DELETE FROM DENDA;  -- BERBAHAYA! Hapus semua denda!
```
