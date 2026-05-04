# 📝 Soal 20 - JOIN Kompleks + Filter + Sorting

## 📖 Konteks Cerita Database

**Bagian marketing** toko online sedang membuat kampanye **promosi kategori Elektronik** dan ingin melihat siapa saja yang sudah membeli produk elektronik berkualitas tinggi (harga > 200000) dan pesanannya sudah terproses (status `'Selesai'` atau `'Dikirim'`).

Target: Hubungi pelanggan ini untuk program upsell dan cross-sell produk elektronik lainnya. Laporan harus diurutkan berdasarkan waktu pemesanan terbaru.

---

## 🗄️ Setup Database

Gunakan database `toko_online_db` yang telah dibuat sebelumnya.

---

## 📊 Tabel Data yang Relevan

### Tabel PELANGGAN

| id_pelanggan | nama_pelanggan | email | kota |
|---|---|---|---|
| 1 | Andi Pratama | andi@email.com | Jakarta |
| 2 | Budi Santoso | budi@email.com | Surabaya |
| 3 | Citra Dewi | citra@email.com | Bandung |
| 4 | Dina Marlina | dina@email.com | Jakarta |
| 5 | Eko Saputra | eko@email.com | NULL |

### Tabel PESANAN

| id_pesanan | id_pelanggan | tanggal_pesanan | status | total_bayar |
|---|---|---|---|---|
| 1 | 1 | 2026-04-01 | Selesai | 15250000.00 |
| 2 | 2 | 2026-04-02 | Dikirim | 425000.00 |
| 3 | 3 | 2026-04-03 | Pending | 85000.00 |
| 4 | 1 | 2026-04-04 | Selesai | 120000.00 |
| 5 | 4 | 2026-04-05 | Dibatalkan | 350000.00 |

### Tabel DETAIL_PESANAN

| id_detail | id_pesanan | id_produk | jumlah | subtotal |
|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 15000000.00 |
| 2 | 1 | 2 | 1 | 250000.00 |
| 3 | 2 | 4 | 1 | 350000.00 |
| 4 | 2 | 3 | 1 | 75000.00 |
| 5 | 3 | 5 | 1 | 85000.00 |
| 6 | 4 | 6 | 1 | 120000.00 |
| 7 | 5 | 4 | 1 | 350000.00 |

### Tabel PRODUK

| id_produk | nama_produk | id_kategori | harga | stok |
|---|---|---|---|---|
| 1 | Laptop Gaming | **1** | **15000000.00** | 5 |
| 2 | Mouse Wireless | **1** | **250000.00** | 20 |
| 3 | Kaos Polos | 2 | 75000.00 | 50 |
| 4 | Celana Jeans | 2 | 350000.00 | 30 |
| 5 | Kopi Arabica 250gr | 3 | 85000.00 | 100 |
| 6 | Buku SQL Dasar | 4 | 120000.00 | 15 |
| 7 | Headphone Bluetooth | **1** | **450000.00** | 0 |
| 8 | Tas Ransel | 2 | 275000.00 | 12 |

### Tabel KATEGORI

| id_kategori | nama_kategori | deskripsi |
|---|---|---|
| 1 | **Elektronik** | Perangkat elektronik dan gadget |
| 2 | Fashion | Pakaian dan aksesoris |
| 3 | Makanan | Makanan dan minuman |
| 4 | Buku | Buku fisik dan digital |

*Produk elektronik dengan harga > 200000 ditandai dengan bold*

---

## ❓ Soal

**Tampilkan `nama_pelanggan`, `kota`, `nama_produk`, dan `tanggal_pesanan` untuk pesanan dengan status `'Selesai'` ATAU `'Dikirim'`, di mana produk berasal dari kategori `'Elektronik'` DAN harga produk > 200000. Urutkan berdasarkan `tanggal_pesanan` DESC.**

### Petunjuk Query
- JOIN: PELANGGAN → PESANAN → DETAIL_PESANAN → PRODUK → KATEGORI (5 tabel!)
- Kondisi JOIN:
  - PELANGGAN.id_pelanggan = PESANAN.id_pelanggan
  - PESANAN.id_pesanan = DETAIL_PESANAN.id_pesanan
  - DETAIL_PESANAN.id_produk = PRODUK.id_produk
  - PRODUK.id_kategori = KATEGORI.id_kategori
- Filter WHERE:
  - `PESANAN.status IN ('Selesai', 'Dikirim')`
  - `KATEGORI.nama_kategori = 'Elektronik'`
  - `PRODUK.harga > 200000`
- ORDER BY tanggal_pesanan DESC
- Hasil: 3 baris

---

## ✅ Contoh Output yang Diharapkan

| nama_pelanggan | kota | nama_produk | tanggal_pesanan |
|---|---|---|---|
| Andi Pratama | Jakarta | Laptop Gaming | 2026-04-01 |
| Andi Pratama | Jakarta | Mouse Wireless | 2026-04-01 |
| Budi Santoso | Surabaya | Celana Jeans | 2026-04-02 |

**Wait, checking the data again...**

Sebenarnya "Celana Jeans" bukan kategori Elektronik. Mari kita periksa:
- Pesanan 1 (Andi, 2026-04-01, Selesai):
  - Produk 1 (Laptop Gaming, Elektronik, 15000000) ✓
  - Produk 2 (Mouse Wireless, Elektronik, 250000) ✓
- Pesanan 2 (Budi, 2026-04-02, Dikirim):
  - Produk 4 (Celana Jeans, Fashion, 350000) ✗ (bukan Elektronik)
  - Produk 3 (Kaos Polos, Fashion, 75000) ✗ (bukan Elektronik)

Jadi hasil yang benar hanya 2 baris:

| nama_pelanggan | kota | nama_produk | tanggal_pesanan |
|---|---|---|---|
| Andi Pratama | Jakarta | Laptop Gaming | 2026-04-01 |
| Andi Pratama | Jakarta | Mouse Wireless | 2026-04-01 |

---

## 📚 Penjelasan JOIN Kompleks Multi-Tabel

**Struktur:**
```sql
SELECT kolom
FROM TABEL1
INNER JOIN TABEL2 ON TABEL1.id = TABEL2.id1
INNER JOIN TABEL3 ON TABEL2.id = TABEL3.id2
INNER JOIN TABEL4 ON TABEL3.id = TABEL4.id3
INNER JOIN TABEL5 ON TABEL4.id = TABEL5.id4
WHERE kondisi1 AND kondisi2 AND kondisi3
ORDER BY kolom DESC;
```

**Chain of Relations:**
```
PELANGGAN → PESANAN → DETAIL_PESANAN → PRODUK → KATEGORI
   ↓            ↓              ↓           ↓         ↓
  id_p     id_pelanggan   id_pesanan   id_produk  id_kat
                                       id_kategori
```

Pastikan foreign key relationships sesuai agar JOIN menghasilkan data yang benar!
