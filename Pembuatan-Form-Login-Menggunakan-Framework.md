
                                                  ***Cara Membuat Form Login menggunakan Codeigniter***
Pertama, download framework ci 4 pada web resmi, kemudian file yang terdownload akan dalam bentuk zip. Ekstrak dan simpan kedalam folder htdocs di xampp

![1](https://user-images.githubusercontent.com/62317429/86732299-2953df80-bfe5-11ea-9cae-acdfce916840.jpg)

Kemudian test instalasi Framework menggunakan CMD dengan perintah 
“php spark serve”
Pertama, masuk dahulu pada folder tempat penyimpanan framework yaitu pada folder htdocs di xampp, kemudian baru ketikkan perintah “php spark serve”
![2](https://user-images.githubusercontent.com/62317429/86732302-2b1da300-bfe5-11ea-8db4-590e13170817.jpg)

Jika sudah berhasil, maka cek http://localhost:8080 pada mesin pencari di internet misalnya Google Chrome, kemudian jika framework codeigniter terinstal, maka akan muncul halaman seperti gambar dibawah ini
![3](https://user-images.githubusercontent.com/62317429/86732304-2bb63980-bfe5-11ea-9fb9-dc8b6193b560.jpg)

Selanjutnya, buatlah database dengan nama “praktikum”
Kemudian buat tabel dengan nama user yang terdiri dari 6 kolom
![4](https://user-images.githubusercontent.com/62317429/86732306-2bb63980-bfe5-11ea-99c7-66dd88eb1e36.jpg)

buka folder app < config < app.php  pada framework.  Lalu buka file app.php pada notepad++
![5](https://user-images.githubusercontent.com/62317429/86732311-2ce76680-bfe5-11ea-8d6b-3385310a744b.jpg)

Kemudian copy url untuk membuka codeigniternya

![6](https://user-images.githubusercontent.com/62317429/86732316-2e189380-bfe5-11ea-83c8-4074d4ce6e59.jpg)

Setelah itu paste atau masukkan url pada file app.php bagian public $baseURL
![7](https://user-images.githubusercontent.com/62317429/86732322-2eb12a00-bfe5-11ea-9c37-2870ec413a05.jpg)

Hapus bagian index php pada file app.php
Selanjutnya, buka file database.php pada notepad++.
![8](https://user-images.githubusercontent.com/62317429/86732325-2eb12a00-bfe5-11ea-9377-1c1a6ae71d24.jpg)

Pada bagian username tambahkan root,  bagian database tambahkan nama database yang sudah dibuat sebelumnya yaitu praktikum, kemudian save file

![9](https://user-images.githubusercontent.com/62317429/86732327-2f49c080-bfe5-11ea-8fb8-e6fb6de45682.jpg)


Langkah berikutnya  buka file env pada notepad ++
Hapus product pada bagian CI_ENVIRONTMENT, ganti menjadi development. Jangan lupa, ubah nama file env menjadi .env, karena  sangat berpengaruh dalam pebuatan form login ini.
Lalu, untuk membuat form login, gunakan template agar lebih memudahkan. Disini saya menggunakan template dari Stisla.
Pindahkan  beberapa  folder-folder pada stisla yang sudah didownload ke framework ci4 pada bagian public

![10](https://user-images.githubusercontent.com/62317429/86732335-307aed80-bfe5-11ea-8a54-b4906c7e61a7.jpg)

Buat folder baru pada public dan beri nama template, kemudian paste semua folder yang sudah di copy kedalam folder template tersebut

![11](https://user-images.githubusercontent.com/62317429/86732338-31ac1a80-bfe5-11ea-80f0-3eca60896179.jpg)

Selanjutnya,  buat folder baru pada folder views dengan nama templates, lalu masukkan folder-folder templates pada public kedalam folder template pada views. Buat beberapa file pada folder templates pada views, diantaranya file content.php, header.php, footer.php dan wrapper.php pada folder templates. Kemudian 2 file yaitu file login.php dan register.php pada folder views

![12](https://user-images.githubusercontent.com/62317429/86732343-32dd4780-bfe5-11ea-8eda-b41894aea2b5.jpg)

![13](https://user-images.githubusercontent.com/62317429/86732347-3375de00-bfe5-11ea-874d-6c4bbc304560.jpg)

Buka folder public, kemudian buka folder pages lalu cari file auth-login.html, yang mana file ini merupakan form login dalam bentuk templates. buka pada notepad++

![14](https://user-images.githubusercontent.com/62317429/86732349-340e7480-bfe5-11ea-9d7a-a2a4c6504492.jpg)

Kemudian copy dan pindahkan pada file login.php yang sudah dibuka pada notepad++

![15](https://user-images.githubusercontent.com/62317429/86732356-340e7480-bfe5-11ea-9526-ab095bb57547.jpg)

Lalu pecah code menjadi 3 bagian, dimana bagian header akan dimasukkan kedalam file header.php, bagian footer pada file footer.php dan bagian login atau isinya pada file login.php

HEADER


![16](https://user-images.githubusercontent.com/62317429/86732363-353fa180-bfe5-11ea-91ff-1890f77f6489.jpg)

FOOTER

![17](https://user-images.githubusercontent.com/62317429/86732372-3670ce80-bfe5-11ea-90a0-4b8f8f929dac.jpg)


LOGIN

![18](https://user-images.githubusercontent.com/62317429/86732379-383a9200-bfe5-11ea-81c0-77c1fce067c3.jpg)

Lalu buat file user.php  pada folder controller 
Setelah itu, pada file content.php buat code pemanggilan pada folder controllers

![21](https://user-images.githubusercontent.com/62317429/86732828-92d3ee00-bfe5-11ea-8f62-217b5c434c8a.jpg)

Pada file wrapper.php


![22](https://user-images.githubusercontent.com/62317429/86732840-95cede80-bfe5-11ea-8d84-c66b540e9c37.jpg)

Pada folder controllers file user, buat code untuk memberi judul pada form yang akan dibuat. Lalu juga pada file header.php dibagian title ganti title menjadi Form login.

![23](https://user-images.githubusercontent.com/62317429/86732844-96677500-bfe5-11ea-9f89-b33b6d5d09e1.jpg)

![24](https://user-images.githubusercontent.com/62317429/86732847-97000b80-bfe5-11ea-8f99-9658b9b80d44.jpg)

Lalu coba run project

![25](https://user-images.githubusercontent.com/62317429/86732861-9a939280-bfe5-11ea-8c0e-06a27f7c20fe.jpg)

 Agar bisa dijalankan jangan lupa lakukan configurasi pada file routes di folder config dengan cara
Ganti home pada code dengan user, berfungsi agar form dapat ditampilkan

![26J](https://user-images.githubusercontent.com/62317429/86732869-9bc4bf80-bfe5-11ea-892f-26ca0d156fd3.jpg)

Lalu agar form dapat sesuai dengan template yang sudah didownload, maka tambahkan base_url pada file header.php dan footer.php. Sesuaikan pemanggilan nama folder dengan folder template yang sudah didownload sehingga tampilannya akan seperti gambar dibawah ini

![27](https://user-images.githubusercontent.com/62317429/86732880-9cf5ec80-bfe5-11ea-8858-91a1c82e05cf.jpg)

Selanjutnya ubah logo dengan cara menambahkan nama gambar pada bagian file login.php. jangan lupa gambar yang ingin ditambahkan harus disimpan kedalam folder assets. Dan jika ingin mengganti gambar sesuai keinginan, cukup ubahdan tambahkan nama gambar atau icon pada bagian assets dalam file login.php
![28](https://user-images.githubusercontent.com/62317429/86732884-9d8e8300-bfe5-11ea-911f-bb2cf3f3b864.jpg)


Sehingga akan menjadi seperti gambar dibawah ini

![29](https://user-images.githubusercontent.com/62317429/86732893-9e271980-bfe5-11ea-9e3c-d63357bbb919.jpg)


 Selanjutnya, membuat file register, yaitu halaman register pada form login kali ini
Cari nama file register pada folder template yang sudah kita download, kemudian buka pada notepad++!
![30](https://user-images.githubusercontent.com/62317429/86732896-9ebfb000-bfe5-11ea-80da-bd4366a815c4.jpg)


Lalu, copy isi file dan pindahkan pada file register.php yang sudah dibuat sebelumnya pada folder views
Kemudian hapus codingan bagian header dan footer, karena bagian tersebut sudah kita gunakan sebelumnya.
![31](https://user-images.githubusercontent.com/62317429/86732900-9f584680-bfe5-11ea-9837-ad6f6048da0d.jpg)

Langkah berikutnya, menghapus bagian login with social pada form dengan menghapus salah satu bagian pada code dalam file login.php
![32](https://user-images.githubusercontent.com/62317429/86732911-a0897380-bfe5-11ea-83ab-220d291723aa.jpg)

Bagian create one pada form, diubah menjadi create now dan code diarahkan pada controller.
Jangan lupa, masukkan  bagian tersebut kedalam form, sehingga nanti ketika dijalankan tidak keluar dari form login yang dibuat
![33](https://user-images.githubusercontent.com/62317429/86732915-a1220a00-bfe5-11ea-8ce7-b58c0c2aa7ea.jpg)

Dan ketika dirun akan menjadi seperti gambar dibawah ini
![34](https://user-images.githubusercontent.com/62317429/86732924-a2533700-bfe5-11ea-9ac0-5181e7849a38.jpg)

Ketika tulisan create now di klik maka form akan mengarah kepada halaman register yang  masih kosong. Kemudian untuk menambahkan halaman register ini, maka buatlah pemanggilan terhadap file register, karena sebelumnya file register sudah dibuat . caranya buka file user.php, kemudian tambahkan code pemanggilan didalamnya
![35](https://user-images.githubusercontent.com/62317429/86732929-a2ebcd80-bfe5-11ea-93bd-2e0ba7161496.jpg)


Lalu, ketika tulisan create now di klik maka halaman register akan muncul seperti gambar dibawah ini
![36](https://user-images.githubusercontent.com/62317429/86732931-a3846400-bfe5-11ea-9333-f65b35e617dd.jpg)

Samakan logo  dengan logo pada halaman login dengan cara yang sama, yaitu menambahkan nama gambar pada bagian assets
![37](https://user-images.githubusercontent.com/62317429/86732937-a41cfa80-bfe5-11ea-8ac2-cc33f08aead9.jpg)

Hapus beberapa bagian yang sekiranya tidak diperlukan pada halaman logo.
Selanjutnya, kita akan membuat form dapat berfungsi.
Pertama buat file M_user pada folder Models, kemudian protected isi table pada database yang sudah dibuat.  Setelah itu buat  method pada file user.php agar form dapat berfungsi. 
Import file M_User pada controllers user atau file user.php
![38](https://user-images.githubusercontent.com/62317429/86732942-a4b59100-bfe5-11ea-8f5c-7b81999855a9.jpg)

Langkah berikutnya,  buat perlindungan pada password, sehingga ketika password masuk kedalam database, password akan terenkripsi dan tidak bisa diketahui oleh siapapun.
![39](https://user-images.githubusercontent.com/62317429/86732950-a5e6be00-bfe5-11ea-8849-7e42982990f6.jpg)

Password hash pada code diatas digunakan untuk membuat password aman dan tidak mudah di hack .
Selanjutnya, lakukan insert kedatabase.
Kemudian kita coba. Jangan lupa, email yang digunakan harus merupakan email yang valid
![40](https://user-images.githubusercontent.com/62317429/86732955-a67f5480-bfe5-11ea-8e20-63a1d78b7b54.jpg)

Ketika Register di klik, maka akan kembali ke halaman utama yaitu halaman form login
Karena kita sudah melakukan  redirect ke halaman utama.
Yang akan dibuat selanjutnya yaitu, membuat alert atau tampilan berhasil jika selesai melakukan registrasi.
Pertama, tambahkan alert pada file user.php

![41](https://user-images.githubusercontent.com/62317429/86732963-a8491800-bfe5-11ea-9172-be2944ba96f6.jpg)

Kemudian pada file login.php

![42](https://user-images.githubusercontent.com/62317429/86732968-a8e1ae80-bfe5-11ea-9f8b-9921bb17d1ee.jpg)

Sehingga ketika selesai melakukan registrasi, maka akan muncul seperti gambar dibawah ini

![43](https://user-images.githubusercontent.com/62317429/86732972-a97a4500-bfe5-11ea-8125-fbe68e95a935.jpg)

Selanjutnya untuk login, ubah atau tambahkan kode pada beberapa file berikut.

Pertama file user.php
![user](https://user-images.githubusercontent.com/62317429/87142991-40e7ce00-c25a-11ea-93cf-91989a3e25a1.jpg)
 
Kedua, file login.php
![klogin](https://user-images.githubusercontent.com/62317429/87143852-ab4d3e00-c25b-11ea-9784-d721716b6a37.jpg)
 
Terakhir buat file koneksi.php untuk mengoneksikan antara form login dengan database yang sudah dibuat dengan cara menambahkan nama database pada codingan didalam file koneksi.php
![koneksi ](https://user-images.githubusercontent.com/62317429/87143865-b1431f00-c25b-11ea-81c0-d9db2e591102.jpg)
 
Nanti ketika email dan password yang dimasukkan tidak sesuai atau tidak terdaftar dalam database, maka akan keluar peringatan/warning

![image](https://user-images.githubusercontent.com/62317429/87140450-5f4bca80-c256-11ea-9d25-a7ff5fc21584.png)

Dan hasilnya

![image](https://user-images.githubusercontent.com/62317429/87140506-7a1e3f00-c256-11ea-8bfd-1f036272008d.png)


Kemudian, jika email dan password yang dimasukkan sesuai dengan yang terdaftar pada database maka akan kembali ke halaman utama






 


