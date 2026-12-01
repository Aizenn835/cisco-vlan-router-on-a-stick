# cisco-vlan-router-on-a-stick


Inter-VLAN Routing (Router on a Stick)

A Cisco Packet Tracer lab with one switch, one router and eight PCs split into two VLANs (IT and SALES). The VLANs keep the two groups on separate networks, and the router lets them communicate through inter-VLAN routing.

Tools: Cisco Packet Tracer, Cisco 2960 switch, Cisco 2911 router

Topology

Topology

IT-PC-1 to IT-PC-4 connect to switch ports Fa0/1 to Fa0/4
SALES-PC-1 to SALES-PC-4 connect to switch ports Fa0/5 to Fa0/8
Switch Gi0/1 connects to router Gi0/0 with a straight-through copper cable
Addressing
Group	Switch ports	VLAN	Network	Gateway
IT	Fa0/1 - Fa0/4	10	192.168.0.0/24	192.168.0.1
SALES	Fa0/5 - Fa0/8	20	192.168.1.0/24	192.168.1.1

All PCs use the subnet mask 255.255.255.0.

Device	IP Address
IT-PC-1	192.168.0.10
IT-PC-2	192.168.0.20
IT-PC-3	192.168.0.30
IT-PC-4	192.168.0.40
SALES-PC-1	192.168.1.10
SALES-PC-2	192.168.1.20
SALES-PC-3	192.168.1.30
SALES-PC-4	192.168.1.40
How it works
The switch places Fa0/1 to Fa0/4 in VLAN 10 and Fa0/5 to Fa0/8 in VLAN 20, so the two groups are separate networks even though they share one switch.
Gi0/1 on the switch is a trunk port. It carries both VLANs over one cable, with each frame tagged using 802.1Q.
The router has two subinterfaces on Gi0/0. Gi0/0.10 uses encapsulation dot1Q 10 and is the gateway for IT. Gi0/0.20 uses encapsulation dot1Q 20 and is the gateway for SALES.
When an IT PC pings a SALES PC, the packet goes to the IT gateway, up the trunk to the router, and back down the trunk tagged for VLAN 20, then the switch delivers it to the SALES PC.
Configuration
switch-config.txt
router-config.txt
Tests and results
From	Ping	Result	What it proves
IT-PC-1	192.168.0.1	Success	IT PC reaches its gateway
SALES-PC-1	192.168.1.1	Success	SALES PC reaches its gateway
IT-PC-1	192.168.0.20	Success	Same-VLAN communication
SALES-PC-1	192.168.1.20	Success	Same-VLAN communication
IT-PC-1	192.168.1.10	Success	Inter-VLAN routing, IT to SALES
SALES-PC-1	192.168.0.10	Success	Inter-VLAN routing, SALES to IT

The first cross-VLAN ping can time out once while ARP resolves the address. The second attempt succeeds.

Verification commands:

show vlan brief on the switch
show interfaces trunk on the switch
show mac address-table on the switch
show ip interface brief on the router
show ip route on the router

show vlan brief show interfaces trunk Ping tests

Troubleshooting

Problem: Every ping from a PC to its gateway timed out, even though the VLANs and the trunk were correct.

Cause: The PCs were addressed in 192.168.0.x and 192.168.1.x, but the router subinterfaces used 192.168.10.1 and 192.168.20.1. A PC can only send directly to a gateway inside its own network, so with mask 255.255.255.0 the first three octets of the PC and the gateway must match.

Fix: Changed the router subinterfaces to 192.168.0.1 and 192.168.1.1, and set each PC's default gateway to the subinterface for its VLAN.

Checklist for each VLAN:

The PC's switch port is in that VLAN.
The PC's IP address is in that VLAN's network.
The PC's gateway is the router subinterface IP for that VLAN.
The encapsulation dot1Q number on the subinterface matches the VLAN ID.
What I learned
Creating VLANs and assigning access ports on a Cisco switch
Configuring a trunk and router subinterfaces for inter-VLAN routing
Reading CIDR notation and why a PC and its gateway must share the same network portion
Diagnosing connectivity problems with show commands, starting from the PC and working toward the router
Next steps
Add a Guest VLAN (VLAN 30)
Add an access list on the router to control which VLANs can reach each other
