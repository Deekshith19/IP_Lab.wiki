# 1.Ping
It is used to check the reachability of a host by sending the icmp request.

![Screenshot (28)](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/a5caff98-7561-4ede-b2c0-37e1dfb24a02)

4.
a. Nslookup is used to get DNS info such as domain names, ip adress,etc.

![Screenshot (28)](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/8cd08008-789f-402c-b64a-0405a67b3206)

b. A Mail Exchanger (mx) is a type of dns record which is responsible for sending and receiving email messages in a particular domain.

![Screenshot (29)](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/d8b55e07-8ba2-4c11-a00f-a1c5c2a32518)

c. Name server of a domain is type of DNS records which include information such as the IP addresses of the domain's web servers, mail servers, subdomains, and other DNS-related settings.
![name server](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/375b891c-8c02-4aa8-aa1a-e4c8fcb90e65)

# 5.ARP & RARP

 ARP- Adress Resolution Protocol  it is used to map an ip adress to the coresponding physical adress(mac adress).
 RARP- Reverse ARP, it is used to map mac adress to  ip adress
a.
![apr1](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/25e1793e-56be-481f-9131-7f497ee89e96)
b.
![arp 3](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/88c438a2-5f3b-418c-8e17-4548494cc746)
c. 
Deleting an arp entry can only be done in administrator mode.
arp -a to view all the current ip and mac adresses.
Add a duplicate ip adress by typing : arp -s dup_ipadress dup_macadress
Then arp -a to view the newly added ipadress and mac adress.
Then arp -d dup_ipadress, to delete the the newly created arp entry

![ar4](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/6875e36a-b926-4851-a284-3e118a93f273)
![Screenshot 2023-07-31 210452](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/16c68670-e7ce-4c2a-93d4-300d6397824d)

d. 
arp -s dup_ipadress dup_macadress
 
![Screenshot 2023-07-31 210452](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/cc480b38-3ab5-455d-af5c-e14264ff340c)


# 6. TCP Dump

tcpdump is used to analyze network traffic.

a. sudo tcpdump -i any -n port 53
This command gives the general incoming traffic with domain names.

![Screenshot from 2023-07-31 21-34-58](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/f510a46d-9813-46c8-a682-4a7d5b9ff214)

b. sudo tcpdump -i eth0  
 This command the displays all the network traffic in eth0 interface.

![Screenshot from 2023-07-31 21-39-32](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/5861683a-558b-488e-aae6-2967884d2c90)


# 7.Wire Shark

## 1.

a. First Upload the evidence.pcapng in wireshark by open in File.
Since the question mentions about PING, so the protocol used is ICMP. 
Search ICMP in the search bar and you will see two options, select any of them. And then 4 layers will be appeared and select the Internet Control Message Protocol-> Data. 

Data = 7061737321402324
![Screenshot from 2023-07-31 18-30-10](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/bf161554-80eb-4434-8b64-b63a6fd608bb)

b. Source = 192.168.31.89    Destination = 192.168.31.16
   

![Screenshot from 2023-07-31 18-49-14](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/5504802b-2298-45f2-9cc2-4f3129567190)


c. Data length = 8 bytes
   Checksum Status = Good


![Screenshot from 2023-07-31 19-00-50](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/2d620fd2-daba-4e18-9918-c0db55be9f74)


## 2.
a. Search http in search bar, select any of the options.
 Then go to file->export object->http->preview

 File name=1   File type=jpg

![Screenshot from 2023-07-31 19-18-38](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/9c965598-a1f2-475c-8bc8-fc2dc50338c3)

b.



