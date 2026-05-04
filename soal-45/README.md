# 📝 Soal 45 - AFTER DELETE Trigger (Rollback Stok)

## 📖 Konteks Cerita Database

**Sistem pembatalan transaksi**: Ketika transaksi KELUAR yang sudah **disetujui** dihapus, stok produk harus dikembalikan (di-rollback) karena transaksi tersebut dianggap dibatalkan.

Trigger ini berjalan **setelah** transaksi dihapus (AFTER DELETE).

---

## 🗄️ Setup Database & Tabel

Gunakan database `gudang_db` dari Soal 41.

---

## 📊 Tabel Data yang Relevan

### Tabel TRANSAKSI (Sebelum DELETE)
| id_transaksi | id_produk | jenis | jumlah | status |
|---|---|---|---|---|
| 3 | 3 | KELUAR | 10 | **Disetujui** |

### Tabel PRODUK (Sebelum Trigger)
| id_produk | nama_produk | stok |
|---|---|---|
| 3 | Keyboard Mekanik | 12 |

---

## ❓ Soal

**Buat trigger `TRG_TRANS_AD_ROLLBACK` pada TRANSAKSI yang berjalan AFTER DELETE.**

**Kondisi Trigger:**
- Jika `OLD.status = 'Disetujui'` DAN `OLD.jenis = 'KELUAR'`, maka:
  1. Kembalikan `jumlah` ke `stok` di tabel `PRODUK` (WHERE id_produk = OLD.id_produk)
  2. Insert ke `LOG_PERUBAHAN` dengan `aksi = 'DELETE ROLLBACK'`, `perubahan = +OLD.jumlah`

**Test Trigger:**
```sql
DELETE FROM TRANSAKSI WHERE id_transaksi=3;
```

---

## ✅ Contoh Output yang Diharapkan

### PRODUK (Setelah Trigger Jalan)
| id_produk | nama_produk | stok |
|---|---|---|
| 3 | Keyboard Mekanik | **22** |

**Penjelasan:** Stok Keyboard meningkat dari 12 → 22 (+ 10 dari transaksi yang dibatalkan)

### TRANSAKSI (Setelah DELETE)
Baris dengan `id_transaksi=3` sudah dihapus.

### LOG_PERUBAHAN (Audit Trail)
| aksi | id_produk | perubahan | stok_sesudah |
|---|---|---|---|
| DELETE ROLLBACK | 3 | 10 | 22 |

---

## 📚 Penjelasan AFTER DELETE TRIGGER

**AFTER DELETE** = Trigger jalan setelah row dihapus.

**OLD vs NEW:**
- `OLD` = Data row yang dihapus (tersedia)
- `NEW` = Tidak ada (DELETE hanya punya OLD)

**Use Case:**
- Audit trail untuk deletion
- Cascading updates
- Rollback/compensation logic

---

## 📌 Petunjuk Pengerjaan

1. **Akses OLD Data:**
   ```sql
   IF OLD.status = 'Disetujui' AND OLD.jenis = 'KELUAR' THEN
       -- Gunakan OLD.id_transaksi, OLD.id_produk, OLD.jumlah, dll
   END IF;
   ```

2. **Update Stok (Tambah Kembali):**
   ```sql
   UPDATE PRODUK 
   SET stok = stok + OLD.jumlah 
   WHERE id_produk = OLD.id_produk;
   ```

3. **Insert Log:**
   ```sql
   INSERT INTO LOG_PERUBAHAN 
   (id_transaksi, id_produk, aksi, perubahan)
   VALUES (OLD.id_transaksi, OLD.id_produk, 'DELETE ROLLBACK', OLD.jumlah);
   ```

---

## 💡 Tips Verifikasi

1. Trigger creation: `SHOW TRIGGERS;`
2. Test: `DELETE FROM TRANSAKSI WHERE id_transaksi=3;`
3. Cek PRODUK: `SELECT stok FROM PRODUK WHERE id_produk=3;` (harus 22)
4. Cek TRANSAKSI: `SELECT * FROM TRANSAKSI WHERE id_transaksi=3;` (no result)
5. Cek LOG: `SELECT * FROM LOG_PERUBAHAN WHERE aksi='DELETE ROLLBACK';`
