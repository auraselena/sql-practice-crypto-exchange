# SQL Practice — Crypto Exchange Analytics (BigQuery)

Catatan latihan SQL untuk analisis data exchange, ditulis dalam dialek **BigQuery**.
Berisi schema tiruan, 10 soal latihan beserta solusinya, dan ringkasan konsep inti.

> Konteks: latihan persiapan peran Data & Research Analyst. Skema dan soal dibuat
> menyerupai data sebuah crypto exchange (basis IDR), di mana fee dihitung sebagai
> persentase dari nilai transaksi.

---

## Schema

```
users                          transactions
-----                          ------------
user_id      INT               txn_id       INT
signup_date  DATE              user_id      INT  -> FK ke users.user_id
age          INT               txn_date     TIMESTAMP
gender       STRING            asset        STRING   ('BTC','ETH','USDT'...)
city         STRING            side         STRING   ('buy'/'sell')
kyc_status   STRING            amount_idr   NUMERIC  (nilai transaksi / "volume")
                               fee_idr      NUMERIC  (fee yang dikenakan)
```

Istilah: **volume** = total nilai yang ditransaksikan (`SUM(amount_idr)`).
**Fee revenue** = total fee yang terkumpul (`SUM(fee_idr)`).

---

## Soal & Solusi

### 1. Total jumlah transaksi dan total volume di seluruh tabel
Tidak ada kata "per ..." → tidak butuh `GROUP BY` (satu ringkasan untuk semua baris).

```sql
SELECT
  COUNT(txn_id)   AS jumlah_transaksi,
  SUM(amount_idr) AS total_volume
FROM transactions;
```

### 2. Total fee revenue per asset, urut dari terbesar
Pola inti analyst: **kolom + agregasi → GROUP BY → ORDER BY hasil**.

```sql
SELECT asset, SUM(fee_idr) AS revenue
FROM transactions
GROUP BY asset
ORDER BY revenue DESC;
```

### 3. Jumlah user unik yang pernah melakukan transaksi 'buy'
`COUNT(DISTINCT ...)` menghitung nilai unik (user yang sama dihitung sekali).

```sql
SELECT COUNT(DISTINCT user_id) AS unique_user
FROM transactions
WHERE side = 'buy';
```

Alternatif dengan CTE (hasil identik):

```sql
WITH unique_user AS (
  SELECT DISTINCT user_id
  FROM transactions
  WHERE side = 'buy'
)
SELECT COUNT(*) FROM unique_user;
```

### 4. Total volume per hari, urut berdasarkan tanggal
`txn_date` bertipe `TIMESTAMP`, dibungkus `DATE()` agar dikelompokkan per tanggal saja.

```sql
SELECT
  DATE(txn_date)  AS transaction_date,
  SUM(amount_idr) AS total_volume_per_day
FROM transactions
GROUP BY DATE(txn_date)
ORDER BY DATE(txn_date);
```

### 5. Segmentasi user per kelompok umur, hitung total fee per segmen
Gabungan **JOIN** (data terpisah di dua tabel) + **CASE WHEN** (membuat segmen).

```sql
SELECT
  CASE
    WHEN users.age BETWEEN 18 AND 25 THEN '18-25'
    WHEN users.age BETWEEN 26 AND 35 THEN '26-35'
    ELSE '36+'
  END AS age_group,
  SUM(transactions.fee_idr) AS total_fee
FROM users
INNER JOIN transactions
  ON transactions.user_id = users.user_id
GROUP BY age_group;
```

### 6. User dengan total volume di atas 10.000.000 IDR
Menyaring **hasil agregasi** → pakai `HAVING`, bukan `WHERE`.

```sql
SELECT user_id, SUM(amount_idr) AS total_volume
FROM transactions
GROUP BY user_id
HAVING SUM(amount_idr) > 10000000;
```

### 7. Total fee per city, hanya untuk user 'verified'
Menyaring **baris mentah** (`kyc_status`) → `WHERE`, ditaruh sebelum `GROUP BY`.

```sql
SELECT
  users.city,
  SUM(transactions.fee_idr) AS total_fee
FROM users
INNER JOIN transactions
  ON transactions.user_id = users.user_id
WHERE users.kyc_status = 'verified'
GROUP BY users.city;
```

### 8. Top 5 user berdasarkan total volume (pakai ranking)
Window function. Ranking dihitung di subquery, baru disaring di luar
(window function dihitung setelah `WHERE`, jadi tidak bisa difilter di level yang sama).

```sql
SELECT user_id, total_volume, rnk
FROM (
  SELECT
    user_id,
    SUM(amount_idr) AS total_volume,
    ROW_NUMBER() OVER (ORDER BY SUM(amount_idr) DESC) AS rnk
  FROM transactions
  GROUP BY user_id
)
WHERE rnk <= 5;
```

Versi ringkas khas BigQuery dengan `QUALIFY`:

```sql
SELECT user_id, SUM(amount_idr) AS total_volume
FROM transactions
GROUP BY user_id
QUALIFY ROW_NUMBER() OVER (ORDER BY SUM(amount_idr) DESC) <= 5;
```

### 9. Running total (kumulatif) fee revenue harian
`SUM(...) OVER (ORDER BY ...)` menghitung total berjalan baris demi baris.

```sql
SELECT
  DATE(txn_date) AS hari,
  SUM(fee_idr)   AS fee_harian,
  SUM(SUM(fee_idr)) OVER (ORDER BY DATE(txn_date)) AS fee_kumulatif
FROM transactions
GROUP BY DATE(txn_date)
ORDER BY hari;
```

### 10. Fee revenue mingguan vs minggu sebelumnya + growth %
`LAG()` mengambil nilai baris sebelumnya untuk perbandingan antar-periode.

```sql
WITH mingguan AS (
  SELECT
    DATE_TRUNC(DATE(txn_date), WEEK) AS minggu,
    SUM(fee_idr) AS fee
  FROM transactions
  GROUP BY minggu
)
SELECT
  minggu,
  fee,
  LAG(fee) OVER (ORDER BY minggu) AS fee_minggu_lalu,
  ROUND((fee - LAG(fee) OVER (ORDER BY minggu))
        / LAG(fee) OVER (ORDER BY minggu) * 100, 2) AS growth_persen
FROM mingguan
ORDER BY minggu;
```

---

## Konsep Inti (Ringkasan)

**Urutan eksekusi SQL** (bukan urutan menulis — baku, tidak bisa ditukar):
`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

**Agregasi** = meringkas banyak baris jadi satu angka: `SUM`, `COUNT`, `AVG`, `MIN`, `MAX`.

**GROUP BY** = memecah ringkasan per kelompok. Tidak ada kata "per ..." di soal →
kemungkinan besar tidak butuh GROUP BY. Aturan: setiap kolom non-agregasi di SELECT
wajib ada di GROUP BY.

**WHERE vs HAVING**
- `WHERE` menyaring **baris mentah**, sebelum agregasi. Tidak bisa "melihat" `SUM`/`COUNT`.
- `HAVING` menyaring **hasil agregasi**, setelah `GROUP BY`. Dipakai untuk syarat
  yang mengandung agregat.

**JOIN**
- `INNER JOIN` → hanya baris yang cocok di kedua tabel.
- `LEFT JOIN` → semua baris tabel kiri + yang cocok dari kanan (sisanya `NULL`).

**CASE WHEN** = membuat kategori sendiri. `WHEN <kondisi> THEN <hasil>`,
ditutup `ELSE <hasil>` (ELSE tanpa THEN), lalu `END`. Dievaluasi atas-ke-bawah,
berhenti di kecocokan pertama.

**Window function** = seperti GROUP BY tapi baris tidak ditumpuk; tiap baris dapat
hasil hitungan dalam grupnya. Bentuk: `FUNGSI() OVER (PARTITION BY ... ORDER BY ...)`.
- `ROW_NUMBER` / `RANK` / `DENSE_RANK` → ranking
- `SUM() OVER (ORDER BY ...)` → running total
- `LAG()` / `LEAD()` → nilai baris sebelum / sesudah (perbandingan antar-periode)

**Alias** (`AS nama`) → biasakan untuk setiap agregasi/ekspresi: bikin output rapi,
bisa dirujuk ulang (ORDER BY/HAVING/CTE), dan langsung siap dipakai di dashboard.

**CTE (`WITH`)** = tabel sementara untuk memecah query rumit. Selalu ditutup dengan
`SELECT ... FROM <nama_cte>` — definisi saja tidak menghasilkan output.

---

## Fungsi Tanggal: MySQL → BigQuery

| Tujuan              | MySQL                     | BigQuery                          |
|---------------------|---------------------------|-----------------------------------|
| Nomor minggu        | `WEEK(d)`                 | `EXTRACT(WEEK FROM d)`           |
| Selisih hari        | `DATEDIFF(a,b)`           | `DATE_DIFF(a, b, DAY)`          |
| Awal minggu/bulan   | `DATE_FORMAT(...)`        | `DATE_TRUNC(d, WEEK)` / `MONTH` |
| Format tanggal      | `DATE_FORMAT(d,'%Y-%m')`  | `FORMAT_DATE('%Y-%m', d)`       |
| Cast aman           | `CAST(x AS ...)`          | `SAFE_CAST(x AS ...)`           |
| Filter hasil window | subquery                  | `QUALIFY`                        |

Catatan BigQuery: `GROUP BY`, `ORDER BY`, dan `HAVING` boleh merujuk alias dari SELECT.
Di dialek lain yang lebih ketat, ulang ekspresinya (mis. `GROUP BY DATE(txn_date)`)
agar aman di mana pun.

---

## Checklist Sebelum Submit
- Semua kolom non-agregasi sudah masuk `GROUP BY`?
- Saring sebelum agregasi → `WHERE`; setelah → `HAVING`.
- Butuh semua baris kiri? `LEFT JOIN`. Cukup yang cocok? `INNER JOIN`.
- Per minggu/bulan? `DATE_TRUNC`, bukan group by tanggal mentah.
- Ranking / kumulatif / banding periode? → sinyal window function.
- Setiap agregasi/ekspresi sudah diberi alias?
- Posisi klausa benar: `FROM → WHERE → GROUP BY → HAVING → ORDER BY`.
