# 📝 Soal 48 - BEFORE INSERT Trigger (Auto-Modify NEW Value)

## 📖 Konteks Cerita Database

**Sistem quality control otomatis:** Ketika ada transaksi dengan jumlah besar (> 15 unit), sistem harus otomatis mengubah status menjadi `'Review'` agar masuk proses persetujuan manual tambahan.

Trigger ini **mengubah nilai NEW** sebelum insert (BEFORE INSERT).

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41.

---

## ❓ Soal

**Buat trigger `TRG_TRANS_BI_AUTO_STATUS` pada TRANSAKSI yang berjalan BEFORE INSERT.**

**Kondisi Trigger:**
- Jika `NEW.jumlah > 15`, ubah secara otomatis:
  ```sql
  SET NEW.status = 'Review';
  ```

**Test Trigger:**
```sql
INSERT INTO TRANSAKSI(id_produk, jenis, jumlah) 
VALUES(1, 'KELUAR', 20);
```

Status seharusnya otomatis menjadi `'Review'`, bukan `'Pending'`!

---

## ✅ Contoh Output yang Diharapkan

### TRANSAKSI (Setelah INSERT & Trigger Jalan)
| id_transaksi | id_produk | jenis | jumlah | status |
|---|---|---|---|---|
| 4 | 1 | KELUAR | 20 | **Review** |

**Penjelasan:** Jumlah 20 > 15, otomatis status berubah menjadi `'Review'`

---

## 📚 Penjelasan BEFORE INSERT & NEW Modification

**Perbedaan Trigger:**
- `AFTER INSERT/UPDATE/DELETE` = Trigger jalan setelah aksi, **tidak bisa mengubah NEW/OLD**
- `BEFORE INSERT/UPDATE/DELETE` = Trigger jalan sebelum aksi, **bisa mengubah NEW** (INSERT/UPDATE)

**Modifying NEW:**
```sql
SET NEW.kolom = nilai;
```

**Gunakan Case untuk:**
- Auto-generate values
- Enforce default logic
- Data normalization

**Struktur:**
```sql
DELIMITER //
CREATE TRIGGER TRG_TRANS_BI_AUTO_STATUS
BEFORE INSERT ON TRANSAKSI
FOR EACH ROW
BEGIN
    IF NEW.jumlah > 15 THEN
        SET NEW.status = 'Review';
    END IF;
END //
DELIMITER ;
```

---

## 📌 Petunjuk Pengerjaan

1. **Simple IF untuk Modifying NEW:**
   ```sql
   IF NEW.jumlah > 15 THEN
       SET NEW.status = 'Review';
   END IF;
   ```

2. **Test Dengan INSERT:**
   ```sql
   INSERT INTO TRANSAKSI(id_produk, jenis, jumlah) 
   VALUES(1, 'KELUAR', 20);
   ```

3. **Query SELECT untuk Cek:**
   ```sql
   SELECT * FROM TRANSAKSI WHERE id_transaksi = (SELECT MAX(id_transaksi) FROM TRANSAKSI);
   ```

4. **Optional: IF/ELSE CASE:**
   ```sql
   IF NEW.jumlah > 15 THEN
       SET NEW.status = 'Review';
   ELSEIF NEW.jumlah > 10 THEN
       SET NEW.status = 'Pending';
   ELSE
       SET NEW.status = 'Disetujui';
   END IF;
   ```

---

## 💡 Tips Verifikasi

1. Trigger creation: `SHOW TRIGGERS;`
2. Test 1: `INSERT INTO TRANSAKSI(id_produk, jenis, jumlah) VALUES(1, 'KELUAR', 20);`
   - Cek status: Harus `'Review'`
3. Test 2: `INSERT INTO TRANSAKSI(id_produk, jenis, jumlah) VALUES(2, 'MASUK', 5);`
   - Cek status: Harus `'Pending'` (default, tidak > 15)
4. Cek tabel: `SELECT * FROM TRANSAKSI WHERE jumlah > 15;` (semua harus status Review)
