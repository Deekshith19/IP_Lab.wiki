# 1.
a.

Client port= 1161
" "    ip = 192.168.1.102
![Screenshot from 2023-08-13 20-48-41](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/dc0d2fc8-d4b3-462c-9f2f-f279fb0cea32)

b.

Dest ip =128.119.245.12
Dest port=80

c.
Seq no(raw)=232129012
Since Syn:Set=1
![Screenshot from 2023-08-13 20-53-32](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/eb971a71-37d2-4681-a690-5b2667c2e2dc)

d.
Seq no (relative)=0
Since Acnowldgment:Set=1 &  Syn:Set=1


![Screenshot from 2023-08-13 20-57-40](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/2c60974f-e4b7-4798-a0e7-fd91d3ddef6a)

e.
Seq no=1

![Screenshot from 2023-08-13 21-01-28](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/14ef8446-d4ad-4e8a-bcd0-30b6cdf6c7ba)

f.
Statistics->Tcp Stream Graphs->Round Trip time->Switch Direction


![Screenshot from 2023-08-13 21-02-35](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/b65675a0-a152-441d-9901-5af7f709ab47)

g. 
Type 'tcp.flags.push==1' ins search bar.
Following shows the length of first 6 TCP Segments(HTTP POST)

h.
There are no retransmission.
Type 'tcp.analysis.retransmission' in search bar to find retransmission


![Screenshot from 2023-08-13 21-07-25](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/4a3eb240-6d2c-4ca3-9da0-d063095ccc68)


i.
       19:14:20.593646	  ACK=1           LEN=0                first time
       19:14:26.026211	Ack=164091    LEN=0                   last time

Here len=0 represents first and last packet transmission of packet and we need to calculate the throughput between these lengths

Now time2-time1= 5.429353=t      Ack last -ack1=164090=a
Throughput=a/t=30222.938165bytes/sec

# 2.

j.  Source port, Dest.port, Length, Checksum

![Screenshot from 2023-08-14 15-22-09](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/c5a7f4cd-e938-4369-867a-c10177466d44)

k. Length is 58 to 59 bytes

![Screenshot from 2023-08-14 15-24-33](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/0f469fd2-f548-437f-9774-23b304639c7b)

l.
![Screenshot from 2023-08-14 23-06-02](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/cc3f8ab8-c19b-4b30-bb2c-64a90ade6f7f)

m.
![Screenshot from 2023-08-14 23-14-11](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/41290014-97d6-4e9a-b263-1938fd1965f1)

n.
Source port:4334
Dest port:161
![Screenshot from 2023-08-14 23-24-24](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/00aed94d-aec7-4214-be53-f23f5b573dd1)


Source port:161
Dest port:4334
![Screenshot from 2023-08-14 23-24-29](https://github.com/Deekshith19/Network_Trouble_Shooting_Commands/assets/56424454/e3dbfa63-f96e-4cb1-b187-0648b1d4557c)

The source port of the UDP packet sent by the host is the same as the destination port of the reply packet, and
the destination port of the UDP packet sent by the host is the same as the source port of the reply packet
