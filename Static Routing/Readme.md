Simple Static Routing Network

Overview
This diagram illustrates a basic network topology configured with static routing. 
It demonstrates how a router is manually configured to forward traffic to a remote network.

Network Components
PC1:A host device on the 192.168.10.0/24 network.
R1:The first router, directly connected to PC1 and R2.
R2:The second router, directly connected to R1 and PC2.
PC2:A host device on the 10.1.1.0/24 network.

Routing Configuration
The core concept shown is the static route configured on (R1). Since R1 is not directly connected to the 10.1.1.0/24 network, 
it needs a specific instruction on where to send traffic destined for that network.

The following command achieves this:
R1(config)# ip route 10.1.1.0 255.255.255.0 209.165.200.226

Breakdown of the command:
ip route: The command to configure a static route.
10.1.1.0: This is the remote network address that R1 wants to reach.
255.255.255.0: This is the subnet mask of the remote network, defining its size.
209.165.200.226: This is the IP address of the next-hop router. In this case, 
it's the IP address of R2's interface on the 209.165.200.224/30 network. R1 will forward any packet destined for 10.1.1.0/24 to this IP address.

How it Works
When PC1 sends a packet to PC2, R1 receives it. R1's routing table is checked for a route to the destination IP address (which is on the 10.1.1.0/24 network). 
Thanks to the static route, R1 knows to forward the packet to 209.165.200.226 (R2's IP). R2 then receives the packet and forwards it to PC2, as R2 is directly connected to the 10.1.1.0/24 network.

This simple setup demonstrates the fundamental principle of static routing: a manually configured, one-way path to a destination network.