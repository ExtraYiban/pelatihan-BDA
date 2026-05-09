# 📝 Soal 10 - UNION

## 📖 Konteks Cerita Database

**Bagian administrasi kelas** sedang membuat laporan konsolidasi peserta kelas. Mereka ingin mendapatkan daftar **semua mahasiswa unik yang terdaftar di kelas KLS-01 atau KLS-04** dalam satu hasil query.

Data ini diperlukan untuk:
1. Membuat daftar hadir gabungan
2. Distribusi materi kuliah
3. Koordinasi jadwal makeup class

Hasil akhir harus **menghilangkan duplikat** dan menampilkan **hanya satu kolom NIM**.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `REGISTRASI_KELAS` sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel REGISTRASI_KELAS

| Kode_Kelas | NIM | Tanggal_Registrasi | Semester | Tahun_Ajaran | Status |
|---|---|---|---|---|---|
| **KLS-01** | **2409106001** | 2025-08-10 | 1 | 2025/2026 | Aktif |
| **KLS-01** | **2409106004** | 2025-08-11 | 1 | 2025/2026 | Aktif |
| KLS-02 | 2409106002 | 2025-09-01 | 2 | 2025/2026 | Aktif |
| KLS-02 | 2409106003 | 2025-09-02 | 2 | 2025/2026 | Tidak Aktif |
| KLS-03 | 2409106001 | 2026-01-05 | 2 | 2025/2026 | Aktif |
| **KLS-04** | **2409106007** | 2025-08-15 | 1 | 2025/2026 | Aktif |
| **KLS-04** | **2409106009** | 2025-08-16 | 1 | 2025/2026 | Aktif |

*Baris yang diambil: KLS-01 (2409106001, 2409106004) dan KLS-04 (2409106007, 2409106009)*

---

## ❓ Soal

**Gabungkan daftar `NIM` mahasiswa yang terdaftar di kelas `'KLS-01'` dengan daftar `NIM` mahasiswa yang terdaftar di kelas `'KLS-04'`. Hasil akhir harus bebas duplikat dan hanya menampilkan satu kolom `NIM`.**

### Petunjuk Query
- Gunakan operator `UNION` untuk menggabungkan hasil dua query
- `UNION` secara otomatis menghilangkan duplikat
- Gunakan `UNION ALL` jika ingin mempertahankan duplikat (tapi di soal ini gunakan `UNION`)
- Query 1: Cari NIM dari KLS-01
- Query 2: Cari NIM dari KLS-04
- Gunakan ORDER BY untuk hasil yang rapi

---

## ✅ Contoh Output yang Diharapkan

| NIM |
|---|
| 2409106001 |
| 2409106004 |
| 2409106007 |
| 2409106009 |

**Penjelasan:**
- Dari KLS-01: NIM 2409106001, 2409106004
- Dari KLS-04: NIM 2409106007, 2409106009
- Hasil gabungan (UNION): 4 baris, semua unik
- Catatan: NIM 2409106001 juga terdaftar di KLS-03, tapi di soal ini hanya mencari KLS-01 dan KLS-04

---

## 🔗 Bonus: Menggabungkan Kolom dengan CONCAT() pada UNION

**Soal Bonus:**

Gabungkan daftar `NIM` dari kelas `'KLS-01'` dan `'KLS-04'`, tetapi tampilkan dalam format `'NIM-XXXX'` menggunakan `CONCAT()` dengan alias `Nomor_Identitas`.

### Petunjuk:
- Gunakan dua query SELECT terpisah dengan kondisi WHERE berbeda
- Gunakan `CONCAT()` untuk menambahkan prefix `'NIM-'` di depan setiap NIM
- Gunakan `UNION` untuk menggabungkan kedua hasil
- Gunakan alias yang sama untuk kedua SELECT: `Nomor_Identitas`
- Urutkan hasil dengan `ORDER BY Nomor_Identitas`

### ✅ Output yang Diharapkan:

| Nomor_Identitas |
|---|
| NIM-2409106001 |
| NIM-2409106004 |
| NIM-2409106007 |
| NIM-2409106009 |


