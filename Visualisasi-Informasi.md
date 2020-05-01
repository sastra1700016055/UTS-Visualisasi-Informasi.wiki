# UJIAN TENGAH SEMESTER
## VISUALISASI INFORMASI

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

![intro](https://user-images.githubusercontent.com/56033563/80799424-0108c880-8bd1-11ea-8cbf-eaebeb75dd0b.PNG)


**Untuk Apa Visualisasi Data?**
Manfaat dari visualisasi data diantaranya adalah:
* Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
* Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
* Membantu pengguna untuk menentukan keputusan.

**Framework yang digunakan pada visualisasi data ini adalah:**
* Codeigniter v3.x.x (PHP Framework)
* Uikit v3.x.x (UI Framework)
* Google Charts (Visualization Framework)

**Syarat Pengembangan**
* Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
* PHP (otomatis tersedia jika menggunakan Xampp).
* Mysql (otomatis tersedia jika menggunakan Xampp).

Untuk dapat menyajikan sejumlah besar informasi sekaligus maka kita perlu mengerjakan visualiasasi ini secara bertahap. Tahapan yang dapat kita lakukan adalah sebagi berikut:

1. Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi. Tabel dibawah ini merupakan contoh data row. Data row dapat berasal dari satu atau beberapa tabel dalam sql, misalnya, atau berasal dari sumber lain misalnya API sebuah sistem atau file excel. Tahap pertama yang harus kita siapkan dalam visualisasi data adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data. 

2. Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

3. Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.

4. Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.

**Menentukan Data Row**
Data row dapat bersumber dari berbagai macam sumber daya terstruktur misalnya sql, json, excel, csv, atau xml. Data row tersebut harus disesuaikan dengan framework pengembangan yang kita gunakan. Misalnya jika kita menggunakan Codeigniter sebagai framework pengembangan maka data row harus tersedia dalam format array PHP. Sumber data dapat berupa sql database atau JSON file.

Studi kasus ini menggunakan sumber data dalam format file JSON. Oleh sebab itu kita memerlukan prosedur untuk mengkonversi data pada file JSON menjadi data dalam format Array PHP.

**Menyiapkan Data dalam File JSON**
Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data tersebut di repostori Github. Untuk menggunakan file JSON tersebut pada project Codeigniter, buat folder pada proyek Codeigniter visin-gcharts/assets dan letakkan file json di dalamnya.

**Menyusun Problem Statement**
Berdasarkan data row yang sudah kita peroleh, problem statement dapat kita susun. Problem statement yang mungkin diperoleh dari data row terebut diantaranya adalah:
1. Bagaimana data penjualan berdasarkan region.
2. Bagaimana data penjualan berdasdarkan sales.
3. Bagaimana data penjualan berdasarkan produk.
4. Bagaimana data penjualan berdasarkan bulan di tahun tertentu.

Problem statement tidak terbatas seperti yang dicontohkan diatas. Penentuan problem statement sangat dipengaruhi oleh target pengguna. Oleh sebab itu, sebaiknya kita menentukan target pengguna terlebih dahulu dan juga melakukan wawancara untuk memperoleh problem statement yang tepat.

Data penjualan kita peroleh dari variabel Units untuk setiap item yang terjual. Oleh sebab itu pada tahap berikutnya kita perlu untuk menentukan algoritma agar diperoleh akumasi jumlah units berdasarkan kategori yang kita tentukan.

**Tahap Visualisasi**

1. Membuat layout dengan menambahkan code berikut ke file visin.php:

![6](https://user-images.githubusercontent.com/56033563/80801333-349a2180-8bd6-11ea-973f-0cb6cdc48fd1.PNG)

2. Kemudian menambahkan variabel yang akan dibuat, misalnya saya akan menambahkan variabel penjualan. Variabel ini berfungsi untuk mengambil data yang ada dari file controller Visin.php

![5](https://user-images.githubusercontent.com/56033563/80801482-c013b280-8bd6-11ea-842e-41a258f8059d.PNG)

3. Lalu menambahkan drawchart yang berfungsi untuk menggambar grafik pada layar

![7](https://user-images.githubusercontent.com/56033563/80801538-f5200500-8bd6-11ea-92e9-a2cfbd0e2036.PNG)

4. Selanjutnya agar tampilan visualisasi data dapat ditampilkan, tambahkan referensi grafik Google Charts pada fungsi drawchart.

![8](https://user-images.githubusercontent.com/56033563/80826461-7a71dc80-8c0c-11ea-9493-f01a44da4177.PNG)

5. Kemudian  membuka file Visin.php dalam folder controller. Tambahkan function index untuk menampilkan output.

![9](https://user-images.githubusercontent.com/56033563/80826214-0d5e4700-8c0c-11ea-8581-0cf4a6e91c26.PNG)

6. Setelah itu menambahkan function untuk grafik yang akan ditampilkan

![10](https://user-images.githubusercontent.com/56033563/80826339-40083f80-8c0c-11ea-92ad-efeaf0ccdb82.PNG)

Berikut adalah hasil tampilan grafik yang telah dibuat:

![11](https://user-images.githubusercontent.com/56033563/80826580-b147f280-8c0c-11ea-9bb3-b454cb4ec9cb.PNG)
![12](https://user-images.githubusercontent.com/56033563/80826661-d2a8de80-8c0c-11ea-9d4e-979af903aa9f.PNG)
![13](https://user-images.githubusercontent.com/56033563/80826758-f66c2480-8c0c-11ea-8272-3c44cfc78ef3.PNG)
![4](https://user-images.githubusercontent.com/56033563/80826948-4ea32680-8c0d-11ea-8c94-14295ecb239e.PNG)
