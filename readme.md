# Analisis Komentar Pengguna Aplikasi OSS

## Tugas UTS Big Data

### Identitas Mahasiswa
- Nama : Suheti
- NIM : 14022300033
- Program Studi : Sistem Informasi

---

# Deskripsi Penelitian

Project ini dibuat untuk menganalisis komentar pengguna aplikasi OSS Indonesia yang tersedia di Google Play Store.  

Analisis dilakukan untuk mengetahui:
- bahasa yang paling sering digunakan pengguna,
- jenis gaya bahasa komentar,
- sentimen komentar,
- serta topik yang sering dibahas pengguna aplikasi.

---

# Pengambilan Dataset

Dataset diambil menggunakan Python dan library:

`google-play-scraper`

Jumlah data yang digunakan:
- 100 komentar pengguna terbaru

Kolom data yang diperoleh:
- userName
- score
- at
- content

---

# Metode Analisis

Analisis data dilakukan menggunakan pendekatan NLP (Natural Language Processing).

## Library yang digunakan
- pandas
- matplotlib
- langdetect
- google-play-scraper

## Analisis yang dilakukan
1. Deteksi bahasa komentar
2. Klasifikasi gaya bahasa
3. Analisis sentimen komentar
4. Pengelompokan topik komentar

---

# Kategori Gaya Bahasa

Komentar pengguna dibagi menjadi beberapa kategori:
- Indonesia Umum
- Gaul
- Sunda
- Inggris

---

# Kategori Sentimen

Hasil sentimen dibagi menjadi:
- Positif
- Negatif
- Netral

---

# Hasil File Analisis

File hasil yang dihasilkan:
- ulasan_google_play.csv
- hasil_sentimen.csv
- hasil_analisis_lengkap.csv

Grafik hasil analisis:
- grafik_sentimen.png
- grafik_gaya_bahasa.png
- grafik_topik_komentar.png

---

# Kesimpulan

Berdasarkan hasil analisis, mayoritas pengguna menggunakan Bahasa Indonesia dalam memberikan komentar pada aplikasi OSS.

Sebagian besar komentar berisi kritik dan saran mengenai:
- login akun,
- error aplikasi,
- pendaftaran usaha,
- serta akses layanan.

Namun terdapat juga komentar positif yang menyatakan aplikasi membantu proses administrasi usaha.

---

# Tools

- Google Colab
- Python
- Pandas
- Matplotlib
- Google Play Scraper
- Langdetect
