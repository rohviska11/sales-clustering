# Sales Time Series Analytics

Dashboard interaktif untuk analisis dan clustering data penjualan berdasarkan pola penjualan mingguan. Proyek ini dikembangkan untuk membandingkan beberapa metode clustering deret waktu menggunakan berbagai pendekatan pengukuran jarak.

Dashboard tersedia dalam versi statis yang di-deploy menggunakan GitHub Pages. Pada versi ini, proses komputasi dilakukan terlebih dahulu secara lokal, kemudian hasil analisis disimpan dalam format JSON untuk ditampilkan melalui website.

## 1. Project Overview

Versi GitHub Pages dikembangkan sebagai alternatif dari aplikasi Streamlit sebelumnya. Perubahan ini dilakukan untuk mengurangi beban komputasi pada saat website diakses dan mempercepat proses pemuatan data.

Beberapa perbedaan antara kedua versi ditampilkan pada tabel berikut.

| Aspek | Streamlit | GitHub Pages |
|---|---|---|
| Proses komputasi | Clustering dijalankan melalui aplikasi | Hasil clustering dihitung sebelum deployment |
| Penyimpanan hasil | Menggunakan data dan matriks jarak | Menggunakan file JSON |
| Pemuatan data | Memuat matriks jarak berukuran besar | Memuat data sesuai analisis yang dipilih |
| Hosting | Memerlukan server aplikasi | Menggunakan GitHub Pages |

Dengan pendekatan tersebut, website dapat menampilkan hasil analisis tanpa harus menjalankan ulang seluruh proses clustering.

## 2. Project Structure

Repository disusun dengan pemisahan antara proses pengolahan data dan file yang digunakan untuk menampilkan dashboard.

```text
sales-clustering-web/
├── build/
│   ├── build_data.py
│   ├── requirements-build.txt
│   └── input/
├── docs/
│   ├── index.html
│   ├── assets/
│   │   ├── css/
│   │   │   └── style.css
│   │   └── js/
│   │       └── app.js
│   └── data/
├── .gitignore
└── README.md
```

Keterangan direktori:

- `build/`: berisi script Python untuk melakukan proses pengolahan dan perhitungan hasil analisis.
- `build/input/`: lokasi penyimpanan dataset dan matriks jarak yang digunakan sebagai input.
- `docs/`: direktori utama yang digunakan oleh GitHub Pages.
- `docs/assets/`: berisi file CSS dan JavaScript untuk tampilan serta interaksi dashboard.
- `docs/data/`: menyimpan hasil perhitungan dalam format JSON.

Dataset dan file matriks jarak tidak disertakan dalam repository karena ukuran penyimpanannya relatif besar.

## 3. Requirements

Proses pengolahan data dilakukan menggunakan Python dengan lingkungan Anaconda.

Perangkat lunak dan library yang digunakan meliputi:

- Python
- Anaconda
- NumPy
- Pandas
- Scikit-learn
- tslearn
- Library pendukung lainnya sesuai kebutuhan script.

Instalasi `tslearn` dapat dilakukan melalui Anaconda Prompt:

```bash
C:\Users\ASUS\anaconda3\python.exe -m pip install tslearn
```

GitHub Desktop atau Git digunakan untuk mengelola repository dan melakukan publikasi ke GitHub.

## 4. Data Preparation

Sebelum menjalankan proses pengolahan, pastikan kedua file berikut sudah tersedia:

1. `Sales transaction data.xlsx`
2. `all_distance_matrices.npz`

File tersebut dapat diletakkan di direktori `build/input/` atau pada root repository sesuai lokasi yang dikenali oleh script.

Kedua file input tidak dimasukkan ke repository publik dan telah diatur dalam `.gitignore`.

## 5. Data Processing

Proses pengolahan dilakukan menggunakan script `build/build_data.py`. Script ini digunakan untuk menghasilkan data yang diperlukan oleh dashboard, sehingga proses clustering tidak perlu dijalankan kembali ketika website dibuka.

Jalankan perintah berikut melalui Anaconda Prompt:

```bash
cd /d D:\Claude\sales-clustering-web
python build/build_data.py
```

Proses pertama membutuhkan waktu komputasi yang relatif lebih lama karena mencakup perhitungan embedding MDS dan clustering K-Means DBA. Hasil tertentu disimpan dalam direktori `build/.cache` agar dapat digunakan kembali pada proses build berikutnya.

Beberapa opsi yang tersedia:

```bash
# Menjalankan proses tanpa K-Means DBA
python build/build_data.py --skip-dba

# Menjalankan proses untuk satu matriks jarak
python build/build_data.py --only DTW_Original
```

Metode clustering dan parameter yang digunakan dalam proses pengolahan disajikan berikut ini.

| Metode | Matriks Jarak | Parameter |
|---|---|---|
| K-Means DBA | DTW, CDTW (R2, R3, R5), DDTW dengan tiga representasi | K = 2–10 |
| K-Medoids | 27 matriks jarak | K = 2–10 |
| Hierarchical Clustering | 27 matriks jarak | Average dan Complete, K = 2–10 |
| DBSCAN | 27 matriks jarak | min_samples = 5, 10, 15; eps persentil 50–95 |

Hasil pengolahan selanjutnya disimpan dalam format JSON pada direktori `docs/data/`.

## 6. Running the Dashboard Locally

Sebelum dipublikasikan, dashboard dapat dijalankan secara lokal untuk memeriksa tampilan dan memastikan seluruh data dapat dimuat dengan baik.

Gunakan perintah berikut:

```bash
python -m http.server 8000 --directory docs
```

Kemudian buka alamat berikut melalui browser:

```text
http://localhost:8000
```

Dashboard perlu dijalankan melalui local server karena browser membatasi penggunaan `fetch` pada file HTML yang dibuka secara langsung.

## 7. Deployment

Dashboard dipublikasikan menggunakan GitHub Pages dengan direktori `docs/` sebagai sumber publikasi.

Tahapan deployment:

1. Buat repository baru di GitHub dengan nama `sales-clustering-web`.
2. Tambahkan folder proyek ke repository menggunakan GitHub Desktop atau Git.
3. Lakukan commit dan push seluruh file yang diperlukan.
4. Buka menu **Settings → Pages** pada repository.
5. Pilih **Deploy from a branch**.
6. Atur branch menjadi `main` dan direktori menjadi `/docs`.
7. Simpan pengaturan dan tunggu hingga proses deployment selesai.

Setelah berhasil, dashboard dapat diakses melalui:

`https://<username>.github.io/sales-clustering-web/`

## 8. Dashboard Customization

Beberapa bagian dashboard dapat disesuaikan melalui file berikut.

| Komponen | File |
|---|---|
| Pengaturan warna dan tampilan | `docs/assets/css/style.css` |
| Struktur halaman dan konten | `docs/index.html` |
| Interpretasi dan profil cluster | `docs/assets/js/app.js` |
| Kategori profil cluster | `docs/assets/js/app.js` |
| Warna masing-masing cluster | `docs/assets/js/app.js` |

Bagian interpretasi dapat disesuaikan berdasarkan hasil analisis clustering dan karakteristik data pada setiap cluster.

## 9. Methodological Notes

Beberapa ketentuan diterapkan dalam proses perhitungan dan penyajian hasil analisis:

1. **K-Medoids** menggunakan implementasi PAM dari `scikit-learn-extra` apabila library tersedia. Jika tidak, proses menggunakan fungsi `kmedoids_pam` yang terdapat pada implementasi aplikasi Streamlit.

2. **Davies-Bouldin Index (DBI)** dan **Calinski-Harabasz Index (CHI)** dihitung berdasarkan embedding MDS lima dimensi.

3. **Silhouette Score** dihitung secara langsung menggunakan matriks jarak yang bersangkutan.

4. Peta kemiripan antarobjek ditampilkan melalui proyeksi PCA dua dimensi dari embedding MDS.

5. Penamaan cluster diurutkan berdasarkan jumlah anggota, dimulai dari cluster dengan jumlah anggota terbesar sebagai Cluster 1.

6. Pemeringkatan metode dilakukan dengan menghitung rata-rata ranking Silhouette Index, CHI, dan DBI. Setiap metrik diberikan bobot yang sama, dengan mempertimbangkan arah penilaian masing-masing metrik.

Implementasi K-Medoids yang digunakan juga dicantumkan pada bagian footer dashboard.

## 10. Notes

Hasil yang ditampilkan pada dashboard merupakan hasil komputasi yang telah dilakukan sebelum proses deployment. Apabila terdapat perubahan pada dataset, matriks jarak, parameter, atau metode clustering, script `build_data.py` perlu dijalankan kembali agar file JSON yang digunakan dashboard sesuai dengan hasil analisis terbaru.
