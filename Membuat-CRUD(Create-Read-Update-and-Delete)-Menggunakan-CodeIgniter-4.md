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



# Membuat Tampilan Untuk Update Data 

Selanjutnya yaitu dnegan membuat View untuk Update data dengan membuat file baru pada folder **_/htdocs/ci4App/App/Views/edit_user_view.php_**. Agar mudah saya mencopynya dari form Login yang sudah dibuat sebelumnya hanya saja ada beberapa yang di modifikasi sesuai dengan kebutuhan seperti Action yang digunakan kemudian dari masing masing table mengambil Value dari database kita. 


Selanjutnya pada **_/Controllers/User.php_** buat function baru yaitu function **_edit()_** yang berfungsi untuk mengarahkan ke tampilan Update yang sebelumnya kita sudah buat. Kemudian function **_update_** yang berfungsi untuk menyimpan hasil perubahan yang sudah di buat. pada function Update terdapat Function UpdateUser yang akan di buat pada **_/Models/UserModel.php_** pada langkah selanjutnya.


Kemudian pada user_view.php tambahkan aksi untuk mengupdate data. 


Selanjutnya yaitu membuat Function updateUser pada **_/Models/UserModel.php_** 


Jika sudah maka tampilannya akan seperti Gambar dibawah

# Membuat Function Untuk Delete

Langkah pertama yaitu membuat aksi untuk mendelete database sama seperti membuat aksi untuk mengupdate Data jangan lupa untuk melink ke function untuk mendeletenya.


Setelah itu membuat Function DeleteUser pada file **_/Models/UserModel.php_** 


Setelah itu membuat function Delete pada **_/Controllers/User.php_** 

