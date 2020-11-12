assalamualaikum gais! kali ini saya akan memberi tahu cara mengubah kepemilikan folder dengan perintah _**chown**_. yuk langsung ke langkah langkahnya!

1. masuk ke dalam folder menggunakan perintah _**cd nama folder**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/ch.png)

2. untuk mengubah kepemilikan folder kita gunakan perintah _**chown -R nama user:nama user /home/namaroot/nama folder**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/ch1.png)

3. untuk mengeceknya kita ketikkan perintah _**ls -lah**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/ch2.png)

4.untuk mengujinya,kita login menggunakan user lain
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/ch3.png)

5. masuk ke folder yang telah kita ganti kepemilikannya,bisa dilihat bahwa user lain tidak bisa mengakses folder ini karena bukan user dari folder tersebut dan mengubah mode bagi UGO pada materi sebelumnya. dibawah ini terlihat unwritable (artinya kita tidak bisa menulis di dalam folder ini)
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/ch4.png)
