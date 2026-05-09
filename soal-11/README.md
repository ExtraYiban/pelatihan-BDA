# 📝 Soal 11 - INNER JOIN Dasar

## 📖 Konteks Cerita Database

Sebuah toko online modern (`toko_online_db`) ingin menampilkan **katalog produk yang lengkap** dengan informasi kategori. Manager toko membutuhkan laporan yang menggabungkan data produk dan nama kategorinya agar lebih informatif untuk website.

Laporan ini akan ditampilkan di halaman katalog produk, di mana setiap produk harus menampilkan kategorinya.

---

## 🗄️ Setup Database & Tabel

Jalankan script berikut terlebih dahulu untuk menyiapkan database `toko_online_db`:

```sql
-- 1. Buat Database Baru
CREATE DATABASE IF NOT EXISTS toko_online_db;
USE toko_online_db;

-- 2. Buat Tabel
CREATE TABLE KATEGORI (
    id_kategori INT PRIMARY KEY AUTO_INCREMENT,
    nama_kategori VARCHAR(50) NOT NULL,
    deskripsi TEXT
);

CREATE TABLE PRODUK (
    id_produk INT PRIMARY KEY AUTO_INCREMENT,
    nama_produk VARCHAR(100) NOT NULL,
    id_kategori INT,
    harga DECIMAL(10,2),
    stok INT,
    FOREIGN KEY (id_kategori) REFERENCES KATEGORI(id_kategori)
);

CREATE TABLE PELANGGAN (
    id_pelanggan INT PRIMARY KEY AUTO_INCREMENT,
    nama_pelanggan VARCHAR(100) NOT NULL,
    email VARCHAR(100),
    kota VARCHAR(50)
);

CREATE TABLE PESANAN (
    id_pesanan INT PRIMARY KEY AUTO_INCREMENT,
    id_pelanggan INT,
    tanggal_pesanan DATE,
    status ENUM('Pending','Dikirim','Selesai','Dibatalkan'),
    total_bayar DECIMAL(10,2),
    FOREIGN KEY (id_pelanggan) REFERENCES PELANGGAN(id_pelanggan)
);

CREATE TABLE DETAIL_PESANAN (
    id_detail INT PRIMARY KEY AUTO_INCREMENT,
    id_pesanan INT,
    id_produk INT,
    jumlah INT,
    subtotal DECIMAL(10,2),
    FOREIGN KEY (id_pesanan) REFERENCES PESANAN(id_pesanan),
    FOREIGN KEY (id_produk) REFERENCES PRODUK(id_produk)
);

-- 3. Insert Data Awal
INSERT INTO KATEGORI VALUES
(1, 'Elektronik', 'Perangkat elektronik dan gadget'),
(2, 'Fashion', 'Pakaian dan aksesoris'),
(3, 'Makanan', 'Makanan dan minuman'),
(4, 'Buku', 'Buku fisik dan digital');

INSERT INTO PRODUK VALUES
(1, 'Laptop Gaming', 1, 15000000.00, 5),
(2, 'Mouse Wireless', 1, 250000.00, 20),
(3, 'Kaos Polos', 2, 75000.00, 50),
(4, 'Celana Jeans', 2, 350000.00, 30),
(5, 'Kopi Arabica 250gr', 3, 85000.00, 100),
(6, 'Buku SQL Dasar', 4, 120000.00, 15),
(7, 'Headphone Bluetooth', 1, 450000.00, 0),
(8, 'Tas Ransel', 2, 275000.00, 12);

INSERT INTO PELANGGAN VALUES
(1, 'Andi Pratama', 'andi@email.com', 'Jakarta'),
(2, 'Budi Santoso', 'budi@email.com', 'Surabaya'),
(3, 'Citra Dewi', 'citra@email.com', 'Bandung'),
(4, 'Dina Marlina', 'dina@email.com', 'Jakarta'),
(5, 'Eko Saputra', 'eko@email.com', NULL);

INSERT INTO PESANAN VALUES
(1, 1, '2026-04-01', 'Selesai', 15250000.00),
(2, 2, '2026-04-02', 'Dikirim', 425000.00),
(3, 3, '2026-04-03', 'Pending', 85000.00),
(4, 1, '2026-04-04', 'Selesai', 120000.00),
(5, 4, '2026-04-05', 'Dibatalkan', 350000.00);

INSERT INTO DETAIL_PESANAN VALUES
(1, 1, 1, 1, 15000000.00),
(2, 1, 2, 1, 250000.00),
(3, 2, 4, 1, 350000.00),
(4, 2, 3, 1, 75000.00),
(5, 3, 5, 1, 85000.00),
(6, 4, 6, 1, 120000.00),
(7, 5, 4, 1, 350000.00);
```

---

## 📊 Tabel Data yang Relevan

### Tabel KATEGORI

| id_kategori | nama_kategori | deskripsi |
|---|---|---|
| 1 | Elektronik | Perangkat elektronik dan gadget |
| 2 | Fashion | Pakaian dan aksesoris |
| 3 | Makanan | Makanan dan minuman |
| 4 | Buku | Buku fisik dan digital |

### Tabel PRODUK

| id_produk | nama_produk | id_kategori | harga | stok |
|---|---|---|---|---|
| 1 | Laptop Gaming | 1 | 15000000.00 | 5 |
| 2 | Mouse Wireless | 1 | 250000.00 | 20 |
| 3 | Kaos Polos | 2 | 75000.00 | 50 |
| 4 | Celana Jeans | 2 | 350000.00 | 30 |
| 5 | Kopi Arabica 250gr | 3 | 85000.00 | 100 |
| 6 | Buku SQL Dasar | 4 | 120000.00 | 15 |
| 7 | Headphone Bluetooth | 1 | 450000.00 | 0 |
| 8 | Tas Ransel | 2 | 275000.00 | 12 |

---

## ❓ Soal

**Tampilkan `nama_produk`, `nama_kategori`, dan `harga` dari semua produk yang memiliki kategori. Gunakan `INNER JOIN` antara tabel `PRODUK` dan `KATEGORI`.**

### Petunjuk Query
- Gunakan `SELECT` untuk menampilkan 3 kolom: nama_produk, nama_kategori, harga
- Gunakan `INNER JOIN` untuk menggabungkan tabel PRODUK dan KATEGORI
- Kondisi join: `PRODUK.id_kategori = KATEGORI.id_kategori`
- Hasil: 8 baris (semua produk yang memiliki kategori)

---

## ✅ Contoh Output yang Diharapkan

| nama_produk | nama_kategori | harga |
|---|---|---|
| Laptop Gaming | Elektronik | 15000000.00 |
| Mouse Wireless | Elektronik | 250000.00 |
| Kaos Polos | Fashion | 75000.00 |
| Celana Jeans | Fashion | 350000.00 |
| Kopi Arabica 250gr | Makanan | 85000.00 |
| Buku SQL Dasar | Buku | 120000.00 |
| Headphone Bluetooth | Elektronik | 450000.00 |
| Tas Ransel | Fashion | 275000.00 |

---

## 📚 Penjelasan INNER JOIN

**INNER JOIN** menampilkan hanya baris yang memiliki pasangan di kedua tabel.

```
Tabel PRODUK (A)     INNER JOIN     Tabel KATEGORI (B)
         ↓                                  ↓
   id_kategori ←────────────→ id_kategori
```

Hasil: Hanya produk yang `id_kategori`-nya ada di tabel KATEGORI.

---

## 🔗 Bonus: INNER JOIN dengan Format CONCAT()

**Soal Bonus:**

Tampilkan katalog produk dalam format `'Nama Produk [Kategori] - Rp XXXXX'` menggunakan `CONCAT()` dan `INNER JOIN`.

### Petunjuk:
- Gunakan `INNER JOIN` untuk menggabungkan tabel PRODUK dan KATEGORI
- Gunakan `CONCAT()` untuk format nama produk, kategori, dan harga
- Gunakan `FORMAT()` untuk format harga dengan pemisah ribuan
- Urutkan dengan `ORDER BY KATEGORI.nama_kategori, PRODUK.nama_produk`
- Buat alias kolom dengan nama `Katalog_Produk`

### ✅ Output yang Diharapkan:

| Katalog_Produk |
|---|
| Buku SQL Dasar [Buku] - Rp 120,000 |
| Headphone Bluetooth [Elektronik] - Rp 450,000 |
| Laptop Gaming [Elektronik] - Rp 15,000,000 |
| Mouse Wireless [Elektronik] - Rp 250,000 |
| Kaos Polos [Fashion] - Rp 75,000 |
| Celana Jeans [Fashion] - Rp 350,000 |
| Tas Ransel [Fashion] - Rp 275,000 |
| Kopi Arabica 250gr [Makanan] - Rp 85,000 |
