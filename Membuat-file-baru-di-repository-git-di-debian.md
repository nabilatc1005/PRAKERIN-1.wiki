Git adalah perangkat lunak pengendali versi atau proyek manajemen kode perangkat lunak yang diciptakan oleh Linus Torvalds, yang pada awalnya ditujukan untuk pengembangan kernel Linux. Desain Git terinspirasi oleh BitKeeper dan Monotone. Fungsi utama git yaitu mengatur versi dari source code program anda dengan mengasih tanda baris dan code mana yang ditambah atau diganti. 
1. Keunggulan dari Git
-Design yang mudah dipahami
-Mendukung dalam pengembangan non-linear(pengembanganparalel)
-Sistem terdistribusi, peer to peer
-Mendukung dalam proyek besar seperti Kernel Linux
-Akses hanya menggunakan command line tanpa memerlukan client server
-Penyimpanan murni berbasis file (tidak menggunakan database/SQL)
-Open Source alias Gratis

2. Kelemahan GIT
-Tidak Optimal untuk pengembang tunggal
-Dukungan untuk Windows terbatas dibandingkan Linux

langkah langkah:
1. buatlah folder baru dengan menggunakan perintah _**mkdir nama folder**_


2. lalu masuk ke folder tsb dengan perintah _**cd nama folder**_ 


3. buatlah sebuah file menggunakan perintah _**touch nama file.txt**_


4. untuk memasukkan sebuah tulisan,gunakan perintah _**echo "tulisan" >> namafile.txt


5. untuk membuat git baru gunakan peritah _**git init .**_


6. untuk menambahkan file kedalam index gunakan perintah _**git add .**_


7. kita masukkan user email dan user name kita. untuk user email perintahnya _**git config --global user.email "example@gmail.com"**_ dan untuk username adalah _**git config --global user.name "example"**_ 


8. agar bisa menghubungkan serverdengan repository lokal gunakan perintah _**git add remote origin**_


9. masukkan perintah _**git reemote -v**_ untuk melihat repository yang sedang kita konfigurasi


10. gunakan perintah _**git commit -m "massage**_ untuk memberi perubahan di head


11. masukkan perintah _**git push origin master**_ untuk mengirimkan perubahan ke master
- masukkan username 
- masukkan password


12. untuk menampilkan daftar perubahan pada master gunakan perintah _**git log**_


13. kemudian buka github master dan cek pada bgian code>branch