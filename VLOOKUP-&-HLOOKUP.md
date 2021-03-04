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
