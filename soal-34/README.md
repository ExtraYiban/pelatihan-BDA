# 📝 Soal 34 - DISTINCT & Pattern LIKE

## 📖 Konteks Cerita Database

**Bagian publikasi** perpustakaan ingin membuat daftar **penulis unik yang namanya mengandung spasi** (biasanya nama lengkap atau nama pena) untuk keperluan indexing dan cataloging. Laporan ini membantu dalam database penulis.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel BUKU
| id_buku | judul | penulis |
|---|---|---|
| 1 | Laskar Pelangi | **Andrea Hirata** |
| 2 | Bumi Manusia | **Pramoedya A. Toer** |
| 3 | Fisika Dasar | Halliday |
| 4 | Sejarah Indonesia Modern | **M.C. Ricklefs** |
| 5 | Clean Code | **Robert C. Martin** |
| 6 | AI: A Modern Approach | **Stuart Russell** |
| 7 | Digital Fortress | **Dan Brown** |

*Penulis dengan spasi ditandai bold*

---

## ❓ Soal

**Tampilkan daftar `penulis` yang unik (tanpa duplikat) yang namanya **mengandung spasi**. Urutkan secara ascending (`ASC`).**

### Petunjuk Query
- Gunakan `SELECT DISTINCT penulis`
- Gunakan `WHERE penulis LIKE '% %'` untuk filter nama dengan spasi
- Gunakan `ORDER BY penulis ASC`
- Hasil: 6 baris (penulis dengan spasi)

---

## ✅ Contoh Output yang Diharapkan

| penulis |
|---|
| Andrea Hirata |
| Dan Brown |
| M.C. Ricklefs |
| Pramoedya A. Toer |
| Robert C. Martin |
| Stuart Russell |

**Penjelasan:**
- Halliday (tanpa spasi) ✗
- Semua yang lain memiliki spasi ✓

---

## 📚 Penjelasan DISTINCT & LIKE

**DISTINCT** menghilangkan duplikat dari hasil query.  
**LIKE '% %'** mencari string yang mengandung spasi (karakter apapun - spasi - karakter apapun).

```sql
SELECT DISTINCT penulis
FROM BUKU
WHERE penulis LIKE '% %'
ORDER BY penulis ASC;
```

**Pattern LIKE untuk spasi:**

| Pattern | Arti |
|---|---|
| `'% %'` | Mengandung spasi di tengah |
| `'%  %'` | Mengandung 2 spasi |
| `'% %  %'` | Mengandung spasi dan 2 spasi |

---

## 📌 DISTINCT pada Praktiknya

**Catatan:** Dalam data ini, semua penulis unik (tidak ada duplikat). DISTINCT berguna jika ada banyak buku dari penulis yang sama.

Contoh jika data berbeda:
```
Buku A: Stephen King
Buku B: Stephen King  ← duplikat
Buku C: J.K. Rowling
```

Hasil dengan `SELECT DISTINCT penulis`:
- Stephen King (muncul sekali)
- J.K. Rowling (muncul sekali)

Hasil tanpa `DISTINCT`:
- Stephen King
- Stephen King ← duplikat
- J.K. Rowling
