# Analisis Pelanggan TheLook dengan Python (pandas)

**[Nama lengkap]** · [link LinkedIn]

## Ringkasan

Saya membersihkan dan menganalisis data pesanan toko pakaian online TheLook dengan Python. Hanya [X]% pelanggan yang berbelanja lebih dari sekali, sementara segmen Champions ([Y]% pelanggan) menyumbang [Z]% pendapatan. Saya merekomendasikan program pembelian kedua untuk pelanggan baru.

![Pendapatan bulanan](images/01_pendapatan_bulanan.png)

## Pertanyaan bisnis

1. Bagaimana tren pendapatan TheLook, dan kategori apa yang menopangnya?
2. Siapa pelanggan terbaik kita, dan apakah mereka kembali berbelanja?

## Data & metode

| | |
| --- | --- |
| Dataset | [`bigquery-public-data.thelook_ecommerce`](https://console.cloud.google.com/marketplace/product/bigquery-public-data/thelook-ecommerce), dimuat dari BigQuery ke Google Colab |
| Periode | Semua data sampai akhir bulan lalu (bulan berjalan tidak dipakai karena belum lengkap) |
| Tools | Python, pandas, matplotlib di Google Colab |
| Metode | Pembersihan data, visualisasi, statistik deskriptif, repeat-purchase rate, segmentasi RFM |

**Catatan pembersihan:** tanggal kirim dan tanggal sampai yang kosong untuk pesanan Processing dan Cancelled dibiarkan karena memang belum terjadi; bulan berjalan dibuang supaya tren tidak menyesatkan.

## Temuan

### 1. Sebagian besar pelanggan hanya berbelanja sekali

Repeat-purchase rate hanya [X]%. Pertumbuhan pendapatan sangat bergantung pada pelanggan baru, yang biaya akuisisinya lebih mahal daripada mempertahankan pelanggan lama.

### 2. Segmen Champions kecil tetapi bernilai besar

Champions hanya [X]% pelanggan tetapi menyumbang [Y]% pendapatan, dengan median belanja [N] kali Pelanggan Baru. Program loyalitas untuk segmen ini melindungi porsi pendapatan yang besar.

![Segmen RFM](images/04_segmen_rfm.png)

### 3. Nilai pesanan tipikal lebih kecil dari kesan rata-rata

Median nilai pesanan [X] USD, sedangkan rata-ratanya [Y] USD karena ada sebagian kecil pesanan besar. Target dan promosi sebaiknya memakai median sebagai acuan "pesanan biasa".

## Rekomendasi

Jalankan program pembelian kedua untuk segmen Pelanggan Baru, misalnya voucher 30 hari setelah pesanan pertama. Ukur keberhasilannya dari kenaikan repeat-purchase rate dari [X]% ke target [Y]%.

## Studi kasus: kategori mana yang sebaiknya diprioritaskan? *(jalur penuh, sesi 12)*

- **Pertanyaan:** Dengan anggaran promosi terbatas, kategori produk mana yang sebaiknya diprioritaskan untuk kuartal depan?
- **Fokus:** Women, semua negara
- **Metode:** porsi pendapatan, pertumbuhan 12 bulan, margin %, dan tingkat retur per kategori → matriks prioritas
- **Jawaban:** Untuk produk Women, kategori yang paling layak diprioritaskan adalah **[kategori]**. Kategori ini baru menyumbang [X]% pendapatan, tetapi tumbuh [Y]% dalam 12 bulan terakhir, di atas median semua kategori ([Z]%), dan marginnya [M]%.
- **Rekomendasi:** Fokuskan anggaran promosi kuartal depan pada [kategori], sambil menjaga kategori Andalan. Ukur keberhasilannya dari pertumbuhan pendapatan [kategori] dibanding kuartal yang sama tahun lalu.
- **File:** [`my_question/`](my_question/)

![Matriks prioritas kategori](images/12_matriks_prioritas_women.png)

## Keterbatasan

- Data TheLook bersifat sintetis.
- Analisis belum memperhitungkan biaya promosi per kategori; pertumbuhan 12 bulan terakhir belum tentu berlanjut.

## Isi repository

| File | Isi |
| --- | --- |
| [`notebooks/05_python_basics.ipynb`](notebooks/05_python_basics.ipynb) | Dasar Python dengan data pesanan |
| [`notebooks/06_functions.ipynb`](notebooks/06_functions.ipynb) | Function untuk label ukuran pesanan |
| [`notebooks/07_pandas_exploration.ipynb`](notebooks/07_pandas_exploration.ipynb) | Eksplorasi data dengan pandas |
| [`notebooks/08_cleaning_and_charts.ipynb`](notebooks/08_cleaning_and_charts.ipynb) | Pembersihan data dan visualisasi |
| [`notebooks/09_customer_analysis.ipynb`](notebooks/09_customer_analysis.ipynb) | Repeat-purchase rate dan segmentasi RFM |
| [`my_question/`](my_question/) | *(jalur penuh)* Studi kasus prioritas kategori |

---

*Dibuat sebagai bagian dari kursus Data Analysis dengan BigQuery, Python & BI.*
