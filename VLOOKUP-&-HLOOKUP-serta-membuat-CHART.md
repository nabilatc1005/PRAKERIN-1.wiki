Vlookup dan Hlookup merupakan bagian dari fungsi Lookup. Lookup digunakan untuk mencari nilai pada baris atau kolom Tertentu. Vlookup digunakan untuk mencari nilai dalam bentuk vertikal, sesuai dengan awalan huruf V yang merupakan singkatan dari Vertikal/tegak Lurus. Sedangkan Hlookup yang berawal Huruf H digunakan untuk mencari nilai dalam bentuk baris /horizontal.

**#Pembahasan Vlookup**

Penggunan istilah vertikal pada VLOOKUP digunakan untuk merujuk pada bentuk tabel referensi yang digunakan, dimana judul kolomnya terletak dibagian atas dan data-datanya tersusun ke bawah secara vertikal.
**Untuk penulisan Fungsi VLOOKUP, Formula bakunya adalah:**

`=VLOOKUP(lookup_value,table_array, col_index_num,[range_lookup])`

Atau bisa juga dibaca seperti ini:

`=VLOOKUP (nilai_kunci, tabel_data, nomor_kolom,tipe_data)`

Penjelasan dari fungsi VLOOKUP diatas

* Nilai_kunci: merupakan nilai yang diajukan untuk membaca tabel referensi. Nilai kunci harus ada pada tabel yang akan disi maupun pada tabel referensi.
* Tabel_data: merupkan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu/referensi yang akan dibaca. range pada tabel data berisikan data-data yang digunakan untuk mengisi  hasil yang diharapkan. Saat anda mengambil tabel_data, pastkan anda tidak menyertakan judul kolomnya.
* Nomor_kolom: merupakan nomor urut kolom untuk pembacaan tabel referensi, dimulai dari kolom paling kiri. Dimulai dengan index ke satu atau nomor 1 , dan seterusnya.
* Tipe data: untuk tipe data ada 2 Jenis, yaitu: True  digunakan jika nilai datanya tidak pasti atau berada range tertentu dan tipe data False digunakan jika nilai datanya itu pasti.
Tipe data TRUE, bisa juga digantikan dengan angka 1, Sedangkan angka 0 untuk tipe data FALSE. Bila penulisan tipe_data ini tidak anda gunakan/hilangkan. Maka otomatis fungsi Vlookup yang anda gunakan mengacu pada tipe Data True.

contoh penggunaan formula  Vlookup dan Hlookup

1. menghitung gaji pokok
Bentuk penulisan fungsi nya sama dengan yang dijelaskan sebelumnya, yaitu `=VLOOKUP(lookup_value,table_array,col_index_num)`.

untuk cara menghitungnya lihat pada gambar dibawah ini:
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/v_hlookup/Screenshot_1.png)
caranya:
kita masukan formula =VLOOKUP( pada cell D5, lalu klik pada cell B5. kemudian drag dari cell B14 hingga Cell E16 dan setelah itu tambahkan tutup kurung lalu enter. untuk cell lainnya pada bagian gaji pokok bisa kita drag dari cell D5 hingga D9.

2. menghitung tunjangan
untuk menghitung tunjangan gunakan formula =VLOOKUP( pada cell E5,lalu klikk pada cell B5. kemudian drag dari cell B14 hingga Cell E16 dan setelah itu tambahkan tutup kurung lalu enter. 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/v_hlookup/Screenshot_2.png)

3. menghitung Transportasi
untuk menghitung transportasi gunakan formula =VLOOKUP( pada cell F5,lalu klikk pada cell B5. kemudian drag dari cell B14 hingga Cell E16 dan setelah itu tambahkan tutup kurung lalu enter. 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/v_hlookup/Screenshot_3.png)

4. menghitung total gaji
untuk menghitung total gaji gunakan formula `=SUM(D5:F5)`
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/v_hlookup/Screenshot_4.png)

5. menghitung pajak 
untuk menghitung pajak gunakan formula =HLOOKUP( pada cell H5,lalu klikk pada cell B5. kemudian drag dari cell G13 hingga Cell H14 dan setelah itu tambahkan tutup kurung lalu enter. jangan lupa kalikan dengan gaji pokok atau cell D5
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/v_hlookup/Screenshot_5.png)

6. Menghitung gaji bersih
untuk menghitung gaji bersih gunakan formula `=SUM(G5-H5)` 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/v_hlookup/Screenshot_6.png)

# membuat chart
1. select dari cell B3 hingga I10
2. cari pada tools insert,kemudian pilih recomended charts
3. jika sudah,inilah hasilnya
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/v_hlookup/Screenshot_10.png)