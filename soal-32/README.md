# 📝 Soal 32 - Subquery NOT IN

## 📖 Konteks Cerita Database

**Bagian koleksi perpustakaan** ingin mengidentifikasi **buku apa saja yang belum pernah dipinjam oleh dosen** untuk keperluan promosi koleksi atau rekomendasi kepada dosen. Laporan ini membantu menemukan buku-buku yang underutilized oleh dosen.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel BUKU
| id_buku | judul | penulis |
|---|---|---|
| 1 | Laskar Pelangi | Andrea Hirata |
| 2 | Bumi Manusia | Pramoedya A. Toer |
| 3 | Fisika Dasar | Halliday |
| 4 | Sejarah Indonesia Modern | M.C. Ricklefs |
| 5 | Clean Code | Robert C. Martin |
| 6 | AI: A Modern Approach | Stuart Russell |
| 7 | Digital Fortress | Dan Brown |

### Tabel PEMINJAMAN + ANGGOTA
| id_peminjaman | id_anggota | id_buku | nama | tipe |
|---|---|---|---|---|
| 4 | 2 | 6 | Budi Santoso | **Dosen** |

*Hanya 1 peminjaman oleh Dosen (id_anggota=2, tipe='Dosen'), yaitu buku dengan id=6*

---

## ❓ Soal

**Tampilkan daftar `judul` buku yang **tidak pernah** dipinjam oleh anggota bertipe `'Dosen'`. Gunakan `NOT IN` dengan subquery untuk mengidentifikasi buku yang dipinjam dosen, lalu tampilkan yang tidak ada di list tersebut.**

### Petunjuk Query
- Subquery: `SELECT DISTINCT id_buku FROM PEMINJAMAN WHERE id_anggota IN (SELECT id_anggota FROM ANGGOTA WHERE tipe = 'Dosen')`
- Main query: `SELECT judul FROM BUKU WHERE id_buku NOT IN (subquery)`
- Hasil: 6 baris (semua buku kecuali AI: A Modern Approach)

---

## ✅ Contoh Output yang Diharapkan

| judul |
|---|
| Laskar Pelangi |
| Bumi Manusia |
| Fisika Dasar |
| Sejarah Indonesia Modern |
| Clean Code |
| Digital Fortress |

**Penjelasan:**
- Buku yang dipinjam Dosen: AI: A Modern Approach (id=6)
- Buku yang TIDAK dipinjam Dosen: Semua yang lain (id = 1,2,3,4,5,7)

---

## 📚 Penjelasan NOT IN

**NOT IN** memeriksa apakah nilai **tidak termasuk** dalam list hasil subquery.

```sql
SELECT BUKU.judul
FROM BUKU
WHERE BUKU.id_buku NOT IN (
    SELECT DISTINCT PEMINJAMAN.id_buku
    FROM PEMINJAMAN
    INNER JOIN ANGGOTA ON PEMINJAMAN.id_anggota = ANGGOTA.id_anggota
    WHERE ANGGOTA.tipe = 'Dosen'
);
```

**Penting:** 
- Gunakan `DISTINCT` dalam subquery agar tidak ada duplikat
- `NOT IN` akan menghasilkan NULL jika ada nilai NULL di subquery (hati-hati!)
- Alternatif: Gunakan `NOT EXISTS` untuk query yang lebih aman

---

## 📌 NOT IN vs NOT EXISTS

| Operator | Keuntungan | Kerugian |
|---|---|---|
| NOT IN | Lebih readable | Lambat untuk tabel besar, masalah dengan NULL |
| NOT EXISTS | Lebih cepat | Syntax lebih kompleks |

Untuk production query dengan tabel besar, `NOT EXISTS` lebih disarankan.
