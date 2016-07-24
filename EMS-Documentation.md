Implementation of Endpoint Masquerading Set of Rules (EMS)
==========================================================
In modern computer networks, NAT (network address translation) routers and some security-motivated features found in them create problems for effective communication in a p2p protocol. EMS aims to solve the problem of communication among two or more peers found behind the same NAT router (in other words the same private router). This document details how this additional functionality was added to the existing p2psp codebase by extending NTS(NAT traversal set of rules) as a part of Google Summer of Code 2016.


## EMS in P2PSP protocol

The solution prescribed to the EMS problem can be found in the p2psp protocol description [description](http://www.ual.es/~vruiz/Investigacion/P2PSP/docs/main/WhitePaper/HTML/indexsu8.xht#x16-130004.8). The basic idea is to take advantage of 2 attributes of the splitter. 
    1, a splitter holds a list of all the peers in a team 
    2, a splitter is responsible for sending this list of peers to each new peer that joins a team