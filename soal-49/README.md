# 📝 Soal 49 - Complex Trigger + SHOW/DROP

## 📖 Konteks Cerita Database

**Sistem audit trail harga produk:** Ketika harga produk diupdate, sistem harus mencatat perubahan ke `LOG_PERUBAHAN` dengan nilai perubahan harga (delta). Juga belajar cara melihat dan menghapus trigger.

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41.

---

## ❓ Soal (3 Bagian)

### Bagian 1: Buat Trigger Kompleks

**Buat trigger `TRG_PROD_AU_HARGA_LOG` pada PRODUK yang berjalan AFTER UPDATE.**

**Kondisi Trigger:**
- Jika `OLD.harga <> NEW.harga` (harga berubah), insert ke `LOG_PERUBAHAN`:
  - `id_produk = NEW.id_produk`
  - `aksi = 'UPDATE HARGA'`
  - `stok_sebelum = OLD.harga` (reuse kolom untuk menyimpan harga lama)
  - `perubahan = NEW.harga - OLD.harga` (delta harga)
  - `stok_sesudah = NEW.harga` (reuse kolom untuk menyimpan harga baru)

**Test:**
```sql
UPDATE PRODUK SET harga = 16000000 WHERE id_produk = 1;
```

### Bagian 2: Tampilkan Semua Trigger Aktif

Gunakan perintah untuk melihat trigger yang aktif di database:
```sql
SHOW TRIGGERS;
```

atau

```sql
SELECT TRIGGER_NAME, EVENT_MANIPULATION, EVENT_OBJECT_TABLE 
FROM information_schema.TRIGGERS 
WHERE TRIGGER_SCHEMA = 'gudang_db';
```

### Bagian 3: Hapus 1 Trigger

Hapus trigger `TRG_PROD_BU_NEGATIVE` setelah verifikasi:
```sql
DROP TRIGGER IF EXISTS TRG_PROD_BU_NEGATIVE;
```

---

## ✅ Contoh Output yang Diharapkan

### Bagian 1: LOG_PERUBAHAN (Setelah UPDATE Harga)
| id_log | id_produk | aksi | stok_sebelum | perubahan | stok_sesudah |
|---|---|---|---|---|---|
| ? | 1 | UPDATE HARGA | 15000000 | 1000000 | 16000000 |

**Penjelasan:**
- Harga lama: 15000000
- Harga baru: 16000000
- Delta: +1000000

### Bagian 2: SHOW TRIGGERS Output
```
Trigger                         | Event  | Table
TRG_TRANS_AI_DISUJUKAI          | INSERT | TRANSAKSI
TRG_TRANS_BI_CEK_STOK           | INSERT | TRANSAKSI
TRG_TRANS_AU_APPROVE            | UPDATE | TRANSAKSI
TRG_PROD_AU_HARGA_LOG           | UPDATE | PRODUK
TRG_TRANS_AD_ROLLBACK           | DELETE | TRANSAKSI
TRG_PROD_BD_CEK_TRANS           | DELETE | PRODUK
TRG_PROD_AU_ALERT               | UPDATE | PRODUK
TRG_TRANS_BI_AUTO_STATUS        | INSERT | TRANSAKSI
```

*(8 trigger aktif, TRG_PROD_BU_NEGATIVE tidak ada jika sudah dibuat di soal 44)*

### Bagian 3: Setelah DROP
```sql
SHOW TRIGGERS;
```
Output akan menampilkan 7 trigger (TRG_PROD_BU_NEGATIVE hilang).

---

## 📚 Penjelasan SHOW TRIGGERS & DROP TRIGGER

**SHOW TRIGGERS;**
- Menampilkan semua trigger di database current
- Format: Trigger, Event, Object, Statement

**information_schema.TRIGGERS**
- Tabel sistem yang menyimpan metadata trigger
- Query lebih fleksibel untuk filter

**DROP TRIGGER**
- Menghapus trigger dari database
- `DROP TRIGGER IF EXISTS nama_trigger;` (safe, tidak error jika tidak ada)

---

## 📌 Petunjuk Pengerjaan

### Bagian 1: Trigger dengan Delta Calculation

```sql
DELIMITER //
CREATE TRIGGER TRG_PROD_AU_HARGA_LOG
AFTER UPDATE ON PRODUK
FOR EACH ROW
BEGIN
    IF OLD.harga <> NEW.harga THEN
        INSERT INTO LOG_PERUBAHAN 
        (id_produk, aksi, stok_sebelum, perubahan, stok_sesudah)
        VALUES (
            NEW.id_produk, 
            'UPDATE HARGA',
            OLD.harga,
            NEW.harga - OLD.harga,
            NEW.harga
        );
    END IF;
END //
DELIMITER ;
```

### Bagian 2: Query SHOW

**Option 1 - Simple:**
```sql
SHOW TRIGGERS;
```

**Option 2 - Detailed:**
```sql
SELECT TRIGGER_NAME, EVENT_MANIPULATION, EVENT_OBJECT_TABLE, ACTION_STATEMENT
FROM information_schema.TRIGGERS
WHERE TRIGGER_SCHEMA = 'gudang_db';
```

### Bagian 3: DROP

```sql
DROP TRIGGER IF EXISTS TRG_PROD_BU_NEGATIVE;
```

Verify:
```sql
SHOW TRIGGERS;
```

---

## 💡 Tips Verifikasi

1. **Buat trigger:** `CREATE TRIGGER TRG_PROD_AU_HARGA_LOG ...`
2. **Lihat trigger:** `SHOW TRIGGERS;` (8 trigger total)
3. **Test trigger:** `UPDATE PRODUK SET harga = 16000000 WHERE id_produk = 1;`
4. **Cek log:** `SELECT * FROM LOG_PERUBAHAN WHERE aksi = 'UPDATE HARGA';`
5. **Hapus trigger:** `DROP TRIGGER IF EXISTS TRG_PROD_BU_NEGATIVE;`
6. **Verifikasi:** `SHOW TRIGGERS;` (7 trigger sekarang)

---

## 🔗 Konsep Terkait

- **Modul 8:** Trigger management, metadata queries
- **information_schema:** System catalog tables di MySQL
- **Arithmetic Operations:** Delta calculation (`NEW - OLD`)
