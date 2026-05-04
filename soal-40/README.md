# 📝 Soal 40 - Integrasi Kompleks (JOIN + GROUP BY + HAVING + CASE)

## 📖 Konteks Cerita Database

**Bagian risk management** perpustakaan ingin membuat laporan analitik buku dengan risiko tinggi berdasarkan jumlah peminjaman dan status denda. Laporan ini menggabungkan banyak teknik SQL untuk mengidentifikasi buku yang sering dipinjam dengan riwayat denda.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel BUKU
| id_buku | judul |
|---|---|
| 1 | Laskar Pelangi |
| 2 | Bumi Manusia |
| 3 | Fisika Dasar |
| 4 | Sejarah Indonesia Modern |
| 5 | Clean Code |
| 6 | AI: A Modern Approach |
| 7 | Digital Fortress |

### Tabel PEMINJAMAN & DENDA
| id_buku | judul | Jumlah Pinjam | Ada Denda |
|---|---|---|---|
| 1 | Laskar Pelangi | 2 | Tidak |
| 2 | Bumi Manusia | 1 | Tidak |
| 3 | Fisika Dasar | 1 | Ya |
| 4 | Sejarah Indonesia Modern | 1 | Tidak |
| 5 | Clean Code | 1 | Tidak |
| 6 | AI: A Modern Approach | 1 | Tidak |

Buku dengan denda: id_buku 3 (dari peminjaman 3)

---

## ❓ Soal

**Tampilkan laporan buku dengan informasi:**
- `judul` buku
- `jumlah_peminjaman` (COUNT dari peminjaman)
- `ada_denda` (Ya/Tidak, berdasarkan apakah ada denda untuk peminjaman buku ini)
- `risk_level` (CASE: 
  - 'TINGGI' jika peminjaman ≥ 2 DAN ada denda
  - 'SEDANG' jika peminjaman ≥ 2 ATAU ada denda
  - 'RENDAH' jika peminjaman < 2 DAN tidak ada denda)

**Filter:** Hanya tampilkan buku yang **dipinjam lebih dari 1 kali ATAU memiliki denda**  
**Urutkan:** Berdasarkan risk_level DESC dan jumlah_peminjaman DESC

### Petunjuk Query
1. LEFT JOIN BUKU dengan PEMINJAMAN
2. LEFT JOIN dengan DENDA melalui PEMINJAMAN
3. GROUP BY buku
4. HAVING COUNT(PEMINJAMAN) > 1 OR EXISTS denda
5. Gunakan CASE untuk risk_level
6. Gunakan IF atau CASE untuk ada_denda (check MAX(DENDA.id_denda) IS NOT NULL)
7. ORDER BY risk_level DESC, COUNT(*) DESC

---

## ✅ Contoh Output yang Diharapkan

| judul | jumlah_peminjaman | ada_denda | risk_level |
|---|---|---|---|
| Laskar Pelangi | 2 | Tidak | SEDANG |
| Fisika Dasar | 1 | Ya | SEDANG |

**Penjelasan:**
- Laskar Pelangi: 2 peminjaman, no denda → SEDANG (≥2 tapi no denda)
- Fisika Dasar: 1 peminjaman, ada denda → SEDANG (< 2 tapi ada denda)
- Buku lain: < 2 peminjaman, no denda → tidak tampil (filtered HAVING)

---

## 📚 Penjelasan Query Kompleks

Query ini menggabungkan beberapa teknik:

```sql
SELECT 
    B.judul,
    COUNT(P.id_peminjaman) as jumlah_peminjaman,
    IF(MAX(D.id_denda) IS NOT NULL, 'Ya', 'Tidak') as ada_denda,
    CASE 
        WHEN COUNT(P.id_peminjaman) >= 2 AND MAX(D.id_denda) IS NOT NULL THEN 'TINGGI'
        WHEN COUNT(P.id_peminjaman) >= 2 OR MAX(D.id_denda) IS NOT NULL THEN 'SEDANG'
        ELSE 'RENDAH'
    END as risk_level
FROM BUKU B
LEFT JOIN PEMINJAMAN P ON B.id_buku = P.id_buku
LEFT JOIN DENDA D ON P.id_peminjaman = D.id_peminjaman
GROUP BY B.id_buku, B.judul
HAVING COUNT(P.id_peminjaman) > 1 OR MAX(D.id_denda) IS NOT NULL
ORDER BY 
    CASE 
        WHEN CASE WHEN COUNT(P.id_peminjaman) >= 2 AND MAX(D.id_denda) IS NOT NULL THEN 'TINGGI'
             WHEN COUNT(P.id_peminjaman) >= 2 OR MAX(D.id_denda) IS NOT NULL THEN 'SEDANG'
             ELSE 'RENDAH' END = 'TINGGI' THEN 1
        WHEN CASE WHEN COUNT(P.id_peminjaman) >= 2 AND MAX(D.id_denda) IS NOT NULL THEN 'TINGGI'
             WHEN COUNT(P.id_peminjaman) >= 2 OR MAX(D.id_denda) IS NOT NULL THEN 'SEDANG'
             ELSE 'RENDAH' END = 'SEDANG' THEN 2
        ELSE 3
    END,
    COUNT(P.id_peminjaman) DESC;
```

**Atau lebih simple menggunakan subquery:**

```sql
SELECT 
    B.judul,
    COUNT(P.id_peminjaman) as jumlah_peminjaman,
    IF(MAX(D.id_denda) IS NOT NULL, 'Ya', 'Tidak') as ada_denda,
    CASE 
        WHEN COUNT(P.id_peminjaman) >= 2 AND MAX(D.id_denda) IS NOT NULL THEN 'TINGGI'
        WHEN COUNT(P.id_peminjaman) >= 2 OR MAX(D.id_denda) IS NOT NULL THEN 'SEDANG'
        ELSE 'RENDAH'
    END as risk_level
FROM BUKU B
LEFT JOIN PEMINJAMAN P ON B.id_buku = P.id_buku
LEFT JOIN DENDA D ON P.id_peminjaman = D.id_peminjaman
GROUP BY B.id_buku, B.judul
HAVING COUNT(P.id_peminjaman) > 1 OR MAX(D.id_denda) IS NOT NULL
ORDER BY risk_level DESC, COUNT(P.id_peminjaman) DESC;
```

---

## 📌 Konsep yang Diintegrasikan

| Konsep | Peran |
|---|---|
| LEFT JOIN | Gabung tabel dengan keep semua buku |
| GROUP BY | Kelompokkan per buku |
| HAVING | Filter grup (buku yang dipinjam > 1 atau ada denda) |
| COUNT() | Hitung jumlah peminjaman |
| IF() | Conditional expression untuk ada_denda |
| CASE | Conditional logic untuk risk_level |
| ORDER BY | Sortir hasil berdasarkan risk |

---

## 🎯 Challenge

Modifikasi query untuk menambahkan:
1. Total value denda per buku: `SUM(D.jumlah_denda)`
2. Category buku: `K.nama_kategori`
3. Member dengan denda terbanyak: `GROUP_CONCAT(A.nama)`
