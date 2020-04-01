1. pertama buka command prompt untuk menjalankan proyek yang sudah di buat sebelumnya
![image](https://user-images.githubusercontent.com/62319661/78170664-7d4aa780-747d-11ea-984c-5c4da82e2fe1.png)

2. edit tampilan awal di file app.component.html dengan menambahkan navigasi home, student dan teacher
![image](https://user-images.githubusercontent.com/62319661/78170074-9bfc6e80-747c-11ea-871a-7869e976993a.png)

3. kemudian buka gitbash di folder proyek sebelumnya dan buat 3 page baru untuk navigasi di website dengan perintah ng generate component pages/"nama navigasi" --module=app. jika berhasil maka  folder page yang berisikan folder navigasi akan otomatis muncul di folder app
![image](https://user-images.githubusercontent.com/62319661/78167892-6c983280-7479-11ea-8331-48bf34f72ea5.png)
![image](https://user-images.githubusercontent.com/62319661/78168092-97828680-7479-11ea-856a-96948391c28b.png)

4. kemudian pada file app.module.ts tambahkan component dari page yang baru di buat tadi
![image](https://user-images.githubusercontent.com/62319661/78168526-4d4dd500-747a-11ea-8e67-45e86f7028da.png)

5. agar navigasi bisa berjalan sesuai tampilannya maka kita atur routing nya pada file app.routing.module.ts
![image](https://user-images.githubusercontent.com/62319661/78168820-c1887880-747a-11ea-820e-93db21beec71.png)

6. untuk mengarahkan navigasi ke halamannya masing-masing maka kita tambahkan routerLink pada masing-masing navigasi di file app.component.html 
![image](https://user-images.githubusercontent.com/62319661/78169408-89ce0080-747b-11ea-926e-8193ad66a629.png)
![image](https://user-images.githubusercontent.com/62319661/78169631-e3362f80-747b-11ea-9fbf-4377539a956d.png)
![image](https://user-images.githubusercontent.com/62319661/78169780-255f7100-747c-11ea-8f89-4be98e049865.png)
![image](https://user-images.githubusercontent.com/62319661/78169819-3314f680-747c-11ea-8b8f-3364d1f091c9.png)

 


 


