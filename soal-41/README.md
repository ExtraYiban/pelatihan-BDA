# 📝 Soal 41 - AFTER INSERT Trigger (Auto Update Stok & Log)

## 📖 Konteks Cerita Database

**Sistem gudang otomatis** perlu mencatat setiap perubahan stok produk. Ketika ada transaksi masuk barang yang **disetujui**, sistem harus secara otomatis:
1. Menambahkan jumlah ke kolom `stok` di tabel `PRODUK`
2. Menyimpan riwayat perubahan di tabel `LOG_PERUBAHAN`

Trigger ini berjalan **setelah** data transaksi dimasukkan (AFTER INSERT).

---

## 🗄️ Setup Database & Tabel

Jalankan script berikut terlebih dahulu:

```sql
CREATE DATABASE IF NOT EXISTS gudang_db;
USE gudang_db;

-- 1. Tabel Produk (Master Data)
CREATE TABLE PRODUK (
    id_produk INT PRIMARY KEY AUTO_INCREMENT,
    nama_produk VARCHAR(50) NOT NULL,
    stok INT NOT NULL DEFAULT 0,
    harga DECIMAL(10,2) NOT NULL,
    batas_min INT NOT NULL DEFAULT 5
);

-- 2. Tabel Transaksi (Aktivitas Gudang)
CREATE TABLE TRANSAKSI (
    id_transaksi INT PRIMARY KEY AUTO_INCREMENT,
    id_produk INT,
    jenis ENUM('MASUK', 'KELUAR') NOT NULL,
    jumlah INT NOT NULL,
    status ENUM('Pending', 'Disetujui', 'Ditolak') DEFAULT 'Pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (id_produk) REFERENCES PRODUK(id_produk)
);

-- 3. Tabel Log Perubahan (Audit Trail)
CREATE TABLE LOG_PERUBAHAN (
    id_log INT PRIMARY KEY AUTO_INCREMENT,
    id_transaksi INT,
    id_produk INT,
    aksi VARCHAR(30),
    stok_sebelum INT,
    perubahan INT,
    stok_sesudah INT,
    waktu TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. Tabel Peringatan Stok (Alert System)
CREATE TABLE PERINGATAN (
    id_peringatan INT PRIMARY KEY AUTO_INCREMENT,
    id_produk INT,
    pesan VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 5. Insert Data Awal
INSERT INTO PRODUK (id_produk, nama_produk, stok, harga, batas_min) VALUES
(1, 'Laptop Gaming', 20, 15000000.00, 5),
(2, 'Mouse Wireless', 50, 250000.00, 10),
(3, 'Keyboard Mekanik', 12, 750000.00, 8);

INSERT INTO TRANSAKSI (id_transaksi, id_produk, jenis, jumlah, status, created_at) VALUES
(1, 1, 'MASUK', 5, 'Disetujui', '2026-05-01 08:00:00'),
(2, 2, 'KELUAR', 3, 'Pending', '2026-05-01 09:00:00'),
(3, 3, 'KELUAR', 10, 'Disetujui', '2026-05-01 10:00:00');
```

---

## 📊 Tabel Data yang Relevan

### Tabel PRODUK (Sebelum Trigger)
| id_produk | nama_produk | stok | harga | batas_min |
|---|---|---|---|---|
| 1 | Laptop Gaming | 20 | 15000000.00 | 5 |
| 2 | Mouse Wireless | 50 | 250000.00 | 10 |
| 3 | Keyboard Mekanik | 12 | 750000.00 | 8 |

### Tabel TRANSAKSI
| id_transaksi | id_produk | jenis | jumlah | status |
|---|---|---|---|---|
| 1 | 1 | MASUK | 5 | Disetujui |
| 2 | 2 | KELUAR | 3 | Pending |
| 3 | 3 | KELUAR | 10 | Disetujui |

---

## ❓ Soal

**Buat trigger `TRG_TRANS_AI_DISUJUKAI` yang berjalan AFTER INSERT di tabel TRANSAKSI.**

**Kondisi Trigger:**
- Jika `NEW.status = 'Disetujui'` DAN `NEW.jenis = 'MASUK'`, maka:
  1. Tambahkan `NEW.jumlah` ke kolom `stok` di tabel `PRODUK` (WHERE id_produk = NEW.id_produk)
  2. INSERT ke `LOG_PERUBAHAN` dengan data:
     - `id_transaksi = NEW.id_transaksi`
     - `id_produk = NEW.id_produk`
     - `aksi = 'INSERT MASUK'`
     - `stok_sebelum = stok lama`
     - `perubahan = NEW.jumlah`
     - `stok_sesudah = stok baru`

**Test Trigger:**
```sql
INSERT INTO TRANSAKSI(id_produk, jenis, jumlah, status) 
VALUES(1, 'MASUK', 2, 'Disetujui');
```

---

## ✅ Contoh Output yang Diharapkan

### PRODUK (Setelah INSERT & Trigger Jalan)
| id_produk | nama_produk | stok |
|---|---|---|
| 1 | Laptop Gaming | **22** |
| 2 | Mouse Wireless | 50 |
| 3 | Keyboard Mekanik | 12 |

**Penjelasan:** Stok Laptop Gaming meningkat dari 20 → 22 (+ 2 dari transaksi baru)

### LOG_PERUBAHAN (Setelah Trigger Jalan)
| id_log | id_transaksi | id_produk | aksi | stok_sebelum | perubahan | stok_sesudah |
|---|---|---|---|---|---|---|
| 1 | 4 | 1 | INSERT MASUK | 20 | 2 | 22 |

---

## 📚 Penjelasan TRIGGER AFTER INSERT

**TRIGGER** adalah prosedur database yang berjalan otomatis saat terjadi event (INSERT, UPDATE, DELETE).

**Timing:**
- `BEFORE` = Trigger jalan sebelum perubahan data
- `AFTER` = Trigger jalan setelah perubahan data

**Struktur Dasar TRIGGER:**
```sql
DELIMITER //
CREATE TRIGGER nama_trigger
AFTER INSERT ON nama_tabel
FOR EACH ROW
BEGIN
    -- Aksi yang dijalankan
    -- Gunakan NEW.kolom untuk akses nilai baru
END //
DELIMITER ;
```

**Variabel Khusus:**
- `NEW` = Row baru (INSERT/UPDATE)
- `OLD` = Row lama (UPDATE/DELETE)
- `NEW` dan `OLD` tidak tersedia di BEFORE DELETE pada beberapa versi

---

## 📌 Petunjuk Pengerjaan

1. **Gunakan DELIMITER:** 
   ```sql
   DELIMITER //
   ```

2. **Tentukan Timing & Event:**
   - `AFTER INSERT` untuk soal ini

3. **Akses Nilai Trigger:**
   - `NEW.id_transaksi`
   - `NEW.id_produk`
   - `NEW.jenis`
   - `NEW.jumlah`
   - `NEW.status`

4. **IF Condition:**
   ```sql
   IF NEW.status = 'Disetujui' AND NEW.jenis = 'MASUK' THEN
       -- Aksi
   END IF;
   ```

5. **Update Stok PRODUK:**
   ```sql
   UPDATE PRODUK 
   SET stok = stok + NEW.jumlah 
   WHERE id_produk = NEW.id_produk;
   ```

6. **Insert ke LOG_PERUBAHAN:**
   - Query SELECT untuk ambil stok_sebelum sebelum UPDATE
   - Atau gunakan variable `SET @stok_lama`

7. **Akhiri dengan DELIMITER:**
   ```sql
   DELIMITER ;
   ```

---

## 🔗 Modul & Konsep Terkait

- **Modul 8:** Trigger & Event Handler
- **Konsep:** Event-driven programming, automatic audit trail
- **Use Case:** Audit logging, real-time inventory updates, referential integrity

---

## 💡 Tips Verifikasi

1. Jalankan trigger creation command
2. Verifikasi: `SHOW TRIGGERS;` atau `SELECT * FROM information_schema.TRIGGERS;`
3. Test dengan INSERT: `INSERT INTO TRANSAKSI(...) VALUES(...);`
4. Cek hasil: `SELECT * FROM PRODUK WHERE id_produk=1;`
5. Cek log: `SELECT * FROM LOG_PERUBAHAN;`
