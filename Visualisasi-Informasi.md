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