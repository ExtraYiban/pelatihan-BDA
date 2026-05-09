# 📝 Soal 2 - INSERT

## 📖 Konteks Cerita Database

Setiap tahun ajaran baru, departemen akademik menerima pendaftar mahasiswa baru. Seorang **staff administrasi akademik** menerima dokumen pengguna baru bernama **Rina Susanti** yang telah diterima sebagai mahasiswa baru di Program Studi Sistem Informasi, Jurusan Teknologi Informasi, dengan NIM `2409106099`.

Data ini perlu dimasukkan ke dalam sistem database agar tercatat di sistem informasi akademik.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `MAHASISWA` sudah ada dan berisi data awal seperti pada soal sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel MAHASISWA (Sebelum INSERT)

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | Andi Pratama | Teknologi Informasi | Informatika |
| 2409106002 | Budi Santoso | Teknik Elektro | Teknik Elektro |
| 2409106003 | Citra Dewi | Teknologi Informasi | Sistem Informasi |
| 2409106004 | Dina Marlina | Teknologi Informasi | Informatika |
| 2409106005 | Eko Saputra | Teknik Mesin | Teknik Mesin |
| 2409106006 | Fani Rahmawati | Teknologi Informasi | Sistem Informasi |
| 2409106007 | Kevin Wijaya | Teknologi Informasi | Informatika |
| 2409106008 | Gita Nirmala | Teknik Sipil | Teknik Sipil |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |
| 2409106010 | Joko Susilo | Teknologi Informasi | Sistem Informasi |

---

## ❓ Soal

**Masukkan data mahasiswa baru ke tabel `MAHASISWA` dengan detail:**
- **NIM**: `'2409106099'`
- **Nama**: `'Rina Susanti'`
- **Jurusan**: `'Teknologi Informasi'`
- **Program_Studi**: `'Sistem Informasi'`

Setelah itu, **tampilkan isi tabel setelah insert** untuk verifikasi data baru sudah tersimpan.

### Petunjuk Query
- Gunakan `INSERT INTO ... VALUES` untuk menambahkan record baru
- Pastikan semua kolom yang menjadi `NOT NULL` harus diisi
- Kolom `NIM` adalah PRIMARY KEY, jadi harus unik

---

## ✅ Contoh Output yang Diharapkan

### Tabel MAHASISWA (Setelah INSERT)

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | Andi Pratama | Teknologi Informasi | Informatika |
| 2409106002 | Budi Santoso | Teknik Elektro | Teknik Elektro |
| 2409106003 | Citra Dewi | Teknologi Informasi | Sistem Informasi |
| 2409106004 | Dina Marlina | Teknologi Informasi | Informatika |
| 2409106005 | Eko Saputra | Teknik Mesin | Teknik Mesin |
| 2409106006 | Fani Rahmawati | Teknologi Informasi | Sistem Informasi |
| 2409106007 | Kevin Wijaya | Teknologi Informasi | Informatika |
| 2409106008 | Gita Nirmala | Teknik Sipil | Teknik Sipil |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |
| 2409106010 | Joko Susilo | Teknologi Informasi | Sistem Informasi |
| **2409106099** | **Rina Susanti** | **Teknologi Informasi** | **Sistem Informasi** |


---

## 🔗 Bonus: Insert dengan Format CONCAT()

**Soal Bonus:**

Setelah insert data Rina Susanti, tampilkan semua mahasiswa dari Program Studi `'Sistem Informasi'` dalam format `'Nama - Jurusan'` menggunakan `CONCAT()`.

### Petunjuk:
- Gunakan fungsi `CONCAT()` untuk menggabungkan kolom Nama dan Jurusan
- Filter dengan `WHERE Program_Studi = 'Sistem Informasi'`
- Urutkan hasil dengan `ORDER BY Nama`
- Buat alias kolom dengan nama `Info_Mahasiswa`

### ✅ Output yang Diharapkan:

| Info_Mahasiswa |
|---|
| Citra Dewi - Teknologi Informasi |
| Fani Rahmawati - Teknologi Informasi |
| Joko Susilo - Teknologi Informasi |
| Rina Susanti - Teknologi Informasi |


