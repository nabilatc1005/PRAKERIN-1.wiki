Fungsi COUNTIF adalah Fungsi Excel yang digunakan untuk mencacah/menghitung jumlah sel berdasarkan pada syarat/kriteria tunggal. Jadi, Rumus COUNTIF digunakan untuk menghitung jumlah sel pada sebuah range data yang memenuhi kriteria atau syarat tunggal yang kita tentukan. Fungsi ini dapat digunakan sebagai rumus excel untuk menghitung jumlah data yang sama, menghitung jumlah cell yang terisi, menghitung sel yang berisi teks tertentu, atau menghitung jumlah angka namun dengan kriteria tertentu, dll. Misal menghitung sel yang berisi kata "apel", menghitung sel yang berisi angka diatas 50, dan lain sebagainya.

### `COUNTIF(Range; Kriteria)`

* RANGE merupakan sekelompok cell yang akan dihitung jumlah data nya.
* CRITERIA merupakan kriteria/syarat/kondisi yang ditentukan, atau bisa juga disebut sebagai syarat data yang akan dihitung jumlah nya.

CONTOH:
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/diskon/Screenshot_28.png)

`=COUNTIF(C2:C8;80) Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai 80.`

`=COUNTIF(C2:C8;">80") >Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai lebih dari 80.`

`=COUNTIF(C2:C8;"<80") Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai kurang dari 80.`

Catatan : Saat menggunakan rumus COUNTIF , kriteria teks atau kriteria apapun yang mencakup simbol ekspresi logika atau matematika harus disertakan dalam tanda kutip ganda ("..."). Jika kriteria adalah numerik, maka tanda kutip ganda tidak diperlukan.