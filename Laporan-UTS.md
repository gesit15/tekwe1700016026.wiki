1. Pertama-pertama Instalasi Angular terlebih dahulu caranya ketik **ng new buku-alamat** pada command line (cmd) NodeJs jika menggunakan Windows seperti berikut lalu ketik **Y**
![image](https://user-images.githubusercontent.com/62542630/80102194-a2be6300-859c-11ea-97f8-9cb3c020a116.png)

2. nanti akan muncul pertanyaan _Which stylesheet format would you like to use?_ Pilihlah CSS agar style desainnya menggunakan CSS.
![image](https://user-images.githubusercontent.com/62542630/80102462-f2049380-859c-11ea-8329-6f219ce325c4.png)

3. setelah selesai maka aka nada folder baru bernama buku-alamat. Masuk kedalam folder dengan cmd
Caranya cd buku-alamat setelah itu masuk ke server dengan cara ng serve seperti gambar berikut
![image](https://user-images.githubusercontent.com/62542630/80102532-12345280-859d-11ea-93da-1146842012a0.png)

4. setelah Compiled successfully. Buka browser lalu masuk localhost:4200. 
![image](https://user-images.githubusercontent.com/62542630/80102637-3ee86a00-859d-11ea-96fc-d432c80bd0d6.png)

5. File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:
•	app-routing-module.ts untuk mengatur navigasi.
•	app.component.css untuk membuat style desain user interface
•	app.component.html untuk membuat desain user interface.
•	app.component.spec.ts
•	app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
•	app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.
![image](https://user-images.githubusercontent.com/62542630/80102708-5a537500-859d-11ea-854b-d443f4cba2c7.png)

6. selanjutnya Memasang Template, pada kesempatan ini kita dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen.
Cara memasangnya dengan perintah 
![image](https://user-images.githubusercontent.com/62542630/80102753-6e977200-859d-11ea-8137-f57eb4ab9434.png)
Pastikan terminal sudah masuk ke folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.

7. Lalu akan muncul pilihan tema dan pilihlah sesuai selera kemudian klik enter > pilih Yes > kemudian pilih Yes lagi
![image](https://user-images.githubusercontent.com/62542630/80102798-7d7e2480-859d-11ea-8a74-b8f7da3b26cb.png)


Langkah selanjutnya yaitu mengedit Template yang sudah kita download tadi, caranya 
8. kita buka file app.module.ts dan import material desain seperti pada program di bawah ini.
![image](https://user-images.githubusercontent.com/62542630/80103056-d352cc80-859d-11ea-8708-b2c77d073e2f.png)

9. Pada file app.component.html , ketikkan perintah seperti gambar di bawah ini.
![image](https://user-images.githubusercontent.com/62542630/80103089-dea5f800-859d-11ea-9c65-19ee8146bd6b.png)

10. Selanjutnya membuat UI desingen catanya, Tambahkan CSS pada file app.component.css dengan kode berikut ini:  
![image](https://user-images.githubusercontent.com/62542630/80103216-14e37780-859e-11ea-9706-45e600d2d761.png)

11. Tambahkan modul komponen Button pada app.module.ts 
![image](https://user-images.githubusercontent.com/62542630/80103377-583de600-859e-11ea-99c3-be4fdc741cea.png)

12. Selanjutnya Tambahkan button pada app.component.html didalam Toolbar 
![image](https://user-images.githubusercontent.com/62542630/80103531-920eec80-859e-11ea-8baa-f1fa9e4872d2.png)

13. Selanjutnya membuat Card Daftar Alamat, caranya dengan  Memasukkan komponen Card, List, dan Icon kedalam app.module.ts seperti gambar berikut
![image](https://user-images.githubusercontent.com/62542630/80103878-d8b11680-859f-11ea-9bb7-698b242432d7.png)

14. Selanjutnya desain card pada app.component.html. simpan gambar pada folder src/assets. Simpan dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![image](https://user-images.githubusercontent.com/62542630/80104417-4447b380-85a1-11ea-9e28-dc1c0453b553.png)

15. Langkah selanjutnya membuat list menu, caranya dengan  memasukkan MatListModule kedalam app.module.ts. 
![image](https://user-images.githubusercontent.com/62542630/80104500-7527e880-85a1-11ea-86e8-8359e63d3d42.png)

16. Selanjutnya kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:
![image](https://user-images.githubusercontent.com/62542630/80105941-69d5bc80-85a3-11ea-8458-a4a27feb947f.png)

17. Selanjutnya membuat Dialog penambahan Alamat, caranya Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![image](https://user-images.githubusercontent.com/62542630/80106103-9d184b80-85a3-11ea-9893-742811b74ba2.png)

18. Selanjutnya Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut. 
![image](https://user-images.githubusercontent.com/62542630/80106140-a9040d80-85a3-11ea-8eea-b215c585087c.png)
Lalu tunggu sampai Lalu tunggu sampai 
![image](https://user-images.githubusercontent.com/62542630/80106165-b4573900-85a3-11ea-9988-2129335b5e50.png)

19. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
![image](https://user-images.githubusercontent.com/62542630/80106771-77d80d00-85a4-11ea-9853-751984c19db1.png)
