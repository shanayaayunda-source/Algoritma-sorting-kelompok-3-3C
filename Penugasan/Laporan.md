# LAPORAN HASIL PERBANDINGAN ALGORITMA SORTING 
## (BUBBLE SORT, SELECTION SORT, DAN INSERTION SORT)


**Kelas 3C Kelompok 3:**
Naura Poppy Kirana (1251170023)
Alisa Andini Berliana FItri (1251170082)
Shanaya Maudy Ayunda (1251170085)
Mutia Irzaini Rahma (1251170095)
Shalwa Hilma (1251170146)
Naura Tsabita (1251170154)

## 1. Pendahuluan
Sorting merupakan proses mengurutkan data berdasarkan urutan tertentu, misalnya dari nilai terkecil hingga terbesar. Setiap algoritma sorting memiliki cara kerja dan tingkat efisiensi yang berbeda. Pengujian ini dilakukan untuk membandingkan Bubble Sort, Selection Sort, dan Insertion Sort serta mengetahui perbedaan kinerja berdasarkan waktu eksekusi, jumlah perbandingan, dan jumlah perpindahan data.

## 2. Tujuan Penelitian
Membandingkan kinerja tiga algoritma sorting.
Mengetahui pengaruh ukuran data terhadap waktu eksekusi.
Mengamati jumlah perbandingan dan perpindahan data.
Menentukan algoritma yang paling sesuai berdasarkan hasil pengujian.

## 3. Metode Eksperimen
### 3.1 Algoritma

Bubble Sort membandingkan elemen yang berdekatan dan menukarnya jika urutannya salah. Selection Sort mencari nilai terkecil pada bagian data yang belum terurut, kemudian menempatkannya pada posisi yang sesuai. Insertion Sort mengambil elemen dan menyisipkannya ke posisi yang tepat pada bagian data yang telah terurut.

#### 3.2 Dataset dan prosedur
Program dibuat menggunakan bahasa C dan dijalankan melalui terminal. Pengujian dilakukan pada dua ukuran data, yaitu 100 angka dan 150 angka. Setiap ukuran data diproses menggunakan tiga algoritma sorting. Hasil pengujian yang dicatat meliputi waktu eksekusi dalam milidetik (ms) dan penggunaan memori dalam byte.
Angka waktu dan memori pada laporan ini disalin dari keluaran program yang terlihat pada foto hasil pengujian. Laporan ini tidak menggunakan lagi data pengujian sebelumnya yang berukuran 100, 300, 500, 1.000, dan 2.000 elemen karena hasil pada foto menunjukkan ukuran data 100 dan 150 elemen.

## 4. Hasil Pengujian

### 4.1 Hasil waktu eksekusi

Tabel berikut disusun berdasarkan hasil pengujian yang telah dilakukan.

-----------------------------------------------------------------------
        Ukuran Data  Bubble Sort (ms)    Selection Sort    Insertion Sort
                                                   (ms)              (ms)
  ----------------- ----------------- ----------------- -----------------
                100          0,040000          0,027000          0,014000

                150          0,074000          0,055000          0,025000
  -----------------------------------------------------------------------

### 4.2 Hasil penggunaan Memori

Penggunaan memori yang ditampilkan oleh program untuk setiap algoritma adalah sebagai berikut.

-----------------------------------------------------------------------
        Ukuran Data       Bubble Sort    Selection Sort    Insertion Sort
                               (Byte)            (Byte)            (Byte)
  ----------------- ----------------- ----------------- -----------------
                100               400               400               400

                150               600               600               600
  -----------------------------------------------------------------------

	Berdasarkan keluaran program, penggunaan memori pada ketiga algoritma sama untuk ukuran data yang sama. Pada 100 elemen, memori yang ditampilkan sebesar 400 Byte, sedangkan pada 150 elemen sebesar 600 Byte. (grafik?masukin?)

### 4.3 Hasil Pengurutan Data
Berdasarkan keluaran terminal pada foto, ketiga algoritma berhasil mengurutkan data dari angka terkecil hingga terbesar. Pada pengujian 100 angka, hasilnya tersusun  1 sampai 100. Pada pengujian 150 angka, hasilnya tersusun 1 samapai 150. Dapat disimpulkan, ketiga algoritma menghasilkan urutan akhir yang benar  pada kedua ukuran data tersebut.  

## 5. Analisis dan Pembahasan

Hasil pengujian memperlihatkan bahwa Insertion Sort menjadi algoritma dengan waktu eksekusi paling singkat pada kedua ukuran data. Pada 100 elemen, Insertion Sort membutuhkan waktu 0,014000 ms, sedangkan Selection Sort membutuhkan 0,027000 ms dan Bubble Sort 0,040000 ms. Pada 150 elemen, Insertion Sort membutuhkan waktu 0,025000 ms, Selection Sort 0,055000 ms, dan Bubble Sort 0,074000 ms.
Jika dibandingkan berdasarkan ukuran data, waktu eksekusi seluruh algoritma bertambah ketika jumlah elemen meningkat dari 100 menjadi 150. Hal ini menunjukkan bahwa penambahan jumlah data dapat memengaruhi waktu yang diperlukan untuk proses pengurutan.
Dari sisi memori, ketiga algoritma menunjukkan angka penggunaan yang sama pada ukuran data yang sama. Masing-masing menggunakan 400 Byte pada 100 elemen dan 600 Byte pada 150 elemen, sesuai dengan angka yang ditampilkan pada terminal. Hasil ini hanya menggambarkan pengujian pada program dan ukuran data yang digunakan, sehingga belum cukup untuk menyimpulkan penggunaan memori pada semua kondisi.

## 6. Kesimpulan dan Rekomendasi
Berdasarkan hasil pengujian pada 100 dan 150 elemen, ketiga algoritma yaitu Bubble Sort, Selection Sort, dan Insertion Sort berhasil mengurutkan data dengan benar. Insertion Sort memperoleh waktu eksekusi paling singkat pada kedua ukuran data. Selection Sort berada di urutan kedua, sedangkan Bubble Sort memiliki waktu eksekusi paling lama.
Penggunaan memori yang ditampilkan juga sama untuk ketiga algoritma pada ukuran data yang sama, yaitu 400 Byte untuk 100 elemen dan 600 Byte untuk 150 elemen. Berdasarkan hasil percobaan ini, Insertion Sort menjadi algoritma yang paling cepat di antara ketiganya. Namun, kesimpulan tersebut terbatas pada pengujian dengan ukuran data 100 dan 150 elemen.


