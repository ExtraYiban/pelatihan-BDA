# 📝 Soal 47 - AFTER UPDATE Trigger (IF/ELSE & Multi-Table Alert)

## 📖 Konteks Cerita Database

**Sistem peringatan stok otomatis:** Ketika stok produk diupdate, jika stok turun di bawah batas minimum (`stok < batas_min`), sistem harus otomatis membuat alert/peringatan di tabel `PERINGATAN`.

Trigger ini menggabungkan logic IF/ELSE dan multi-table insert (AFTER UPDATE pada PRODUK).

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41.

---

## 📊 Tabel Data yang Relevan

### Tabel PRODUK (Sebelum UPDATE)
| id_produk | nama_produk | stok | batas_min |
|---|---|---|---|
| 3 | Keyboard Mekanik | 12 | 8 |

*(stok 12 >= batas_min 8, masih aman)*

---

## ❓ Soal

**Buat trigger `TRG_PROD_AU_ALERT` pada PRODUK yang berjalan AFTER UPDATE.**

**Kondisi Trigger:**
- Jika setelah update, `NEW.stok < NEW.batas_min`, maka:
  1. INSERT ke tabel `PERINGATAN` dengan:
     - `id_produk = NEW.id_produk`
     - `pesan = 'PERINGATAN: Stok [nama_produk] di bawah batas aman!'` (concatenate nama_produk)

**Test Trigger:**
```sql
UPDATE PRODUK SET stok = 4 WHERE id_produk=3;
```

Karena stok 4 < batas_min 8, harus ada alert yang dibuat!

---

## ✅ Contoh Output yang Diharapkan

### PRODUK (Setelah UPDATE)
| id_produk | nama_produk | stok |
|---|---|---|
| 3 | Keyboard Mekanik | **4** |

### PERINGATAN (Setelah Trigger Jalan)
| id_peringatan | id_produk | pesan |
|---|---|---|
| 1 | 3 | **PERINGATAN: Stok Keyboard Mekanik di bawah batas aman!** |

---

## 📚 Penjelasan AFTER UPDATE & String Concatenation

**AFTER UPDATE** = Trigger jalan setelah update selesai.

**String Concatenation dalam MySQL:**
```sql
SET @msg = CONCAT('PERINGATAN: Stok ', NEW.nama_produk, ' di bawah batas aman!');
```

**CASE vs IF:**
- `IF ... THEN ... END IF;` untuk logic simple (procedural)
- `CASE WHEN ... THEN ... END;` untuk assignment atau query SELECT

**Struktur:**
```sql
DELIMITER //
CREATE TRIGGER TRG_PROD_AU_ALERT
AFTER UPDATE ON PRODUK
FOR EACH ROW
BEGIN
    IF NEW.stok < NEW.batas_min THEN
        INSERT INTO PERINGATAN (id_produk, pesan)
        VALUES (NEW.id_produk, CONCAT('PERINGATAN: Stok ', NEW.nama_produk, ' di bawah batas aman!'));
    END IF;
END //
DELIMITER ;
```

---

## 📌 Petunjuk Pengerjaan

1. **Kondisi IF:**
   ```sql
   IF NEW.stok < NEW.batas_min THEN
       -- Insert alert
   END IF;
   ```

2. **Concatenate String:**
   ```sql
   CONCAT('PERINGATAN: Stok ', NEW.nama_produk, ' di bawah batas aman!')
   ```

3. **Insert dengan Concatenation:**
   ```sql
   INSERT INTO PERINGATAN (id_produk, pesan)
   VALUES (NEW.id_produk, CONCAT('PERINGATAN: Stok ', NEW.nama_produk, ' di bawah batas aman!'));
   ```

4. **Optional: Variable untuk Pesan:**
   ```sql
   DECLARE v_pesan VARCHAR(255);
   SET v_pesan = CONCAT('PERINGATAN: Stok ', NEW.nama_produk, ' di bawah batas aman!');
   INSERT INTO PERINGATAN (id_produk, pesan) VALUES (NEW.id_produk, v_pesan);
   ```

---

## 💡 Tips Verifikasi

1. Trigger creation: `SHOW TRIGGERS;`
2. Test: `UPDATE PRODUK SET stok = 4 WHERE id_produk=3;`
3. Cek PERINGATAN: `SELECT * FROM PERINGATAN;` (harus ada 1 baris)
4. Cek pesan: `SELECT pesan FROM PERINGATAN WHERE id_produk=3;`
   - Output: `PERINGATAN: Stok Keyboard Mekanik di bawah batas aman!`
5. Test dengan UPDATE naik stok: `UPDATE PRODUK SET stok = 10 WHERE id_produk=3;`
   - Alert tidak akan dibuat karena stok >= batas_min
