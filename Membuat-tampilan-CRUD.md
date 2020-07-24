# Membuat tampilan CRUD dengan Codeigniter 3.

(Sebelumnya saya sudah membuat menu login, tetapi ada masalah yang mengharuskan saya membuat menu login baru dan akhirnya hanya bisa menggunakan CI 3.jadi saya membuat dari awal lagi )

## Step #1. Persiapan
Untuk membuat CRUD dengan Codeigniter dan Modal Bootstrap, inilah yang perlu Anda persiapkan:
1.	Code Editor.
2.	Web Server.
3.	Web Browser.
4.	CodeIgniter.
5.	Bootstrap.
6.	SB Admin 2.
7.	Font Awesome.

saya menggunakan CI3 atau CodeIngneter3 versi 3.1.11 https://codeigniter.com/download

Dan untuk memperbagus tampilan saya menggunakan framework Bootstrap. Kali ini saya memakai Boostrap 4. https://getbootstrap.com/docs/4.0/getting-started/introduction/

Dan untuk pembuatan Crud kali ini saya menggunakan template yang sudah di sediakan oleh boostrap yaitu SB Admin 2. https://startbootstrap.com/themes/sb-...

Dan yang terahkhir, saya menggunakan library font. Library font yang saya pakai kalie ini yaitu Font Awesome. 
 https://fontawesome.com/

## Step #2. Persiapan – Membuat Sistem Login dan Registrasi.

Langkah awal kita mendownload template, dengan menggunakan template bawaan boostrap 4, yaitu SB Admin 2..
Download Template SB Admin 2nya terlebih dahulu lalu simpan di folder kita.
![1](https://user-images.githubusercontent.com/62319228/88361387-070edf80-cda3-11ea-9a0c-e0ebe7846cda.png)
 
Sesudah di donwload kita simpan file tersbut sesuai yang kita ingin, tetapi kali ini saya simpanya di dekstop untuk mempermudah. Dan langkah selanjutnya sesudah di simpan lalu di Extract.
   
Sesudah medonwload file dan simpan file, langkah yang selanjutnya membuat menu login dan menu registrasi dan menu logout.
![2](https://user-images.githubusercontent.com/62319228/88361389-08d8a300-cda3-11ea-93bf-e722ac467e21.png)

![3](https://user-images.githubusercontent.com/62319228/88361393-09713980-cda3-11ea-83c4-4585d68323f0.png)

Masuk ke tahap pembuatannya.
Buatlah satu folder yang dimana folder tersebut mencakup beberapa folder lainnya, sperti CI3, SB Admin 2, dll. Saya membuat folder tersebut dengan nama ( uad-login ).

Isi Folder (uad-login)

![4](https://user-images.githubusercontent.com/62319228/88361395-0b3afd00-cda3-11ea-99bf-54809e2238db.png)
 


Sesudah membuat folder lalu tarik folder tersebut ke menu editor yang kalian memiliki, kali ini saya menggunakan code editor visual studio.
![5](https://user-images.githubusercontent.com/62319228/88361396-0bd39380-cda3-11ea-95e5-85bf7d522a47.png)

Langkah pertama ialah, ke file aplication lalu ke menu config untuk mengkonfigurasikan untuk web login yang kita buat. Dengan cara menganti base url. = ‘http ://localhost/uad-login/’;.
Kali ini file kita sudah tersambung oleh web broswser.
![6](https://user-images.githubusercontent.com/62319228/88361397-0c6c2a00-cda3-11ea-9e85-68b7757105e5.png)

Sesudah menggabungkan antara file ke web browser, saya akan menghilangkan index.php di menu config.  Untuk kedepannya kita tida perlu mengetik index.php. Tetapi kalo sudah dihapus indexnya jangan lupa  di setting mod_rewritenya dengan membuat file baru dengan nama .htaccess. 
![7](https://user-images.githubusercontent.com/62319228/88361398-0d04c080-cda3-11ea-8394-9744084842c3.png)
![8](https://user-images.githubusercontent.com/62319228/88361399-0d9d5700-cda3-11ea-84b6-d719b63136eb.png)

Sesudah membuat .htaccess dan menghilangkan index.php, langkah selanjutnya ke menu autoload untuk menambahkan library dan helper sperti [email, session, database’] untuk library dan [url, file, security] untuk helper...

![9](https://user-images.githubusercontent.com/62319228/88361400-0e35ed80-cda3-11ea-8717-af60cbe38d3f.png)

![10](https://user-images.githubusercontent.com/62319228/88361401-0ece8400-cda3-11ea-8c37-a5fe237308ba.png)

Langkah selanjutnya kita membuat controlernya.Dengan membuka routes dan menganti setting routes dengan ‘auth’ Authentication.

![11](https://user-images.githubusercontent.com/62319228/88363434-3ffe8280-cdaa-11ea-93b2-25fe8e08e4c8.png)

Lalu buat folder baru di menu controler yaitu. Dengan nama auth.

![12](https://user-images.githubusercontent.com/62319228/88361403-0fffb100-cda3-11ea-8527-005f18689d9e.png)

Dan membuat controler Login, Registration dan Logout seperti dibawah ini.
![13](https://user-images.githubusercontent.com/62319228/88361405-10984780-cda3-11ea-8fff-d4175e7d30fa.png)

![14](https://user-images.githubusercontent.com/62319228/88361406-1130de00-cda3-11ea-85c3-22b794039340.png)

Controler registration.
![15](https://user-images.githubusercontent.com/62319228/88361408-11c97480-cda3-11ea-89cd-45447ccd41b9.png)

![16](https://user-images.githubusercontent.com/62319228/88361410-12620b00-cda3-11ea-947b-ff3949b32943.png)

Controler Logout.

![17](https://user-images.githubusercontent.com/62319228/88361412-12faa180-cda3-11ea-9dc2-a61415cb8c5a.png)

Sesusah kita buat ke menu controler langkah selanjutny buat ke menu view. Tambahkan folder baru ‘auth’ yang didalamnya terdapat masing-masing file  yaitu login dan registration.
View Login
![18](https://user-images.githubusercontent.com/62319228/88361414-13933800-cda3-11ea-9153-a851103fc279.png)

![19](https://user-images.githubusercontent.com/62319228/88361416-142bce80-cda3-11ea-8d64-41367724bcbc.png)

View Registration.
![20](https://user-images.githubusercontent.com/62319228/88361420-14c46500-cda3-11ea-80ba-d8cfd632bc51.png)

![21](https://user-images.githubusercontent.com/62319228/88361422-155cfb80-cda3-11ea-8f5d-5c03bb12d8a0.png)

Sesudah membuat dan mengedit controler dan tampilan viewnya. Maka tampilan login dan registration akan seperti ini.
![22](https://user-images.githubusercontent.com/62319228/88361423-155cfb80-cda3-11ea-9b47-ac7bb2b65c21.png)

![23](https://user-images.githubusercontent.com/62319228/88361426-18f08280-cda3-11ea-9d45-cd8b5dd5d2c6.png)

Jika kita tidak memasukan apapun di menu registration maka akan diberitahukan harus mengisi data-data seperti nama, email, dan paswoord.
![24](https://user-images.githubusercontent.com/62319228/88361427-1a21af80-cda3-11ea-8569-a0086cd90b47.png)

Step #3. Membuat user registration.
Step ke3 membuat database  untuk mengisi data yang ada di menu Registration dan Login.
Disini saya membuat 2 database. Database pertama yaitu user yang isinya ada beberapa tabel didalamnya ada id, name, email, password, image, role_id, is_active dan date_created, dan untuk database ke yang kedua (user_role) Saya membuat 2 tabel yaitu ‘id dan role.
Untuk tampilan setting database user.
![25](https://user-images.githubusercontent.com/62319228/88361430-1beb7300-cda3-11ea-8466-068aa78d67e2.png)

Untuk tampilan setting database user_role.
![26](https://user-images.githubusercontent.com/62319228/88361434-1d1ca000-cda3-11ea-9f63-cb05eb03f9ed.png)

Sesudah membuat databasenya yaitu dengan nama uad_login dan dua tabel user dan user_role.
Dan saya sudah membuat tampilan view registration dan view login. Maka jika kita membuat satu akun di menu register akan terhubung ke databasenya.
Contoh saya disini membuat akun dengan nama saya.
![27](https://user-images.githubusercontent.com/62319228/88361341-ee062e80-cda2-11ea-9558-5616ded37c63.png)

Dan sesudah membuat 1 akun, lalu klik tombol register maka akun yang saya buat akan masuk ke database.
Dan sesudah membuat akun maka akan diarahkan ke menu login.

![28](https://user-images.githubusercontent.com/62319228/88361344-f2cae280-cda2-11ea-897f-da7264523fc8.png)

Sekarang tampilan pada databasenya sudah masuk data yang tadi barusan kita buat.
![29](https://user-images.githubusercontent.com/62319228/88361345-f3fc0f80-cda2-11ea-9247-b33e6e36682e.png)

Dan jika kita membuat data yang sama contoh email sudah dipakai sebelumnya maka database akan menolak, dikarenakan email sudah tersebut sudah digunakan.
Contoh saya membuat akun dengan email yang sama.
![30](https://user-images.githubusercontent.com/62319228/88361348-f5c5d300-cda2-11ea-9f9d-934873aceab4.png)

Langkah selanjutnya membuat menu user di menu controler untuk menampilkan ke halaman login.
![31](https://user-images.githubusercontent.com/62319228/88361350-f6f70000-cda2-11ea-985d-5ea41dd03ddc.png)

Sesudah membuat menu controler yang isi filenya berisi user, maka langkah selanjutnya membuat menu view yang didalamnya folder user yang didalamnya membuat file index. Untuk menampilan ke halaman login.
![32](https://user-images.githubusercontent.com/62319228/88361354-f78f9680-cda2-11ea-9e2f-5fb693404904.png)

Sesudah semuanya membuat data user. Langkah selanjutnya kita login dari data yang seblumnya sudah di buat.
![33](https://user-images.githubusercontent.com/62319228/88361356-f8c0c380-cda2-11ea-9d84-6da33f054aad.png)

Sesudah login dan memasukan data yang sudah dibuat makan tampilan data user..
Sekarang saya sudah bisa masuk ke login dengan data yang tadi saya buat.

![34](https://user-images.githubusercontent.com/62319228/88361358-f9595a00-cda2-11ea-994d-c4938501eb8a.png)

Sekarang kita juga bisa menambahkan beberapa data akun sesuai yang kita inginkan dengan register akun, lalu data sudah bisa di gunakan.
Kita akan membuat satu user tambahan.
Disini saya membuat 1 akun user, dengan data yang berbeda.
![35](https://user-images.githubusercontent.com/62319228/88361361-f9f1f080-cda2-11ea-84b1-efc810041e63.png)

Maka data tersebut sudah tersedia dan bisa login. Ke menu login page.
Dan data sudah masuk ke database, sekarang database memiliki 2 akun yang berbeda.
![36](https://user-images.githubusercontent.com/62319228/88361363-fb231d80-cda2-11ea-94cc-2b7505e90361.png)

Sekarang kita coba login kembali dengan akun yang berbeda.
![37](https://user-images.githubusercontent.com/62319228/88361366-fbbbb400-cda2-11ea-8480-2fa23171ddab.png)

Sudah masuk akun yang barusan saya buat, dengan data yang berbeda.
![38](https://user-images.githubusercontent.com/62319228/88361368-fcece100-cda2-11ea-8ab4-1be515d9e488.png)

Dan sekarang kita coba delete data yang sudah dibuat seblumnnya. Dikarenakan ini fiturnya cuma user maka saya menghapus dengan cara manual yaitu dengan menghapus di databasenya.
Disini saya coba menghapus menghapus data Rian.
![39](https://user-images.githubusercontent.com/62319228/88361372-fe1e0e00-cda2-11ea-86c5-b068e81de0b0.png)

Sekarang data Rian sudah dihapus jadi ketika kita login di menu Login Page akan ditolak atau data tersebut sudah tidak ada
![40](https://user-images.githubusercontent.com/62319228/88361383-037b5880-cda3-11ea-9823-99205bfe7343.png)
	
Mari kita coba login dengan data Rian.
![41](https://user-images.githubusercontent.com/62319228/88361385-05451c00-cda3-11ea-955a-d573bbe45e80.png)

Keterangan :
Maka sudah tidak bisa login dikarenakan data yang bernama Rian sudah terhapus...
