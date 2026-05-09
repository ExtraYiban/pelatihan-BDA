# 📝 Soal 3 - UPDATE & WHERE

## 📖 Konteks Cerita Database

Seorang mahasiswa bernama **Dina Marlina** telah menyelesaikan program Sarjana (S1) dan telah lulus dengan gelar `S.Kom` (Sarjana Komputer). **Bagian Kemahasiswaan** meminta untuk memperbarui nama mahasiswa di sistem dari `'Dina Marlina'` menjadi `'Dina Marlina S.Kom'` untuk keperluan arsip dan sertifikat resmi.

Data yang perlu diupdate adalah mahasiswa dengan `NIM = '2409106004'`.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `MAHASISWA` sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel MAHASISWA (Sebelum UPDATE)

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | Andi Pratama | Teknologi Informasi | Informatika |
| 2409106002 | Budi Santoso | Teknik Elektro | Teknik Elektro |
| 2409106003 | Citra Dewi | Teknologi Informasi | Sistem Informasi |
| **2409106004** | **Dina Marlina** | **Teknologi Informasi** | **Informatika** |
| 2409106005 | Eko Saputra | Teknik Mesin | Teknik Mesin |
| 2409106006 | Fani Rahmawati | Teknologi Informasi | Sistem Informasi |
| 2409106007 | Kevin Wijaya | Teknologi Informasi | Informatika |
| 2409106008 | Gita Nirmala | Teknik Sipil | Teknik Sipil |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |
| 2409106010 | Joko Susilo | Teknologi Informasi | Sistem Informasi |

---

## ❓ Soal

**Ubah nama mahasiswa yang memiliki `NIM = '2409106004'` menjadi `'Dina Marlina S.Kom'` di tabel `MAHASISWA`.**

Setelah update, tampilkan data mahasiswa dengan `NIM = '2409106004'` untuk verifikasi.

### Petunjuk Query
- Gunakan `UPDATE` untuk memodifikasi data yang sudah ada
- Gunakan `WHERE` untuk menentukan record mana yang akan diupdate
- Pastikan hanya update kolom `Nama`, kolom lain tetap sama

---

## ✅ Contoh Output yang Diharapkan

### Tabel MAHASISWA (Setelah UPDATE)

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106004 | **Dina Marlina S.Kom** | Teknologi Informasi | Informatika |


---

## 🔗 Bonus: Update dengan Format CONCAT()

**Soal Bonus:**

Tampilkan semua mahasiswa dengan format `'Nama (NIM)'` menggunakan `CONCAT()` dari Program Studi `'Informatika'` untuk melihat perubahan yang telah dilakukan.

### Petunjuk:
- Gunakan fungsi `CONCAT()` untuk menggabungkan kolom Nama dan NIM
- Filter dengan `WHERE Program_Studi = 'Informatika'`
- Urutkan hasil dengan `ORDER BY Nama`
- Buat alias kolom dengan nama `Info_Mahasiswa`

### ✅ Output yang Diharapkan (Setelah Update):

| Info_Mahasiswa |
|---|
| Andi Pratama (2409106001) |
| Dina Marlina S.Kom (2409106004) |
| Ika Puspita (2409106009) |
| Kevin Wijaya (2409106007) |


