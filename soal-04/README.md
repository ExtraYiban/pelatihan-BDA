# 📝 Soal 4 - DELETE & WHERE

## 📖 Konteks Cerita Database

Seorang mahasiswa bernama **Dina Marlina** (`NIM = '2409106004'`) telah mengajukan **pengunduran diri** dari semua kelas yang sedang diambil pada semester ini. 

Bagian akademik meminta untuk menghapus semua data registrasi kelas mahasiswa tersebut dari sistem agar tidak masuk dalam laporan daftar hadir dan nilai akhir semester. Jadi, semua entry dengan `NIM = '2409106004'` di tabel `REGISTRASI_KELAS` harus dihapus.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan semua tabel sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel REGISTRASI_KELAS (Sebelum DELETE)

| Kode_Kelas | NIM | Tanggal_Registrasi | Semester | Tahun_Ajaran | Status |
|---|---|---|---|---|---|
| KLS-01 | **2409106001** | 2025-08-10 | 1 | 2025/2026 | Aktif |
| KLS-01 | **2409106004** | 2025-08-11 | 1 | 2025/2026 | Aktif |
| KLS-02 | **2409106002** | 2025-09-01 | 2 | 2025/2026 | Aktif |
| KLS-02 | **2409106003** | 2025-09-02 | 2 | 2025/2026 | Tidak Aktif |
| KLS-03 | **2409106001** | 2026-01-05 | 2 | 2025/2026 | Aktif |
| KLS-04 | **2409106007** | 2025-08-15 | 1 | 2025/2026 | Aktif |
| KLS-04 | **2409106009** | 2025-08-16 | 1 | 2025/2026 | Aktif |

*Entry yang akan dihapus ditandai dengan **`NIM = '2409106004'`***

---

## ❓ Soal

**Hapus data registrasi mahasiswa dengan `NIM = '2409106004'` dari tabel `REGISTRASI_KELAS`.**

Setelah delete, tampilkan isi tabel `REGISTRASI_KELAS` untuk verifikasi bahwa data mahasiswa tersebut sudah tidak ada di sistem.

### Petunjuk Query
- Gunakan `DELETE FROM` untuk menghapus record dari tabel
- Gunakan `WHERE` untuk menentukan record mana yang akan dihapus
- Pastikan Anda hanya menghapus record yang tepat (periksa kondisi WHERE sebelum eksekusi)

---

## ✅ Contoh Output yang Diharapkan

### Tabel REGISTRASI_KELAS (Setelah DELETE)

| Kode_Kelas | NIM | Tanggal_Registrasi | Semester | Tahun_Ajaran | Status |
|---|---|---|---|---|---|
| KLS-01 | 2409106001 | 2025-08-10 | 1 | 2025/2026 | Aktif |
| KLS-02 | 2409106002 | 2025-09-01 | 2 | 2025/2026 | Aktif |
| KLS-02 | 2409106003 | 2025-09-02 | 2 | 2025/2026 | Tidak Aktif |
| KLS-03 | 2409106001 | 2026-01-05 | 2 | 2025/2026 | Aktif |
| KLS-04 | 2409106007 | 2025-08-15 | 1 | 2025/2026 | Aktif |
| KLS-04 | 2409106009 | 2025-08-16 | 1 | 2025/2026 | Aktif |

*Baris dengan `NIM = '2409106004'` sudah tidak ada*

---

## 🔗 Bonus: Delete dengan Format CONCAT()

**Soal Bonus:**

Setelah delete, tampilkan daftar registrasi kelas yang masih aktif dengan format `'NIM - Kode_Kelas'` menggunakan `CONCAT()`.

### Petunjuk:
- Gunakan fungsi `CONCAT()` untuk menggabungkan kolom NIM dan Kode_Kelas
- Filter dengan `WHERE Status = 'Aktif'`
- Urutkan hasil dengan `ORDER BY NIM`
- Buat alias kolom dengan nama `Registrasi_Aktif`

### ✅ Output yang Diharapkan (Setelah Delete):

| Registrasi_Aktif |
|---|
| 2409106001 - KLS-01 |
| 2409106001 - KLS-03 |
| 2409106002 - KLS-02 |
| 2409106007 - KLS-04 |
| 2409106009 - KLS-04 |


