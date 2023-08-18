# 1.

The following commands are executed in the Linux Environment.

![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/e9e3c04b-6f15-4e88-813d-a6b20f0c8354)
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/476d8727-0627-4a4c-b4c5-4b3d8bffccb5)


# 2.

a. DHCP messages are sent over UDP
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/93b0eb76-6171-4e90-8863-5eef74de5ffc)

b.

![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/6060fc23-9266-4853-8efc-f4927aed5563)

c.
Ethernet Adress : 00:08:74:4f:36:23
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/545c8201-0807-4fd7-85ee-7c5759e3ee58)

d.
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/71a89eb6-0f6d-45e6-9cd9-b201055a468e)
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/ff8f1fad-8a08-4d92-89fb-bfdc105a7e64)

e.
First 4 Transaction-ID

![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/210a949d-7aec-4bd1-b837-fecd7ce43574)

Second 2 Transaction-ID

![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/1a0f7893-360f-4d29-9252-8c5c0c55e697)

The purpose of transaction-id is to avoid counting duplicate conversations.

f.
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/135c5533-bb18-45f2-aa30-e3a10905c86b)

g. 192.168.1.1

h.

![Screenshot from 2023-08-18 22-28-21](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/f3714374-b189-47cf-b43c-7713e05590bd)


Dhcp message type = offer
![Screenshot from 2023-08-18 22-33-38](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/8a6b87ba-01cb-4375-8ee6-b73c0739fea8)

i. There is no relay agent because the relay agent ip adress is 0.0.0.0

![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/ec5e570c-af88-4a86-a1ca-0ae35d757291)

j. The subnet mask line tells the client which subnet mask to use. The router line indicates where the client should send messages by default.

k.
The client accepts the IP address given in the oﬀer message within the request message. After being oﬀered the IP address 192.168.1.101 in the oﬀer message, my client sent back a message further requesting that speciﬁc IP address
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/e7b423cf-b44d-47ac-8c87-a595e6a13ce9)

l.
The purpose of lease time is to tell the client how long they can use the speciﬁc IP address assigned by the server before they will have to be assigned a new one."!The lease time in my experiment is 1 day
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/a065a94d-7fbd-427a-a4d8-c3699a7a927d)


m.
The purpose of the release message is to release the IP address back to the server."!There is no veriﬁcation that the release message has been received by the server."!If the message is lost, the client releases the IP address, but the server will not reassign that address until the clients lease on the address expires

n.
Yes, ARP packets are sent as broadcast message during DHCP packet exchange period.
![image](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/7cdbe3a1-f827-4950-a1e6-2936dc4012e2)

The ARP retrieves the receiver's physical address in a network to facilitate accurate data packet delivery.



