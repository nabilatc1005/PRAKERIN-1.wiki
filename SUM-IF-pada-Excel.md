Fungsi SUMIF digunakan untuk melakukan penjumlahan bersyarat pada microsoft excel. Fungsi excel ini termasuk dalam kelompok fungsi Math & Trig (Mathematics and Trigonometri). Fungsi atau rumus Sumif digunakan sebagai rumus penjumlahan dengan sebuah kriteria atau untuk menjumlahkan nilai sebuah range yang memenuhi syarat tertentu.
Penjelasan sintaksis Fungsi SUMIF :

* Range
Merupakan Range data dimana pada range ini kriteria akan diterapkan. Sel di setiap rentang ini harus berbentuk angka atau nama range, array, atau referensi yang berisi angka. Sel kosong (blank cell) atau nilai teks akan diabaikan.
* Kriteria
Merupakan kriteria yang akan diterapkan pada argumen Range. Kriteria ini akan menentukan sel mana saja yang akan dijumlahkan. Kriteria dapat berupa angka, ekspresi logika, referensi sel, teks, atau fungsi yang menentukan sel mana pada argument Range yang akan ditambahkan.
* Sum_range
Argumen ini bersifat opsional. Jika range data yang akan dijumlahkan berbeda dengan range data dimana kriteria diterapkan maka range data yang akan dijumhlakan tersebut ditulis pada bagian ini. Jika arugumen ini diisi maka range data inilah yang akan dijumlahkan. Jika argumen sum_range ini dihilangkan atau tidak diisi, Excel akan menjumlahkan sel yang ditentukan di argumen range (sel yang sama di mana kriteria diterapkan)

![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/sumif/Screenshot_1.png])

* =SUMIF(K2:K8;100) Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai 100 pada range K2:K8.

* =SUMIF(K2:K8;">"&100) Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai lebih dari 100 pada range K2:K8.

* Angka yang lebih dari 100 pada range K2:K8 adalah 200+300+200 = 700

* =SUMIF(K2:K8;"<"&100) Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai kurang dari 100 pada range K2:K8.

* Angka yang kurang dari 100 pada range K2:K8 adalah 50+50 = 100
