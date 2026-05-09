# 📝 Soal 17 - LEFT JOIN + CASE

## 📖 Konteks Cerita Database

**Bagian warehouse** toko online ingin membuat laporan **status ketersediaan produk** untuk sistem otomatis restock. Laporan harus menampilkan **nama produk**, **jumlah stok**, dan **status apakah tersedia atau habis**.

Jika stok > 0, status = `'Tersedia'`. Jika stok = 0, status = `'Habis'`. Data ini digunakan untuk update website dan notifikasi kepada pelanggan.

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

**Tampilkan `nama_produk`, `stok`, dan status ketersediaan (`'Tersedia'` jika stok > 0, `'Habis'` jika stok = 0). Gunakan `LEFT JOIN` antara PRODUK dan KATEGORI, serta gunakan `CASE` untuk menentukan status.**

### Petunjuk Query
- Gunakan `SELECT` untuk menampilkan nama_produk, stok, dan status
- Gunakan `LEFT JOIN` dari PRODUK ke KATEGORI
- Gunakan `CASE WHEN` untuk logika kondisional:
  - `CASE WHEN stok > 0 THEN 'Tersedia' ELSE 'Habis' END AS status_ketersediaan`
- Hasil: 8 baris (semua produk dengan status)

---

## ✅ Contoh Output yang Diharapkan

| nama_produk | stok | status_ketersediaan |
|---|---|---|
| Laptop Gaming | 5 | Tersedia |
| Mouse Wireless | 20 | Tersedia |
| Kaos Polos | 50 | Tersedia |
| Celana Jeans | 30 | Tersedia |
| Kopi Arabica 250gr | 100 | Tersedia |
| Buku SQL Dasar | 15 | Tersedia |
| Headphone Bluetooth | 0 | Habis |
| Tas Ransel | 12 | Tersedia |

---

## 📚 Penjelasan CASE

**CASE** adalah struktur kondisional di SQL yang mirip dengan IF-ELSE:

```sql
CASE 
    WHEN kondisi1 THEN nilai1
    WHEN kondisi2 THEN nilai2
    ELSE nilai_default
END AS nama_kolom
```

**Contoh dengan CASE Sederhana:**
```sql
SELECT nama_produk, stok,
    CASE 
        WHEN stok > 0 THEN 'Tersedia'
        WHEN stok = 0 THEN 'Habis'
        ELSE 'Unknown'
    END AS status_ketersediaan
FROM PRODUK;
```

**Contoh dengan CASE Kompleks:**
```sql
CASE 
    WHEN stok >= 100 THEN 'Stok Banyak'
    WHEN stok >= 50 AND stok < 100 THEN 'Stok Cukup'
    WHEN stok > 0 AND stok < 50 THEN 'Stok Terbatas'
    ELSE 'Habis'
END
```

---

## 🔗 Bonus: CASE + CONCAT dengan Format Output

**Soal Bonus:**

Tampilkan produk dengan status ketersediaan dalam format yang lebih detail: `'Produk: XXXX [Kategori] - Status: YYY (Stok: ZZ unit)'` menggunakan `CONCAT()` dan `CASE`.

### Petunjuk:
- Gunakan `LEFT JOIN` untuk menggabungkan PRODUK dan KATEGORI
- Gunakan `CASE` untuk menentukan status:
  - 'Tersedia Banyak' jika stok >= 50
  - 'Tersedia Terbatas' jika stok > 0 dan < 50
  - 'Habis' jika stok = 0
- Gunakan `CONCAT()` untuk menggabungkan semua informasi
- Urutkan dengan `ORDER BY PRODUK.stok DESC`
- Buat alias kolom dengan nama `Status_Produk_Lengkap`

### ✅ Output yang Diharapkan:

| Status_Produk_Lengkap |
|---|
| Produk: Kopi Arabica 250gr [Makanan] - Status: Tersedia Banyak (Stok: 100 unit) |
| Produk: Kaos Polos [Fashion] - Status: Tersedia Banyak (Stok: 50 unit) |
| Produk: Celana Jeans [Fashion] - Status: Tersedia Terbatas (Stok: 30 unit) |
| Produk: Mouse Wireless [Elektronik] - Status: Tersedia Terbatas (Stok: 20 unit) |
| Produk: Buku SQL Dasar [Buku] - Status: Tersedia Terbatas (Stok: 15 unit) |
| Produk: Tas Ransel [Fashion] - Status: Tersedia Terbatas (Stok: 12 unit) |
| Produk: Laptop Gaming [Elektronik] - Status: Tersedia Terbatas (Stok: 5 unit) |
| Produk: Headphone Bluetooth [Elektronik] - Status: Habis (Stok: 0 unit) |
