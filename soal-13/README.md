# 📝 Soal 13 - LEFT JOIN

## 📖 Konteks Cerita Database

**Bagian inventory** toko online ingin membuat laporan lengkap **semua produk beserta kategornya** untuk audit stok. Ada kemungkinan ada produk yang belum dikategorikan (kategori = NULL) yang perlu ditunjukkan.

Laporan ini tidak boleh menghilangkan produk apapun, bahkan jika kategorinya tidak ada. Untuk kategori yang kosong, tampilkan teks `'Tanpa Kategori'` agar informasi lebih jelas.

---

## 🗄️ Setup Database

Gunakan database `toko_online_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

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

### Tabel KATEGORI

| id_kategori | nama_kategori | deskripsi |
|---|---|---|
| 1 | Elektronik | Perangkat elektronik dan gadget |
| 2 | Fashion | Pakaian dan aksesoris |
| 3 | Makanan | Makanan dan minuman |
| 4 | Buku | Buku fisik dan digital |

---

## ❓ Soal

**Tampilkan semua produk beserta nama kategorinya. Jika produk tidak memiliki kategori (`id_kategori` NULL), tampilkan `'Tanpa Kategori'` pada kolom nama_kategori. Gunakan `LEFT JOIN`.**

### Petunjuk Query
- Gunakan `SELECT` untuk menampilkan nama_produk dan nama_kategori
- Gunakan `LEFT JOIN` dari PRODUK ke KATEGORI
- Gunakan `COALESCE()` atau `IFNULL()` untuk mengganti NULL dengan `'Tanpa Kategori'`
- Hasil: Semua produk (8 baris) ditampilkan

---

## ✅ Contoh Output yang Diharapkan

| nama_produk | nama_kategori |
|---|---|
| Laptop Gaming | Elektronik |
| Mouse Wireless | Elektronik |
| Kaos Polos | Fashion |
| Celana Jeans | Fashion |
| Kopi Arabica 250gr | Makanan |
| Buku SQL Dasar | Buku |
| Headphone Bluetooth | Elektronik |
| Tas Ransel | Fashion |

---

## 📚 Penjelasan LEFT JOIN

**LEFT JOIN** menampilkan semua baris dari tabel kiri, dan baris yang cocok dari tabel kanan. Jika tidak ada pasangan, kolom dari tabel kanan akan bernilai NULL.

```
Tabel PRODUK (Kiri)          Tabel KATEGORI (Kanan)
     ┌─────────────┐              ┌──────────────┐
     │ (Semua      │              │ (Hanya yang  │
     │  ditampilkan)│      ←→      │  cocok)      │
     └─────────────┘              └──────────────┘
```

**COALESCE()** atau **IFNULL()** berguna untuk mengubah NULL menjadi nilai default.

---

## 🔗 Bonus: LEFT JOIN dengan Format CONCAT()

**Soal Bonus:**

Tampilkan semua produk dengan format `'Produk: XXXX | Kategori: YYYY | Stok: ZZ'` menggunakan `CONCAT()` dan `LEFT JOIN`. Jika tidak ada kategori, tampilkan `'Tanpa Kategori'`.

### Petunjuk:
- Gunakan `LEFT JOIN` untuk menampilkan semua produk
- Gunakan `IFNULL()` atau `COALESCE()` untuk handle kategori NULL
- Gunakan `CONCAT()` untuk menggabungkan data
- Urutkan dengan kategori terlebih dahulu, kemudian nama produk
- Buat alias kolom dengan nama `Info_Produk_Lengkap`

### ✅ Output yang Diharapkan:

| Info_Produk_Lengkap |
|---|
| Produk: Buku SQL Dasar \| Kategori: Buku \| Stok: 15 |
| Produk: Headphone Bluetooth \| Kategori: Elektronik \| Stok: 0 |
| Produk: Laptop Gaming \| Kategori: Elektronik \| Stok: 5 |
| Produk: Mouse Wireless \| Kategori: Elektronik \| Stok: 20 |
| Produk: Kaos Polos \| Kategori: Fashion \| Stok: 50 |
| Produk: Celana Jeans \| Kategori: Fashion \| Stok: 30 |
| Produk: Tas Ransel \| Kategori: Fashion \| Stok: 12 |
| Produk: Kopi Arabica 250gr \| Kategori: Makanan \| Stok: 100 |
