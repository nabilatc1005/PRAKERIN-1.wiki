holla! kali ini kita aka membuat tugas tentang hak akses dan subnetting
1. buatlah user dengan divisinya masing masing dan buat 5 file disetiap foldernya dengan permission yang telah ditentukan!

divisi Teach_Lead_databese
1. masukkan user terlebih dahulu dengan perintah _**useradd**_


2. masukkan folder dengan perintah _**mkdir nama folder**_


3. masukkan grup dengan perintah _**groupadd**_

 
4. gabungkan ketiganya dengan perintah _**usermod -a nama user -d nama folder -G nama group**_


5. untuk mengecek gunakan perintah _**cat /etc/group**_


6. setelah itu kita masuk ke cd nya dengan perintah _**cd Databese-Management**_ dan buatlah 5 file dengan basis text


7. lalu kita ubah permissionnya dengan perintah _**chmod xxx nama file**_


8. kita ubah kepemilikannya dengan perintah _**chown -R namauser:namauser /home/namauser/nama folder


9. lalu kita cek dengan perintah _**ls -lah**_


10. kita gunakan user lain untuk menguji 


11. bisa dilihat bahwa ada tulisan unwritable yang artinya tidak bisa dimenulis

 