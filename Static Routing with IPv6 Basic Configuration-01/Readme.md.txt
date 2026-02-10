This lab demonstrates the implementation of a dual-stack ready IPv6 network using a Cisco ISR 4331 router and Layer 2 switches. The primary goal was to move away from traditional IPv4 and establish a fully functional IPv6 environment where devices communicate using Global Unicast Addresses.

The topology consists of two distinct subnets linked via a central router, simulating a core office network where end-devices (PCs) are partitioned for better traffic management.
Key Technical Highlights

    IPv6 Unicast Routing: Enabled the router to forward IPv6 packets globally using the ipv6 unicast-routing command.

    Global Unicast Addressing (GUA): Implemented the 2001:CAFE:ABCD::/64 address space, utilizing subnets ::1/64 and ::2/64 for logical network separation.

    Static Gateway Configuration: Configured Link-Local and Global addresses on the router interfaces to act as the default gateway for all end-nodes.

    SLAAC/Static Endpoint Config: Manually assigned IPv6 addresses to four workstations (PC-01 through PC-04) to verify interface stability and neighbor discovery.

Key Commands Used:
ipv6 unicast-routing 
ipv6 address 2001:CAFE:ABCD:1::1/64
no shutdown