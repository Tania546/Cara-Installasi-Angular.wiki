1. Cara membuat navigasi pada angular caranya pertama on server terlebih dahulu dengan cara buka cmd, lalu tuliskan perintah  **ng serve**
![image](https://user-images.githubusercontent.com/62320821/78162507-28a12f80-7471-11ea-9db3-01c7d16f2f3d.png)

2. Setelah itu masuk localhost:4200 untuk menampilkan project yang akan kita buat sebelumnya
![image](https://user-images.githubusercontent.com/62320821/78162650-5dad8200-7471-11ea-8c74-8b8726d51011.png)

3. Selanjutnya buka file project kita yang ada pada directory user, lalu klik kanan pilih git bash
![image](https://user-images.githubusercontent.com/62320821/78162927-cac11780-7471-11ea-87ac-e1116094a730.png)
![image](https://user-images.githubusercontent.com/62320821/78163558-c2b5a780-7472-11ea-99b5-3989bed20c6d.png)

4. Setelah itu buka Sublimate text/notepad++, lalu edit project app.component yang terdapat pada folder src, seperti gambar di bawah 
![image](https://user-images.githubusercontent.com/62320821/78166712-699c4280-7477-11ea-98ec-e16062d50bb7.png)

5. Lalu buka app.module.ts lalu copy bagian import yang nanti kita ekspor pada bagian Routing
![image](https://user-images.githubusercontent.com/62320821/78164940-c3e7d400-7474-11ea-8969-d9f718ac61ee.png)

6. Apabila sudah maka kita lanjut ke app-routing module, buat { path: 'home',component:HomeComponent }, { path:'student',
component:StudentComponent }, { path:'teacher', component:TeacherComponent} 
![image](https://user-images.githubusercontent.com/62320821/78165350-66a05280-7475-11ea-9179-aec2b8278852.png)

7. Setelah itu buka file Halaman-utama.html, lalu hubungkan dengan file home
![image](https://user-images.githubusercontent.com/62320821/78166233-a74c9b80-7476-11ea-8fb9-4886bcd2f39e.png)

8. Kemudian isi per link bisa di isikan pada file teacher.component.html / home.component.html / student.component.html terserah kita isinya apa. contoh seperti gambar dibawah 
![image](https://user-images.githubusercontent.com/62320821/78167259-635a9600-7478-11ea-952e-924b2a33c4e1.png)

9. Kemudian lihat hasilnya pada browser pada **localhot:4200**
![image](https://user-images.githubusercontent.com/62320821/78167486-c2b8a600-7478-11ea-8964-ea5606f8b146.png)
![image](https://user-images.githubusercontent.com/62320821/78167656-027f8d80-7479-11ea-81bd-5563ab8c754a.png)





