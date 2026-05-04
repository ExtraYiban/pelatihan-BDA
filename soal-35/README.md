# 📝 Soal 35 - UNION & Alias

## 📖 Konteks Cerita Database

**Bagian follow-up** perpustakaan membuat daftar prioritas kontak untuk:
1. Anggota yang memiliki denda belum lunas (perlu pengingat pembayaran)
2. Anggota yang sedang meminjam buku (perlu pengingat pengembalian)

Daftar gabungan ini membantu dalam customer engagement dan reminder campaign.

---

## 🗄️ Setup Database

Gunakan database `perpustakaan_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel DENDA (Belum Lunas)
| id_denda | id_peminjaman | status_bayar |
|---|---|---|
| 1 | 3 | **Belum Lunas** |

Peminjaman 3 → id_anggota 3 → Citra Dewi

### Tabel PEMINJAMAN (Status Dipinjam)
| id_peminjaman | id_anggota | status |
|---|---|---|
| 2 | 1 | **Dipinjam** |
| 4 | 2 | **Dipinjam** |
| 6 | 3 | **Dipinjam** |

### Tabel ANGGOTA
| id_anggota | nama |
|---|---|
| 1 | Andi Pratama |
| 2 | Budi Santoso |
| 3 | Citra Dewi |

---

## ❓ Soal

**Gabungkan daftar `nama` anggota yang memiliki denda `'Belum Lunas'` dengan daftar `nama` anggota yang sedang meminjam buku dengan status `'Dipinjam'`. Pastikan hasil **bebas duplikat** dan beri alias kolom `Daftar_Prioritas`. Urutkan secara ascending.**

### Petunjuk Query
- Query 1: `SELECT nama FROM ANGGOTA WHERE id_anggota IN (SELECT id_anggota FROM PEMINJAMAN WHERE id_peminjaman IN (SELECT id_peminjaman FROM DENDA WHERE status_bayar = 'Belum Lunas'))`
- Query 2: `SELECT nama FROM ANGGOTA WHERE id_anggota IN (SELECT id_anggota FROM PEMINJAMAN WHERE status = 'Dipinjam')`
- Gunakan `UNION` untuk menggabungkan (tidak `UNION ALL` karena ingin unik)
- Beri alias: `... AS Daftar_Prioritas`
- Hasil: 3 baris (Andi, Budi, Citra - duplikat Citra dihilangkan)

---

## ✅ Contoh Output yang Diharapkan

| Daftar_Prioritas |
|---|
| Andi Pratama |
| Budi Santoso |
| Citra Dewi |

**Penjelasan:**
- Denda Belum Lunas: Citra Dewi (dari peminjaman 3)
- Sedang Meminjam (Dipinjam): Andi Pratama, Budi Santoso, Citra Dewi
- UNION: {Citra} ∪ {Andi, Budi, Citra} = {Andi, Budi, Citra} (duplikat Citra dihilangkan)

---

## 📚 Penjelasan UNION

**UNION** menggabungkan hasil dari 2 query atau lebih:
- `UNION` = menggabungkan dengan menghilangkan duplikat
- `UNION ALL` = menggabungkan tanpa menghilangkan duplikat

```sql
SELECT nama AS Daftar_Prioritas
FROM ANGGOTA
WHERE id_anggota IN (...)  -- Denda belum lunas
UNION
SELECT nama
FROM ANGGOTA
WHERE id_anggota IN (...)  -- Sedang meminjam
ORDER BY Daftar_Prioritas;
```

**Syarat UNION:**
- Jumlah kolom harus sama
- Tipe data kolom harus kompatibel
- Nama kolom mengikuti query pertama (gunakan alias untuk kejelasan)

---

## 📌 UNION vs UNION ALL

| Operator | Duplikat | Kecepatan | Kegunaan |
|---|---|---|---|
| UNION | Dihilangkan | Lambat (perlu sorting) | Daftar unik |
| UNION ALL | Dipertahankan | Cepat | Daftar lengkap dengan duplikat |

Gunakan `UNION ALL` jika duplikat memang diinginkan untuk performa lebih baik.
