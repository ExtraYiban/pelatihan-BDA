# 📝 Soal 21 - COUNT & GROUP BY Dasar

## 📖 Konteks Cerita Database

**Bagian Human Resources (HR)** perusahaan ingin membuat laporan **jumlah karyawan di setiap departemen** untuk perencanaan headcount dan distribusi SDM. Laporan ini akan digunakan untuk:
- Perencanaan budget departemen
- Rebalancing beban kerja antar departemen
- Proyeksi rekrutmen tahun depan

---

## 🗄️ Setup Database & Tabel

Jalankan script berikut terlebih dahulu untuk menyiapkan database `perusahaan_db`:

```sql
-- 1. Buat Database Baru
CREATE DATABASE IF NOT EXISTS perusahaan_db;
USE perusahaan_db;

-- 2. Buat Tabel
CREATE TABLE DEPARTEMEN (
    id_dept INT PRIMARY KEY AUTO_INCREMENT,
    nama_dept VARCHAR(50) NOT NULL,
    lokasi VARCHAR(50)
);

CREATE TABLE KARYAWAN (
    id_karyawan INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(100) NOT NULL,
    id_dept INT,
    jabatan VARCHAR(50),
    gaji DECIMAL(10,2),
    tanggal_masuk DATE,
    FOREIGN KEY (id_dept) REFERENCES DEPARTEMEN(id_dept)
);

CREATE TABLE PENJUALAN (
    id_penjualan INT PRIMARY KEY AUTO_INCREMENT,
    id_karyawan INT,
    tanggal DATE,
    jumlah_produk INT,
    total_penjualan DECIMAL(10,2),
    FOREIGN KEY (id_karyawan) REFERENCES KARYAWAN(id_karyawan)
);

CREATE TABLE PROYEK (
    id_proyek INT PRIMARY KEY AUTO_INCREMENT,
    nama_proyek VARCHAR(100) NOT NULL,
    id_dept INT,
    anggaran DECIMAL(10,2),
    status ENUM('Berjalan','Selesai','Dibatalkan'),
    FOREIGN KEY (id_dept) REFERENCES DEPARTEMEN(id_dept)
);

-- 3. Insert Data Awal
INSERT INTO DEPARTEMEN VALUES
(1, 'IT', 'Jakarta'),
(2, 'Marketing', 'Surabaya'),
(3, 'HRD', 'Jakarta'),
(4, 'Finance', 'Bandung');

INSERT INTO KARYAWAN VALUES
(1, 'Andi Pratama', 1, 'Developer', 15000000.00, '2022-01-15'),
(2, 'Budi Santoso', 1, 'Manager', 25000000.00, '2020-03-10'),
(3, 'Citra Dewi', 2, 'Sales', 12000000.00, '2023-05-20'),
(4, 'Dina Marlina', 2, 'Sales Lead', 18000000.00, '2021-07-12'),
(5, 'Eko Saputra', 3, 'Staff', 9000000.00, '2024-02-01'),
(6, 'Fani Rahmawati', 3, 'Manager', 22000000.00, '2019-11-05'),
(7, 'Gita Nirmala', 4, 'Accountant', 14000000.00, '2022-08-30'),
(8, 'Hendra Gunawan', 4, 'Auditor', 16000000.00, '2023-01-15'),
(9, 'Ika Puspita', 1, 'Developer', 14500000.00, '2023-09-10'),
(10, 'Joko Susilo', 2, 'Intern', 5000000.00, '2025-06-01');

INSERT INTO PENJUALAN VALUES
(1, 3, '2026-01-10', 15, 45000000.00),
(2, 3, '2026-02-15', 20, 60000000.00),
(3, 4, '2026-01-05', 25, 75000000.00),
(4, 4, '2026-03-10', 30, 90000000.00),
(5, 3, '2026-03-20', 10, 30000000.00),
(6, 10, '2026-04-01', 5, 15000000.00);

INSERT INTO PROYEK VALUES
(1, 'Sistem ERP', 1, 500000000.00, 'Berjalan'),
(2, 'Website Redesign', 1, 150000000.00, 'Selesai'),
(3, 'Kampanye Q1', 2, 200000000.00, 'Selesai'),
(4, 'Rekrutmen Massal', 3, 50000000.00, 'Dibatalkan'),
(5, 'Audit Tahunan', 4, 100000000.00, 'Berjalan');
```

---

## 📊 Tabel Data yang Relevan

### Tabel DEPARTEMEN

| id_dept | nama_dept | lokasi |
|---|---|---|
| 1 | IT | Jakarta |
| 2 | Marketing | Surabaya |
| 3 | HRD | Jakarta |
| 4 | Finance | Bandung |

### Tabel KARYAWAN

| id_karyawan | nama | id_dept | jabatan | gaji | tanggal_masuk |
|---|---|---|---|---|---|
| 1 | Andi Pratama | 1 | Developer | 15000000.00 | 2022-01-15 |
| 2 | Budi Santoso | 1 | Manager | 25000000.00 | 2020-03-10 |
| 3 | Citra Dewi | 2 | Sales | 12000000.00 | 2023-05-20 |
| 4 | Dina Marlina | 2 | Sales Lead | 18000000.00 | 2021-07-12 |
| 5 | Eko Saputra | 3 | Staff | 9000000.00 | 2024-02-01 |
| 6 | Fani Rahmawati | 3 | Manager | 22000000.00 | 2019-11-05 |
| 7 | Gita Nirmala | 4 | Accountant | 14000000.00 | 2022-08-30 |
| 8 | Hendra Gunawan | 4 | Auditor | 16000000.00 | 2023-01-15 |
| 9 | Ika Puspita | 1 | Developer | 14500000.00 | 2023-09-10 |
| 10 | Joko Susilo | 2 | Intern | 5000000.00 | 2025-06-01 |

---

## ❓ Soal

**Tampilkan `nama_dept` dan jumlah karyawan di setiap departemen menggunakan `COUNT()` dan `GROUP BY`.**

### Petunjuk Query
- Gunakan `SELECT nama_dept, COUNT(*) AS jumlah_karyawan`
- Gunakan `GROUP BY nama_dept` atau `GROUP BY id_dept`
- Tabel yang digunakan: DEPARTEMEN (LEFT JOIN) KARYAWAN
- Atau cukup GROUP BY dari KARYAWAN dengan JOIN ke DEPARTEMEN
- Hasil: 4 baris (satu untuk setiap departemen)

---

## ✅ Contoh Output yang Diharapkan

| nama_dept | jumlah_karyawan |
|---|---|
| IT | 3 |
| Marketing | 3 |
| HRD | 2 |
| Finance | 2 |

**Penjelasan:**
- IT: Andi, Budi, Ika = 3 orang
- Marketing: Citra, Dina, Joko = 3 orang
- HRD: Eko, Fani = 2 orang
- Finance: Gita, Hendra = 2 orang

---

## 📚 Penjelasan GROUP BY dan COUNT

**GROUP BY** mengelompokkan baris berdasarkan kolom yang ditentukan.  
**COUNT()** menghitung jumlah baris dalam setiap grup.

Struktur dasar:
```sql
SELECT kolom_grup, COUNT(*) AS jumlah
FROM TABEL
GROUP BY kolom_grup;
```

**Penting:** Semua kolom di SELECT harus ada di GROUP BY, kecuali yang menggunakan fungsi agregat.

---

## 📌 Tabel Ringkas untuk Reference

**Distribusi Karyawan per Departemen:**

| Departemen | Karyawan |
|---|---|
| IT (1) | Andi, Budi, Ika |
| Marketing (2) | Citra, Dina, Joko |
| HRD (3) | Eko, Fani |
| Finance (4) | Gita, Hendra |
