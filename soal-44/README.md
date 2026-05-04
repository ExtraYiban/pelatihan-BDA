# 📝 Soal 44 - BEFORE UPDATE Trigger (Data Locking & Negative Prevention)

## 📖 Konteks Cerita Database

**Sistem proteksi data** harus memastikan bahwa stok produk **tidak pernah bernilai negatif**. Ketika ada percobaan update stok menjadi nilai negatif, trigger harus menolak dengan error.

Trigger ini berjalan **sebelum** update terjadi (BEFORE UPDATE) untuk mencegah state invalid.

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41.

---

## ❓ Soal

**Buat trigger `TRG_PROD_BU_NEGATIVE` pada PRODUK yang berjalan BEFORE UPDATE.**

**Kondisi Trigger:**
- Jika `NEW.stok < 0`, tolak update dengan error:
  ```
  SIGNAL SQLSTATE '45000' 
  SET MESSAGE_TEXT = 'Stok tidak boleh bernilai negatif!';
  ```

**Test Trigger (Kasus GAGAL):**
```sql
UPDATE PRODUK SET stok = -5 WHERE id_produk = 1;
```

Seharusnya **Error** karena stok tidak boleh negatif!

---

## ✅ Contoh Output yang Diharapkan

### Error Output (Jika Trigger Aktif)
```
Error Code: 1644
Message: Stok tidak boleh bernilai negatif!
```

### PRODUK (Tetap Tidak Berubah)
| id_produk | nama_produk | stok |
|---|---|---|
| 1 | Laptop Gaming | 22 |

*(Stok tetap 22, update dibatalkan)*

---

## 📚 Penjelasan BEFORE UPDATE TRIGGER & Constraint

**BEFORE UPDATE** = Trigger jalan sebelum update dieksekusi.

**Use Case:**
- Validasi data sebelum update
- Mencegah state invalid
- Data locking/protection

**Struktur:**
```sql
DELIMITER //
CREATE TRIGGER TRG_PROD_BU_NEGATIVE
BEFORE UPDATE ON PRODUK
FOR EACH ROW
BEGIN
    IF NEW.stok < 0 THEN
        SIGNAL SQLSTATE '45000' 
        SET MESSAGE_TEXT = 'Stok tidak boleh bernilai negatif!';
    END IF;
END //
DELIMITER ;
```

---

## 📌 Petunjuk Pengerjaan

1. **Simple IF Check:**
   ```sql
   IF NEW.stok < 0 THEN
       SIGNAL SQLSTATE '45000' 
       SET MESSAGE_TEXT = 'Stok tidak boleh bernilai negatif!';
   END IF;
   ```

2. **Trigger bisa di-test langsung dengan UPDATE**

3. **Alternatif: Gunakan CHECK Constraint (non-trigger):**
   ```sql
   ALTER TABLE PRODUK ADD CONSTRAINT chk_stok_positive CHECK (stok >= 0);
   ```
   Tapi soal ini fokus pada TRIGGER!

---

## 💡 Tips Verifikasi

1. Trigger creation: `SHOW TRIGGERS;`
2. Test GAGAL: `UPDATE PRODUK SET stok = -5 WHERE id_produk = 1;` (error expected)
3. Test SUKSES: `UPDATE PRODUK SET stok = 10 WHERE id_produk = 1;` (success expected)
4. Cek data: `SELECT * FROM PRODUK;` (tidak berubah jika error)
