1. Pertama-pertama Instalasi Angular terlebih dahulu caranya ketik **ng new buku-alamat** pada command line (cmd) NodeJs jika menggunakan Windows seperti berikut lalu ketik **Y**
![image](https://user-images.githubusercontent.com/62542630/80102194-a2be6300-859c-11ea-97f8-9cb3c020a116.png)

2. nanti akan muncul pertanyaan _Which stylesheet format would you like to use?_ Pilihlah CSS agar style desainnya menggunakan CSS.
![image](https://user-images.githubusercontent.com/62542630/80102462-f2049380-859c-11ea-8329-6f219ce325c4.png)

3. setelah selesai maka aka nada folder baru bernama buku-alamat. Masuk kedalam folder dengan cmd
Caranya cd buku-alamat setelah itu masuk ke server dengan cara ng serve seperti gambar berikut.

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

20. Selanjutnya kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts. 
![image](https://user-images.githubusercontent.com/62542630/80106909-a9e96f00-85a4-11ea-9860-2fa73257e304.png)

21. Selanjutnya kita buat dialog tambah alamatnya caranya dengan  menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html
![image](https://user-images.githubusercontent.com/62542630/80106992-c5ed1080-85a4-11ea-978a-2cc701976960.png)

22. Selanjutnya berikan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![image](https://user-images.githubusercontent.com/62542630/80107203-fd5bbd00-85a4-11ea-8d7e-9d169713187f.png)

23. Selanjutnya Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![image](https://user-images.githubusercontent.com/62542630/80107280-16646e00-85a5-11ea-92cc-32b8d75a4c08.png)

Selanjutnya membuat Dialog detail almat
Catanya 
24. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal. Dengan cara 
![image](https://user-images.githubusercontent.com/62542630/80107652-8f63c580-85a5-11ea-8b79-148ea44d103d.png)

25. Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
![image](https://user-images.githubusercontent.com/62542630/80107706-9f7ba500-85a5-11ea-9896-741929558fc7.png)

26. Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts, lalu tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog
![image](https://user-images.githubusercontent.com/62542630/80107780-bae6b000-85a5-11ea-9b3e-f11293b8cfed.png)

27. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
![image](https://user-images.githubusercontent.com/62542630/80107933-ebc6e500-85a5-11ea-8d5c-4554a2c129c0.png)

Membuat Dialog Konfirmasi Hapus Data
28. membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. 
![image](https://user-images.githubusercontent.com/62542630/80107975-f6817a00-85a5-11ea-803f-90c120f7037d.png)

29. selanjutnya Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts
![image](https://user-images.githubusercontent.com/62542630/80108018-0731f000-85a6-11ea-9c65-77278d42e616.png)

30. lalu beri kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![image](https://user-images.githubusercontent.com/62542630/80108108-203aa100-85a6-11ea-8d69-a023a8bf46a7.png)

31. lalu menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol hapus 
![image](https://user-images.githubusercontent.com/62542630/80108161-3183ad80-85a6-11ea-93aa-c90b6ab737af.png)

Membuat Dialog Edit Data
Selanjutnya membuat dialog edit data, caranya bagaimana?
Berikut ini caranya 
32. kita akan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Setelah selesai download, maka Ekstrak dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api
![image](https://user-images.githubusercontent.com/62542630/80108210-3fd1c980-85a6-11ea-94a5-978f3be71757.png)

33. selanjutnya kita atur koneksi http angularnya pada app.module.ts seperti berikut
![image](https://user-images.githubusercontent.com/62542630/80108285-524c0300-85a6-11ea-9af4-ddb7978accdd.png)

34. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut
![image](https://user-images.githubusercontent.com/62542630/80108316-5a0ba780-85a6-11ea-809b-8b736887321d.png)

35. Tuliskan kode berikut ini pada file api.service.ts.
![image](https://user-images.githubusercontent.com/62542630/80108363-68f25a00-85a6-11ea-82d2-0d33330276a6.png)

36. Selanjutnya membuat fungsi pada api.service.ts. caranya sebagai berikut
![image](https://user-images.githubusercontent.com/62542630/80108390-6f80d180-85a6-11ea-8483-71634d04c841.png)

37. Setelah itu, memanggil data pada server melalui komponen app.component.ts. catanya sebagai berikut.
![image](https://user-images.githubusercontent.com/62542630/80108408-77407600-85a6-11ea-8003-f9f58b739e31.png)

38. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut apabila sudah benar maka akan seperti berikut 
![image](https://user-images.githubusercontent.com/62542630/80108465-845d6500-85a6-11ea-9b7f-961620339e12.png)

Menyediakan Data pada API
Langkah selanjutnya membuat database yang akan di tampilkan nanti, caranya sebagai berikut :
39. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat, dan table dengan nama alamat seperti gambar berikut, apabila sudah selesai maka insertkan script brikut INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (001, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
![image](https://user-images.githubusercontent.com/62542630/80108495-8de6cd00-85a6-11ea-994d-6d0cfc7819dc.png)

40. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database
![image](https://user-images.githubusercontent.com/62542630/80108535-9939f880-85a6-11ea-8774-9bc18db93d03.png)

41. Berikutnya buka file application/controllers/Api.php, lalu masukkan script seperti d bawah ini. underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET 
![image](https://user-images.githubusercontent.com/62542630/80108807-e9b15600-85a6-11ea-842e-88751d06faef.png)

Menampilkan Data pada Aplikasi Angular
42. update file api.service.ts sehingga menjadi seperti kode berikut:
![image](https://user-images.githubusercontent.com/62542630/80108840-f59d1800-85a6-11ea-850a-c6e4af17ff6f.png)

43. selanjutnya Update file app.component.ts.
![image](https://user-images.githubusercontent.com/62542630/80108861-fc2b8f80-85a6-11ea-8a91-d932f89fa9c8.png)

44. selanjutnya untuk memeriksa maka Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser. Maka kalua sukses tampilannya akan menjadi seperti berikut
![image](https://user-images.githubusercontent.com/62542630/80108879-03eb3400-85a7-11ea-8b42-e810125d6d2e.png)

45. setelah iyu update file app.component.html sehingga seperti pada kode berikut:
![image](https://user-images.githubusercontent.com/62542630/80108904-0cdc0580-85a7-11ea-8128-6d17e12368fd.png)

46. apabila semua sudah benar maka tampilannya akan seperti berikut, tampilan ini mengambil data dari database yang tadi sudah kita buat
![image](https://user-images.githubusercontent.com/62542630/80109988-63960f00-85a8-11ea-9c58-4cfd1fc38332.png)

Menambahkan Data Baru
Sekarang kita akan membuat dialog tambah data baru untuk menyimpan data ke database. Caranya sebagai berikut :
47. buka kembali file api.service.ts lalu ubah menjadi seperti gambar berikut . fungsi simpan(data) akan mengirimkan data ke server dengan metode POST
![image](https://user-images.githubusercontent.com/62542630/80110034-71e42b00-85a8-11ea-8e40-b99a02f084aa.png)

48. setelah itu buka file tambah-alamat.component.ts. Parameter data pada fungsi simpan() diperoleh dari tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir. Ubahlah kodingannya hingga menjadi seperti gambar berikut
![image](https://user-images.githubusercontent.com/62542630/80110213-a35cf680-85a8-11ea-9fa6-915c7e7dfffe.png)

49. selanjutnya  buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini
![image](https://user-images.githubusercontent.com/62542630/80110305-bbcd1100-85a8-11ea-9cac-f76686ade69a.png)

50. tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut
![image](https://user-images.githubusercontent.com/62542630/80110349-c8ea0000-85a8-11ea-990d-c67b321d07d5.png)
Membuat List Daftar Alamat Otomatis Diperbarui
Selanjutnya membuat daftar alamat otomatis diperbarui caranya dengan buka file app.component.ts lalu tambahkan kodingan berikut 
![image](https://user-images.githubusercontent.com/62542630/80110383-d1423b00-85a8-11ea-8372-4e05dd381fb7.png)

Menampilkan Data
Selanjutnya menampilkan data 
51. sesuaiakan button yang membuka dialog detail data pada file app.component.html.
![image](https://user-images.githubusercontent.com/62542630/80110416-dd2dfd00-85a8-11ea-8ca0-b8a8449b67f2.png)

52. langkah selanjutnya buka file app.component.ts dan beri kodingan berikut
![image](https://user-images.githubusercontent.com/62542630/80110445-e4550b00-85a8-11ea-8929-89af09c1ec54.png)

53. lalu buka file detail-alamat.component.ts dan beri kodingan seperti berikut ini
![image](https://user-images.githubusercontent.com/62542630/80110575-06e72400-85a9-11ea-95bf-f72ec725a60d.png)

54. lalu selanjutnya buka file detail-alamat.component.html, dan ubah kodinagnnya menjadi seperti berikut ini 
![image](https://user-images.githubusercontent.com/62542630/80110633-15354000-85a9-11ea-9cdb-35a400821cc6.png)

Memperbarui Data
Pada langkah memperbarui data, kita akan menggunakan fungsi yang sama dengan penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data
55. buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)). 
![image](https://user-images.githubusercontent.com/62542630/80110688-267e4c80-85a9-11ea-98c0-b190a83a843e.png)

56. setelah itu ubah kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir seperti gambar berikut
![image](https://user-images.githubusercontent.com/62542630/80110710-2c742d80-85a9-11ea-8b40-9679b940f7bb.png)

57. setelah itu ubah file tambah-alamat.component.ts seperti gambar berikut 
![image](https://user-images.githubusercontent.com/62542630/80110754-385fef80-85a9-11ea-93df-b742fe240698.png)

58. selanjutnya kita juga ubah file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Lakukan seperti gambar berikut 
![image](https://user-images.githubusercontent.com/62542630/80110782-401f9400-85a9-11ea-892a-f54050ea18f1.png)

Menghapus Data
Membuat fungsi hapus data caranya 
59. Untuk membuat fungsi penghapusan data, kita perlu untuk menambahkan kodiingan pada app.component.ts. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![image](https://user-images.githubusercontent.com/62542630/80110812-4a419280-85a9-11ea-84f9-1eb3813fabb7.png)

60. Terahir Mendistribusikan Aplikasi ke Website 
Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Caranya dengan menuniskan perintah berikut ini
![image](https://user-images.githubusercontent.com/62542630/80110852-575e8180-85a9-11ea-832d-c4e57fad409d.png)

61. Perintah tersebut akan menciptakan folder dist pada proyek Angular.
Setelah itu maka akan jadi folder yang berisikan file file berikut ini, lalu pindah ke dalam file htdoc agasr bias di panggil dengan cara menuliskan perintah localhost/buku-alamat
![image](https://user-images.githubusercontent.com/62542630/80110879-5fb6bc80-85a9-11ea-8a9e-e860e6752b34.png)
