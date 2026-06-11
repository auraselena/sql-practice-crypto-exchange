# SQL Refresher — BigQuery (untuk Tes Indodax)

Dibangun ulang dari nol, pakai schema crypto exchange. Baca dari atas ke bawah sekali (~15 menit), nanti polanya balik sendiri.

```
users                          transactions
-----                          ------------
user_id      INT               txn_id       INT
signup_date  DATE              user_id      INT  -> nyambung ke users.user_id
age          INT               txn_date     TIMESTAMP
gender       STRING            asset        STRING   ('BTC','ETH','USDT'...)
city         STRING            side         STRING   ('buy'/'sell')
kyc_status   STRING            amount_idr   NUMERIC
                               fee_idr      NUMERIC
```

---

## 0. Model mental

Setiap query intinya cuma: **ambil baris dari tabel → saring → kelompokkan → hitung → urutkan.**
Kalau bingung, baca query dari `FROM` dulu, baru `SELECT` terakhir.

Urutan SQL dieksekusi (bukan urutan nulisnya):
`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

---

## 1. Kerangka dasar: SELECT / FROM / WHERE / ORDER BY / LIMIT

```sql
SELECT txn_id, asset, amount_idr      -- kolom yang mau ditampilkan ( * = semua )
FROM transactions                     -- dari tabel mana
WHERE side = 'buy'                    -- saring baris
ORDER BY amount_idr DESC              -- urutkan (DESC = besar->kecil)
LIMIT 10;                             -- ambil 10 teratas
```

`WHERE` operator yang sering: `=`, `!=`, `>`, `<`, `>=`, `<=`, `AND`, `OR`,
`IN ('BTC','ETH')`, `BETWEEN 100 AND 500`, `LIKE '%BTC%'`, `IS NULL`.

---

## 2. Agregasi: hitung sesuatu per kelompok

Fungsi: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

```sql
-- Total fee per asset, urut dari terbesar
SELECT
  asset,
  COUNT(*)        AS jumlah_txn,
  SUM(fee_idr)    AS total_fee
FROM transactions
GROUP BY asset            -- satu baris hasil per asset
ORDER BY total_fee DESC;
```

Aturan emas: **setiap kolom di SELECT yang bukan agregasi WAJIB ada di GROUP BY.**

`HAVING` = `WHERE` tapi buat menyaring SETELAH agregasi:

```sql
SELECT user_id, SUM(amount_idr) AS total_volume
FROM transactions
GROUP BY user_id
HAVING SUM(amount_idr) > 10000000;   -- cuma user dengan volume > 10jt
```

(`WHERE` saring baris mentah; `HAVING` saring hasil hitungan.)

---

## 3. JOIN: gabung dua tabel

Dipakai saat info-nya kepisah (mis. `city` ada di `users`, `fee` ada di `transactions`).

```sql
SELECT
  u.city,
  SUM(t.fee_idr) AS total_fee
FROM transactions AS t
INNER JOIN users AS u
  ON t.user_id = u.user_id          -- kunci penghubung
WHERE u.kyc_status = 'verified'
GROUP BY u.city;
```

Beda dua JOIN yang paling sering keluar:

- **INNER JOIN** → cuma baris yang COCOK di kedua tabel. (User tanpa transaksi hilang.)
- **LEFT JOIN** → SEMUA baris tabel kiri, plus yang cocok dari kanan. Yang nggak cocok → kolom kanan jadi `NULL`.

Contoh kapan LEFT penting: "tampilkan SEMUA user termasuk yang belum pernah transaksi":

```sql
SELECT u.user_id, COUNT(t.txn_id) AS jumlah_txn
FROM users AS u
LEFT JOIN transactions AS t ON u.user_id = t.user_id
GROUP BY u.user_id;        -- user tanpa txn tetap muncul dengan COUNT = 0
```

---

## 4. CASE WHEN: bikin kategori sendiri

```sql
SELECT
  CASE
    WHEN age BETWEEN 18 AND 25 THEN '18-25'
    WHEN age BETWEEN 26 AND 35 THEN '26-35'
    ELSE '36+'
  END AS age_group,
  SUM(t.fee_idr) AS total_fee
FROM transactions AS t
JOIN users AS u ON t.user_id = u.user_id
GROUP BY age_group;
```

---

## 5. Fungsi tanggal — DIALEK BIGQUERY (beda dari MySQL!)

```sql
EXTRACT(WEEK  FROM txn_date)        -- nomor minggu (1-53)
EXTRACT(MONTH FROM txn_date)        -- nomor bulan
DATE_TRUNC(DATE(txn_date), WEEK)    -- "bulatkan" ke awal minggu  <- ini si "TRUNC"
DATE_TRUNC(DATE(txn_date), MONTH)   -- "bulatkan" ke awal bulan
FORMAT_DATE('%Y-%m', txn_date)      -- jadikan teks '2018-10'
DATE_DIFF(date_a, date_b, DAY)      -- selisih hari
```

`DATE_TRUNC` itu kuncinya buat grouping per minggu/bulan:

```sql
-- Total volume per minggu
SELECT
  DATE_TRUNC(DATE(txn_date), WEEK) AS minggu,
  SUM(amount_idr) AS volume
FROM transactions
GROUP BY minggu
ORDER BY minggu;
```

Catatan: nama tabel asli di BigQuery pakai backtick → `` `project.dataset.transactions` ``.

---

## 6. CTE (WITH): pecah query rumit jadi langkah

Bikin "tabel sementara" yang bisa dipakai di bawahnya. Bikin query panjang jauh lebih kebaca.

```sql
WITH volume_per_user AS (
  SELECT user_id, SUM(amount_idr) AS total_volume
  FROM transactions
  GROUP BY user_id
)
SELECT *
FROM volume_per_user
WHERE total_volume > 10000000;
```

---

## 7. Window function + PARTITION BY (gap utama — fokus di sini)

Mirip `GROUP BY`, TAPI baris aslinya TIDAK hilang. Tiap baris dapat hasil hitungan "di dalam grupnya".

Bentuk umum:
```sql
FUNGSI() OVER (PARTITION BY <kolom_grup> ORDER BY <kolom_urut>)
```
- `PARTITION BY` = "hitung ulang per grup ini" (mirip GROUP BY).
- `ORDER BY` di dalam OVER = urutan buat ranking / kumulatif.

**a) Ranking — ambil top-N per grup**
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
WHERE rnk <= 5;            -- 5 user volume tertinggi
```
`ROW_NUMBER` = 1,2,3,4... unik. `RANK` = boleh kembar (1,1,3). `DENSE_RANK` = kembar tanpa lompat (1,1,2).

**b) Running total (kumulatif)**
```sql
SELECT
  DATE(txn_date) AS hari,
  SUM(fee_idr) AS fee_harian,
  SUM(SUM(fee_idr)) OVER (ORDER BY DATE(txn_date)) AS fee_kumulatif
FROM transactions
GROUP BY hari
ORDER BY hari;
```

**c) Bandingkan dengan periode sebelumnya — LAG**
```sql
WITH mingguan AS (
  SELECT DATE_TRUNC(DATE(txn_date), WEEK) AS minggu,
         SUM(fee_idr) AS fee
  FROM transactions
  GROUP BY minggu
)
SELECT
  minggu,
  fee,
  LAG(fee) OVER (ORDER BY minggu) AS fee_minggu_lalu,
  ROUND( (fee - LAG(fee) OVER (ORDER BY minggu))
         / LAG(fee) OVER (ORDER BY minggu) * 100, 2) AS growth_persen
FROM mingguan;
```
`LAG` = nilai baris sebelumnya. `LEAD` = nilai baris berikutnya.

**Contoh PARTITION BY beneran** — ranking transaksi tiap user:
```sql
SELECT
  user_id, txn_id, amount_idr,
  ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount_idr DESC) AS rank_di_user
FROM transactions;
-- rank_di_user = 1 artinya transaksi terbesar user itu
```

---

## 8. MySQL → BigQuery: beda yang sering bikin error

| Tujuan              | MySQL                      | BigQuery                          |
|---------------------|----------------------------|-----------------------------------|
| Nomor minggu        | `WEEK(d)`                  | `EXTRACT(WEEK FROM d)`            |
| Selisih hari        | `DATEDIFF(a,b)`            | `DATE_DIFF(a, b, DAY)`           |
| Awal minggu/bulan   | `DATE_FORMAT(...)`         | `DATE_TRUNC(d, WEEK)` / `MONTH`  |
| Format tanggal      | `DATE_FORMAT(d,'%Y-%m')`   | `FORMAT_DATE('%Y-%m', d)`        |
| Cast aman           | `CAST(x AS ...)`           | `SAFE_CAST(x AS ...)` (anti error)|
| Kutip nama tabel    | `` `table` ``              | `` `project.dataset.table` ``     |
| Filter hasil window | subquery / —               | bisa pakai `QUALIFY` langsung     |

---

## Checklist 1 menit sebelum kirim jawaban tes
- Semua kolom non-agregasi sudah masuk `GROUP BY`?
- Saring sebelum agregasi → `WHERE`; setelah → `HAVING`.
- JOIN: butuh semua baris kiri? pakai `LEFT`. Cukup yang cocok? `INNER`.
- Per minggu/bulan? pakai `DATE_TRUNC`, jangan group by tanggal mentah.
- Ranking / kumulatif / banding periode? itu sinyal window function.
