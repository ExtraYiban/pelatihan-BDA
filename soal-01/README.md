# 📝 Soal 1 - Dasar SELECT & WHERE

## 📖 Konteks Cerita Database

Sistem Informasi Akademik universitas menyimpan data mahasiswa, mata kuliah, kelas, dan registrasi kelas. Setiap semester, sistem ini membantu administrator dan dosen melacak data akademik dengan baik.

Suatu hari, **Kepala Program Studi Informatika** meminta laporan semua mahasiswa yang berada di program studi `'Informatika'` agar dapat diverifikasi data mereka untuk keperluan administrasi internal.

---

## 🗄️ Setup Database

Jalankan script berikut terlebih dahulu untuk menyiapkan database:

```sql
-- 1. Buat Database & Gunakan
CREATE DATABASE IF NOT EXISTS latihan_db;
USE latihan_db;

-- 2. Buat Tabel
CREATE TABLE MAHASISWA (
    NIM VARCHAR(15) PRIMARY KEY,
    Nama VARCHAR(100) NOT NULL,
    Jurusan VARCHAR(100),
    Program_Studi VARCHAR(100)
);

CREATE TABLE MATA_KULIAH (
    Kode_MK VARCHAR(20) PRIMARY KEY,
    Nama_Mata_Kuliah VARCHAR(100),
    SKS INT,
    Kategori VARCHAR(20)
);

CREATE TABLE KELAS (
    Kode_Kelas VARCHAR(20) PRIMARY KEY,
    Kode_MK VARCHAR(20),
    Kapasitas INT,
    Semester INT,
    Tahun_Ajaran VARCHAR(20),
    FOREIGN KEY (Kode_MK) REFERENCES MATA_KULIAH(Kode_MK)
);

CREATE TABLE REGISTRASI_KELAS (
    Kode_Kelas VARCHAR(20),
    NIM VARCHAR(15),
    Tanggal_Registrasi DATE,
    Semester INT,
    Tahun_Ajaran VARCHAR(20),
    Status ENUM('Aktif','Tidak Aktif'),
    PRIMARY KEY (Kode_Kelas, NIM),
    FOREIGN KEY (Kode_Kelas) REFERENCES KELAS(Kode_Kelas),
    FOREIGN KEY (NIM) REFERENCES MAHASISWA(NIM)
);

-- 3. Insert Data Awal
INSERT INTO MAHASISWA VALUES
('2409106001', 'Andi Pratama', 'Teknologi Informasi', 'Informatika'),
('2409106002', 'Budi Santoso', 'Teknik Elektro', 'Teknik Elektro'),
('2409106003', 'Citra Dewi', 'Teknologi Informasi', 'Sistem Informasi'),
('2409106004', 'Dina Marlina', 'Teknologi Informasi', 'Informatika'),
('2409106005', 'Eko Saputra', 'Teknik Mesin', 'Teknik Mesin'),
('2409106006', 'Fani Rahmawati', 'Teknologi Informasi', 'Sistem Informasi'),
('2409106007', 'Kevin Wijaya', 'Teknologi Informasi', 'Informatika'),
('2409106008', 'Gita Nirmala', 'Teknik Sipil', 'Teknik Sipil'),
('2409106009', 'Ika Puspita', 'Teknologi Informasi', 'Informatika'),
('2409106010', 'Joko Susilo', 'Teknologi Informasi', 'Sistem Informasi');

INSERT INTO MATA_KULIAH VALUES
('MK-101', 'Algoritma Pemrograman', 4, 'Teori'),
('MK-201', 'Basis Data', 3, 'Praktikum'),
('MK-301', 'Jaringan Komputer', 3, 'Gabungan'),
('MK-401', 'Matematika Diskrit', 3, 'Teori');

INSERT INTO KELAS VALUES
('KLS-01', 'MK-101', 35, 1, '2025/2026'),
('KLS-02', 'MK-201', 45, 2, '2025/2026'),
('KLS-03', 'MK-101', 20, 2, '2025/2026'),
('KLS-04', 'MK-301', 38, 1, '2025/2026');

INSERT INTO REGISTRASI_KELAS VALUES
('KLS-01', '2409106001', '2025-08-10', 1, '2025/2026', 'Aktif'),
('KLS-01', '2409106004', '2025-08-11', 1, '2025/2026', 'Aktif'),
('KLS-02', '2409106002', '2025-09-01', 2, '2025/2026', 'Aktif'),
('KLS-02', '2409106003', '2025-09-02', 2, '2025/2026', 'Tidak Aktif'),
('KLS-03', '2409106001', '2026-01-05', 2, '2025/2026', 'Aktif'),
('KLS-04', '2409106007', '2025-08-15', 1, '2025/2026', 'Aktif'),
('KLS-04', '2409106009', '2025-08-16', 1, '2025/2026', 'Aktif');
```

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
| 2409106007 | Kevin Wijaya | Teknologi Informasi | Informatika |
| 2409106008 | Gita Nirmala | Teknik Sipil | Teknik Sipil |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |
| 2409106010 | Joko Susilo | Teknologi Informasi | Sistem Informasi |

---

## ❓ Soal

**Tampilkan semua kolom data mahasiswa dari tabel `MAHASISWA` yang memiliki `Program_Studi` bernilai `'Informatika'`.**

### Petunjuk Query
- Gunakan `SELECT *` untuk menampilkan semua kolom
- Gunakan klausa `WHERE` untuk filter berdasarkan `Program_Studi = 'Informatika'`
- Tabel yang digunakan: `MAHASISWA`

---

## ✅ Contoh Output yang Diharapkan

| NIM | Nama | Jurusan | Program_Studi |
|---|---|---|---|
| 2409106001 | Andi Pratama | Teknologi Informasi | Informatika |
| 2409106004 | Dina Marlina | Teknologi Informasi | Informatika |
| 2409106007 | Kevin Wijaya | Teknologi Informasi | Informatika |
| 2409106009 | Ika Puspita | Teknologi Informasi | Informatika |

---

## 🔗 Bonus: Menampilkan Data dengan Format CONCAT()

**Soal Bonus:**

Tampilkan data mahasiswa Program Studi `'Informatika'` dalam format `'NIM: XXXX | Nama: YYYY'` menggunakan `CONCAT()` dengan alias `Info_Mahasiswa`.

### Petunjuk:
- Gunakan fungsi `CONCAT()` untuk menggabungkan kolom NIM dan Nama
- Gunakan `WHERE` untuk filter Program_Studi = 'Informatika'
- Buat alias kolom dengan nama `Info_Mahasiswa`

### ✅ Output yang Diharapkan:

| Info_Mahasiswa |
|---|
| NIM: 2409106001 \| Nama: Andi Pratama |
| NIM: 2409106004 \| Nama: Dina Marlina |
| NIM: 2409106007 \| Nama: Kevin Wijaya |
| NIM: 2409106009 \| Nama: Ika Puspita |


