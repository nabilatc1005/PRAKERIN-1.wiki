holla! kali ini kita aka membuat tugas tentang hak akses dan subnetting
1. buatlah user dengan divisinya masing masing dan buat 5 file disetiap foldernya dengan permission yang telah ditentukan!

divisi Teach_Lead_databese
1. masukkan user terlebih dahulu dengan perintah _**useradd**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_1.png)

2. masukkan folder dengan perintah _**mkdir nama folder**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_2.png)

3. masukkan grup dengan perintah _**groupadd**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/3.png)
 
4. gabungkan ketiganya dengan perintah _**usermod -a nama user -d nama folder -G nama group**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_3.png)

5. untuk mengecek gunakan perintah _**cat /etc/group**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_4.png)

6. setelah itu kita masuk ke cd nya dengan perintah _**cd Databese-Management**_ dan buatlah 5 file dengan basis text
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_5.png)

7. lalu kita ubah permissionnya dengan perintah _**chmod xxx nama file**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_6.png)

8. kita ubah kepemilikannya dengan perintah _**chown -R namauser:namauser /home/namauser/nama folder
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_16.png)

9. lalu kita cek dengan perintah _**ls -lah**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_17.png)

10. kita gunakan user lain untuk menguji 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_12.png)

11. bisa dilihat bahwa ada tulisan unwritable yang artinya tidak bisa dimenulis
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/user%20grup%20other/Screenshot_8.png)


2. tentukan subnet untuk 120 orang!

IP Address     : 192.168.43.1/25
Rumus          : 2^6(32-25)= 2^7=128
Broadcast      : 192.168.43.126
Network        : 192.168.43.0
Host Min       : 192.168.43.1
Host Max       : 192.168.43.126
Range IP Valid : 192.168.43.1-192.168.43.126
Subnetmask     : 255.255.255.128