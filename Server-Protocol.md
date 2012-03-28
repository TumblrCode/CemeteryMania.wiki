To keep track of the growing server protocol, we'll be keeping track of packets and their usage on this page.
# Packet Structure
``` { packetID : 0, event: event-name data: {} } ```
# Client → Server Packets
These packets will be sent from clients to the server. Any packet in this category should be limited in its efficacy. These packets are mostly "requests" more than anything. The server should be able to catch any malicious packets and refuse to acknowledge them.
## Player Move
# Server → Client Packets
## Set Terrain Tile
## Create Entity
## Remove Entity
## Move Entity
## Chat Message
