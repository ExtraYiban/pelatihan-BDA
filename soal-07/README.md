# 📝 Soal 7 - Operator IN & OR

## 📖 Konteks Cerita Database

**Bagian penerimaan siswa baru** ingin mencari semua kelas yang memenuhi **kriteria perencanaan kapasitas** atau **mata kuliah inti**.

Kriteria yang dicari:
1. Kelas dengan kapasitas **lebih besar dari 35** (untuk penggabungan offering)
2. ATAU kelas dengan `Kode_MK` yang merupakan **mata kuliah inti** yaitu `'MK-101'` atau `'MK-301'`

Hasil ini akan digunakan untuk merencanakan jadwal dan ruang kuliah yang tepat.

---

## 🗄️ Setup Database

Gunakan database `latihan_db` yang telah dibuat sebelumnya. Pastikan tabel `KELAS` sudah ada dan berisi data awal.

---

## 📊 Tabel Data yang Relevan

### Tabel KELAS

| Kode_Kelas | Kode_MK | Kapasitas | Semester | Tahun_Ajaran |
|---|---|---|---|---|
| **KLS-01** | **MK-101** | **35** | 1 | 2025/2026 |
| **KLS-02** | **MK-201** | **45** | 2 | 2025/2026 |
| **KLS-03** | **MK-101** | **20** | 2 | 2025/2026 |
| **KLS-04** | **MK-301** | **38** | 1 | 2025/2026 |

*Semua baris akan muncul di hasil (lihat penjelasan di bawah)*

---

## ❓ Soal

**Tampilkan data kelas yang memiliki `Kapasitas > 35`, ATAU `Kode_MK` yang termasuk dalam `('MK-101', 'MK-301')`.**

### Petunjuk Query
- Gunakan operator `>` untuk perbandingan kapasitas
- Gunakan operator `OR` untuk kondisi alternatif
- Gunakan operator `IN` sebagai alternatif untuk `OR` pada kondisi Kode_MK
- Tabel yang digunakan: `KELAS`

---

## ✅ Contoh Output yang Diharapkan

| Kode_Kelas | Kode_MK | Kapasitas | Semester | Tahun_Ajaran |
|---|---|---|---|---|
| KLS-01 | MK-101 | 35 | 1 | 2025/2026 |
| KLS-02 | MK-201 | 45 | 2 | 2025/2026 |
| KLS-03 | MK-101 | 20 | 2 | 2025/2026 |
| KLS-04 | MK-301 | 38 | 1 | 2025/2026 |

**Penjelasan Hasil:**
- **KLS-01**: Kode_MK = MK-101 ✓ (masuk kriteria `IN` meskipun kapasitas = 35, bukan > 35)
- **KLS-02**: Kapasitas = 45 > 35 ✓ (masuk kriteria kapasitas)
- **KLS-03**: Kode_MK = MK-101 ✓ (masuk kriteria `IN`)
- **KLS-04**: Kode_MK = MK-301 ✓ DAN Kapasitas = 38 > 35 ✓ (masuk kedua kriteria)


---

## 🔗 Bonus: IN Operator dengan Format CONCAT()

**Soal Bonus:**

Tampilkan kelas dengan Kode_MK `'MK-101'` atau `'MK-301'` dalam format `'Kode_Kelas: XXXX (Kapasitas: YY)'` menggunakan `CONCAT()` dan `IN`.

### Petunjuk:
- Gunakan fungsi `CONCAT()` untuk menggabungkan kolom dan teks
- Gunakan operator `IN` untuk filter Kode_MK
- Urutkan hasil dengan `ORDER BY Kode_Kelas`
- Buat alias kolom dengan nama `Info_Kelas`

### ✅ Output yang Diharapkan:

| Info_Kelas |
|---|
| Kode_Kelas: KLS-01 (Kapasitas: 35) |
| Kode_Kelas: KLS-03 (Kapasitas: 20) |
| Kode_Kelas: KLS-04 (Kapasitas: 38) |


