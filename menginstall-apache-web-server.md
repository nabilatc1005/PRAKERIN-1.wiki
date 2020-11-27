assalamualaikum teman temn kali ini kita akan membahas tentang penginstallan apache web server
Server HTTP Apache atau Server Web/WWW Apache adalah server web yang dapat dijalankan di banyak sistem operasi yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP. Fungsinya adalah membuat koneksi antara server dan browser milik visitor website (Firefox, Google Chrome, Safari, dan lain-lain) sembari mengirimkan file bolak-balik (antara klien-server). Apache merupakan software lintas platform, dan karena itulah server ini dapat berfungsi baik di server Unix maupun server Windows.
keuntungan:
1. Lisensinya gratis (open source). 
2. Mempunyai perangkat lunak yang stabil dan andal. 
3. Patch keamanan yang terus diperbarui. 
4. Konfigurasi mudah.

langkah langkah penginstalan 
1. pastikan linux kita sudah tersambung ke jaringan dengan cara _**ping google.com**_

2. kemudian install paket apache web server pada server. perintah: _**apt install apache2 -y**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_1.png)

3. jika sudah,untuk mengizinkan semua koneksi (HTTP) port 80 masuk gunakan perintah: 
_**sudo iptables -A INPUT -p tcp --dport 80 -m conntrack NEW,ESTABLISHED -j ACCEPT**_
_**sudo iptables -A OUTPUT -p tcp --sport 80 -m conntrack ESTABLISHED -j ACCEPT**_

4. masukkan perintah _**netstat -tlpn**_ untuk menampilkan service
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_2.png)
 
5. cek status apache apakah tersambung atau tidak dengan perintah _**systemctl status apache2**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_4.png)

6. masuk ke _**cd /etc/apache2**_ dan masukkan perintah _**ls -lah**_ untuk menampilkan semua file beserta permissionnya
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_6.png)

7. masuk ke _**cd sites-available**_ dan masukkan perintah _**ls -lah**_ untuk menampilkan semua file besert permissionnya
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_7.png)

8. untuk menampilkan seluruh konten file dalam file 000-default.conf masukkan perintah: _**less 000-default.conf**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_8.png)

9. untuk keluar dari cd bisa menggunakan perintah _**cd ..**_
![](https://github.com/nabilatc1005/PRAKERIN-1/blob/main/git%20linux/webserver/Screenshot_10.png)
