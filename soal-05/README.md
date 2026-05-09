# 📝 Soal 5 - DISTINCT & Alias AS

## 📖 Konteks Cerita Database

**Rektor universitas** ingin mengetahui berapa jumlah **jurusan unik** yang ada di universitas dan ingin melihat daftar lengkap jurusan-jurusan tersebut untuk keperluan perencanaan akademik dan alokasi sumber daya.

Dari tabel `MAHASISWA`, perlu diambil data `Jurusan` yang unik (tanpa duplikat) karena setiap mahasiswa memiliki data jurusan. Jika tidak menggunakan `DISTINCT`, hasil akan menunjukkan semua jurusan termasuk yang duplikat.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `MAHASISWA` sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel MAHASISWA

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | Andi Pratama | **Teknologi Informasi** | Informatika |
| 2409106002 | Budi Santoso | **Teknik Elektro** | Teknik Elektro |
| 2409106003 | Citra Dewi | **Teknologi Informasi** | Sistem Informasi |
| 2409106004 | Dina Marlina | **Teknologi Informasi** | Informatika |
| 2409106005 | Eko Saputra | **Teknik Mesin** | Teknik Mesin |
| 2409106006 | Fani Rahmawati | **Teknologi Informasi** | Sistem Informasi |
| 2409106007 | Kevin Wijaya | **Teknologi Informasi** | Informatika |
| 2409106008 | Gita Nirmala | **Teknik Sipil** | Teknik Sipil |
| 2409106009 | Ika Puspita | **Teknologi Informasi** | Informatika |
| 2409106010 | Joko Susilo | **Teknologi Informasi** | Sistem Informasi |

---

## ❓ Soal

**Tampilkan daftar `Jurusan` yang unik (tanpa duplikat) dari tabel `MAHASISWA`. Beri alias `Daftar_Jurusan` pada kolom hasil.**

### Petunjuk Query
- Gunakan `DISTINCT` untuk menghilangkan duplikat
- Gunakan `AS` untuk memberikan alias (nama baru) pada kolom hasil
- Tabel yang digunakan: `MAHASISWA`
- Jumlah baris hasil: 5 jurusan unik

---

## ✅ Contoh Output yang Diharapkan

| Daftar_Jurusan |
|---|
| Teknologi Informasi |
| Teknik Elektro |
| Teknik Mesin |
| Teknik Sipil |

*Catatan: Urutan mungkin berbeda tergantung order data di database*

---

## 🔗 Bonus: Menggabungkan Kolom dengan CONCAT()

**Apa itu CONCAT?**
`CONCAT()` adalah fungsi untuk menggabungkan (concatenate) dua atau lebih nilai string menjadi satu string.

**Soal Bonus:**

Tampilkan daftar `Jurusan` yang unik, tetapi tampilkan dalam format `Jurusan - Program_Studi` menggunakan `CONCAT()` dengan alias `Info_Jurusan`.

### Petunjuk:
- Gunakan `DISTINCT` untuk menghilangkan duplikat
- Gunakan `CONCAT()` untuk menggabungkan kolom Jurusan dan Program_Studi dengan pemisah `' - '`
- Urutkan hasil dengan `ORDER BY Info_Jurusan`
- Buat alias kolom dengan nama `Info_Jurusan`

### ✅ Output yang Diharapkan:

| Info_Jurusan |
|---|
| Teknik Elektro - Teknik Elektro |
| Teknik Mesin - Teknik Mesin |
| Teknik Sipil - Teknik Sipil |
| Teknologi Informasi - Informatika |
| Teknologi Informasi - Sistem Informasi |


