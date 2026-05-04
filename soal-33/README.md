# 📝 Soal 33 - Operator ALL

## 📖 Konteks Cerita Database

**Bagian analisis perpustakaan** ingin menemukan **peminjaman yang dilakukan paling awal** dibandingkan dengan **semua** peminjaman yang dilakukan oleh anggota tipe `'Umum'`. Ini berguna untuk mengidentifikasi loyalitas pelanggan umum vs anggota lain.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel ANGGOTA (tipe 'Umum')
| id_anggota | nama | tipe |
|---|---|---|
| 4 | Dina Marlina | Umum |

### Tabel PEMINJAMAN
| id_peminjaman | id_anggota | id_buku | tanggal_pinjam | nama | tipe |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 2026-04-01 | Andi Pratama | Mahasiswa |
| 2 | 1 | 5 | 2026-04-10 | Andi Pratama | Mahasiswa |
| 3 | 3 | 3 | 2026-04-05 | Citra Dewi | Mahasiswa |
| 4 | 2 | 6 | 2026-04-12 | Budi Santoso | Dosen |
| 5 | 4 | 2 | 2026-04-08 | Dina Marlina | **Umum** |
| 6 | 3 | 4 | 2026-04-15 | Citra Dewi | Mahasiswa |
| 7 | 5 | 1 | 2026-04-02 | Eko Saputra | Mahasiswa |

*Tanggal pinjam Umum (Dina): 2026-04-08. Peminjaman lebih awal: 01, 05, 02*

---

## ❓ Soal

**Tampilkan `id_peminjaman`, `nama` anggota, dan `tanggal_pinjam` untuk peminjaman yang dilakukan **lebih awal** daripada **semua** tanggal pinjam anggota bertipe `'Umum'`. Gunakan operator `ALL`.**

### Petunjuk Query
- Subquery: `SELECT tanggal_pinjam FROM PEMINJAMAN WHERE id_anggota IN (SELECT id_anggota FROM ANGGOTA WHERE tipe = 'Umum')`
- Main query: `WHERE tanggal_pinjam < ALL (subquery)`
- Hasil: 3 baris (peminjaman sebelum 2026-04-08)

---

## ✅ Contoh Output yang Diharapkan

| id_peminjaman | nama | tanggal_pinjam |
|---|---|---|
| 1 | Andi Pratama | 2026-04-01 |
| 3 | Citra Dewi | 2026-04-05 |
| 7 | Eko Saputra | 2026-04-02 |

**Penjelasan:**
- Tanggal pinjam tipe Umum: 2026-04-08
- `< ALL (2026-04-08)` berarti lebih awal dari tanggal terbaru tipe Umum
- Tanggal: 04-01 < 04-08 ✓, 04-05 < 04-08 ✓, 04-02 < 04-08 ✓
- Tanggal: 04-10 > 04-08 ✗, 04-12 > 04-08 ✗, 04-08 = 04-08 ✗, 04-15 > 04-08 ✗

---

## 📚 Penjelasan Operator ALL

**ALL** membandingkan nilai dengan **semua** nilai dalam subquery.

- `> ALL(...)` = lebih besar dari **nilai maksimum** di subquery
- `< ALL(...)` = lebih kecil dari **nilai minimum** di subquery
- `= ALL(...)` = sama dengan **semua** nilai di subquery (jarang digunakan)

```sql
SELECT P.id_peminjaman, A.nama, P.tanggal_pinjam
FROM PEMINJAMAN P
INNER JOIN ANGGOTA A ON P.id_anggota = A.id_anggota
WHERE P.tanggal_pinjam < ALL (
    SELECT PEMINJAMAN.tanggal_pinjam
    FROM PEMINJAMAN
    INNER JOIN ANGGOTA ON PEMINJAMAN.id_anggota = ANGGOTA.id_anggota
    WHERE ANGGOTA.tipe = 'Umum'
);
```

---

## 📌 ALL vs ANY vs IN

| Operator | Arti | Contoh |
|---|---|---|
| ALL | Lebih besar/kecil dari SEMUA nilai | `> ALL(...)` = max |
| ANY | Lebih besar/kecil dari SALAH SATU nilai | `> ANY(...)` = min |
| IN | Termasuk dalam list | `IN (1,2,3)` |

**Analogi:**
- `> ALL(10, 20, 30)` = harus > 30 (lebih besar dari yang terbesar)
- `> ANY(10, 20, 30)` = harus > 10 (lebih besar dari yang terkecil)
