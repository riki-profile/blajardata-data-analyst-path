# Dashboard Penjualan TheLook (Power BI)

**[Nama lengkap]** · [link LinkedIn]

## Ringkasan

[Periode, misalnya Nov 2025–Okt 2026]: pendapatan [naik/turun] [X]%, didorong [Kategori A] dan [Kategori B]; margin stabil di [Y]%.

File Power BI ini punya dua halaman:

| Halaman | Isi |
| --- | --- |
| **Dashboard** | Untuk memantau: KPI, tren, kategori, filter tanggal dan kategori |
| **Insight** | Kesimpulan untuk manajemen: headline, 2–3 visual pendukung, rekomendasi (periode terkunci) |

![Halaman Dashboard](images/dashboard_final.png)

![Halaman Insight](images/insight.png)

**File:** [PDF dashboard](dashboard/thelook_dashboard.pdf) · [file Power BI (.pbix)](dashboard/thelook_dashboard.pbix)

## Pertanyaan bisnis

Dashboard ini membantu manajemen TheLook memantau setiap minggu:

1. Berapa pendapatan, jumlah pesanan, nilai pesanan rata-rata (AOV), dan margin kita?
2. Bagaimana trennya dari bulan ke bulan?
3. Kategori mana yang menyumbang pendapatan dan margin terbesar?

## Data & model

| | |
| --- | --- |
| Dataset | [`bigquery-public-data.thelook_ecommerce`](https://console.cloud.google.com/marketplace/product/bigquery-public-data/thelook-ecommerce), diekspor ke 3 file CSV |
| Model data | Tabel fakta `penjualan` + tabel dimensi `produk` dan `pelanggan` (relasi many-to-one) |
| Measure (DAX) | Pendapatan, Jumlah Pesanan (`DISTINCTCOUNT`), AOV, Margin, Margin % |
| Interaksi | Halaman Dashboard: filter tanggal dan kategori untuk semua visual. Halaman Insight: periode dikunci |

## Isi dashboard

**Halaman Dashboard**
- Kartu KPI: pendapatan, jumlah pesanan, AOV, margin %
- Tren pendapatan bulanan
- Pendapatan per kategori (dengan margin % di tooltip)
- Pendapatan per negara

**Halaman Insight**
- Headline: kesimpulan + angka + periode (sama dengan Ringkasan di atas)
- Tren pendapatan bulanan, pendapatan per kategori, dan margin % per kategori
- Kotak rekomendasi

## Temuan & rekomendasi

1. Pendapatan [periode] [naik/turun] [X]% dibanding periode yang sama sebelumnya; kenaikannya terutama dari jumlah pesanan, sedangkan AOV relatif stabil di [Y] USD.
2. [Kategori A] dan [Kategori B] menyumbang [X]% pendapatan, dengan margin % [di atas/di bawah] rata-rata.

**Rekomendasi:** Pertahankan stok dan promosi untuk [Kategori A] dan [Kategori B], lalu pantau margin % setiap bulan di halaman Dashboard supaya penurunan terlihat lebih awal.

---

*Dibuat sebagai bagian dari kursus Data Analysis dengan BigQuery, Python & BI.*
