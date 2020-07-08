## 1. Mendownload CodeIgniter 4 

      Langkah pertama yang dilakukan untuk memulai untuk membuat Login Form menggunakan CodeIgniter 4 yaitu dengan mendownloadnya menggunay browser dengan menuliskan kata kunci Download CodeIgniter 4 atau yang lainnya. tampilan yang akan muncul makan akan seperti pada Gambar 1. pada website CodeIgniter tersebut kita bisa memilih versi CodeIgniter yang akan kita download karena pada materi ini kita akan menggunakan CodeIgniter 4 maka yang kita download yaitu CodeIgniter 4. 


## 2. Memindahkan Kedalam Htdocs 

      Selanjutnya ketika kita sudah selesai mendwonload kita bisa mengestark file tersebut jika sudah di ekstrak folder tersebut bisa kita pindahkan ke XAMPP / htdocs (Jika menggunakan Windows) kemudian kita bebas merename folder tersebut sesuai keinginan kita agar mempermudah.


## 3. Membuat Database 

      Langkah selanjutnya yaitu membuat database, karena kita membutuhkan database untuk menyimpan data user yang login kedalam aplikasi yang akan kita buat. disini saya membuat database dengan nama **_Praktikum_** kemudian di dalam database tersebut terdapat tabel **_Userr_** yang memuat user_id,user_nama,user_email, dan user_pass (yang berisi password user). 


## 4. Mengkonfigurasi Database / Menghubungkan Database 

      Selanjutnya yaitu mengkonfigurasi database yang telah kita buat dengan CodeIgniter 4 kita yaitu dengan cara buka file Database.php pada folder 
_** htdocs / ci4App / App / Config **_ Setelah itu pada bagian hostname disi dengn localhost, user name diisi dengan root dan kemudian pada bagian database disi dengan nama database yang telah kita buat.


## 5. Membuat Models untuk User 

      Langkah selanjutnya yaitu membuat Model baru untuk User di folder _**htdocs / ci4App / App / Models**_  yaitu dengan klik kanan kemudian New File kemudian beri nama file tersebut saya memberi nama file dengan **_M_User.php_**. Setelah itu copykan code file _**Home.php**_ sebagai contoh struktur kemudian pada bagian namspace ganti menjadi **_App\Models_** kemudian tampahkan **_use CodeIgniterModel_**. Ganti nama class sesuai dengan nama file yang kita  buat yaitu _**M_User.php**_  kemudian buat function **_get_data_** utnuk mengambil data dari database yang sudah kita buat. Untuk lebih jelas bisa dilihat pada Gambar 7. 


## 6. Membuat Controler Untuk Login

      Setelah membuat Models untuk user langkah selanjutnya yaitu membuat Controler baru untuk loginnya pada foler _**htdocs / ci4App / App / Controler**_  File tersebut saya berinama **_Login.php_**.  


## 7. Membuat File View Baru untuk Tampilan Login 

      Langkah selanjutnya yaitu membuat file view untuk tampilan form loginya dengan klik kanan pada folder **_htdocs / ci4App / App / View_** File tersebut saya berinama **_user_form.php_**. Selanjutkan kita tinggal mendesign tampilan login yang akan kita buat. Untuk mempermudah kita bisa mengambil nya dari Boostrap kemudian copykan di file user_form.php.


## 8. Melink Controler ke View 

      Selanjutnya yaitu kita buka file _**Login.php**_ yang sudah kita buat di dalam **_Controler_** tadi. Kemudian Copy Struktur yang ada pada file **_Home.php_** yang ada di folder Connection. 

      Kemudian rubah namespacenya menjadi App\Controllers, serta ubah nama class nya sesuai nama File nya agar mempermudah kemudian pada function index kita **_return view('user_form)_**. Menggapa kita mereturn ke view('user_form') itu bertujuan ketika kita membuka **_https://localhost8080/Login_** maka tampilannya akan sesuai dengan tampilan yang sudah kita buat di user_form. 

      Setelah itu buka Commandpromt kemudian masuk kedalm folder ci4App setelah itu tulis perintah **_Spark Serve_** perintah tersebut digunakan agar kita bisa mengakakses Project yang kita buat. 


Setelah itu buka browser kemudian klik **_localhost8080/Login** maka jika berhasil tampilannya akan seperti dibawah ini.


## 9. Membuat Link File user_form ke Function untuk Login

      Langkah selanjutnya yaitu Memperbaiki tampilan Login serta melink user_form ke function yang berisikan fungsi untuk mengarahkan pengguna user untuk login sesuai database. Yaitu dengan menambahkan method, action serta url pada tage <form>. 

## 10. Membuat Controler Baru 

       Langkah Selanjutnya yaitu membuat Controler baru pada folder **_htdocs / ci4App / App / Controler_** kemudian Copykan Struktur yang ada pada file **_home.php_** setlah itu ganti nama Class sesuai dengan nama file yang kita buat agar mempermudah. Setelah itu pad function index **_return view('user_view')_** mengap ita return ke view('user_view') itu bertujuan agar tampilan User sesuai dengan tampilan yang sudah kita buat di user_view. File **_user_view.php_** akan dibuat setelah ini.



## 11. Membuat Function Login_Action

       Selanjutnya yaitu membuta function Login_Action pada file **_Login.php_** function tersebut berfungsi untuk menyesuaikan data yang di inputkan oleh pengguna atau user dengan data yang ada di database yang sudah kita buat. 


## 12. Membuat Tampilan Setelah Berhasil Login 

       Langkah selanjutnya yaitu membuat file view baru untuk membuat tampilan setelah berhasil login. pertama kita membuat file baru pada folder **_htdocs / ci4App / App / Views_** file tersebut saya berinama **_user_form.php_**.


       Selanjutnya yaitu membuat tampilan pada file **_user_view.php_**. Untuk memeperbudak kita bisa mengambilnya di Boostrap disni saya memngambil tampilan Jumbotron di Boostrap kemudian di copykan ke file user_view.php.


       Kemudian buka **_Localhost8080/User_** jika berhasil maka tampilannya akan seperti gambar dibawah.


## 12. Membuat Code Gagal Jika Password / Username Salah 

       Selanjutnya yaitu membuat Code untuk memberi tahu jika Password / Username / Email Salah yaitu dengan menambahkan **_session()->setFlashdata('gagal', 'Username / Password Salah');_** pada function **_Login_Action_**.


       Kemudian tambahkan code seperti gambar di bawah pada file user_form.php pada bagian bawah button Submit.


      Jika kita salah menginputkan Email atau Password tampilannya akan seperti Gambar di bawah .


## 13. Membuat Fuction Logout 

       Langkah selanjutnya yaitu membuat fuction Logout pada file **_Login.php_** seperti gambar di bawah ini. 

       Kemudian pada Bottoun Logout pada file user_view.php berikan url ke function Lougout agar ketika kita mengklik Logout kita akan kembali ke halaman Login.  