2.Task 1 we need 3 VMs

![](https://user-images.githubusercontent.com/140642506/278332775-3aab6702-2eed-4dde-8583-0a4564aca16f.png)

VPN client can communicate with server

![](https://user-images.githubusercontent.com/140642506/278361847-17be92cf-4308-4e54-8531-8a0a0ec4bfe5.png)

![](https://user-images.githubusercontent.com/140642506/278339549-b0947d25-c022-43c8-a173-92235e71d94b.png)

VPN server and Host V should be configured

VPN server

![](https://user-images.githubusercontent.com/140642506/278362225-30b8de92-b70b-4eff-bfe1-9ea29a4faca4.png)

Host V
![](https://user-images.githubusercontent.com/140642506/278363370-f123008c-67cc-464b-a755-01345b6a64db.png)


![](https://user-images.githubusercontent.com/140642506/278363246-dbeaed94-1ce6-40ae-a291-4ccf979e7d20.png)



![](https://user-images.githubusercontent.com/140642506/278363635-7dc1f4eb-ec62-4cbc-842c-d05636d17e08.png)

![](https://user-images.githubusercontent.com/140642506/278363923-a5e3b2bd-5e30-4fd8-9e3e-7e506c35f1ee.png)

Client is not able to communicate with Host V

2.b
Tun.py


![](htt
![](https://user-images.githubusercontent.com/83402050/278395441-2f9b4089-51dd-4991-8778-9447f2870da8.png)
ps://user-images.githubusercontent.com/83402050/278400334-d780c5b2-2b9d-4ac8-9a11-9c6fb645524f.png)

Task 2.c: Read from the TUN Interface


![](https://user-images.githubusercontent.com/83402050/278405662-e516391c-29d0-4352-a1fc-48a446d122c5.png)



![](https://user-images.githubusercontent.com/83402050/278405700-637b33c6-8dca-441a-b433-09d26f1204d3.png)

Task 2.d: Write to the TUN Interface Please modify the tun.py code according to the following requirements:

After getting a packet from the TUN interface, if this packet is an ICMP echo request packet, construct a corresponding echo reply packet and write it to the TUN inter
![](https://user-images.githubusercontent.com/83402050/278550075-8a8648bf-3263-4d07-91bf-f1446a665c67.png)
face. Please provide evidence to show that the code works as expected.



![](https://user-images.githubusercontent.com/83402050/278551146-33bb27f0-770d-46f1-a3d5-38b34d8459a4.png)


Here the icmp packet to destination so we are getting the replies

When packet with an arbitary value it show error while the e
![](https://user-images.githubusercontent.com/83402050/278573528-bfed4759-a093-4f18-b5e8-e73a395f9606.png)
execution

packet will be send to destination so there packet loss

Task 3: Send the IP Packet to VPN Server Through a Tunnel

Tun _server.py

![](https://user-images.githubusercontent.com/83402050/278642617-977cb2a3-11fe-49fb-a40b-8414cd2a8abc.png)

Tun_client.py

![](https://user-images.githubusercontent.com/83402050/278643152-9bdaa56e-a17e-4001-b25c-f8b5213b5daf.png)



![](https://user-images.githubusercontent.com/83402050/278642334-64e90ec3-bdc5-48ec-b6b2-77d979c2740c.png)

We can see that packet flow through tun0 interface and reach the server

Task 4: Set Up the VPN Server

Enabling the port forwarding

![](https://user-images.githubusercontent.com/83402050/278665082-950d3961-f6aa-4a03-af73-a3e31bbb07b0.png)

tun_server.py

![](https://user-images.githubusercontent.com/83402050/278689421-74be9c04-66cd-4d30-b4ab-1ef40f3f9e3c.png)

tun_client.py

![](https://user-images.githubusercontent.com/83402050/278689888-7ab53b30-404f-47e1-b2a3-7e2e2df5c785.png)

after configuring the output



![](https://user-images.githubusercontent.com/83402050/278688191-9dc13a3c-e995-48e8-b6a2-f072c7ecf7fb.png)



