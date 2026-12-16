# Fitur Urutkan Transaksi Berdasarkan Nilai Penjualan (Dashboard Retail) – Perbandingan Efisiensi Insertion Sort (Iteratif) dan Merge Sort (Rekursif)

Laporan Tugas Besar mata kuliah **Analisis Kompleksitas Algoritma** ini membahas perancangan, implementasi, serta pengujian perbandingan waktu eksekusi antara **Insertion Sort (Iteratif)** dan **Merge Sort (Rekursif)** pada fitur pengurutan data transaksi **Dashboard Retail Superstore**. Kedua algoritma dihubungkan menggunakan **Strategy Pattern** agar mudah ditukar dan diuji pada berbagai ukuran serta kondisi data.

---

## 1. Identitas Kelompok

| No. | Nama Lengkap | NIM | Peran / Kontribusi |
| --- | --- | --- | --- |
| 1 | `Felda Ardelia Oktrianti` | `109092500023` | `melakukan desain UI pada dashboard serta membuat visualisasi` |
| 2 | `Dwi Wulan Ramadhani` | `109092530006` | `melakukan implementasi algoritma kedalam kodingan` |
| 3 | `Arisandi Fanansyah` | `20104018` | `menganalisis dan membuat laporan akhir` |

---

## 2. Deskripsi Studi Kasus Permasalahan

Pada operasional ritel seperti **Superstore Dataset**, tim keuangan (*finance*) rutin mengevaluasi ribuan catatan transaksi yang memiliki atribut utama:

* **`Sales`**: Nilai penjualan tiap transaksi.
* **`Category`**: Jenis produk (*Furniture*, *Office Supplies*, *Technology*).
* **`Discount`**: Besaran diskon pada transaksi tersebut.

Tim keuangan membutuhkan fitur pengurutan berdasarkan kolom **`Sales`** (secara *ascending* maupun *descending*) untuk keperluan berikut:

1. **Mencari Transaksi Tertinggi**: Mengurutkan penjualan dari nilai terbesar untuk melihat produk atau transaksi yang paling menyumbang pendapatan.
2. **Audit Diskon**: Mengecek transaksi bernilai besar yang diberi diskon tinggi karena berisiko mengurangi keuntungan.
3. **Menjaga Responsivitas Web**: Saat jumlah transaksi mencapai ribuan hingga puluhan ribu baris, proses *sorting* di *browser* harus berjalan cepat agar halaman tidak *lag* atau membeku (*freeze*).

---

## 3. Deskripsi Algoritma & Relevansi

Aplikasi ini membandingkan dua algoritma pengurutan dengan cara kerja yang berbeda, lalu membungkusnya dalam pola desain **Strategy Pattern**.

### 3.1. Insertion Sort (Iteratif)

Algoritma ini mengurutkan data dengan mengambil satu elemen pada satu waktu, lalu membandingkan dan menyisipkannya ke posisi yang tepat pada bagian array sebelah kiri yang sudah terurut.

* **Sifat**: Bekerja langsung di dalam array asal (*in-place*) dengan memori tambahan konstan $O(1)$, **stabil**, dan **adaptif** (sangat cepat jika data sudah terurut atau hampir terurut).

### 3.2. Merge Sort (Rekursif)

Algoritma ini menggunakan pendekatan **Divide and Conquer** secara rekursif:

1. **Divide**: Memecah array menjadi dua bagian secara berulang hingga tersisa sub-array berisi 1 elemen.
2. **Conquer & Combine**: Menggabungkan kembali sub-array tersebut secara berurutan menjadi satu array utuh.

* **Sifat**: Waktu eksekusinya stabil di $O(n \log n)$ untuk semua kondisi data, bersifat **stabil**, namun membutuhkan memori tambahan sebesar $O(n)$ untuk menampung array sementara saat proses penggabungan.

### 3.3. Implementasi Strategy Pattern

Pemilihan algoritma dipisahkan dari tampilan menggunakan antarmuka `SortStrategy`, dua kelas konkret (`InsertionSortStrategy` dan `MergeSortStrategy`), serta kelas pengelola `TransactionSorter` pada `src/algorithms/sorting.ts`.

### 3.4. Relevansi dengan Kasus Transaksi

1. **Urutan Data Tetap Terjaga (*Stable*)**: Jika ada beberapa transaksi dengan nilai `Sales` yang sama persis, urutan kemunculan awalnya tidak akan tertukar.
2. **Perbandingan Performa Nyata**: Insertion Sort mewakili algoritma sederhana yang unggul pada data kecil atau hampir rapi, sedangkan Merge Sort mewakili algoritma yang tahan banting untuk mengolah dataset besar.

---

## 4. Cara Menjalankan Aplikasi secara Lokal

### Prasyarat

* **Node.js** versi `18.x` atau lebih baru beserta `npm`.

### Langkah Instalasi & Eksekusi

1. **Instalasi Dependensi**
```bash
npm install

```


2. **Menjalankan Server Pengembangan Lokal**
```bash
npm run dev

```


3. **Akses Aplikasi di Browser**
Buka peramban dan kunjungi `http://localhost:3000`.

---

## 5. Screenshot Aplikasi

Simpan tangkapan layar aplikasi ke dalam folder `screenshots/`:

* `screenshots/01-dashboard-utama.jpeg`: Tampilan 3 kolom simulasi (`Grid 10×10`, `Grafik & Records`, dan `Control Panel`).
* `screenshots/02-kontrol-sorting.jpeg`: Panel kontrol strategi pengurutan (`Input Size`, `K (Loop)`, `Scenario`, `Order`, `Run Iterative`, `Run Recursive`).
* `screenshots/03-tabel-transaksi.jpeg`: Mode `Tabel Transaksi` untuk verifikasi kolom `Order ID`, `Category`, `Sales`, dan `Discount`.
* `screenshots/04-modul-benchmark.jpeg`: Hasil eksekusi otomatis `100–50k` pada tabel `Records of Average Execution Time`.

---

## 6. Grafik Perbandingan Running Time

Gunakan tombol **100–50k** dan **PNG** pada aplikasi untuk menyimpan grafik skenario:

* `screenshots/chart-best-case.png` (*Best Case*)
* `screenshots/chart-average-case.png` (*Average Case*)
* `screenshots/chart-worst-case.png` (*Worst Case*)

| Ukuran Input ($n$) | Best Case: Insertion Sort (ms) | Best Case: Merge Sort (ms) | Average Case: Insertion Sort (ms) | Average Case: Merge Sort (ms) | Worst Case: Insertion Sort (ms) | Worst Case: Merge Sort (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| **100** | `0.00` | `0.00` | `0.02` | `0.04` | `0.04` | `0.00` |
| **500** | `0.00` | `0.06` | `0.12` | `0.10` | `0.26` | `0.02` |
| **1.000** | `0.00` | `0.04` | `0.44` | `0.14` | `1.00` | `0.06` |
| **5.000** | `0.02` | `0.32` | `12.42` | `1.16` | `28.32` | `0.84` |
| **9.000** | `0.06` | `0.90` | `43.56` | `2.02` | `116.74` | `1.20` |

---

## 7. Tabel Rangkuman Kelas Kompleksitas Waktu & Ruang

| Aspek Analisis | Insertion Sort (Iteratif) | Merge Sort (Rekursif) |
| --- | --- | --- |
| **Pendekatan / Paradigma** | Inkremental (*Iterative*) | *Divide and Conquer* (*Recursive*) |
| **Best Case Time Complexity** | $O(n)$ | $O(n \log n)$ |
| **Average Case Time Complexity** | $O(n^2)$ | $O(n \log n)$ |
| **Worst Case Time Complexity** | $O(n^2)$ | $O(n \log n)$ |
| **Space Complexity (Auxiliary)** | $O(1)$ *(in-place)* | $O(n)$ *(butuh array sementara)* |
| **Sifat Stabilitas (*Stability*)** | **Stabil** | **Stabil** |
| **Sifat Adaptif** | **Ya** | **Tidak** |

---

## 8. Analisis Perbandingan Empiris vs Teori

1. **Data Kecil ($n \le 500$)**: Waktu eksekusi Insertion Sort sebanding bahkan terkadang lebih cepat daripada Merge Sort. Hal ini karena perulangan iteratif tidak terbebani biaya pemanggilan fungsi rekursif (*call stack*) maupun pembuatan array baru.
2. **Data Menengah hingga Besar ($n = 5.000$ – $50.000$)**: Pada kondisi acak (*Average Case*) dan terbalik (*Worst Case*), waktu Insertion Sort melonjak drastis mengikuti pola kuadratik $O(n^2)$ (misalnya pada *Worst Case* naik dari `1.00 ms` di $n=1.000$ menjadi `116.74 ms` di $n=9.000$). Sebaliknya, Merge Sort tetap konsisten di kisaran `1–2 ms` sesuai kurva $O(n \log n)$.
3. **Kondisi Terurut (*Best Case*)**: Insertion Sort selalu unggul ($O(n)$) karena cukup memeriksa setiap elemen satu kali tanpa melakukan pergeseran data, sedangkan Merge Sort tetap memecah dan menggabungkan array ($O(n \log n)$).
4. **Pengaruh Lingkungan Browser**: Nilai `0.00 ms` pada data kecil terjadi karena pembatasan presisi timer `performance.now()` di browser demi keamanan. Selain itu, proses *Garbage Collection* pada JavaScript dapat sedikit memengaruhi waktu eksekusi Merge Sort saat mengalokasikan banyak sub-array di ukuran data besar.

---

## 9. Mini ADR (Architecture Decision Record)

### ADR-001: Pemilihan Algoritma Sorting pada Dashboard Retail

* **Keputusan**: Gunakan **Insertion Sort** untuk dataset kecil ($n \le 500$) atau saat menambahkan sedikit transaksi baru ke daftar laporan yang **sudah terurut sebelumnya**. Gunakan **Merge Sort** untuk mengurutkan ulang data dalam jumlah besar ($n > 500$) yang kondisinya masih acak atau terbalik.
* **Alasan**: Insertion Sort memiliki biaya aktual $O(n + I)$ dengan $I$ adalah jumlah posisi elemen yang tertukar. Jika laporan berisi puluhan ribu baris sudah terurut dan hanya ketambahan beberapa transaksi harian baru di bagian bawah, Insertion Sort hanya perlu mengecek sekali per baris dengan sedikit pergeseran sehingga sangat ringan dan tidak memakan memori tambahan ($O(1)$). Sebaliknya, Merge Sort tetap bekerja dari nol dan mengalokasikan memori $O(n)$ meskipun datanya hampir rapi.

---

## 10. Referensi

[1] T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein, *Introduction to Algorithms*, 4th ed. Cambridge, MA, USA: MIT Press, 2022.

[2] R. Sedgewick and K. Wayne, *Algorithms*, 4th ed. Boston, MA, USA: Addison-Wesley Professional, 2011.

[3] V. Chowdhury, "Superstore Dataset," *Kaggle*, 2021. [Online]. Available: [https://www.kaggle.com/datasets/vivek468/superstore-dataset-final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).

[4] E. Gamma, R. Helm, R. Johnson, and J. Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*. Reading, MA, USA: Addison-Wesley, 1994.

[5] Mozilla Developer Network (MDN), "Performance: now() method - Web APIs," *MDN Web Docs*. [Online]. Available: [https://developer.mozilla.org/en-US/docs/Web/API/Performance/now](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now).
