# 📝 Soal 14 - RIGHT JOIN (atau LEFT JOIN dengan urutan dibalik)

## 📖 Konteks Cerita Database

**Bagian marketing** toko online ingin membuat laporan **analisis kategori** untuk mengetahui berapa banyak produk di setiap kategori. Laporan ini harus menampilkan **semua kategori**, bahkan jika kategori tersebut tidak memiliki produk apapun (misalnya kategori baru yang baru dibuat tapi belum ada produk).

Data ini berguna untuk inventory planning dan strategi merchandising.

---

## 🗄️ Setup Database

Gunakan database `toko_online_db` yang telah dibuat sebelumnya.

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
| 7 | Headphone Bluetooth | 1 | 450000.00 | 0 |
| 3 | Kaos Polos | 2 | 75000.00 | 50 |
| 4 | Celana Jeans | 2 | 350000.00 | 30 |
| 8 | Tas Ransel | 2 | 275000.00 | 12 |
| 5 | Kopi Arabica 250gr | 3 | 85000.00 | 100 |
| 6 | Buku SQL Dasar | 4 | 120000.00 | 15 |

---

## ❓ Soal

**Tampilkan semua kategori beserta jumlah produk di dalamnya. Jika kategori tidak memiliki produk, tampilkan `0` pada kolom `jumlah_produk`. Gunakan `RIGHT JOIN` atau `LEFT JOIN` dengan urutan tabel dibalik, dan gunakan `COUNT()` dengan `GROUP BY`.**

### Petunjuk Query
- Gunakan `SELECT` untuk menampilkan nama_kategori dan COUNT(id_produk)
- Gunakan `RIGHT JOIN` dari PRODUK ke KATEGORI
- Atau gunakan `LEFT JOIN` dengan urutan tabel KATEGORI → PRODUK
- Gunakan `GROUP BY nama_kategori` untuk mengelompokkan
- Gunakan `COALESCE()` atau `IFNULL()` jika diperlukan
- Hasil: 4 baris (semua kategori dengan jumlah produk)

---

## ✅ Contoh Output yang Diharapkan

| nama_kategori | jumlah_produk |
|---|---|
| Elektronik | 3 |
| Fashion | 3 |
| Makanan | 1 |
| Buku | 1 |

---

## 📚 Penjelasan RIGHT JOIN vs LEFT JOIN

**RIGHT JOIN:**
```sql
SELECT K.nama_kategori, COUNT(P.id_produk) AS jumlah_produk
FROM PRODUK P
RIGHT JOIN KATEGORI K ON P.id_kategori = K.id_kategori
GROUP BY K.id_kategori, K.nama_kategori;
```

**LEFT JOIN (dengan urutan tabel dibalik):**
```sql
SELECT K.nama_kategori, COUNT(P.id_produk) AS jumlah_produk
FROM KATEGORI K
LEFT JOIN PRODUK P ON K.id_kategori = P.id_kategori
GROUP BY K.id_kategori, K.nama_kategori;
```

Kedua cara menghasilkan output yang sama, tetapi `LEFT JOIN` dengan urutan KATEGORI di depan lebih intuitif.

---

## 🔗 Bonus: RIGHT JOIN dengan Format CONCAT()

**Soal Bonus:**

Tampilkan kategori dan jumlah produknya dalam format `'Kategori: XXXX (Total Produk: YY)'` menggunakan `CONCAT()` dan `RIGHT JOIN`.

### Petunjuk:
- Gunakan `RIGHT JOIN` untuk menampilkan semua kategori
- Gunakan `COUNT()` untuk menghitung jumlah produk per kategori
- Gunakan `GROUP BY` untuk mengelompokkan per kategori
- Gunakan `CONCAT()` untuk format output
- Urutkan dengan `ORDER BY KATEGORI.nama_kategori`
- Buat alias kolom dengan nama `Kategori_Dengan_Stok`

### ✅ Output yang Diharapkan:

| Kategori_Dengan_Stok |
|---|
| Kategori: Buku (Total Produk: 1) |
| Kategori: Elektronik (Total Produk: 3) |
| Kategori: Fashion (Total Produk: 3) |
| Kategori: Makanan (Total Produk: 1) |
