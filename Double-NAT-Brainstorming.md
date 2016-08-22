# Possible Methods of Double-NAT Detection

This is relevant to EMS as local endpoint identification of peers behind the same NAT will fail if a peer is behind an additional NAT device.

1. 2 peers have the same external endpoint, but a different local subnet. This should indicate a double NAT where one of the peers have an additional NAT.

2. If a peer sends a "ping" message with a TTL=2, the second NAT (in the case of a double NAT situation) the peer should receive a ICMP message with the private end-point of the second NAT and the public end-point of the first (closest) NAT 

