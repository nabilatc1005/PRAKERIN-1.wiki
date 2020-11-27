assalamualaikum teman teman kali ini kita bakal mengkonfigurasi tenrtang virtual hosting
Hosting virtual adalah metode hosting beberapa nama domain pada satu server. Ini memungkinkan satu server untuk berbagi sumber dayanya, seperti siklus memori dan prosesor, tanpa memerlukan semua layanan yang disediakan untuk menggunakan nama host yang sama.

langkah langkah 
1. buka file/etc/hosts lalu masukkan ip untuk nama domainnya 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_24.png)

2. buat folder baru degan perintah _**mkdir -p /var/www/namafolder.com/public_html
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_14.png)

3. ubahah hak aksesnya menjadi 755
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_15.png)

4. masuk kedalam cd /var/www/namafolder.com/public_html 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_16.png)

5. buatlah sebuah file dengan perintah _**touch namafile.html**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_17.png)

6. masuk kedalam file lalu ketikkan sesuatu dalam file tsb 
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_19.png)

7. keluar dengan file dengan perintah _**cd ..**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_20.png)

8. masuk ke cd sites-available
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_22.png)

9. copy file 000-default.conf ke nama file kita
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_23.png)

10. lalu buka file yang sudah kita copy dan isilah file tsb menjadi seperti ini jika sudah save
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_26.png)

11. kemudian kita aktifkan virtual host dengan perintah _**a2ensite namafile**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_27.png)

12. reload menggunakan perintah _**systemctl reload apache2**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_28.png)

13. kita tes menggunakan ip yang tadi kita masukan file etc/hosts/
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_29.png)
