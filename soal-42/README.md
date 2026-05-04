# 📝 Soal 42 - BEFORE INSERT Trigger (Validasi Stok & SIGNAL)

## 📖 Konteks Cerita Database

**Sistem kontrol kualitas transaksi gudang** harus memastikan bahwa transaksi keluar barang **tidak akan pernah** menghabiskan stok lebih dari yang tersedia. Jika ada percobaan insert transaksi KELUAR dengan jumlah > stok, sistem harus menolak dengan pesan error yang jelas.

Trigger ini berjalan **sebelum** data transaksi dimasukkan (BEFORE INSERT) untuk validasi preemptif.

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` yang telah dibuat sebelumnya di Soal 41.

---

## 📊 Tabel Data yang Relevan

### Tabel PRODUK (Current)
| id_produk | nama_produk | stok |
|---|---|---|
| 1 | Laptop Gaming | 22 |
| 2 | Mouse Wireless | 50 |
| 3 | Keyboard Mekanik | 12 |

---

## ❓ Soal

**Buat trigger `TRG_TRANS_BI_CEK_STOK` yang berjalan BEFORE INSERT di tabel TRANSAKSI.**

**Kondisi Trigger:**
- Jika `NEW.jenis = 'KELUAR'`, cek apakah stok produk di `PRODUK` mencukupi
- Validasi: `stok >= NEW.jumlah`
- Jika validasi GAGAL, tolak dengan error:
  ```
  SIGNAL SQLSTATE '45000' 
  SET MESSAGE_TEXT = 'Gagal: Stok tidak mencukupi!';
  ```

**Test Trigger (Kasus GAGAL):**
```sql
INSERT INTO TRANSAKSI(id_produk, jenis, jumlah, status) 
VALUES(3, 'KELUAR', 20, 'Disetujui');
```

Karena stok Keyboard Mekanik = 12, dan transaksi mau ambil 20, seharusnya **Error**!

---

## ✅ Contoh Output yang Diharapkan

### Error Output (Jika Trigger Aktif & Validasi Gagal)
```
Error Code: 1644
Message: Gagal: Stok tidak mencukupi!
```

### Test Trigger (Kasus SUKSES)
```sql
INSERT INTO TRANSAKSI(id_produk, jenis, jumlah, status) 
VALUES(2, 'KELUAR', 10, 'Disetujui');
```

| TRANSAKSI Setelah INSERT (Sukses) |
|---|
| id_transaksi = 4 |
| id_produk = 2 |
| jenis = KELUAR |
| jumlah = 10 |
| status = Disetujui |

*(Transaksi berhasil masuk karena stok Mouse = 50, >= 10)*

---

## 📚 Penjelasan BEFORE INSERT TRIGGER & SIGNAL

**BEFORE INSERT** = Trigger jalan sebelum baris ditambahkan ke tabel.  
**SIGNAL** = Perintah untuk mengeluarkan error custom dan membatalkan transaksi.

**Struktur SIGNAL:**
```sql
SIGNAL SQLSTATE 'xxxxx' 
SET MESSAGE_TEXT = 'Pesan Error';
```

**SQLSTATE Code:**
- `'00000'` = Success (jarang digunakan)
- `'45000'` = Unhandled user-defined exception (standard untuk custom error)
- `'HY000'` = General error

**Efek SIGNAL:**
- Membatalkan INSERT/UPDATE/DELETE yang memicu trigger
- Rollback otomatis jika dalam transaction
- Query yang memicu trigger akan return error

---

## 📌 Petunjuk Pengerjaan

1. **Gunakan DELIMITER:**
   ```sql
   DELIMITER //
   ```

2. **Tentukan Timing & Event:**
   - `BEFORE INSERT`

3. **Gunakan SELECT untuk Ambil Stok:**
   ```sql
   SELECT stok INTO @stok_produk 
   FROM PRODUK 
   WHERE id_produk = NEW.id_produk;
   ```

4. **Atau Gunakan IF dengan Subquery:**
   ```sql
   IF NEW.jenis = 'KELUAR' THEN
       IF (SELECT stok FROM PRODUK WHERE id_produk = NEW.id_produk) < NEW.jumlah THEN
           SIGNAL SQLSTATE '45000' 
           SET MESSAGE_TEXT = 'Gagal: Stok tidak mencukupi!';
       END IF;
   END IF;
   ```

5. **Variable untuk Menyimpan Nilai:**
   ```sql
   DECLARE v_stok INT;
   SELECT stok INTO v_stok FROM PRODUK WHERE id_produk = NEW.id_produk;
   
   IF NEW.jenis = 'KELUAR' AND v_stok < NEW.jumlah THEN
       SIGNAL SQLSTATE '45000' 
       SET MESSAGE_TEXT = 'Gagal: Stok tidak mencukupi!';
   END IF;
   ```

6. **Akhiri dengan DELIMITER:**
   ```sql
   DELIMITER ;
   ```

---

## 🔗 Modul & Konsep Terkait

- **Modul 8:** Trigger & Exception Handling
- **Konsep:** Data validation, constraint enforcement, error handling
- **Use Case:** Business rule validation, preventing invalid state

---

## 💡 Tips Verifikasi

1. Jalankan trigger creation command
2. Verifikasi: `SHOW TRIGGERS WHERE Trigger = 'TRG_TRANS_BI_CEK_STOK';`
3. Test GAGAL: INSERT dengan jumlah > stok (error diharapkan)
4. Test SUKSES: INSERT dengan jumlah <= stok (sukses diharapkan)
5. Cek data: `SELECT * FROM TRANSAKSI;`

---

## ⚠️ Penting!

- **SIGNAL** hanya berfungsi dalam trigger/stored procedure
- Gunakan **SQLSTATE '45000'** untuk custom error
- Error message maksimal 128 karakter (di beberapa versi MySQL)
- Jika trigger gagal, status INSERT = ROLLBACK, tabel tidak berubah
