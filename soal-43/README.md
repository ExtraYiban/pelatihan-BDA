# 📝 Soal 43 - AFTER UPDATE Trigger (Status Change & Stok Reduction)

## 📖 Konteks Cerita Database

**Workflow persetujuan transaksi gudang:** Ketika status transaksi KELUAR berubah dari `'Pending'` menjadi `'Disetujui'`, sistem harus secara otomatis:
1. Mengurangi stok produk di tabel `PRODUK`
2. Mencatat perubahan di tabel `LOG_PERUBAHAN`

Trigger ini berjalan **setelah** data transaksi diupdate (AFTER UPDATE).

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41.

---

## 📊 Tabel Data yang Relevan

### Tabel TRANSAKSI (Sebelum UPDATE)
| id_transaksi | id_produk | jenis | jumlah | status |
|---|---|---|---|---|
| 2 | 2 | KELUAR | 3 | **Pending** |

### Tabel PRODUK (Sebelum Trigger)
| id_produk | nama_produk | stok |
|---|---|---|
| 2 | Mouse Wireless | 50 |

---

## ❓ Soal

**Buat trigger `TRG_TRANS_AU_APPROVE` pada TRANSAKSI yang berjalan AFTER UPDATE.**

**Kondisi Trigger:**
- Jika `OLD.status = 'Pending'` DAN `NEW.status = 'Disetujui'` DAN `NEW.jenis = 'KELUAR'`, maka:
  1. Kurangi `stok` di tabel `PRODUK` sebanyak `NEW.jumlah` (WHERE id_produk = NEW.id_produk)
  2. INSERT ke `LOG_PERUBAHAN` dengan data:
     - `id_transaksi = NEW.id_transaksi`
     - `id_produk = NEW.id_produk`
     - `aksi = 'UPDATE KELUAR'`
     - `stok_sebelum = stok sebelum pengurangan`
     - `perubahan = -NEW.jumlah` (negatif karena keluar)
     - `stok_sesudah = stok setelah pengurangan`

**Test Trigger:**
```sql
UPDATE TRANSAKSI SET status='Disetujui' WHERE id_transaksi=2;
```

---

## ✅ Contoh Output yang Diharapkan

### TRANSAKSI (Setelah UPDATE)
| id_transaksi | id_produk | jenis | jumlah | status |
|---|---|---|---|---|
| 2 | 2 | KELUAR | 3 | **Disetujui** |

### PRODUK (Setelah Trigger Jalan)
| id_produk | nama_produk | stok |
|---|---|---|
| 2 | Mouse Wireless | **47** |

**Penjelasan:** Stok Mouse berkurang dari 50 → 47 (- 3 dari transaksi yang disetujui)

### LOG_PERUBAHAN (Audit Trail)
| id_log | id_transaksi | id_produk | aksi | stok_sebelum | perubahan | stok_sesudah |
|---|---|---|---|---|---|---|
| ? | 2 | 2 | UPDATE KELUAR | 50 | -3 | 47 |

---

## 📚 Penjelasan AFTER UPDATE TRIGGER

**AFTER UPDATE** = Trigger jalan setelah data transaksi diupdate.

**Akses OLD & NEW:**
- `OLD.status` = Status lama (sebelum update)
- `NEW.status` = Status baru (setelah update)
- `OLD.jenis` = Jenis lama
- `NEW.jenis` = Jenis baru

**Struktur untuk AFTER UPDATE:**
```sql
DELIMITER //
CREATE TRIGGER nama_trigger
AFTER UPDATE ON TRANSAKSI
FOR EACH ROW
BEGIN
    IF OLD.status = 'Pending' AND NEW.status = 'Disetujui' THEN
        -- Aksi untuk approval
    END IF;
END //
DELIMITER ;
```

---

## 📌 Petunjuk Pengerjaan

1. **Deklarasi Variable untuk Stok Lama:**
   ```sql
   DECLARE v_stok_lama INT;
   SELECT stok INTO v_stok_lama 
   FROM PRODUK WHERE id_produk = NEW.id_produk;
   ```

2. **Conditional untuk Status Change:**
   ```sql
   IF OLD.status = 'Pending' AND NEW.status = 'Disetujui' AND NEW.jenis = 'KELUAR' THEN
       -- Update stok
       -- Insert log
   END IF;
   ```

3. **Update PRODUK:**
   ```sql
   UPDATE PRODUK 
   SET stok = stok - NEW.jumlah 
   WHERE id_produk = NEW.id_produk;
   ```

4. **Insert LOG_PERUBAHAN:**
   ```sql
   INSERT INTO LOG_PERUBAHAN 
   (id_transaksi, id_produk, aksi, stok_sebelum, perubahan, stok_sesudah)
   VALUES (NEW.id_transaksi, NEW.id_produk, 'UPDATE KELUAR', v_stok_lama, -NEW.jumlah, v_stok_lama - NEW.jumlah);
   ```

---

## 🔗 Modul & Konsep Terkait

- **Modul 8:** Trigger & Workflow Automation
- **Konsep:** State machine, approval workflow, cascading updates
- **Use Case:** Inventory management, approval chains

---

## 💡 Tips Verifikasi

1. Trigger creation: `SHOW TRIGGERS;`
2. Test: `UPDATE TRANSAKSI SET status='Disetujui' WHERE id_transaksi=2;`
3. Cek PRODUK: `SELECT stok FROM PRODUK WHERE id_produk=2;` (harus 47)
4. Cek LOG: `SELECT * FROM LOG_PERUBAHAN WHERE aksi='UPDATE KELUAR';`
