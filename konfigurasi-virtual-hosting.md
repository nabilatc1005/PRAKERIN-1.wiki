assalamualaikum teman teman kali ini kita bakal mengkonfigurasi tenrtang virtual hosting
Hosting virtual adalah metode hosting beberapa nama domain pada satu server. Ini memungkinkan satu server untuk berbagi sumber dayanya, seperti siklus memori dan prosesor, tanpa memerlukan semua layanan yang disediakan untuk menggunakan nama host yang sama.

langkah langkah 
1. buka file/etc/hosts lalu masukkan ip untuk nama domainnya 

2. buat folder baru degan perintah _**mkdir -p /var/www/namafolder.com/public_html

3. ubahah hak aksesnya menjadi 755

4. masuk kedalam cd /var/www/namafolder.com/public_html 

5. buatlah sebuah file dengan perintah _**touch namafile.html**_

6. masuk kedalam file lalu ketikkan sesuatu dalam file tsb 

7. keluar dengan file dengan perintah _**cd ..**_

8. masuk ke cd sites-available

9. copy file 000-default.conf ke nama file kita

10. lalu buka file yang sudah kita copy

11. isilah file tsb menjadi seperti ini jika sudah save

12. copy file 1 ke file 2

13. buka dan isilah file tsb menajadi seperti ini 

14. kemudian kita aktifkan virtual host dengan perintah _**a2ensite namafile**_

15. kita tes menggunakan ip yang tadi kita masukan file etc/hosts

