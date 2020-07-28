
Pada kesempatan kali ini kita akan membuat Daftar Kontak App dengan Angular dan CodeIgniter 4 (CI-4) sebagai Rest Apinya.
Sebelumnya kita akan membagi projek ini menjadi 3 bagian:

1. Angular (Front-end)
2. CI4 sebagai rest api (Back-end)
3. Integrasi antara Angular dengan CI4

**Bagian 1 (Front End Angular)**

**1. Mengaktifkan Angular**
Aktifkan angular dengan syarat harus ada NodeJs dan NPM-nya. Jika sudah buat folder di command promt (cmd) ng new tekweblanjutUas. Buka folder tersebut, kemudian buka cmd aktifkan angular dengan mengetikkan perintah "ng serve". Untuk membuat Daftar Kontak App kita mulai dari membuat beberapa halaman/component pada angular kemudian membuat tampilan atau UI desainnya.

![u-1](https://user-images.githubusercontent.com/62318343/88689252-d9bc8b80-d12c-11ea-8d97-3563492aadd4.png)

_ng g c login_
_ng g c kontak_

**2. Instal Material Design**
Untuk membuat tampilan dari aplikasi, disini saya menggunakan material desain dari google. Untuk menggunakannya kita perlu menginstallnya dulu dengan perintah berikut.

ng add @angular/material

![u-2](https://user-images.githubusercontent.com/62318343/88689253-da552200-d12c-11ea-860c-fa3696cbd09a.png)

Kemudian buat folder material di dalam folder app, lalu di folder material buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material design.

Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

**3. Mengatur routing**
Untuk mempermudahkan navigasi antarhalaman maka routingnya perlu diatur.

Buka app-routing.module.ts kemudian import LoginComponent dan KontakComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.

**4. Membuat desain UI halaman utama**

Pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.
router-outlet kita gunakan untuk menampung atau menampilkan halaman yang sudah kita routing.

Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.

Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.

tambahkan form module ke dalam app.module.ts supaya bisa memproses inputan pada form
Selanjutnya buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi todo, kita pakai logika if disini, dan ini kita buat sementara saja sebelum nantinya kita masuk ke bagain backend dan database, oke sesuaikan kodenya seperti ini.
kemudian kita lanjut mengatur tampilan halaman todo, buka todo.component.html kemudian tambahkan kode html berikut.
elanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Saya menggunakan komponen dialog material desain.

Sebelumnya buat dulu komponen baru untuk tambah data, ketikka perintah berikut.

ng g c tambah-data
Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya.
Karena kita akan menampilkan dialog, maka buka app.module.ts dan tambahkan entryComponents berikut.
pada todo.component.ts tambahkan kode berikut.
Fungsi buatKegiatan() berfungsi untuk menampilkan dialog tambah-data yang sudah kita buat, sehingga tampilannya menjadi seperti ini.

**Bagian 2 membuat back end (codeigniter 4)**

Pada bagian yang kedua ini saya akan membuat bagian back end dari aplikasi yang akan memuat CRUD. 

**5. Install codeigniter 4**

Pertama download dulu coigniter 4 Kemudian extract hasil download tersebut dan ganti nama foldernya menjadi restapi_ci4

Silahkan buka project rest api tersebut ke dalam kode editor favorit kalian. Untuk menjalankan project codeigniter, masuk dulu ke folder projectnya lalu klik kanan open terminal or cmd dan ketikkan perintah php spark serve

Jangan lupa untuk mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file .env (jika namanya env ubah menjadi .env)

Untuk lebih jelasnya saya pernah membuat video instalasi, bisa diliat pada Cara Install Codeigniter 4

**6. Koneksi ke database**

Sebelumnya silahkan buat databasenya terlebih dahulu, disini saya membuat database dengan nama rest_ci4 lalu di dalamnya saya buat sebuah tabel dengan nama todo yang memiliki 4 kolom(id[auto increment], judul, deskripsi, jadwal_selesai) jangan lupa juga untuk isi datanya.
Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini.


**7. Membuat Model**

Pada folder Models silahkan buat file baru dengan nama Mtodo.php kemudian isi dengan kode berikut.
Fungsi getTodo akan kita gunakan untuk mengambil data di dalam tabel, jika id nya kosong maka semua data akan ditampilkan, namun jika id nya ada maka akan ditampilkan data berdasarkan id.

**8. Membuat controller**

Pada folder Controllers buat sebuah file dengan nama Todo.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut.
Disini kita menggunakan ResourceController sebagai parent dari controller yang memuat berbagai macam fungsi seperti edit, delete, dll. yang akan mempermudah kita dalam membuat CRUD.

Kemudian variabel $format bertugas untuk mengatur format data yang ditampilkan dalam hal ini adalaj JSON. Saya juga membuat objek $mtodo agar bisa mengakses fungsi yang ada di dalam model Mtodo.php.

**9. Mengatur resources kontak**

Buka file Routes.php kemdudian tambahkan kode berikut ini dibawah $routes->get('/', 'Home::index'); sehingga menjadi seperti berikut.

**10. Membuat fungsi tambah data**
Buka file Mtodo.php dan tambahkan fungsi berikut ini.
Fungsi insertData berfungsi untuk melakukan insert/menambah data ke dalam database.

Kemudian buka controller Todo.php dan tambahkan juga fungsi create untuk memanggil fungsi yang ada pada model sehingga bisa menambah data.

**11. Menambahkan fungsi show dan edit**
Masih di controller Todo.php tambahkan kode berikut.

**12. Menambah fungsi update**
Buka file model Mtodo.php kemudian tambahkan fungsi updateTodo untuk melakukan update pada data.
Kemudian bukan file Todo.php dan tambahkan fungsi update berikut.

**13. Menambahkan fungsi delete**
Terakhir kita tambahkan fungsi untuk menghapus data, buka Mtodo.php dan tambahkan fungsi deleteTodo berikut.
Kemudian pada controllernya tambahkan fungsi delete.

**14. Testing**
Untuk mengecek apakah rest api yang sudah kita buat berjalan dengan baik, kita bisa cek menggunakan aplikasi Postman. 

Setelah postman di install, silahkan buka.

Jangan lupa untuk menjalankan server CI terlebih dahulu dengan perintah php spark serve.

Kemudian tulisankan localhost:8080/todo dengan method GET, maka hasilnya akan seperti ini.
Bagian 3 integrasi angular dan codeigniter
Setelah sebelumnya kita sudah membuat front end angular untuk tampilan dan backend codeigniter untuk rest apinya. Sekarang kita akan melakukan integrasi atau menggabungkan keduanya sehingga menghasilkan aplikasi todo yang memuat operasi CRUD dengan data yang disimpan pada database.

**15. Koneksi ke rest api**
Sekarang kita akan coba untuk melakukan koneksi antara angular dengan rest api yang sudah kita buat.

Karena kita masih menggunakan local server, maka perlu disediakan web server lokal dan yang akan kita gunakan adalah xampp. Oke langsung saja start xampp kalian.

Kemudian pindahkan projek rest api yang sudah dibuat ke dalam folder htdocs di xampp kalian dan ganti namanya menjadi rest-api sehingga menjadi seperti ini.
Lalu tambahkan module http client ke dalam app.module.ts.
Selanjutnya buat api service pada angular dengan perintah berikut.

ng g service api
Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini.
apiUrl merupakan base url dari rest api yang sudah kita buat yang di dalamnya bisa mengakses fungsi CRUD, sedangkan fungsi baca() merupakan sebuah fungsi yang akan kita gunakan untuk membaca data dari api.

Kemudian buka file todo.component.ts dan tambah dan sesauikan kodenya menjadi seperti ini.
fungsi getData() kita gunakan untuk mengambil atau membaca data dari api ke aplikasi angular yang kita buat.

Jalankan aplikasi angular dengan perintah ng s --o kemudian cek konsole (f12) dan pada menu network kemudian todo dan seharusnya data sudah berhasil ditampilkan seperti berikut ini.

16. Menampilkan data ke user interface
Setelah front end dan backend berhasil kita integrasikan, sekarang kita tinggal menampilkan datanya ke dalam user interface yang sudah kita buat.

Buka file todo.component.html dan sesuaikan kode yang ada menjadi seperti berikut.

**17. Membuat fungsi insert data**

Buka file api.service.ts kemudian tambahkan fungsi simpan() dengan method http post untuk membuat data baru, sehingga fungsinya seperti berikut.
Fungsi diatas akan memanggil method create yang sudah dibuat pada codeigniter 4 karena menggunakan ResourceController sebagai parent dari controller dalam pembuatan rest. Ada juga method show, edit, dan delete.

Lalu buka `tambah-data.component.ts dan sesuaikan kodenya menjadi seperti berikut.
Saya menambahkan fungsi insert untuk memanggil api dan melakukan penambahan data sesaui method pada api.

Sekarang buka tambah-data.component.html kemudian tambahkan ngModel dan juga onclick sehingga menjadi seperti ini.

**18. Membuat fungsi edit data**
Buka kembali file api.service.ts dan tambahkan fungsi ubah seperti berikut.
Lalu tambahkan fungsi editKontak pada file kontak.component.ts untuk memunculkan dialog edit.
 
**19. Membuat fungsi hapus data**
Buka lagi file api.service.ts dan tambahkan fungs hapus dengan method delete by id seperti berikut.

Terakhir di kontak.component.ts tambahkan fungsi hapusTodo dengan paramter id sehingga seperti ini.

