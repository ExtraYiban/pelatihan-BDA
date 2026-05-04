# 📝 Soal 36 - HAVING & Subquery Agregat

## 📖 Konteks Cerita Database

**Bagian manajemen inventori** perpustakaan ingin mengidentifikasi **kategori buku yang memiliki stok di atas rata-rata** untuk keperluan restock planning dan resource allocation. Ini membantu menentukan kategori mana yang perlu perhatian khusus.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel KATEGORI_BUKU & BUKU
| id_kategori | nama_kategori | Buku | Stok |
|---|---|---|---|
| 1 | Fiksi | Laskar Pelangi, Bumi Manusia, Digital Fortress | 5+3+0=**8** |
| 2 | Sains | Fisika Dasar | **2** |
| 3 | Sejarah | Sejarah Indonesia Modern | **4** |
| 4 | Teknologi | AI: A Modern Approach | **6** |
| 5 | Komputer | Clean Code | **1** |

**Rata-rata stok per kategori:** (8+2+4+6+1)/5 = **4.2**

Kategori di atas rata-rata: Fiksi (8), Teknologi (6)

---

## ❓ Soal

**Tampilkan `nama_kategori` dan total `stok` untuk kategori buku yang memiliki **total stok di atas rata-rata** dari semua kategori. Urutkan berdasarkan stok descending.**

### Petunjuk Query
- Subquery agregat 1: `SELECT AVG(total_stok) FROM (...)`
- Subquery agregat 2: `SELECT id_kategori, SUM(stok) as total_stok FROM BUKU GROUP BY id_kategori`
- Main query: Gabung KATEGORI_BUKU dan hasil GROUP BY
- Gunakan `HAVING` untuk filter: `HAVING SUM(stok) > (subquery rata-rata)`
- Hasil: 2 baris (Fiksi=8, Teknologi=6)

---

## ✅ Contoh Output yang Diharapkan

| nama_kategori | total_stok |
|---|---|
| Fiksi | 8 |
| Teknologi | 6 |

**Penjelasan:**
- Total stok per kategori:
  - Fiksi: 5+3+0 = 8 ✓ (> 4.2)
  - Sains: 2 ✗ (< 4.2)
  - Sejarah: 4 ✗ (< 4.2)
  - Teknologi: 6 ✓ (> 4.2)
  - Komputer: 1 ✗ (< 4.2)

---

## 📚 Penjelasan HAVING & Subquery Agregat

**HAVING** adalah filter untuk hasil GROUP BY (seperti WHERE tapi untuk agregat).  
**Subquery Agregat** menghitung nilai dari banyak baris.

```sql
SELECT K.nama_kategori, SUM(B.stok) as total_stok
FROM KATEGORI_BUKU K
LEFT JOIN BUKU B ON K.id_kategori = B.id_kategori
GROUP BY K.id_kategori, K.nama_kategori
HAVING SUM(B.stok) > (
    SELECT AVG(total_stok) FROM (
        SELECT id_kategori, SUM(stok) as total_stok
        FROM BUKU
        GROUP BY id_kategori
    ) subq
)
ORDER BY total_stok DESC;
```

---

## 📌 WHERE vs HAVING

| Klausa | Kapan | Contoh |
|---|---|---|
| WHERE | Filter baris SEBELUM GROUP BY | `WHERE stok > 2` |
| HAVING | Filter baris SETELAH GROUP BY (pada agregat) | `HAVING SUM(stok) > 5` |

**Penting:**
- Tidak bisa menggunakan alias di HAVING, harus ulang fungsi agregat
- `HAVING SUM(stok) > 5` ✓
- `HAVING total_stok > 5` ✗ (di MySQL bisa tapi tidak standar SQL)
