# 📝 Soal 6 - Pattern Matching LIKE

## 📖 Konteks Cerita Database

Untuk keperluan undangan acara wisuda khusus, **staff bagian kemahasiswaan** ingin mengirim surat undangan kepada semua mahasiswa yang namanya **berakhiran dengan huruf 'a'**.

Dengan informasi ini, bagian kemahasiswaan bisa memfilter mahasiswa dan mencetak surat undangan secara otomatis. Kriteria pencarian: nama mahasiswa yang akhir katanya adalah huruf 'a'.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `MAHASISWA` sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel MAHASISWA

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | **Andi Pratama** | Teknologi Informasi | Informatika |
| 2409106002 | Budi Santoso | Teknik Elektro | Teknik Elektro |
| 2409106003 | **Citra Dewi** | Teknologi Informasi | Sistem Informasi |
| 2409106004 | **Dina Marlina** | Teknologi Informasi | Informatika |
| 2409106005 | Eko Saputra | Teknik Mesin | Teknik Mesin |
| 2409106006 | **Fani Rahmawati** | Teknologi Informasi | Sistem Informasi |
| 2409106007 | Kevin Wijaya | Teknologi Informasi | Informatika |
| 2409106008 | **Gita Nirmala** | Teknik Sipil | Teknik Sipil |
| 2409106009 | **Ika Puspita** | Teknologi Informasi | Informatika |
| 2409106010 | Joko Susilo | Teknologi Informasi | Sistem Informasi |

*Nama yang **berakhiran huruf 'a'** ditandai dengan bold*

---

## ❓ Soal

**Tampilkan data mahasiswa yang namanya **berakhiran huruf `'a'`** dari tabel `MAHASISWA`.**

### Petunjuk Query
- Gunakan operator `LIKE` untuk pattern matching
- Pattern: `'%a'` (% = karakter apapun, a = akhir dengan huruf 'a')
- Gunakan `LIKE` dengan klausa `WHERE`
- Case sensitivity tergantung konfigurasi MySQL Anda

---

## ✅ Contoh Output yang Diharapkan

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | Andi Pratama | Teknologi Informasi | Informatika |
| 2409106003 | Citra Dewi | Teknologi Informasi | Sistem Informasi |
| 2409106004 | Dina Marlina | Teknologi Informasi | Informatika |
| 2409106006 | Fani Rahmawati | Teknologi Informasi | Sistem Informasi |
| 2409106008 | Gita Nirmala | Teknik Sipil | Teknik Sipil |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |


---

## 🔗 Bonus: LIKE dengan Format CONCAT()

**Soal Bonus:**

Tampilkan mahasiswa yang namanya berakhiran dengan huruf `'a'` dalam format `'Nama [NIM]'` menggunakan `CONCAT()` dan `LIKE`.

### Petunjuk:
- Gunakan fungsi `CONCAT()` untuk menggabungkan kolom Nama dan NIM
- Gunakan `LIKE '%a'` untuk filter nama yang berakhiran 'a'
- Urutkan hasil dengan `ORDER BY Nama`
- Buat alias kolom dengan nama `Info_Mahasiswa`

### ✅ Output yang Diharapkan:

| Info_Mahasiswa |
|---|
| Andi Pratama [2409106001] |
| Citra Dewi [2409106003] |
| Dina Marlina [2409106004] |
| Fani Rahmawati [2409106006] |
| Gita Nirmala [2409106008] |
| Ika Puspita [2409106009] |


