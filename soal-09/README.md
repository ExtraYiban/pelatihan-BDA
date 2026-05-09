# 📝 Soal 9 - Subquery Perbandingan

## 📖 Konteks Cerita Database

**Bagian bimbingan akademik** ingin mengetahui siapa saja mahasiswa yang **masuk lebih lambat** dari **Kevin Wijaya** (dilihat dari NIM yang merupakan nomor urut pendaftaran). Data ini diperlukan untuk menentukan siapa yang termasuk dalam batch penerimaan mahasiswa terbaru.

Untuk menyelesaikan ini, bagian akademik perlu:
1. Mencari NIM dari Kevin Wijaya terlebih dahulu
2. Kemudian mencari semua mahasiswa yang NIM-nya lebih besar dari NIM Kevin Wijaya

Proses ini bisa diselesaikan dengan **subquery**.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `MAHASISWA` sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel MAHASISWA

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | Andi Pratama | Teknologi Informasi | Informatika |
| 2409106002 | Budi Santoso | Teknik Elektro | Teknik Elektro |
| 2409106003 | Citra Dewi | Teknologi Informasi | Sistem Informasi |
| 2409106004 | Dina Marlina | Teknologi Informasi | Informatika |
| 2409106005 | Eko Saputra | Teknik Mesin | Teknik Mesin |
| 2409106006 | Fani Rahmawati | Teknologi Informasi | Sistem Informasi |
| **2409106007** | **Kevin Wijaya** | **Teknologi Informasi** | **Informatika** |
| 2409106008 | Gita Nirmala | Teknik Sipil | Teknik Sipil |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |
| 2409106010 | Joko Susilo | Teknologi Informasi | Sistem Informasi |

*NIM Kevin Wijaya adalah `2409106007`. Mahasiswa yang dicari adalah yang NIM-nya > 2409106007*

---

## ❓ Soal

**Tampilkan data mahasiswa yang memiliki `NIM` lebih besar dari `NIM` mahasiswa bernama `'Kevin Wijaya'`. Gunakan subquery di klausa `WHERE`.**

### Petunjuk Query
- Gunakan subquery dalam klausa `WHERE` untuk mencari NIM Kevin Wijaya
- Subquery: `WHERE NIM > (SELECT NIM FROM MAHASISWA WHERE Nama = 'Kevin Wijaya')`
- Query utama: Tampilkan mahasiswa yang NIM-nya lebih besar dari hasil subquery
- Tabel yang digunakan: `MAHASISWA`

---

## ✅ Contoh Output yang Diharapkan

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106008 | Gita Nirmala | Teknik Sipil | Teknik Sipil |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |
| 2409106010 | Joko Susilo | Teknologi Informasi | Sistem Informasi |

**Penjelasan:**
- NIM Kevin Wijaya = `2409106007` (dari subquery)
- NIM yang > 2409106007 adalah: 2409106008, 2409106009, 2409106010


---

## 🔗 Bonus: Subquery dengan Format CONCAT()

**Soal Bonus:**

Tampilkan mahasiswa yang lebih baru dari Kevin Wijaya dalam format `'Nama [NIM]'` menggunakan `CONCAT()` dan subquery.

### Petunjuk:
- Gunakan subquery untuk mencari NIM Kevin Wijaya
- Gunakan kondisi `WHERE NIM > (subquery)` untuk filter mahasiswa yang lebih baru
- Gunakan `CONCAT()` untuk format output
- Urutkan hasil dengan `ORDER BY NIM`
- Buat alias kolom dengan nama `Info_Mahasiswa`

### ✅ Output yang Diharapkan:

| Info_Mahasiswa |
|---|
| Gita Nirmala [2409106008] |
| Ika Puspita [2409106009] |
| Joko Susilo [2409106010] |


