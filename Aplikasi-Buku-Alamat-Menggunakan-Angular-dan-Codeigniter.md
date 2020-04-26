### 1. Pengantar
 
![image](https://user-images.githubusercontent.com/62318660/80225137-dd93ca00-8674-11ea-86f2-62b2d1b06a63.png)

Sebelum membuat tutorial dalam bentuk cookbook ini saya sudah membuat beberapa tutorial dalam bentuk video. Saya merasa perlu untuk juga membuat tutorial versi cookbook untuk mendemonstrasikan pembuatan mini aplikasi. Saya berharap cookbook ini dapat memberikan petunjuk praktis bagi Anda untuk membangun aplikasi dengan kompleksitas yang lebih luas.

**Apa yang akan kita buat?**

Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.

**Skema Aplikasi**

Skema aplikasi yang akan kita buat adalah seperti ditunjukkan pada gambar berikut ini:

    
![image](https://user-images.githubusercontent.com/62318660/80225219-f69c7b00-8674-11ea-840b-e7319af04f9b.png)

**Mengapa Angular?**

Angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform). Aplikasi yang dibuat menggunakan Angular dapat didistribusikan melalui website , Aplikasi Ekstensi Chrome, mobile (Android, iOS), dan juga desktop (Linux, Mac, Windows).

### 2. Kebutuhan Sistem

Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS

### 3. Instalasi Angular

Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io

### 4. Memulai Angular

Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:

`ng new buku-alamat`

Perintah tersebut akan menghasilkan output `Would you like to add Angular routing? (y/N)`. Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

Selanjutnya akan muncul pertanyaan `Which stylesheet format would you like to use?`. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:
 
![image](https://user-images.githubusercontent.com/62318660/80225274-0a47e180-8675-11ea-90dc-73d43372bc0d.png)

> Pastikan perangkat Anda terhubung internet saat membuat proyek Angular baru. Ada beberapa paket yang mengharuskan perangkat terhubung dengan internet.

Perintah `ng new buku-alamat` akan menghasilkan folder baru bernama **buku-alamat**. Arahkan terminal kedalam folder yang baru saja dibuat. Jika Anda menggunakan linux cukup dengan membuka file explorer kemudian klik kanan dan pilih Terminal. Jika menggunakan Windows dapat dilakukan dengan cara menuliskan perintah `cd /path/to/folder`.

Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80225413-3c594380-8675-11ea-9a93-4a53c5cd4697.png)

Tanda proses ini berhasil adalah munculnya informasi `Compiled successfully`. Buka browser Anda dan arahkan ke alamat `localhost:4200`. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain `localhost` dengan port 4200.
 
![image](https://user-images.githubusercontent.com/62318660/80225480-5430c780-8675-11ea-92b4-a57dbdac749d.png)

Gambar diatas adalah aplikasi Angular yang berhasil Anda buat. Sekarang kita akan mulai membangun aplikasi Buku Alamat.

**Struktur File Angular**

Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80225549-6ca0e200-8675-11ea-9af3-d11c7ed90f5d.png)

File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:

* app-routing-module.ts untuk mengatur navigasi.
* app.component.css untuk membuat style desain user interface
* app.component.html untuk membuat desain user interface.
* app.component.spec.ts
* app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
* app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

### 5. Memasang Template

Secara default Angular tidak menyedikan template yang memungkinkan bagi pengembang untuk membuat desain user interface dengan mudah. Angular hanya menyediakan arsitektur utama. Namun pengembang dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen.
Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.
 
![image](https://user-images.githubusercontent.com/62318660/80225646-87735680-8675-11ea-8df3-c43dab28e28c.png)

Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
 
![image](https://user-images.githubusercontent.com/62318660/80225824-cf927900-8675-11ea-9274-526cee2149e9.png)

> Pastikan terminal Anda sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.
 
![image](https://user-images.githubusercontent.com/62318660/80225862-de792b80-8675-11ea-9535-b6d81f79c69b.png)

MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.

**Menerapkan Template dalam Aplikasi**

Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

1. Memasukkan modul komponen Material Desain kedalam modul app.modul. Buka file app.module.ts dan import modul material desain seperti pada kode program berikut:

   ![image](https://user-images.githubusercontent.com/62318660/80225917-efc23800-8675-11ea-9f8b-6b86f768fad3.png)

2. Memasukkan komponen desain pada app.component.html
Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

   ![image](https://user-images.githubusercontent.com/62318660/80226028-0e283380-8676-11ea-8103-6ce823be6548.png)

Gambar di atas adalah hasil setelah melakukan dua langkah penerapan komponen desain.Dua langkah tersebut merupakan posedur umum untuk memasukkan komponen kedalam desain aplikasi yang akan dibuat. Selebihnya Anda dapat memasukkan komponen sesuai dengan kebutuhan dengan melihat referensi di situs resmi Material Desain untuk Angular (http://material.angular.io).

### 6. Membuat Desain UI

Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:

![image](https://user-images.githubusercontent.com/62318660/80226075-1c764f80-8676-11ea-8ec0-f945c8867d46.png)

Pembuatan desain UI seperti tampilan diatas adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.

Alur aktivitas yang akan kita buat adalah sebagai berikut:
1. Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
2. Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

### 7. Membuat Toolbar

Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol **Buat Alamat** yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:
1. Tambahkan CSS pada file **app.component.css **dengan kode berikut ini:

   ![image](https://user-images.githubusercontent.com/62318660/80226146-33b53d00-8676-11ea-8e0a-e11b2d68fb13.png)

2. Tambahkan modul komponen Button pada **app.module.ts**

   ![image](https://user-images.githubusercontent.com/62318660/80226210-4465b300-8676-11ea-8ef6-94ae66101962.png)

3. Tambahkan button pada app.component.html didalam Toolbar

   ![image](https://user-images.githubusercontent.com/62318660/80226240-4fb8de80-8676-11ea-9e0a-5e110cc1d38b.png)

### 8. Membuat Card Daftar Alamat

Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

1. Memasukkan komponen Card, List, dan Icon kedalam **app.module.ts**

   ![image](https://user-images.githubusercontent.com/62318660/80226284-5e06fa80-8676-11ea-870e-3a2a51058318.png)

2. Membuat desain card pada `app.component.html`. Gambar pada `matListAvatar` mengarah pada folder `src/assets`. Oleh sebab itu Anda perlu menambahkan gambar dengan nama `avatar.png` agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
 
   ![image](https://user-images.githubusercontent.com/62318660/80226410-85f65e00-8676-11ea-9f3d-9a946ca47a17.png)

3. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

   ![image](https://user-images.githubusercontent.com/62318660/80226460-9575a700-8676-11ea-969a-435e4340a903.png)

**Membuat List Menu**

List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.

![image](https://user-images.githubusercontent.com/62318660/80226604-c8b83600-8676-11ea-9041-fac07789af83.png)

Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:
Pada app.module.ts
 
![image](https://user-images.githubusercontent.com/62318660/80226893-25b3ec00-8677-11ea-94f5-1c3d95232b53.png)
Pada app.component.html
 

![image](https://user-images.githubusercontent.com/62318660/80226956-382e2580-8677-11ea-9448-40de220a438d.png)

### 9. Dialog Penambahan Alamat

Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80227048-57c54e00-8677-11ea-8a39-087d82e29d5f.png)

Untuk menambahkan dialog ikuti langkah berikut:
Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
 

![image](https://user-images.githubusercontent.com/62318660/80227115-6dd30e80-8677-11ea-8d7b-e864904e9504.png)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
 
![image](https://user-images.githubusercontent.com/62318660/80227685-3022b580-8678-11ea-9c3a-c0ef0abaaeca.png)

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80227762-50527480-8678-11ea-8d59-8cd84a929044.png)

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
 
![image](https://user-images.githubusercontent.com/62318660/80227817-66603500-8678-11ea-80d4-057d2f8f3416.png)

Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
 
![image](https://user-images.githubusercontent.com/62318660/80227861-724bf700-8678-11ea-9dea-b947bbaf16b5.png)

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80227914-8e4f9880-8678-11ea-8a09-34bff48c6fdb.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
 
![image](https://user-images.githubusercontent.com/62318660/80227966-a0c9d200-8678-11ea-9f38-80f84205f5f2.png)

Perintah diatas memanggil halaman `TambahAlamatComponent` yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi `buatAlamat()` yang sudah dibuat pada proses sebelum ini. Tambahkan perintah `(click)="tambahAlamat()"` pada file app.component.html.
 
![image](https://user-images.githubusercontent.com/62318660/80227993-ad4e2a80-8678-11ea-818a-6c480619eff4.png)

Perintah `(click)="tambahAlamat()` adalah trigger untuk memanggil fungsi `tambahAlamat()` pada saat tombol TAMBAH ALAMAT ditekan.

10. Dialog Detail Alamat
 
![image](https://user-images.githubusercontent.com/62318660/80228125-d5d62480-8678-11ea-8d27-accba7920f9d.png)

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
 
![image](https://user-images.githubusercontent.com/62318660/80228181-e6869a80-8678-11ea-96f2-218fa1c857b9.png)

Tambahkan kode HTML berikut ini pada `detail-alamat.component.html`:
 
![image](https://user-images.githubusercontent.com/62318660/80228266-0ae27700-8679-11ea-872a-0ec9ecc76f24.png)

Tambahkan komponen `DetailAlamatComponent` pada `EntryComponents` dalam file `app.module.ts`. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen `DetailAlamatComponent` pada `app.component.ts` dan buat juga fungsi untuk membuka dialog.
 
![image](https://user-images.githubusercontent.com/62318660/80228321-1df54700-8679-11ea-95d2-bdd04fee4232.png)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
 
![image](https://user-images.githubusercontent.com/62318660/80228396-32394400-8679-11ea-9a43-0de7c2559cfa.png)

**Membuat Dialog Konfirmasi Hapus Data**
 
![image](https://user-images.githubusercontent.com/62318660/80228493-5137d600-8679-11ea-956e-6354ef354895.png)

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen `dialog-konfirmasi` menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
 
![image](https://user-images.githubusercontent.com/62318660/80228566-63197900-8679-11ea-8fb7-0dff7d290bea.png)

Kedua, Menambahkan `DialogKonfirmasiComponent` pada atribut `entryComponents` pada file `app.module.ts`.Import komponen `DialogKonfirmasiComponent` pada `app.component.ts` dan tambahkan fungsi untuk menampilkan dialog.
 
![image](https://user-images.githubusercontent.com/62318660/80228640-7d535700-8679-11ea-9e78-669c58f4a1c0.png)

Ketiga, tambahkan kode HTML pada file `dialog-konfirmasi/dialog-konfirmasi.html`.
 
![image](https://user-images.githubusercontent.com/62318660/80228696-8f34fa00-8679-11ea-81dc-777d4efa3c75.png)

Keempat, menambahkan fungsi `konfirmasi()` pada `dialog-konfirmasi/dialog-konfirmasi.ts` untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
 
![image](https://user-images.githubusercontent.com/62318660/80228762-a673e780-8679-11ea-8ea6-d66277722b25.png)

Kondisional `if(result == 'true')` pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel `result` bernilai `true` maka hal itu berarti pengguna menyetujui penghapusan data. Buka console `(Ctrl+Shift+i)` pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output `Menghapus data` saat tombol YA, Hapus! maka semua benar-benar sudah benar.

### 11. Membuat Dialog Edit Data

Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.

### 12. Komunikasi Angular dengan Server

Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

### 13. Membuat API menggunakan Codeigniter

Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

**Instalasi Codeigniter**

Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder `htdocs` pada XAMPP. Ubah nama folder menjadi `rest-api`.
 
![image](https://user-images.githubusercontent.com/62318660/80228810-b7bcf400-8679-11ea-96b3-aa093c08c03e.png)

Pastikan isi folder `rest-api` adalah seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62318660/80228838-c3101f80-8679-11ea-9cb2-a9ee1de7cb2a.png)

**Mengatur Koneksi HTTP Angular**

Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

**Pertama**, kita perlu untuk memasang modul HTTP pada `app.module.ts` seperti tampak pada kode berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80228876-d02d0e80-8679-11ea-8275-3e255ec715b2.png)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
 
![image](https://user-images.githubusercontent.com/62318660/80228894-d8854980-8679-11ea-85f4-052be12320d4.png)

Perintah `ng g service api` akan menciptakan dua file yaitu `api.service.spec.ts` dan `api.service.ts`. Tuliskan kode berikut ini pada file `api.service.ts`.
 
![image](https://user-images.githubusercontent.com/62318660/80228919-e20eb180-8679-11ea-9a9c-b3e0fcd2a8c9.png)

Selanjutnya adalah membuat fungsi pada `api.service.ts`. Perhatikan kode berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80228961-ee930a00-8679-11ea-8f00-d7b589767754.png)

Setelah itu, memanggil data pada server melalui komponen `app.component.ts`. Tambahkan kode berikut ini pada file `app.component.ts`.
 
![image](https://user-images.githubusercontent.com/62318660/80228985-fa7ecc00-8679-11ea-8ab0-7d1d1703a008.png)

Terdapat tiga bagian kode yang harus ditambahkan pada file `app.component.ts`. Kode `this.getData()` akan dieksekusi ketika halaman tersebut ditampilkan. Kode `this.getData()` akan mengeksekusi fungsi `getData()`. Fungsi tersebut memanggil `this.api` yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi `status()` yang memanggil data dari server `http://localhost/rest-api/index.php/api/status`.

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian **Network** dan perhatikan gambar berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80229011-066a8e00-867a-11ea-9268-1fe2e4b3dbd6.png)

### 14. Menampilkan Data Server

Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.

**Menyediakan Data pada API**

Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

**Pertama**, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi **Phpmyadmin** melalui browser dengan alamat `localhost/phpmyadmin`. Buatlah database baru dengan nama `buku_alamat`.


![image](https://user-images.githubusercontent.com/62318660/80229075-1c784e80-867a-11ea-8f66-eff77a7faa75.png)

Buatlah data sample dengan mengeksekusi kode sql berikut ini:

INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
***


> Bagi pengguna Ubuntu, jika terdapat error saat mengakses localhost/phpmyadmin dan muncul peringatan Wrong permissions on configuration file, should not be world writable! ikuti panduan ini untuk mengatasinya.

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada `application/config/database.php` dan isikan `buku_alamat` pada atribut `database `sesuai dengan nama database yang sudah kita buat pada langkah pertama.
 
![image](https://user-images.githubusercontent.com/62318660/80229133-3023b500-867a-11ea-9f6d-ab36c5d2edbc.png)

Berikutnya buka file `application/controllers/Api.php` yang ada pada aplikasi API Codeigniter.
 
![image](https://user-images.githubusercontent.com/62318660/80229204-47fb3900-867a-11ea-95fa-f4bac80cbb9f.png)

Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda **underscore** (_) adalah metode transmisi data via HTTP. Misalnya `data_get()` maka itu berarti fungsi tersebut dapat diakses melalui url `http://localhost/rest-api/index.php/api/data` dengan metode GET. Segmen **api** merupakan nama file pada controller (Api.php) dan segmen **data** adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.

**Menampilkan Data pada Aplikasi Angular**

Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

**Pertama**, update file `api.service.ts` sehingga menjadi seperti kode berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80232115-901c5a80-867e-11ea-892d-ec7fded1c974.png)

**kedua**, Update file `app.component.ts`.
 

![image](https://user-images.githubusercontent.com/62318660/80232223-be019f00-867e-11ea-8c2d-40ee098d0c76.png)

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa **Network** pada Browser.
 

![image](https://user-images.githubusercontent.com/62318660/80233726-2782ad00-8681-11ea-9629-0e19108d744d.png)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi `getData()`. Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

**Ketiga**, update file `app.component.html` sehingga seperti pada kode berikut:

![image](https://user-images.githubusercontent.com/62318660/80233768-35d0c900-8681-11ea-92af-a222cd48db25.png)

Kode `*ngFor="let item of dataAlamat"` yang ada pada tag `list-item` akan melakukan perulangan sepanjang data `dataAlamat` yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.
 

![image](https://user-images.githubusercontent.com/62318660/80233801-45e8a880-8681-11ea-9632-88995879f10f.png)

Gambar di atas merupakan contoh tampilan data yang berhasil diambil dari server.

> Gambar avatar yang tampil merupakan gambar yang statis, tersedia dalam folder `assets/avatar.png`.

### 15. Menambahkan Data Baru

Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:

**Pertama**, buka kembali file `api.service.ts` dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![image](https://user-images.githubusercontent.com/62318660/80233919-76304700-8681-11ea-852a-303a8b35e0c8.png)

Fungsi `simpan(data)` akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi `data_post()` pada Class Api.php.

**Kedua**, buka file `tambah-alamat.component.ts`. Sesuaikan kode terhadap penambahan kode berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80234371-4170bf80-8682-11ea-93d0-29a10a1d6821.png)

ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi `simpan(data)`.

Parameter `data` pada fungsi `simpan()` diperoleh dari trigger tombol yang terdapat pada `tambah-alamat.component.html`. Parameter `data` tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

**Ketiga**, buka file `tambah-alamat.component.html` dan sesuaikan sehigga kode menjadi seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62318660/80234491-71b85e00-8682-11ea-8110-0e5a43d382fe.png)

Pada contoh ini, kita menggunakan `[(ngModel)]` untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi `simpan(data)`.

**Keempat**, tambahkan modul Form pada `app.module.ts`. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80234600-a3312980-8682-11ea-88d4-f9ee3d034dcc.png)

**Membuat List Daftar Alamat Otomatis Diperbarui**

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah `this.dialogRef.close(true);` yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file `app.component.ts` dan sesuaikan kode menjadi seperti dibawah ini:
 
![image](https://user-images.githubusercontent.com/62318660/80234637-b217dc00-8682-11ea-8e7b-1166559ca898.png)

### 16. Menampilkan Data

Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

**Pertama**, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file `app.component.html`.

![image](https://user-images.githubusercontent.com/62318660/80234717-d4a9f500-8682-11ea-8424-46b70f2a7df8.png)

Membuka detail alamat dieksekusi oleh perintah `(click)="detailAlamat(item)"`. Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

**Kedua**, buka file `app.component.ts` dan sesuaikan kode dengan kode berikut:


![image](https://user-images.githubusercontent.com/62318660/80234740-dffd2080-8682-11ea-91ef-524f4e101093.png)

Atribut `data:item` pada object `dialogRef` akan mengirimkan data item ke komponen dialog detail data.

**Ketiga**, buka file `detail-alamat.component.ts` dan sesuaikan kode menjadi seperti berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80234792-f0150000-8682-11ea-832a-6a45bcef75c3.png)

Object `data : any` merupakan variabel yang dapat dibaca pada komponen HTML.

**Keempat**, buka file `detail-alamat.component.html` dan sesuaikan kode menjadi seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62318660/80234815-f905d180-8682-11ea-9031-198a563bb23b.png)

`{{data.nama}}` akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

### 17. Memperbarui Data

Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file `tambah-alamat.component.ts` sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

**Pertama**, buka file `app.component.html` dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter `item (editAlamat(item))`.


![image](https://user-images.githubusercontent.com/62318660/80234874-1044bf00-8683-11ea-8d79-69f35576d55c.png)

**Kedua**, sesuaikan kode pada `app.component.ts `sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80234887-1470dc80-8683-11ea-8584-f9f64787c07d.png)

Parameter `data` akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.

**Ketiga**, sesuaikan file `tambah-alamat.component.ts` menjadi seperti di bawah ini:

![image](https://user-images.githubusercontent.com/62318660/80234933-23578f00-8683-11ea-9d94-f9718a05da78.png)

Variabel `data` akan diisi oleh data detail alamat jika nilai variabel itemData bernilai `null`. Kita juga perlu melakukan modifikasi juga terhadap file `app.component.ts` untuk fungsi `buatAlamat()` agar fungsi `simpan(data)` memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada `app.component.ts` menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62318660/80234956-2eaaba80-8683-11ea-8412-49028cfc00e0.png)

Kondisional `if(data.id == undefined)` pada fungsi `simpan(data)` adalah untuk membedakan fungsu tambah baru atau pembaruan `data`. Jika variabel data tidak memiliki atribut `id` maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.

### 18. Menghapus Data

Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada `app.component.ts`. Sesuaikan kode sehigga menjadi seperti berikut:
 
![image](https://user-images.githubusercontent.com/62318660/80235000-408c5d80-8683-11ea-985c-027a9a50012a.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter `id` data.
 
![image](https://user-images.githubusercontent.com/62318660/80235019-484c0200-8683-11ea-8af2-d2cdf8435cd2.png)

### 19. Mendistribusikan Aplikasi ke Website

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
 
![image](https://user-images.githubusercontent.com/62318660/80235047-539f2d80-8683-11ea-82a4-8cdfc9a09903.png)
Perintah tersebut akan menciptakan folder dist pada proyek Angular.
 
![image](https://user-images.githubusercontent.com/62318660/80235072-6285e000-8683-11ea-914d-dce1d3a6c92a.png)

File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder `htdocs` pada Xampp. Pastikan nama folder pada `htdocs` adalah `buku-alamat`. Akses melalui browser dengan alamat `localhost/buku-alamat`. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.

**Error**

![image](https://user-images.githubusercontent.com/62318660/80314086-6c414c00-8819-11ea-877e-e70f35b20a8c.png)

Ketika ingin menambahkan alamat baru terjadi error seperti pada gambar diatas, ternyata setelah dicari tahu error tersebut muncul dikarenakan tidak adanya kolom kodepos pada database. 

