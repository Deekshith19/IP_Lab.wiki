1.Downloaded the BitTorrent software.

    2.Downloaded the Torrent file.

   3. Open Wireshark in the background.

a.Give a detailed study about the working of BitTorrent in your downloading scenario. b.Working of BitTorrent.

The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to download/upload the file. The tracker server responds with a list of peers and seeds who are currently sharing the file or downloading it. The downloading peer selects a few peers from the list and establishes connections with them. The downloading peer requests specific pieces of the file from the connected peers. Peers respond by sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.

c.Protocol LevelAnalysis.

Handshake: Initiating communication, peers exchange handshake messages containing protocol identifiers, info_hash, and peer_id. Keep-Alive: Empty message sent to maintain the connection.

Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to specific peers. Interested/Not Interested: Indicate whether a peer is interested in the pieces another peer has. Have: Sent when a peer has downloaded a specific piece. Bitfield: Indicates which pieces a peer has. Request: Sent to request a specific piece from another peer. Piece: Contains a piece of the file requested by another peer. Cancel: Sent to cancel a request previously made. Port: Sent by a peer to inform about its listening port for incoming connections

d..Tracker’s status.

![WhatsApp Image 2023-10-09 at 23 30 19](https://github.com/Deekshith19/IP_Lab/assets/56424454/70c76ac3-f02e-45d4-ba4f-6cbfbeed69f7)

f.DHT status f.Identify other peers involved in the communication

![WhatsApp Image 2023-10-09 at 23 28 31](https://github.com/Deekshith19/IP_Lab/assets/56424454/914465ae-b53f-44c9-a692-9af7c41b1055)

g.Try to identify the name of the file downloaded.


![WhatsApp Image 2023-10-09 at 23 31 12](https://github.com/Deekshith19/IP_Lab/assets/56424454/a3966e73-9c9a-41d7-9f4c-f0aef90ba392)

5.Try to export the 20% of data you have captured as traffic in Wireshark while downloading filesin Torrent.


![WhatsApp Image 2023-10-09 at 23 32 03](https://github.com/Deekshith19/IP_Lab/assets/56424454/f5b5b099-51eb-4ab1-946a-29fa3cb3f604)

6.Afterthe Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic

Downloading involves more varied requests for different pieces of the file. Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent



