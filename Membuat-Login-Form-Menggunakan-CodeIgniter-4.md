## 1. Mendownload CodeIgniter 4 
Langkah pertama yang dilakukan untuk memulai untuk membuat Login Form menggunakan CodeIgniter 4 yaitu dengan mendownloadnya menggunay browser dengan menuliskan kata kunci Download CodeIgniter 4 atau yang lainnya. tampilan yang akan muncul makan akan seperti pada Gambar 1. pada website CodeIgniter tersebut kita bisa memilih versi CodeIgniter yang akan kita download karena pada materi ini kita akan menggunakan CodeIgniter 4 maka yang kita download yaitu CodeIgniter 4. 

![1 1](https://user-images.githubusercontent.com/62318507/86876399-d8d8a100-c10e-11ea-8f19-bab4b6a8e03e.PNG) 
Gambar 1

## 2. Memindahkan Kedalam Htdocs 
 Selanjutnya ketika kita sudah selesai mendwonload kita bisa mengestark file tersebut jika sudah di ekstrak folder tersebut bisa kita pindahkan ke XAMPP / htdocs (Jika menggunakan Windows) kemudian kita bebas merename folder tersebut sesuai keinginan kita agar mempermudah.

![1](https://user-images.githubusercontent.com/62318507/86876409-dece8200-c10e-11ea-9f91-f4598075b7e3.PNG) 
Gambar 2

## 3. Membuat Database 
Langkah selanjutnya yaitu membuat database, karena kita membutuhkan database untuk menyimpan data user yang login kedalam aplikasi yang akan kita buat. disini saya membuat database dengan nama **_Praktikum_** kemudian di dalam database tersebut terdapat tabel **_Userr_** yang memuat user_id,user_nama,user_email, dan user_pass (yang berisi password user). 

![3](https://user-images.githubusercontent.com/62318507/86876419-e3933600-c10e-11ea-8f97-3975fbf86952.PNG)
Gambar 3

## 4. Mengkonfigurasi Database / Menghubungkan Database 
Selanjutnya yaitu mengkonfigurasi database yang telah kita buat dengan CodeIgniter 4 kita yaitu dengan cara buka file Database.php pada folder 
_** htdocs / ci4App / App / Config **_ Setelah itu pada bagian hostname disi dengan localhost, user name diisi dengan root dan kemudian pada bagian database disi dengan nama database yang telah kita buat.

![4](https://user-images.githubusercontent.com/62318507/86876454-f86fc980-c10e-11ea-9ef3-1f9dac6bd271.PNG)

Gambar 4

## 5. Membuat Models untuk User 
Langkah selanjutnya yaitu membuat Model baru untuk User di folder _**htdocs / ci4App / App / Models**_  yaitu dengan klik kanan kemudian New File kemudian beri nama file tersebut saya memberi nama file dengan **_M_User.php_**. 

![5](https://user-images.githubusercontent.com/62318507/86876456-f9a0f680-c10e-11ea-8919-912aa9aa398d.PNG)

Gambar 5

Setelah itu copykan code file _**Home.php**_ sebagai contoh struktur kemudian pada bagian namspace ganti menjadi **_App\Models_** kemudian tampahkan **_use CodeIgniterModel_**. Ganti nama class sesuai dengan nama file yang kita  buat yaitu _**M_User.php**_  kemudian buat function **_get_data_** utnuk mengambil data dari database yang sudah kita buat. Untuk lebih jelas bisa dilihat pada Gambar 6. 

![6](https://user-images.githubusercontent.com/62318507/86876457-fad22380-c10e-11ea-93de-e2a07a9c0cad.PNG)

Gambar 6

## 6. Membuat Controler Untuk Login
Setelah membuat Models untuk user langkah selanjutnya yaitu membuat Controler baru untuk loginnya pada foler _**htdocs / ci4App / App / Controler**_  File tersebut saya berinama **_Login.php_**.  

![7](https://user-images.githubusercontent.com/62318507/86876460-fc9be700-c10e-11ea-9b5a-2883f33a65eb.PNG)

Gambar 7

## 7. Membuat File View Baru untuk Tampilan Login 
Langkah selanjutnya yaitu membuat file view untuk tampilan form loginya dengan klik kanan pada folder **_htdocs / ci4App / App / View_** File tersebut saya berinama **_user_form.php_**. 

![8](https://user-images.githubusercontent.com/62318507/86876463-fdcd1400-c10e-11ea-879f-21a599cb344f.PNG)

Gambar 8

Selanjutkan kita tinggal mendesign tampilan login yang akan kita buat. Untuk mempermudah kita bisa mengambil nya dari Boostrap kemudian copykan di file user_form.php.

![9](https://user-images.githubusercontent.com/62318507/86876466-fefe4100-c10e-11ea-9c42-e30ed244e373.PNG)
Gambar 9

## 8. Melink Controler ke View 
Selanjutnya yaitu kita buka file _**Login.php**_ yang sudah kita buat di dalam **_Controler_** tadi. Kemudian Copy Struktur yang ada pada file **_Home.php_** yang ada di folder Connection. Kemudian rubah namespacenya menjadi App\Controllers, serta ubah nama class nya sesuai nama File nya agar mempermudah kemudian pada function index kita **_return view('user_form)_**. Menggapa kita mereturn ke view('user_form') itu bertujuan ketika kita membuka **_https://localhost8080/Login_** maka tampilannya akan sesuai dengan tampilan yang sudah kita buat di user_form. 

![10](https://user-images.githubusercontent.com/62318507/86876484-0a516c80-c10f-11ea-851c-464292592736.PNG)

Gambar 10

Setelah itu buka Commandpromt kemudian masuk kedalm folder ci4App setelah itu tulis perintah **_Spark Serve_** perintah tersebut digunakan agar kita bisa mengakakses Project yang kita buat. 

![2](https://user-images.githubusercontent.com/62318507/86876413-e130dc00-c10e-11ea-9f11-e69475435219.PNG)

Gambar 11

Setelah itu buka browser kemudian klik **_localhost8080/Login** maka jika berhasil tampilannya akan seperti dibawah ini.

![11](https://user-images.githubusercontent.com/62318507/86876485-0b829980-c10f-11ea-8ed4-e9cc5a200534.PNG)
Gambar 12

## 9. Membuat Link File user_form ke Function untuk Login
Langkah selanjutnya yaitu Memperbaiki tampilan Login serta melink user_form ke function yang berisikan fungsi untuk mengarahkan pengguna user untuk login sesuai database. Yaitu dengan menambahkan method, action serta url pada tage <form>. 

![12](https://user-images.githubusercontent.com/62318507/86876489-0cb3c680-c10f-11ea-98cd-9acbe7a730b1.PNG)
Gambar 13

## 10. Membuat Controler Baru 
Langkah Selanjutnya yaitu membuat Controler baru pada folder **_htdocs / ci4App / App / Controler_** kemudian Copykan Struktur yang ada pada file **_home.php_** setlah itu ganti nama Class sesuai dengan nama file yang kita buat agar mempermudah. Setelah itu pad function index **_return view('user_view')_** mengap ita return ke view('user_view') itu bertujuan agar tampilan User sesuai dengan tampilan yang sudah kita buat di user_view. File **_user_view.php_** akan dibuat setelah ini.

![13 1](https://user-images.githubusercontent.com/62318507/86876491-0e7d8a00-c10f-11ea-9f1c-d14e0215ab18.PNG)

Gambar 14

## 11. Membuat Function Login_Action
Selanjutnya yaitu membuta function Login_Action pada file **_Login.php_** function tersebut berfungsi untuk menyesuaikan data yang di inputkan oleh pengguna atau user dengan data yang ada di database yang sudah kita buat. 

![13](https://user-images.githubusercontent.com/62318507/86876493-10474d80-c10f-11ea-9102-d709a469c665.PNG)
Gambar 15

## 12. Membuat Tampilan Setelah Berhasil Login 
Langkah selanjutnya yaitu membuat file view baru untuk membuat tampilan setelah berhasil login. pertama kita membuat file baru pada folder **_htdocs / ci4App / App / Views_** file tersebut saya berinama **_user_form.php_**.

![14](https://user-images.githubusercontent.com/62318507/86876511-19381f00-c10f-11ea-91bd-3eb0b7355bbb.PNG)

Gambar 16

Selanjutnya yaitu membuat tampilan pada file **_user_view.php_**. Untuk memeperbudak kita bisa mengambilnya di Boostrap disni saya memngambil tampilan Jumbotron di Boostrap kemudian di copykan ke file user_view.php.

![15](https://user-images.githubusercontent.com/62318507/86876513-1a694c00-c10f-11ea-9e16-8278d919d2ff.PNG)
Gambar 17 

Kemudian buka **_Localhost8080/User_** jika berhasil maka tampilannya akan seperti gambar dibawah.

![17](https://user-images.githubusercontent.com/62318507/86876525-1f2e0000-c10f-11ea-8d72-365c7452f10d.PNG)
Gambar 18

## 12. Membuat Code Gagal Jika Password / Username Salah 
Selanjutnya yaitu membuat Code untuk memberi tahu jika Password / Username / Email Salah yaitu dengan menambahkan **_session()->setFlashdata('gagal', 'Username / Password Salah');_** pada function **_Login_Action_**.

![18](https://user-images.githubusercontent.com/62318507/86876529-22c18700-c10f-11ea-984b-8b5973cca3e4.PNG)

Gambar 19 

Kemudian tambahkan code seperti gambar di bawah pada file user_form.php pada bagian bawah button Submit.

![19](https://user-images.githubusercontent.com/62318507/86876532-248b4a80-c10f-11ea-8cfc-b138503eac77.PNG)

Gambar 20

Jika kita salah menginputkan Email atau Password tampilannya akan seperti Gambar di bawah .

![20](https://user-images.githubusercontent.com/62318507/86876535-25bc7780-c10f-11ea-998f-589fec979cc6.PNG)
Gambar 21 

## 13. Membuat Fuction Logout 
Langkah selanjutnya yaitu membuat fuction Logout pada file **_Login.php_** seperti gambar di bawah ini. 

![21](https://user-images.githubusercontent.com/62318507/86876537-26eda480-c10f-11ea-9477-d3190ee48a07.PNG)

Gambar 22

Kemudian pada Bottoun Logout pada file user_view.php berikan url ke function Lougout agar ketika kita mengklik Logout kita akan kembali ke halaman Login.  

![22](https://user-images.githubusercontent.com/62318507/86876390-d5ddb080-c10e-11ea-9cc8-4b841199c5c1.PNG)

Gambar 23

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
