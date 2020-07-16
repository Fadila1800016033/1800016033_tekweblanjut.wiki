# Mengubah Tampilan Awal Setelah Berhasil Login 

Langkah pertama yang dapat dilakukan yaitu mengubah tampilan awal setelah berhasil login / Tampilan User yang berisikan data dari database yang kita buat sebelumnya.Yang mana tampilan User sebelumnya hanya menampilkan selamat datang dan button untuk logout saja. Menggubah tampilan tersebut bisa menggunakan boostrap sesuai dengan kebutuhan kita. Jika berhasil tampilan yang saya buat seperti Gambar di bawah.


# Membuat Models Baru

Selanjutnya yaitu membuat Models baru pada folder **_/htdocs/ci4App/App/Models_** dengan nama **_UserModel.php_**. Kemudian buat function baru dengan nama **_getUser_** yang berfungsi untuk memamnggil data dari database yang kemarin sudah dibuat.


Kemudian pada file **_/htdocs/ci4App/App/Controllers/User.php_** panggil function **_getUser_** yang sudah di buat pada file UserModel.php 


Selanjutnya pada file **_user_view.php_** panggil masing masing kolom sesuai database yang kita buat.


Jika sudah maka tampilannya seperti Gambar di bawah.


# Membuat Tampilan Tambah Data 

Langkah selanjutnya yaitu membuat Tampilan untuk Menambahkan Data Baru yaitu dengan membuat file baru di **_/htdocs/ci4App/App/Views_** dengan nama _**add_user_view.php**_. untuk mempermudah bisa copy dari form Login kemarin kemudian modifikasi sesuai dengan kebutuhan. Kemudian pada Action form Arahkan ke Function Save. function save akan di  buat setelah langkah ini. 


Selanjutnya membuat function **_Add_new()_** untuk mengarahkan ke tampilan Tambah data ketika mengklik button Tambah data serta **_save_** untuk menyimpa data ke dalam database kita. Kedua function tersebut di buat pada file **_/htdocs/ci4App/App/Controllers/User._php**


Kemudian membuat function **_saveUser_** pada file **_htdocs/ci4App/App/Models/UserModel.php_** function tersebut bersikan perintah query untuk menginsertkan data baru ke dalam database tersebut.


Setelah itu pada Button Tambah data yang ada di user_view arahkan ke function Add_new.  


Jika sudah berhasil maka tampilan ketika kita mengkil Tambah Data akan seperti Gambar dibawah


Kemudian saya mencoba menambahkan data baru sebagai berikut kemudian ketika di save data akan masuk kedalam database kita 



