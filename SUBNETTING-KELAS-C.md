assallamualaikum gais,kali ini saya bakal share tentang subnetting. yuk simak!
rumus: 2^(n-2)

1.	192.168.22.1/28
2^(32-28) : 2^4 = 16
Seluruh host : 16 – 2 (untuk broadcast dan network)= 14
Network : 192.168.22.0
Broadcast : 192.168.22.15
ip min : 192.168.22.1
ip max : 192.168.22.14
Range IP aktif : 192.168.22.1 – 192.168.22.14
Subnetmask : 255.255.255.(256-16)
                       255.255.255.240

2.	192.168.23.1/26
2^(32-26) : 2^6 = 64
Seluruh host : 64 – 2 (untuk broadcast dan network)= 62
Network : 192.168.23.0
Broadcast : 192.168.23.63
ip min : 192.168.23.1
ip max : 192.168.23.62
Range IP aktif : 192.168.23.1 – 192.168.23.62
Subnetmask : 255.255.255.(256-64)
                       255.255.255.192


3.	172.16.0.1/25
2^(32-25) : 2^7 = 128
Seluruh host : 128 – 2(untuk broadcast dan network)=126
Network : 172.16.0.0
Broadcast : 172.16.0.127
Ip min : 172.16.0.1
Ip max : 172.16.0.126
Range IP aktif : 172.16.0.1 – 172.16.0.126
Subnetmask : 255.255.255.(256-128)
                       255.255.255.128


4.	172.16.1.1/27
2^(32-27) : 2^5 = 32
Seluruh host : 32 – 2 (untuk broadcast dan network)= 30
Network : 172.16.1.0
Broadcast : 172.16.1.31
ip min : 172.16.1.1
ip max : 172.16.1.30
Rang IP aktif : 172.16.1.1 – 172.16.1.30
Subnetmask : 255.255.255.(256-32)
                       255.255.255.224


5.	172.16.2.1/26 
2^(32-26) : 2^6 = 64
Seluruh host : 64 – 2 (untuk broadcast dan network)=62
Network : 172.16.2.0
Broadcast : 172.16.2.63
ip min : 172.16.2.1
ip max : 172.16.2.62
Range IP aktif : 172.16.2.1 – 172.16.2.62
Subnetmask : 255.255.255.(256-64)
                       255.255.255.192

6.	192.168.20.1/28
2^(32-28) : 2^4 = 16
Seluruh host : 16 – 2 (untuk broadcast dan network)=14
Network : 192.168.20.0
Broadcast : 192.168.20.15
ip min : 192.168.20.1
ip max : 192.168.20.14
Range IP aktif : 192.168.20.1 – 192.168.20.14
Subnetmask : 255.255.255.(256-16)
                       255.255.255.240

