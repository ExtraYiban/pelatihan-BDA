# 🏆 📝 Soal 50 - SOAL ULTIMATE (Integrasi DDL, DML, JOIN, AGREGAT, TRIGGER)

## 📖 Konteks Cerita Database

**Sistem reporting inventory terintegrasi:** Membuat laporan analitik produk dengan status ketersediaan berdasarkan stok aktual, transaksi yang disetujui, dan alert yang diterima. Laporan ini menggabungkan TRIGGER (otomasi), JOIN (relasi), GROUP BY (agregasi), CASE (logic), dan SUBQUERY (analitik kompleks).

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41-49.

---

## ❓ Soal (2 Bagian)

### Bagian 1: Buat Trigger Ultimate

**Buat trigger `TRG_TRANS_ULTIMATE` pada TRANSAKSI yang berjalan AFTER INSERT atau AFTER UPDATE.**

**Fungsi Trigger:**
1. Jika `NEW.status = 'Disetujui'`:
   - Jika `NEW.jenis = 'MASUK'`: Tambah stok (`UPDATE PRODUK SET stok = stok + NEW.jumlah`)
   - Jika `NEW.jenis = 'KELUAR'`: Kurangi stok (`UPDATE PRODUK SET stok = stok - NEW.jumlah`)
   - Insert log ke `LOG_PERUBAHAN`

2. Setelah update stok, cek apakah `stok < batas_min`:
   - Jika ya, INSERT ke `PERINGATAN` dengan pesan alert

**Struktur (Pseudocode):**
```
IF NEW.status = 'Disetujui' THEN
    IF NEW.jenis = 'MASUK' THEN
        UPDATE stok += NEW.jumlah
    ELSE
        UPDATE stok -= NEW.jumlah
    END IF
    INSERT LOG
    
    // Cek alert
    IF (new_stok) < batas_min THEN
        INSERT PERINGATAN
    END IF
END IF
```

### Bagian 2: Query Reporting Kompleks (THE MAIN QUERY)

**Tampilkan laporan berikut menggunakan SATU query yang menggabungkan: JOIN, GROUP BY, HAVING, CASE, SUBQUERY, dan ORDER BY:**

**Kolom Output:**
- `Nama_Produk` (dari PRODUK)
- `Total_Transaksi_Disetujui` (COUNT dari TRANSAKSI dengan status='Disetujui')
- `Stok_Saat_Ini` (current stok dari PRODUK)
- `Status_Ketersediaan` (CASE statement):
  - `'Kritis'` jika stok < batas_min
  - `'Cukup'` jika stok >= batas_min AND stok < batas_min * 2
  - `'Aman'` jika stok >= batas_min * 2
- `Jumlah_Alert` (COUNT dari PERINGATAN untuk produk tersebut)

**Filter:**
- Hanya produk yang **pernah mendapat alert** (EXISTS di PERINGATAN)
- DAN memiliki **total transaksi disetujui > 0**

**Urutkan:** Berdasarkan `Stok_Saat_Ini` ASC (stok paling kritis di atas)

---

## ✅ Contoh Output yang Diharapkan

Assuming data setelah semua trigger jalan:

| Nama_Produk | Total_Transaksi_Disetujui | Stok_Saat_Ini | Status_Ketersediaan | Jumlah_Alert |
|---|---|---|---|---|
| Keyboard Mekanik | 2 | 4 | Kritis | 1 |
| Mouse Wireless | 1 | 47 | Aman | 0 |

**Penjelasan:**
- **Keyboard Mekanik:** 
  - Stok = 4, batas_min = 8
  - 4 < 8 → Kritis
  - Ada 2 transaksi disetujui
  - Ada 1 alert

- **Mouse Wireless:**
  - Stok = 47, batas_min = 10
  - 47 >= 20 (10*2) → Aman
  - Ada 1 transaksi disetujui
  - Tidak ada alert (filtered OUT karena no alert)

---

## 📚 Query Structure (Skeleton)

```sql
SELECT 
    p.nama_produk AS Nama_Produk,
    COUNT(t.id_transaksi) AS Total_Transaksi_Disetujui,
    p.stok AS Stok_Saat_Ini,
    CASE 
        WHEN p.stok < p.batas_min THEN 'Kritis'
        WHEN p.stok < p.batas_min * 2 THEN 'Cukup'
        ELSE 'Aman'
    END AS Status_Ketersediaan,
    (SELECT COUNT(*) FROM PERINGATAN a WHERE a.id_produk = p.id_produk) AS Jumlah_Alert
FROM PRODUK p
LEFT JOIN TRANSAKSI t ON p.id_produk = t.id_produk AND t.status = 'Disetujui'
WHERE p.id_produk IN (SELECT DISTINCT id_produk FROM PERINGATAN)
GROUP BY p.id_produk, p.nama_produk, p.stok, p.batas_min
HAVING COUNT(t.id_transaksi) > 0
ORDER BY p.stok ASC;
```

---

## 📌 Petunjuk Pengerjaan

### Bagian 1: Trigger Ultimate

```sql
DELIMITER //
CREATE TRIGGER TRG_TRANS_ULTIMATE
AFTER INSERT ON TRANSAKSI
FOR EACH ROW
BEGIN
    IF NEW.status = 'Disetujui' THEN
        -- Step 1: Update stok berdasarkan jenis
        IF NEW.jenis = 'MASUK' THEN
            UPDATE PRODUK SET stok = stok + NEW.jumlah WHERE id_produk = NEW.id_produk;
        ELSE
            UPDATE PRODUK SET stok = stok - NEW.jumlah WHERE id_produk = NEW.id_produk;
        END IF;
        
        -- Step 2: Insert log
        -- (similar to soal 41/43)
        
        -- Step 3: Cek alert
        IF (SELECT stok FROM PRODUK WHERE id_produk = NEW.id_produk) < 
           (SELECT batas_min FROM PRODUK WHERE id_produk = NEW.id_produk) THEN
            INSERT INTO PERINGATAN (id_produk, pesan)
            SELECT NEW.id_produk, CONCAT('PERINGATAN: Stok ', nama_produk, ' di bawah batas aman!')
            FROM PRODUK WHERE id_produk = NEW.id_produk;
        END IF;
    END IF;
END //
DELIMITER ;
```

### Bagian 2: Query Reporting

**Step by step:**
1. Ambil dari PRODUK (main table)
2. LEFT JOIN TRANSAKSI (untuk count transaksi disetujui)
3. Subquery untuk count alert per produk
4. CASE untuk status ketersediaan
5. WHERE untuk filter produk dengan alert
6. GROUP BY dengan HAVING
7. ORDER BY stok

```sql
SELECT 
    p.nama_produk,
    COUNT(t.id_transaksi),
    p.stok,
    CASE ... END,
    (SELECT COUNT(*) FROM PERINGATAN WHERE id_produk = p.id_produk)
FROM PRODUK p
LEFT JOIN TRANSAKSI t ON ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...;
```

---

## 🎯 Konsep yang Diintegrasikan

| Konsep | Penggunaan |
|---|---|
| TRIGGER | TRG_TRANS_ULTIMATE untuk auto-update stok & alert |
| JOIN | LEFT JOIN untuk menghubungkan PRODUK-TRANSAKSI |
| GROUP BY | Kelompokkan per produk |
| HAVING | Filter grup dengan transaksi > 0 |
| CASE | Conditional logic untuk status ketersediaan |
| SUBQUERY | Count alert per produk, filter produk dengan alert |
| ORDER BY | Urutkan by stok ascending |
| Agregat | COUNT(*) untuk jumlah transaksi & alert |

---

## 💡 Tips Verifikasi

1. **Buat Trigger:**
   ```sql
   CREATE TRIGGER TRG_TRANS_ULTIMATE ...
   ```

2. **Test Trigger dengan Transaksi:**
   ```sql
   INSERT INTO TRANSAKSI(id_produk, jenis, jumlah, status) VALUES(1, 'MASUK', 5, 'Disetujui');
   ```

3. **Cek Efek:**
   - PRODUK.stok berubah
   - LOG_PERUBAHAN ter-insert
   - PERINGATAN ter-insert (jika stok < batas_min)

4. **Jalankan Query Reporting:**
   - Test filter (ada data dengan alert)
   - Test CASE logic (cek status ketersediaan)
   - Test aggregation (count transaksi & alert)

5. **Verifikasi Output:**
   - Kolom lengkap
   - Data sesuai ekspektasi
   - Urutan berdasarkan stok ascending

---

## 🏆 Challenge (Opsional)

1. Modifikasi query untuk menambahkan:
   - `Total_Nilai_Transaksi = SUM(PRODUK.harga * TRANSAKSI.jumlah)`
   - `Perubahan_Stok_Total = SUM(CASE WHEN jenis='MASUK' THEN jumlah ELSE -jumlah END)`

2. Buat trigger untuk AFTER UPDATE pada TRANSAKSI juga (saat status berubah menjadi Disetujui dari Pending)

3. Tambahkan error handling di trigger dengan TRY-CATCH (MySQL 5.7+)

---

## 🔗 Modul & Konsep Terkait

- **Modul 1-7:** DDL, DML, JOIN, GROUP BY, Subquery
- **Modul 8:** Trigger, Event Handler, Automation
- **Advanced:** Cascading logic, referential integrity, real-time analytics
