Implementation of Endpoint Masquerading Set of Rules (EMS)
==========================================================
In modern computer networks, NAT (network address translation) routers and some security-motivated features found in them create problems for effective communication in a p2p protocol. EMS aims to solve the problem of communication among two or more peers found behind the same NAT router (in other words the same private router). This document details how this additional functionality was added to the existing p2psp codebase by extending NTS(NAT traversal set of rules) as a part of Google Summer of Code 2016.


## EMS in the P2PSP protocol

The solution prescribed to the EMS problem can be found in the p2psp protocol [description](http://www.ual.es/~vruiz/Investigacion/P2PSP/docs/main/WhitePaper/HTML/indexsu8.xht#x16-130004.8). The basic idea is to take advantage of 2 attributes of the splitter. 

1. a splitter holds a list of all the peers in a team 
2. a splitter is responsible for sending this list of peers to each new peer that joins a team

The solution is to have each joining peer send to the splitter its local endpoint (in its own LAN). The splitter will then know about both the private and public endpoint of each peer. When the list of peers is sent out to a new peer, the splitter will make sure that for peers found in the same LAN as the new peer (denoted by the fact that the 2 share the same public address), the private endpoint will be sent instead of the public one. In this way each new peer will always recognize its neighbor peers in the same LAN by their local endpoints which can be easily resolved by ARP.

## The EMS Peer
The EMS peer is completely identical to the NTS peer except for the addition of a message to the splitter sent when the peer is joining a team. This is achieved by overriding ConnectToTheSplitter method in the IMS (IP Multicast set of rules) layer. The EMS version of ConnectToTheSplitter simply calls the IMS method to join a splitter as usual. After the IMS method returns successfully and the peer makes a successful connection with the splitter, the peer gets the local endpoint from its socket connection to the splitter and sends this information to the splitter. The splitter will need to make sure to process this message. 

## The EMS Monitor 
No changes are made to the monitor compared to NTS, it simply inherits from the EMS peer like the NTS monitor does the NTS peer and has duplicates of the methods found in the NTS Monitor to preserve NAT traversal functionality

## The EMS Splitter
The EMS Splitter extends the NTS Splitter in 3 ways. First, add a map of public to private endpoints of all peers in the team. Second, receive the peer's local endpoint message when handling its arrival. Third, as each element of the peer list is sent to a new peer, use the map of public to private endpoints to ensure that the new peer will receive the private endpoints of neighboring peers that share its local area network (are behind the same NAT device).







