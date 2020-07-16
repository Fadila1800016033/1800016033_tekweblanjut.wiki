# Mengubah Tampilan Awal Setelah Berhasil Login 

Langkah pertama yang dapat dilakukan yaitu mengubah tampilan awal setelah berhasil login / Tampilan User yang berisikan data dari database yang kita buat sebelumnya.Yang mana tampilan User sebelumnya hanya menampilkan selamat datang dan button untuk logout saja. Menggubah tampilan tersebut bisa menggunakan boostrap sesuai dengan kebutuhan kita. Jika berhasil tampilan yang saya buat seperti Gambar di bawah.

![1](https://user-images.githubusercontent.com/62318507/87671503-a6c4e000-c79b-11ea-94e2-2836b5ebb2fb.PNG)

# Membuat Models Baru

Selanjutnya yaitu membuat Models baru pada folder **_/htdocs/ci4App/App/Models_** dengan nama **_UserModel.php_**. Kemudian buat function baru dengan nama **_getUser_** yang berfungsi untuk memamnggil data dari database yang kemarin sudah dibuat.

![2](https://user-images.githubusercontent.com/62318507/87671515-ab899400-c79b-11ea-8e24-02350e1258a2.PNG)

Kemudian pada file **_/htdocs/ci4App/App/Controllers/User.php_** panggil function **_getUser_** yang sudah di buat pada file UserModel.php 

![3](https://user-images.githubusercontent.com/62318507/87671531-b17f7500-c79b-11ea-8f3b-df5822f2ec85.PNG)

Selanjutnya pada file **_user_view.php_** panggil masing masing kolom sesuai database yang kita buat.

![3 1](https://user-images.githubusercontent.com/62318507/87671526-af1d1b00-c79b-11ea-8418-c86dced3ac0f.PNG)

Jika sudah maka tampilannya seperti Gambar di bawah.

![4](https://user-images.githubusercontent.com/62318507/87672278-e9d38300-c79c-11ea-86b2-b32dc758c286.PNG)

# Membuat Tampilan Tambah Data 

Langkah selanjutnya yaitu membuat Tampilan untuk Menambahkan Data Baru yaitu dengan membuat file baru di **_/htdocs/ci4App/App/Views_** dengan nama _**add_user_view.php**_. untuk mempermudah bisa copy dari form Login kemarin kemudian modifikasi sesuai dengan kebutuhan. Kemudian pada Action form Arahkan ke Function Save. function save akan di  buat setelah langkah ini. 

![5](https://user-images.githubusercontent.com/62318507/87671580-c8be6280-c79b-11ea-9615-624ac7d4f50f.PNG)

Selanjutnya membuat function **_Add_new()_** untuk mengarahkan ke tampilan Tambah data ketika mengklik button Tambah data serta **_save_** untuk menyimpa data ke dalam database kita. Kedua function tersebut di buat pada file **_/htdocs/ci4App/App/Controllers/User._php**

![6](https://user-images.githubusercontent.com/62318507/87672521-4f277400-c79d-11ea-9e08-7ba56e1fd2e4.PNG)

Kemudian membuat function **_saveUser_** pada file **_htdocs/ci4App/App/Models/UserModel.php_** function tersebut bersikan perintah query untuk menginsertkan data baru ke dalam database tersebut.

![7](https://user-images.githubusercontent.com/62318507/87671648-e390d700-c79b-11ea-8552-82d60cb88668.PNG)

Setelah itu pada Button Tambah data yang ada di user_view arahkan ke function Add_new.  

![8](https://user-images.githubusercontent.com/62318507/87671663-ea1f4e80-c79b-11ea-844c-ef632ae42abd.PNG)

Jika sudah berhasil maka tampilan ketika kita mengkil Tambah Data akan seperti Gambar dibawah

![9](https://user-images.githubusercontent.com/62318507/87671665-eb507b80-c79b-11ea-8451-5b3a14f0defc.PNG)

Kemudian saya mencoba menambahkan data baru sebagai berikut kemudian ketika di save data akan masuk kedalam database kita 

![10](https://user-images.githubusercontent.com/62318507/87671670-ed1a3f00-c79b-11ea-8139-53ef29081598.PNG)

![11](https://user-images.githubusercontent.com/62318507/87671686-f1465c80-c79b-11ea-88ca-fed208d4f9f9.PNG)

# Membuat Tampilan Untuk Update Data 

Selanjutnya yaitu dnegan membuat View untuk Update data dengan membuat file baru pada folder **_/htdocs/ci4App/App/Views/edit_user_view.php_**. Agar mudah saya mencopynya dari form Login yang sudah dibuat sebelumnya hanya saja ada beberapa yang di modifikasi sesuai dengan kebutuhan seperti Action yang digunakan kemudian dari masing masing table mengambil Value dari database kita. 

![12](https://user-images.githubusercontent.com/62318507/87671699-f5727a00-c79b-11ea-832f-4c770fb3ef17.PNG)

Selanjutnya pada **_/Controllers/User.php_** buat function baru yaitu function **_edit()_** yang berfungsi untuk mengarahkan ke tampilan Update yang sebelumnya kita sudah buat. Kemudian function **_update_** yang berfungsi untuk menyimpan hasil perubahan yang sudah di buat. pada function Update terdapat Function UpdateUser yang akan di buat pada **_/Models/UserModel.php_** pada langkah selanjutnya.

![13](https://user-images.githubusercontent.com/62318507/87671712-fe634b80-c79b-11ea-9ddd-9a8dfc7862cb.PNG)

Kemudian pada user_view.php tambahkan aksi untuk mengupdate data. 

![14](https://user-images.githubusercontent.com/62318507/87672374-08d21500-c79d-11ea-922e-d872e059ce11.PNG)

Selanjutnya yaitu membuat Function updateUser pada **_/Models/UserModel.php_** 

![15](https://user-images.githubusercontent.com/62318507/87672402-16879a80-c79d-11ea-89c6-70d43c318ea1.PNG)

Jika sudah maka tampilannya akan seperti Gambar dibawah

![16](https://user-images.githubusercontent.com/62318507/87671879-47b39b00-c79c-11ea-9d3c-d492447859a0.PNG)

![17](https://user-images.githubusercontent.com/62318507/87671892-4c784f00-c79c-11ea-9c90-868718f2b082.PNG)

![18](https://user-images.githubusercontent.com/62318507/87671906-50a46c80-c79c-11ea-83f3-3e42ca1e9b02.PNG)

![19](https://user-images.githubusercontent.com/62318507/87672259-e213de80-c79c-11ea-9e43-e6bc15db8b03.PNG)

# Membuat Function Untuk Delete

Langkah pertama yaitu membuat aksi untuk mendelete database sama seperti membuat aksi untuk mengupdate Data jangan lupa untuk melink ke function untuk mendeletenya.

![20](https://user-images.githubusercontent.com/62318507/87672007-79c4fd00-c79c-11ea-8539-7a9a84acd5a3.PNG)

Setelah itu membuat Function DeleteUser pada file **_/Models/UserModel.php_** 

![21](https://user-images.githubusercontent.com/62318507/87672033-834e6500-c79c-11ea-8110-713d91c12ff6.PNG)

Setelah itu membuat function Delete pada **_/Controllers/User.php_** 

![22](https://user-images.githubusercontent.com/62318507/87672052-8ba6a000-c79c-11ea-9b88-33d562f6f8a6.PNG)

![23](https://user-images.githubusercontent.com/62318507/87672094-98c38f00-c79c-11ea-855d-19cbc5c942ab.PNG)

![24](https://user-images.githubusercontent.com/62318507/87671495-a298c280-c79b-11ea-81fc-3c17532e726f.PNG)

## Mempush File Ke GitHub
### 1) Buka folder yang ingin di push kemudian klik kanan pilih GitBush Here 

### 2) Setelah itu tuliskan perintah git init untuk menginisialisasi 

![a1](https://user-images.githubusercontent.com/62318507/86879601-86e74980-c115-11ea-9876-c0899865a0f0.PNG)

Gambar 24

### 3) Kemudian tuliskan perintah git status untuk melihat file apa saja yang belum di push 

![a2](https://user-images.githubusercontent.com/62318507/86879610-8949a380-c115-11ea-805b-6edabd7035ef.PNG)

Gambar 25 

### 4) Kemudian tuliskan perintah git add . untuk memsukan file yang belum terpush 

![a3](https://user-images.githubusercontent.com/62318507/86879616-8c449400-c115-11ea-8acb-f354583a3a7a.PNG)

Gambar 26

### 5) Kemudian tuliskan perintah git status lagi untuk melihat apakah sudah benar benar teradd atau belum 

![a4](https://user-images.githubusercontent.com/62318507/86879624-8d75c100-c115-11ea-9705-3bec249f29dd.PNG)

Gambar 27

### 6) Setelah itu tuliskan perintah git commit -m "nama comit" 

![a5](https://user-images.githubusercontent.com/62318507/86879648-98305600-c115-11ea-94b6-22ab66fb6a38.PNG)

Gambar 28

### 7) kemudian https://github.com/Fadila1800016033/1800016033_tekweblanjut

![a6](https://user-images.githubusercontent.com/62318507/86879668-a4b4ae80-c115-11ea-951b-1a400074242c.PNG)

Gambar 29

### 8) Setelah itu baru push file tersebut jika berhasil maka akan seperti gambar berikut 

![a7](https://user-images.githubusercontent.com/62318507/86879582-82229580-c115-11ea-9741-b0d7a769a2d2.PNG)

Gambar 30