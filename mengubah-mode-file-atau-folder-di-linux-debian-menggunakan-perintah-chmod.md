assalamualaikum gais! kali ini kita bakal mengubah mode file atau folder dengan perintah chmod. yuk langsung ke langkah langkahnya!

1. masuk ke dalam folder terlebih dahulu dengan perintah _**cd nama folder**_

2. cek  file di dalam flder tersebut dengan perintah _**ls -lah**_ perhatikan modenya 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/3.png)

3. ketikkan perintah _**chmod 777 namafile.txt**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/bis1.png)

4. jika sudah terganti modeny,akan seperti jadinya 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/bis2.png)

5. sekarang kita cek menggunakan user yang lain menggunakan folder  humas dengan perintah _**su nama user**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/su.png)

6. bisa kita lihat bahwa file ini tidak bisa di edit karena sudah kita ubah modenya dan dibawah ini terdapat tulisan permission denied yang berarti tidak dizinkan untuk membuka file tsb
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/su1.png)