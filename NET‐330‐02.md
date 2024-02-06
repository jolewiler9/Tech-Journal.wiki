# LABS
## Lab 2-1: Subnet Design
### Important Commands
- `config t`: This allows you to enable the configuration mode within a Cisco switch/router. Thats where you then can go along into interfaces and configure the specific interface how you see fit.
- `enable`: This allows you to enter privileged mode on the router/switch and enables you to make executive decisions on the machine. Such as the config command mentioned last.
- `vlan (number) name (vlan name)`: This command allows you to create a VLAN within the VLAN database of a switch. It's necessary when segmenting a network
- `no vlan (number)`: This allows you to remove a VLAN from the database.
- `switchport mode (trunk/access)`: This lets you set what mode a port on the system is.
- `ip routing`: This enables routing on multilayer cisco switches.
- `ip address (address) (subnet mask)`: This allows you to configure the default gateway for a specific VLAN while in the config mode with a VLAN selected.
- `interface range FastEthernet 0/x-y`: This allows you to configure multiple interfaces at one time.
- `switchport access vlan (number)`: When used in conjunction with the previous command, this allows you to set a specific VLAN to all specified interfaces.
### Access Ports and Trunk Ports
Access and trunk ports are necessary to configure to allow proper traffic flow through a network, especially when segmented. Without them, theres no way to have reliable communication between systems outside of the group connected to the same switch. Access ports are the ports used to directly access the users systems the traffic is going to. Any switch that's to be connected to a users system must be connected to an access port if traffic from outside the subnet is to get to the system itself. Trunk ports are what carry that subnets traffic or other subnets traffic to the destination it needs to reach. For example, if someone is having a chat with someone on another network trunk ports on the switches carry those messages through the network to the desired system. An access port then allows that message to exit the switch at the desired subnet and be received on the internal users workstation. The way I remember the difference, is if its a switch to switch connection, its trunk ports, if its switch to workstation, then its an access port.
### Different modes on Cisco Switch
There are different modes within a Cisco switch on the CLI. These modes allow you to run certain commands and make configuration changes to specific interfaces on the switch. The way to tell the difference is on the far left side at the name. There can be a few different things that show. If it shows "cisco>" that means you're in unelevated mode, and you can run basic commands to the system. If it shows "cisco#", that means you are in elevated mode and can access things like the config mode to configure different ports and interfaces. It also shows when your in config mode by having (config) at the end.  
## Lab 3-2: DHCP Server in PT
### Creating DHCP Pools
Creating pools on a cisco server is pretty straightforward. You enter the server you wish for the DHCP service to run on, then access the services menu. In there you select DHCP and it will show you a list of whats needed. To do this you'll need to have the default gateway of the address pool you're gonna create, and the create a name. Then you input what you wish the starting address to be within the host count your network allows. I recommend leaving some breathing room in the first few addresses for things that need to be static. Then you input the networks subnet mask so the system knows how many hosts remain after the starting address and then you just add it to the pool using "Add". This creates a new address pool for DHCP to pull from and assign them to systems within the network without a static address assigned.
### Server Pool
Within the DHCP address pool, you'll see an already made pool named serverPool. This is the default networks server pool and acts as a placeholder and example for your own pools. You can also use it as the base networks DHCP pool and edit it to fit your needs.
### IP Helper Addresses
IP helper addresses are a necessity for utilizing DHCP. The helper address is the address the router will send out as a response to a system that broadcasts for a DHCP set address. For the system that's not directly connected to the server to find the DHCP server and receive an address from it, it needs to be directed. In my use, I created a segmented network made up of a few different VLANS, so I needed to assign an IP helper address to these VLANS to allow them to find the server. You can do so by utilizing the `ip helper-address (address)` command when interfaced into a VLAN through the router.   
## Lab 4-1: Small Enterprise Class Lab
Within this lab me and a small group configured a small, three switch based network in the classroom. It was rather difficult and we kept running into quite a few problems. One of which was the configuration not properly saving on the switches when we had to call it a day. For the future, to do so you must use the `copy running-config startup-config` and then using the `write memory` command to save the configuration to the system after shutdown. Aside from that, it went rather well after we got the configuration back up and running. Utilizing the COM ports for the first time as well was a little confusing, as I had never interfaced into a switch physically before prior. A good note to keep in mind is when looking for the COM port, go into the setting of device manager and be sure the port isn't hidden.
## Lab 5-1: Network in PT
This lab was an overall recap of the last few major labs throughout the course. It went incredibly smoothly and I ran into very few problems. One thing to keep in mind is to be sure when creating DHCP pools, to make sure the network address specified is fully correct, as well as be sure to segment the biggest networks first. I ran into an issue with assigning an address to a specific VLAN as I did it backwards and it was registering an address I put in as being overlapping. After I went back and resegmented it by size, it moved completely smoothly. As for what all I did, refer back to the commands posted from the first lab and be sure to look at the small details to avoid stupid problems. It was easiest for me to start with configuring the edge switches first and then moving up the hierarchy. Then I placed down the client workstations, configured their IP address through the interface and wired them to the appropriate switches. Once that was all finished I added the VLANs to the database, configured IP routing for all of them, and assigned the appropriate VLANs the ports. Thats also where I created the trunk and access ports to allow cross communication. We also set up DNS as a new milestone, and that was as simple as wiring up the server, enabling the DNS service, and inputting the desired domain name with the associated address. Then I just had to go back and configure the DNS address in the systems, which I used DHCP to complete quickly.

## Lab 6-1 Static NAT
**Lab Title:** NAT Configuration - Static NAT

**Lab Objective:**

The objective of this lab is to configure Static Network Address Translation (NAT) on Router 1 to enable a web server with a private IP address (10.0.0.2) to be accessible as if it has a public IP address (50.0.0.1) from the 30.0.0.2 network. This involves creating a static NAT rule to map the private IP to the public IP.

**Lab Description:**

In this lab, we aim to set up a scenario where a web server with a private IP address (10.0.0.2) can be accessed by clients from a different network (30.0.0.2) as if it had a public IP address (50.0.0.1). To achieve this, we will configure Static NAT on Router 1, which will involve creating a static NAT rule to map the private IP address to the desired public IP address.

***

**Lab Steps:**

**Configuration of Router Interfaces:**

Configure interfaces on Router 1 (R1) to set up the internal and external network connections.

On R1, configure the FastEthernet 0/0 interface with an IP address of 10.0.0.1 and the Serial 0/0/0 interface with an IP address of 20.0.0.2.

Configure interfaces on Router 0 (R0) to set up its connections to the external network.

On R0, configure the FastEthernet 0/0 interface with an IP address of 30.0.0.1 and the Serial 0/0/0 interface with an IP address of 20.0.0.1, setting the clock rate and bandwidth accordingly.

**Configure Routing:**

On Router 1 (R1), create a route to the 30.0.0.0 network via 20.0.0.1:

`R1(config)# ip route 30.0.0.0 255.0.0.0 20.0.0.1`

On Router 0 (R0), create a route to the 50.0.0.0 network via 20.0.0.2:

`R0(config)# ip route 50.0.0.0 255.0.0.0 20.0.0.2`

**Test Connectivity:**

Verify connectivity from the PCs by pinging the router addresses at 20.0.0.1 and 30.0.0.1. These should work since there is a direct route.

**Configure Static NAT on Router 1:**

Define "Inside" and "Outside" interfaces on your NAT interfaces:

`R1(config)# interface FastEthernet 0/0`

`R1(config-if)# ip nat inside`

`R1(config-if)# exit`

`R1(config)# interface Serial 0/0/0`

`R1(config-if)# ip nat outside`

`R1(config-if)# exit`

Create the Static NAT rule to map the private IP 10.0.0.2 to the public IP 50.0.0.1:

`R1(config)# ip nat inside source static 10.0.0.2 50.0.0.1`

***

**Verification:**

Confirm that Static NAT is working by pinging the web server using its NAT address, which is now 50.0.0.1.
Open the web page of 50.0.0.1 on one of the PCs and ensure that it successfully loads the page.

**Tech Journal Entry Summary:**
In this lab, we successfully configured Static NAT on Router 1 to allow a web server with a private IP address to be accessible as if it has a public IP address from the 30.0.0.2 network. The key steps involved configuring router interfaces, setting up routing, and creating a static NAT rule to map the private IP to the public IP. This exercise demonstrates how NAT can be used to enable external access to internal resources while maintaining security.

## Lab 6-2 PAT
**Lab Title:** NAT Configuration - PAT

**Lab Objective:**

The objective of this lab is to configure Port Address Translation (PAT) on Router 1 to enable multiple internal clients to share a single public IP address (30.0.0.120). This will allow internal clients in the 192.168.0.0/24 network to access external resources via the public IP.

**Lab Description:**

In this lab, we are setting up a network where the internal clients are on the 192.168.0.0/24 network, and Router 1 is acting as the NAT device. The goal is to use PAT to enable multiple internal clients to share the same public IP address (30.0.0.120) for external communications.

**Lab Topology:**

Router 1 (NAT device)

FastEthernet 0/0: 192.168.0.1/24 (Inside)

Serial 0/0/0: 30.0.0.1/8 (Outside)

Router 2

FastEthernet 0/0: 20.0.0.1/8 (External network)

Serial 0/0/0: 30.0.0.2/8 (External network)

***

**Lab Steps:**

**Configure Router Interfaces:**

On Router 1, set the following interface IP addresses:

FastEthernet 0/0: 192.168.0.1/24 (Inside)

Serial 0/0/0: 30.0.0.1/8 (Outside)

On Router 2, set the following interface IP addresses:

FastEthernet 0/0: 20.0.0.1/8 (External network)

Serial 0/0/0: 30.0.0.2/8 (External network)

**Configure Routing:**

On Router 1, set the default route (Gateway of Last Resort) to Router 2 with the following command:

`ip route 0.0.0.0 0.0.0.0 30.0.0.2`

At this stage, there should be no connectivity between the PCs and external networks, and pinging 20.0.0.2 should fail.

**Configure PAT on Router 1:**

Define "Inside" and "Outside" interfaces.

`R1(config-if)# ip nat inside/outside`

Create an Address Pool named "test" for the public IP addresses that 192.168 clients can use. In this case, it contains only 1 IP (30.0.0.120):

`R1(config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

Create an access-list (ACL) that defines which internal IPs can use the public IP pool "test":

`R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255`

Assign the pool and access rule to the interface with a NAT statement, indicating that access-list 1 (192.168 addresses) can be translated to the PAT IP from the pool "test" when going from "inside" to "outside." The "overload" option allows the IP to be used by many clients (up to 64,000):

`R1(config)# ip nat inside source list 1 pool test overload`

To verify if PAT is working correctly, access the R1 router and use the following command to display NAT translations:

`R1# show ip nat translations`

This command will display the NAT table showing how TCP ports are used to track connections. It should look similar to the provided example in the lab document.

***

**Tech Journal Entry Summary:**
In this lab, we successfully configured Port Address Translation (PAT) on Router 1, allowing multiple internal clients from the 192.168.0.0/24 network to share the public IP address 30.0.0.120. This enables them to access external resources through the shared public IP. The key steps involved configuring router interfaces, defining NAT policies, and verifying PAT functionality through the display of NAT translations. These skills are essential for managing network traffic and conserving public IP addresses.

##Lab 8-1 OSPF
**Lab Title:** Configuring OSPF in Packet Tracer

**Lab Objective:**

The objective of this lab is to configure OSPF (Open Shortest Path First) for a small enterprise network consisting of four routers. The goal is to set up OSPF to enable communication between different parts of the network, with specific IP addressing and routing requirements.

**Lab Description:**

In this lab, we will configure OSPF for a network consisting of four routers: Border, East-Router, Data Center-Router, and West-Router. Each router plays a critical role in ensuring proper connectivity between different network segments. OSPF will be used to establish routing between these routers.

***

**Lab Steps:**

**Network Configuration:**

Open the provided Packet Tracer file (NET-330-Lab-OSPF-Starter-1.pkt) and save it with your name at the start of the lab to trigger auto-save.

Assign IP addresses to the router interfaces based on the provided table. Ensure that the IP addressing aligns with the specified networks and subnet masks.

Add your name as part of the hostname on each router. For example, "hostname Adam-EastRouter2" to differentiate your PT file.

**IP Assignment to PCs:**

Assign IP addresses to the East and West PCs from their respective network segments as per the IP addressing table.

**Configure OSPF on Routers:**

For each router, configure OSPF by following these steps:

a. Create an OSPF instance with a specified instance number (1 is fine):

`router ospf 1`

b. In the OSPF configuration mode, tell the router to advertise all its directly connected networks in Area 0 (the backbone area):

`network network_address wildcard_mask area 0`

***

**Verification:**

The goal is to enable successful communication between the East PC and the West PC. Ensure that East PC can ping West PC.

Perform the following verifications on each router:

East and West PCs can communicate via OSPF routing.

Output of `show ip route` on the Data Center Router, showing that all network segments are in the routing table, with East and West networks acquired through OSPF.

Output of `show ip route` on the East Router.

Output of `show ip route` on the West Router.

**Tech Journal Entry Summary:**
In this lab, we configured OSPF for a network consisting of four routers, each with specific IP addressing and routing requirements. OSPF was used to establish routing between routers, and the goal was to enable successful communication between the East and West PCs. The key steps involved configuring OSPF instances and ensuring proper routing between network segments. This exercise provides a solid foundation for configuring OSPF in future labs and demonstrates how OSPF can be used to manage routing in a network.

## Lab 9-2 BGP
**Lab Title:** Configuring BGP for Network Extension

**Lab Objective:**

The objective of this lab is to extend network connectivity by using BGP (Border Gateway Protocol) to connect to a Partner Network, a Customer Network, and external networks. This will involve configuring BGP on specific routers, setting default routes, redistributing OSPF routes, and ensuring proper routing between multiple networks.

**Lab Description:**

During this lab we took the frame work from the last lab and built out BGP from BTV-Router to Vermont-ISP then to Pacific-ISP.

***

`Lab Steps:`

**BTV Router Configuration:**

`enable`

`config t`

`interface FastEthernet 0/1`

`ip address 192.168.2.2 255.255.255.252`

`interface FastEthernet 0/0`

`ip address 172.16.10.1 255.255.255.0`

`interface Serial 0/1/0`

`ip address 172.16.0.1 255.255.255.252`

`router ospf 1`

`default-information originate`

`network 172.16.10.0 0.0.0.255 area 0`

`network 172.16.0.0 0.0.0.3 area 0`

`ip route 0.0.0.0 0.0.0.0 192.168.2.1`

`router bgp 3033`

`neighbor 192.168.2.1 remote-as 1010`

`redistribute ospf 1`

`network 192.168.2.0 mask 255.255.255.252`

Ensure that OSPF is configured for routing within Foster 202 Co.

**BTV Multilayer Configuration:**

`enable`

`config t`

`ip routing`

`interface vlan 1`

`no shutdown`

`interface vlan 5`

`ip address 172.16.5.1 255.255.255.0`

`interface vlan 6`

`ip address 172.16.6.1 255.255.255.0`

`interface vlan 10`

`ip address 172.16.10.2 255.255.255.0`

`interface range FastEthernet 0/2`

`switchport access vlan 5`

`interface range FastEthernet 0/6`

`switchport access vlan 6`

`interface range FastEthernet 0/1`

`switchport access vlan 10`

`router ospf 1`

`network 172.16.5.0 0.0.0.255 area 0`

`network 172.16.6.0 0.0.0.255 area 0`

`network 172.16.10.0 0.0.0.255 area 0`

**MTL Router Configuration:**

`enable`

`config t`

`hostname mtl-router`

`interface FastEthernet 0/0`

`ip address 172.16.20.1 255.255.255.0`

`no shutdown`

`exit`

`interface Serial 0/1/0`

`ip address 172.16.0.2 255.255.255.252`

`no shutdown`

`exit`

`router ospf 1`

`network 172.16.20.0 0.0.0.255 area 0`

`network 172.16.0.0 0.0.0.3 area 0`

**Pacific ISP Configuration:**

`enable`

`config t`

`interface FastEthernet 0/0`

`ip address 192.168.1.2 255.255.255.252`

`interface FastEthernet 0/1`

`ip address 192.168.3.1 255.255.255.252`

`interface Serial 0/1/0`

`ip address 192.168.4.1 255.255.255.252`

`router bgp 2054`

`neighbor 192.168.1.1 remote-as 1010`

`neighbor 192.168.3.2 remote-as 34908`

`neighbor 192.168.4.2 remote-as 5132`

`network 192.168.3.0 mask 255.255.255.252`

`network 192.168.4.0 mask 255.255.255.252`

**Customer Router Configuration:**

`enable`

`config t`

`interface FastEthernet 0/0`

`ip address 10.200.24.1 255.255.255.0`

`interface Serial 0/1/0`

`ip address 192.168.4.2 255.255.255.252`

`router bgp 5132`

`neighbor 192.168.4.1 remote-as 2054`

`network 10.200.24.0 mask 255.255.255.0`

**Partner Router Configuration:**

`enable`

`config t`

`interface FastEthernet 0/0`

`ip address 192.168.3.2 255.255.255.252`

`interface FastEthernet 0/1`

`ip address 10.15.6.1 255.255.255.0`

`router bgp 34908`

`neighbor 192.168.3.1 remote-as 2054`

`network 10.15.6.0 mask 255.255.255.0`

**Verification:**

Utilize the following command to view the BGP table within the routers:

`sh ip bgp summary`

**Tech Journal Entry Summary:**
In this lab, we configured BGP to extend network connectivity to a Partner Network, a Customer Network, and external networks. The key steps involved setting default routes, redistributing OSPF routes, and configuring BGP on specific routers. This exercise provides an understanding of how BGP can be used to manage routing between different network segments and lays the foundation for configuring BGP in future labs.

