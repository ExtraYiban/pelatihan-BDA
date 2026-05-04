# 📝 Soal 8 - ORDER BY ASC/DESC

## 📖 Konteks Cerita Database

**Direktur Akademik** ingin membuat laporan manajemen ruangan dan kapasitas kelas untuk perencanaan semester berikutnya. Laporan ini harus diurutkan berdasarkan **kapasitas ruangan dari yang terbesar ke terkecil** agar mudah mengidentifikasi ruangan-ruangan mana yang paling besar.

Jika kapasitas dua kelas sama, maka urutkan berdasarkan **Kode_Kelas secara menaik** (ascending) untuk konsistensi.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `KELAS` sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel KELAS (Sebelum Sorting)

| Kode_Kelas | Kode_MK | Kapasitas | Semester | Tahun_Ajaran |
|---|---|---|---|---|
| KLS-01 | MK-101 | 35 | 1 | 2025/2026 |
| KLS-02 | MK-201 | 45 | 2 | 2025/2026 |
| KLS-03 | MK-101 | 20 | 2 | 2025/2026 |
| KLS-04 | MK-301 | 38 | 1 | 2025/2026 |

---

## ❓ Soal

**Tampilkan data kelas yang diurutkan berdasarkan `Kapasitas` secara menurun (descending). Jika kapasitas sama, urutkan berdasarkan `Kode_Kelas` secara menaik (ascending).**

### Petunjuk Query
- Gunakan `ORDER BY` untuk mengurutkan hasil
- Gunakan `DESC` untuk urutan menurun (descending)
- Gunakan `ASC` untuk urutan menaik (ascending) atau default
- Bisa menggunakan multiple columns dalam ORDER BY dengan prioritas urutan

---

## ✅ Contoh Output yang Diharapkan

| Kode_Kelas | Kode_MK | Kapasitas | Semester | Tahun_Ajaran |
|---|---|---|---|---|
| KLS-02 | MK-201 | 45 | 2 | 2025/2026 |
| KLS-04 | MK-301 | 38 | 1 | 2025/2026 |
| KLS-01 | MK-101 | 35 | 1 | 2025/2026 |
| KLS-03 | MK-101 | 20 | 2 | 2025/2026 |

**Penjelasan Urutan:**
1. **45** (KLS-02) - Kapasitas terbesar
2. **38** (KLS-04) - Kapasitas ke-2 terbesar
3. **35** (KLS-01) - Kapasitas ke-3
4. **20** (KLS-03) - Kapasitas terkecil


