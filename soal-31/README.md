# 📝 Soal 31 - Subquery IN Dasar

## 📖 Konteks Cerita Database

Perpustakaan digital ingin membuat laporan **buku teknologi apa saja yang sedang dipinjam** untuk keperluan inventori dan tracking. Laporan harus menampilkan nama anggota dan judul buku yang dipinjam untuk kategori `'Teknologi'`.

---

## 🗄️ Setup Database & Tabel

Jalankan script berikut terlebih dahulu untuk menyiapkan database `perpustakaan_db`:

```sql
CREATE DATABASE IF NOT EXISTS perpustakaan_db;
USE perpustakaan_db;

CREATE TABLE KATEGORI_BUKU (
    id_kategori INT PRIMARY KEY AUTO_INCREMENT,
    nama_kategori VARCHAR(50) NOT NULL
);

CREATE TABLE BUKU (
    id_buku INT PRIMARY KEY AUTO_INCREMENT,
    judul VARCHAR(150) NOT NULL,
    penulis VARCHAR(100),
    tahun_terbit INT,
    id_kategori INT,
    stok INT,
    FOREIGN KEY (id_kategori) REFERENCES KATEGORI_BUKU(id_kategori)
);

CREATE TABLE ANGGOTA (
    id_anggota INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    tanggal_daftar DATE,
    tipe VARCHAR(20) CHECK (tipe IN ('Mahasiswa', 'Dosen', 'Umum'))
);

CREATE TABLE PEMINJAMAN (
    id_peminjaman INT PRIMARY KEY AUTO_INCREMENT,
    id_anggota INT,
    id_buku INT,
    tanggal_pinjam DATE,
    tanggal_kembali DATE,
    tanggal_pengembalian DATE,
    status ENUM('Dipinjam', 'Selesai', 'Terlambat'),
    FOREIGN KEY (id_anggota) REFERENCES ANGGOTA(id_anggota),
    FOREIGN KEY (id_buku) REFERENCES BUKU(id_buku)
);

CREATE TABLE DENDA (
    id_denda INT PRIMARY KEY AUTO_INCREMENT,
    id_peminjaman INT,
    jumlah_denda DECIMAL(10,2),
    tanggal_bayar DATE,
    status_bayar ENUM('Belum Lunas', 'Lunas'),
    FOREIGN KEY (id_peminjaman) REFERENCES PEMINJAMAN(id_peminjaman)
);

-- Insert Data Awal
INSERT INTO KATEGORI_BUKU VALUES
(1, 'Fiksi'), (2, 'Sains'), (3, 'Sejarah'), (4, 'Teknologi'), (5, 'Komputer');

INSERT INTO BUKU VALUES
(1, 'Laskar Pelangi', 'Andrea Hirata', 2005, 1, 5),
(2, 'Bumi Manusia', 'Pramoedya A. Toer', 1980, 1, 3),
(3, 'Fisika Dasar', 'Halliday', 2010, 2, 2),
(4, 'Sejarah Indonesia Modern', 'M.C. Ricklefs', 2001, 3, 4),
(5, 'Clean Code', 'Robert C. Martin', 2008, 5, 1),
(6, 'AI: A Modern Approach', 'Stuart Russell', 2020, 4, 6),
(7, 'Digital Fortress', 'Dan Brown', 2004, 1, 0);

INSERT INTO ANGGOTA VALUES
(1, 'Andi Pratama', 'andi@mail.com', '2025-01-10', 'Mahasiswa'),
(2, 'Budi Santoso', 'budi@mail.com', '2024-05-20', 'Dosen'),
(3, 'Citra Dewi', 'citra@mail.com', '2025-03-15', 'Mahasiswa'),
(4, 'Dina Marlina', 'dina@mail.com', '2023-11-01', 'Umum'),
(5, 'Eko Saputra', 'eko@mail.com', '2025-02-28', 'Mahasiswa');

INSERT INTO PEMINJAMAN VALUES
(1, 1, 1, '2026-04-01', '2026-04-15', '2026-04-14', 'Selesai'),
(2, 1, 5, '2026-04-10', '2026-04-24', NULL, 'Dipinjam'),
(3, 3, 3, '2026-04-05', '2026-04-19', '2026-04-25', 'Terlambat'),
(4, 2, 6, '2026-04-12', '2026-04-26', NULL, 'Dipinjam'),
(5, 4, 2, '2026-04-08', '2026-04-22', '2026-04-20', 'Selesai'),
(6, 3, 4, '2026-04-15', '2026-04-29', NULL, 'Dipinjam'),
(7, 5, 1, '2026-04-02', '2026-04-16', NULL, 'Terlambat');

INSERT INTO DENDA VALUES
(1, 3, 5000.00, NULL, 'Belum Lunas'),
(2, 7, 15000.00, '2026-04-20', 'Lunas');
```

---

## 📊 Tabel Data yang Relevan

### Tabel KATEGORI_BUKU
| id_kategori | nama_kategori |
|---|---|
| 1 | Fiksi |
| 2 | Sains |
| 3 | Sejarah |
| 4 | Teknologi |
| 5 | Komputer |

### Tabel BUKU (Relevant)
| id_buku | judul | penulis | tahun_terbit | id_kategori |
|---|---|---|---|---|
| 5 | Clean Code | Robert C. Martin | 2008 | 5 |
| 6 | AI: A Modern Approach | Stuart Russell | 2020 | 4 |

### Tabel PEMINJAMAN
| id_peminjaman | id_anggota | id_buku | tanggal_pinjam | status |
|---|---|---|---|---|
| 2 | 1 | 5 | 2026-04-10 | Dipinjam |
| 4 | 2 | 6 | 2026-04-12 | Dipinjam |

### Tabel ANGGOTA
| id_anggota | nama | tipe |
|---|---|---|
| 1 | Andi Pratama | Mahasiswa |
| 2 | Budi Santoso | Dosen |

---

## ❓ Soal

**Tampilkan `nama` anggota dan `judul` buku yang dipinjam oleh anggota yang **berada di kategori 'Teknologi' ATAU 'Komputer'**. Gunakan `INNER JOIN` dan subquery pada klausa `WHERE` dengan operator `IN`.**

### Petunjuk Query
- Subquery: `SELECT id_buku FROM BUKU WHERE id_kategori IN (4, 5)` atau gunakan nama kategori
- Main query: Cari peminjaman di mana id_buku hasil subquery
- Gabung dengan ANGGOTA dan BUKU untuk tampilkan nama dan judul
- Hasil: 2 baris (Andi dengan Clean Code, Budi dengan AI)

---

## ✅ Contoh Output yang Diharapkan

| nama | judul |
|---|---|
| Budi Santoso | AI: A Modern Approach |

*Catatan: Andi Pratama juga meminjam Clean Code (kategori Komputer, id_kategori=5), tapi soal menanyakan kategori 'Teknologi' (id_kategori=4)*

**Output yang benar jika mengikuti soal dengan kategori 'Teknologi' saja:**

| nama | judul |
|---|---|
| Budi Santoso | AI: A Modern Approach |

---

## 📚 Penjelasan Subquery IN

**Subquery** adalah query di dalam query.  
**IN** memeriksa apakah nilai termasuk dalam list hasil subquery.

```sql
SELECT ANGGOTA.nama, BUKU.judul
FROM ANGGOTA
INNER JOIN PEMINJAMAN ON ANGGOTA.id_anggota = PEMINJAMAN.id_anggota
INNER JOIN BUKU ON PEMINJAMAN.id_buku = BUKU.id_buku
WHERE BUKU.id_kategori IN (
    SELECT id_kategori FROM KATEGORI_BUKU WHERE nama_kategori = 'Teknologi'
);
```

**Alternatif tanpa subquery (lebih umum):**
```sql
SELECT ANGGOTA.nama, BUKU.judul
FROM ANGGOTA
INNER JOIN PEMINJAMAN ON ANGGOTA.id_anggota = PEMINJAMAN.id_anggota
INNER JOIN BUKU ON PEMINJAMAN.id_buku = BUKU.id_buku
INNER JOIN KATEGORI_BUKU ON BUKU.id_kategori = KATEGORI_BUKU.id_kategori
WHERE KATEGORI_BUKU.nama_kategori = 'Teknologi';
```

---

## 📌 Kegunaan Subquery

Subquery berguna untuk:
- Filter berdasarkan hasil agregat
- Cross-referencing antar tabel
- Query yang lebih readable (kadang)
- Sub-kondisi kompleks
