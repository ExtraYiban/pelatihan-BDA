# 📝 Soal 46 - BEFORE DELETE Trigger (Referential Integrity Manual)

## 📖 Konteks Cerita Database

**Sistem proteksi data master:** Produk tidak boleh dihapus jika masih ada transaksi yang **disetujui** (referential integrity). Trigger ini mencegah penghapusan produk dengan kondisi tertentu.

Trigger ini berjalan **sebelum** delete terjadi (BEFORE DELETE).

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41.

---

## 📊 Tabel Data yang Relevan

### Tabel PRODUK
| id_produk | nama_produk | stok |
|---|---|---|
| 1 | Laptop Gaming | 22 |

### Tabel TRANSAKSI (Untuk Produk 1)
| id_transaksi | id_produk | status |
|---|---|---|
| 1 | 1 | **Disetujui** |

*(Produk 1 memiliki transaksi Disetujui, jadi tidak boleh dihapus)*

---

## ❓ Soal

**Buat trigger `TRG_PROD_BD_CEK_TRANS` pada PRODUK yang berjalan BEFORE DELETE.**

**Kondisi Trigger:**
- Cek apakah ada transaksi dengan `status = 'Disetujui'` untuk produk yang akan dihapus
- Gunakan COUNT(*) dalam subquery: `SELECT COUNT(*) FROM TRANSAKSI WHERE id_produk = OLD.id_produk AND status = 'Disetujui'`
- Jika ada (COUNT > 0), tolak delete dengan error:
  ```
  SIGNAL SQLSTATE '45000' 
  SET MESSAGE_TEXT = 'Gagal: Produk masih memiliki transaksi aktif!';
  ```

**Test Trigger (Kasus GAGAL):**
```sql
DELETE FROM PRODUK WHERE id_produk=1;
```

Seharusnya **Error** karena Produk 1 punya transaksi Disetujui!

---

## ✅ Contoh Output yang Diharapkan

### Error Output (Jika Trigger Aktif)
```
Error Code: 1644
Message: Gagal: Produk masih memiliki transaksi aktif!
```

### PRODUK (Tetap Tidak Berubah)
| id_produk | nama_produk |
|---|---|
| 1 | Laptop Gaming |

*(Produk tidak dihapus, tetap ada di tabel)*

---

## 📚 Penjelasan BEFORE DELETE & Referential Integrity

**Referential Integrity = Menjaga hubungan parent-child antar tabel.**

**Opsi:**
1. **Foreign Key Constraint:** Database level
2. **Trigger Manual:** Aplikasi level (lebih fleksibel)

**Soal ini menggunakan Trigger Manual untuk kontrol business logic.**

**Struktur:**
```sql
DELIMITER //
CREATE TRIGGER TRG_PROD_BD_CEK_TRANS
BEFORE DELETE ON PRODUK
FOR EACH ROW
BEGIN
    DECLARE v_count INT;
    SELECT COUNT(*) INTO v_count 
    FROM TRANSAKSI 
    WHERE id_produk = OLD.id_produk AND status = 'Disetujui';
    
    IF v_count > 0 THEN
        SIGNAL SQLSTATE '45000' 
        SET MESSAGE_TEXT = 'Gagal: Produk masih memiliki transaksi aktif!';
    END IF;
END //
DELIMITER ;
```

---

## 📌 Petunjuk Pengerjaan

1. **Deklarasi Variable untuk COUNT:**
   ```sql
   DECLARE v_count INT;
   ```

2. **Query COUNT dengan INTO:**
   ```sql
   SELECT COUNT(*) INTO v_count 
   FROM TRANSAKSI 
   WHERE id_produk = OLD.id_produk AND status = 'Disetujui';
   ```

3. **IF Check:**
   ```sql
   IF v_count > 0 THEN
       SIGNAL SQLSTATE '45000' 
       SET MESSAGE_TEXT = 'Gagal: Produk masih memiliki transaksi aktif!';
   END IF;
   ```

4. **Alternatif dengan EXISTS (lebih efisien):**
   ```sql
   IF EXISTS (SELECT 1 FROM TRANSAKSI 
              WHERE id_produk = OLD.id_produk AND status = 'Disetujui') THEN
       SIGNAL ...
   END IF;
   ```

---

## 💡 Tips Verifikasi

1. Trigger creation: `SHOW TRIGGERS;`
2. Test GAGAL: `DELETE FROM PRODUK WHERE id_produk=1;` (error expected)
3. Test SUKSES: Hapus semua transaksi Disetujui untuk produk tertentu, baru delete produk (success expected)
4. Cek PRODUK: `SELECT * FROM PRODUK;` tetap ada jika ada transaksi Disetujui
