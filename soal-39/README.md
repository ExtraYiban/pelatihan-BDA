# 📝 Soal 39 - Operator ANY

## 📖 Konteks Cerita Database

**Bagian new releases** perpustakaan ingin menemukan **buku-buku terbaru yang diterbitkan SETELAH tahun minimum dari semua buku yang pernah dipinjam oleh 'Dina Marlina'**. Ini berguna untuk recommendation system untuk memberi saran buku baru kepada member aktif.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel ANGGOTA & PEMINJAMAN
| id_anggota | nama | id_peminjaman | id_buku |
|---|---|---|---|
| 4 | **Dina Marlina** | 5 | 2 |

Buku yang dipinjam Dina: Bumi Manusia (tahun_terbit=1980)

### Tabel BUKU
| id_buku | judul | tahun_terbit |
|---|---|---|
| 1 | Laskar Pelangi | **2005** |
| 2 | Bumi Manusia | 1980 |
| 3 | Fisika Dasar | 2010 |
| 4 | Sejarah Indonesia Modern | 2001 |
| 5 | Clean Code | **2008** |
| 6 | AI: A Modern Approach | **2020** |
| 7 | Digital Fortress | 2004 |

**Tahun publikasi buku Dina:** 1980  
**Buku yang diterbitkan > 1980:** 2001, 2004, 2005, 2008, 2010, 2020

---

## ❓ Soal

**Tampilkan `judul` dan `tahun_terbit` untuk buku yang diterbitkan LEBIH BARU daripada SALAH SATU dari tahun publikasi buku yang dipinjam oleh 'Dina Marlina'. Gunakan operator `ANY`.**

### Petunjuk Query
- Subquery: `SELECT tahun_terbit FROM BUKU WHERE id_buku IN (SELECT id_buku FROM PEMINJAMAN WHERE id_anggota IN (SELECT id_anggota FROM ANGGOTA WHERE nama = 'Dina Marlina'))`
- Main query: `WHERE tahun_terbit > ANY (subquery)`
- Hasil: 6 baris (semua buku kecuali Bumi Manusia)

---

## ✅ Contoh Output yang Diharapkan

| judul | tahun_terbit |
|---|---|
| Laskar Pelangi | 2005 |
| Fisika Dasar | 2010 |
| Sejarah Indonesia Modern | 2001 |
| Clean Code | 2008 |
| AI: A Modern Approach | 2020 |
| Digital Fortress | 2004 |

**Penjelasan:**
- `> ANY (1980)` = lebih besar dari nilai minimum/salah satu (1980)
- Semua tahun > 1980: ✓
- Tahun = 1980: ✗

---

## 📚 Penjelasan Operator ANY

**ANY** membandingkan nilai dengan **salah satu** nilai dalam subquery.

- `> ANY(...)` = lebih besar dari **nilai minimum** di subquery
- `< ANY(...)` = lebih kecil dari **nilai maksimum** di subquery
- `= ANY(...)` = sama dengan **salah satu** nilai di subquery

```sql
SELECT BUKU.judul, BUKU.tahun_terbit
FROM BUKU
WHERE BUKU.tahun_terbit > ANY (
    SELECT BUKU_DINA.tahun_terbit
    FROM BUKU BUKU_DINA
    INNER JOIN PEMINJAMAN ON BUKU_DINA.id_buku = PEMINJAMAN.id_buku
    INNER JOIN ANGGOTA ON PEMINJAMAN.id_anggota = ANGGOTA.id_anggota
    WHERE ANGGOTA.nama = 'Dina Marlina'
);
```

---

## 📌 ANY vs ALL vs IN

| Operator | Dibanding | Logika |
|---|---|---|
| `= ANY(...)` | Salah satu nilai | Sama seperti `IN` |
| `> ANY(...)` | Minimum nilai | Lebih besar dari yang terkecil |
| `< ANY(...)` | Maksimum nilai | Lebih kecil dari yang terbesar |
| `> ALL(...)` | Maksimum nilai | Lebih besar dari yang terbesar |
| `< ALL(...)` | Minimum nilai | Lebih kecil dari yang terkecil |

**Analogi:**
- `> ANY(1, 5, 10)` = harus > 1 (minimum)
- `> ALL(1, 5, 10)` = harus > 10 (maksimum)
- `= ANY(1, 5, 10)` = sama dengan `IN (1, 5, 10)`
