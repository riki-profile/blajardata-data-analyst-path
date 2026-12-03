# Hasil Akhir Sesi (paket kejar ketinggalan)

Paket ini berisi **isi portofolio sebagaimana seharusnya di akhir kelas**: semua bagian yang dikerjakan bersama di kelas sudah terisi (demo, *Kerjakan bersama*, Proyek SQL, studi kasus). Gunakan untuk peserta yang banyak absen dan tidak sempat mengejar dari rekaman.

| Folder | Diunggah ke repo peserta | Sesi |
| --- | --- | --- |
| [`thelook-sql-analysis/`](thelook-sql-analysis/) | `thelook-sql-analysis` | 1–4 |
| [`thelook-python-analysis/`](thelook-python-analysis/) | `thelook-python-analysis` | 5–9 + studi kasus sesi 12 |
| [`thelook-powerbi-dashboard/`](thelook-powerbi-dashboard/) | `thelook-powerbi-dashboard` | 10–11 |
| [`profil-github/`](profil-github/) | repo profil (nama = username) | 13 |

**Yang sengaja tidak terisi:**
- **Latihan mandiri:** tetap kosong, karena opsional dan tidak dinilai. Kuncinya tetap hanya di `kunci-jawaban/`.
- **Angka di README:** ditulis `[X]`, `[kategori]`, dan seterusnya, karena angkanya berubah mengikuti tanggal query dijalankan. Peserta mengisinya dari output notebook dan query miliknya sendiri.
- **Output notebook dan gambar grafik:** muncul setelah peserta menjalankan notebook di Colab dengan akun BigQuery-nya sendiri (langkah 2 di bawah).

## Cara membagikan

Folder ini ada di dalam `instruktur/`, jadi **jangan bagikan link repo kursus**. Unduh folder yang dibutuhkan (atau seluruh `hasil-akhir/`), jadikan zip, lalu kirim ke peserta yang bersangkutan.

## Langkah untuk peserta

Kirim langkah ini bersama zip-nya.

### 1. SQL (±10 menit)

1. Buka repo `thelook-sql-analysis` → folder `sql/` → **Add file → Upload files** → unggah keempat file `.sql` → **Commit changes**.
2. Buka `sql/04_dates_case_cte.sql` di BigQuery, jalankan **P1, P2, P3**, dan catat angkanya.
3. Edit `README.md` repo → tempel isi `thelook-sql-analysis/README.md` dari paket → ganti semua `[...]` dengan nama dan angkamu → **Commit changes**.

### 2. Python (±30 menit)

Untuk **setiap** notebook (`05` sampai `09`, lalu `my_question/10_my_question.ipynb`):

1. Buka [colab.research.google.com](https://colab.research.google.com) → **Upload** → pilih notebook-nya.
2. Notebook 07 sampai 10: ganti `PROJECT_ID = "isi-project-id-kamu"` dengan Project ID BigQuery-mu (notebook 05 dan 06 tidak memakai BigQuery).
3. **Runtime → Run all**. Izinkan login Google saat diminta.
4. Tunggu sampai semua sel selesai tanpa error. Notebook 08, 09, dan 10 otomatis mengunduh gambar grafik (izinkan unduhan ganda di browser).
5. **File → Download → Download .ipynb**. Notebook yang diunduh sekarang berisi output.

Lalu unggah ke repo `thelook-python-analysis`:

| File | Folder di repo |
| --- | --- |
| `05_...` sampai `09_....ipynb` (yang sudah berisi output) | `notebooks/` |
| `10_my_question.ipynb` + `10_my_question.sql` | `my_question/` |
| Semua gambar `.png` yang terunduh | `images/` |

Terakhir, edit `README.md` repo → tempel isi `thelook-python-analysis/README.md` dari paket → ganti semua `[...]` dengan angka dari output notebook 09 (temuan) dan notebook 10 bagian 10 (studi kasus).

> Studi kasus memakai fokus **Women**. Kalau ingin Men, ganti `FOKUS_DEPARTMENT = "Men"` di notebook dan `'Women'` di file `.sql` sebelum dijalankan, lalu ganti `women` menjadi `men` di nama gambar pada README.

### 3. Power BI (±20 menit)

File `.pbix`, PDF, dan screenshot dibuat di Power BI Desktop, jadi tidak ada di paket ini. Pilih salah satu:

- **Peserta membuat sendiri** (disarankan): ikuti [panduan Power BI sesi 10](../../materi/sesi-10-dashboard-1/panduan-power-bi.md) dan [sesi 11](../../materi/sesi-11-dashboard-2/panduan-power-bi.md) dengan rekaman kelas.
- **Instruktur mengirim file contoh**: taruh `thelook_dashboard.pbix`, `thelook_dashboard.pdf`, `dashboard_final.png`, dan `insight.png` milikmu di folder `thelook-powerbi-dashboard/` paket ini sebelum di-zip.

Unggah `.pbix` + PDF ke `dashboard/` dan kedua screenshot ke `images/`, lalu tempel `thelook-powerbi-dashboard/README.md` dan isi `[...]` dari halaman Insight.

### 4. Profil GitHub (±10 menit)

Ikuti README sesi 13 bagian 4: buat repo bernama sama dengan username, tempel `profil-github/README.md`, isi `[...]`, lalu pin ketiga repo.

### Cek akhir

Pakai **Checklist portofolio** di README sesi 13. Yang paling sering terlewat: masih ada `[...]` di README, notebook diunggah tanpa output, dan gambar tidak tampil karena nama file berbeda.

## Catatan untuk instruktur

- Isi paket ini sama untuk semua peserta. Minta peserta minimal menulis ulang **Ringkasan** dan **Rekomendasi** dengan kata-katanya sendiri, supaya portofolionya tidak identik dengan teman lain dan tetap bisa ia ceritakan saat wawancara.
- Paket ini dibuat dari file kerja peserta (`materi/`) dan `kunci-jawaban/`. Kalau file di sana berubah, buat ulang paket ini supaya tetap sama.
