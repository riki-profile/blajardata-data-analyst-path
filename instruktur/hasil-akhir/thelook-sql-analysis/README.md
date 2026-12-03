# Analisis Kondisi Bisnis TheLook dengan SQL (BigQuery)

**[Nama lengkap]** · [link LinkedIn]

## Ringkasan

Saya menganalisis data penjualan toko pakaian online TheLook dengan SQL di BigQuery. Pendapatan 12 bulan terakhir naik [X]% dibanding 12 bulan sebelumnya, tetapi [Y]% pelanggan hanya berbelanja sekali. Saya merekomendasikan program untuk mendorong pembelian kedua.

## Pertanyaan bisnis

Manajemen TheLook ingin mengetahui:

1. **Bagaimana kondisi bisnis kita?** Pendapatan, jumlah pesanan, dan nilai pesanan rata-rata.
2. **Di mana uang kita dihasilkan?** Kategori mana yang menyumbang pendapatan dan margin terbesar.
3. **Apakah pelanggan kembali berbelanja?**

## Data & metode

| | |
| --- | --- |
| Dataset | [`bigquery-public-data.thelook_ecommerce`](https://console.cloud.google.com/marketplace/product/bigquery-public-data/thelook-ecommerce): data e-commerce sintetis dari Google |
| Periode | 12 bulan terakhir yang lengkap, dibandingkan dengan 12 bulan sebelumnya |
| Definisi pendapatan | Total `sale_price` dari barang yang tidak dibatalkan atau dikembalikan |
| Tools | SQL di Google BigQuery: agregasi, JOIN, CASE WHEN, CTE, fungsi tanggal |

## Temuan

### 1. Pendapatan naik [X]%, didorong jumlah pesanan

Pendapatan 12 bulan terakhir naik [X]%, dari [A] menjadi [B] USD. Jumlah pesanan naik, sedangkan nilai pesanan rata-rata (AOV) hampir sama di [C] USD. Artinya bisnis tumbuh karena makin banyak orang berbelanja, bukan karena belanja per pesanan naik. *(Query P1)*

### 2. [Kategori A] dan [Kategori B] menopang [X]% pendapatan

[Kategori A] dan [Kategori B] bersama menyumbang [X]% pendapatan 12 bulan terakhir. Margin [Kategori A] [lebih tinggi/lebih rendah] dari rata-rata, jadi kategori terbesar [juga/belum tentu] yang paling menguntungkan. *(Query P2)*

### 3. [X]% pelanggan hanya berbelanja sekali

Dari semua pelanggan yang pernah memesan, [X]% hanya berbelanja satu kali dan hanya [Y]% yang berbelanja 3 kali atau lebih. Pertumbuhan sangat bergantung pada pelanggan baru, padahal mendatangkan pelanggan baru lebih mahal daripada membuat pelanggan lama kembali. *(Query P3)*

## Rekomendasi

Buat program pembelian kedua, misalnya voucher yang berlaku 30 hari setelah pesanan pertama, dimulai dari kategori dengan margin tertinggi. Ukur keberhasilannya dari kenaikan persentase pelanggan yang berbelanja 2 kali atau lebih.

## Keterbatasan

- Data TheLook bersifat sintetis, sehingga pola tertentu mungkin tidak mencerminkan perilaku pelanggan sungguhan.
- Analisis belum memperhitungkan biaya pemasaran dan pengiriman.

## Isi repository

| File | Isi |
| --- | --- |
| [`sql/01_basics.sql`](sql/01_basics.sql) | Eksplorasi tabel, filter, dan pengurutan |
| [`sql/02_aggregation.sql`](sql/02_aggregation.sql) | Agregasi: pendapatan per kategori, pelanggan per negara, top 10 brand |
| [`sql/03_joins.sql`](sql/03_joins.sql) | JOIN: pendapatan per kategori, negara, umur, dan gender |
| [`sql/04_dates_case_cte.sql`](sql/04_dates_case_cte.sql) | Tren bulanan, CASE WHEN, CTE, dan **Proyek SQL** (P1–P3) |

---

*Dibuat sebagai bagian dari kursus Data Analysis dengan BigQuery, Python & BI.*
