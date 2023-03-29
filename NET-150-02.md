# Lab Entries for Net-150
## Lab 1-1: Network Connectivity Test
This lab was used to show how to test a computer's connectivity on a network. 
* **Useful Commands**
* nslookup - Nslookup shows you the domain name of a network and the IP addresses associated with it. You enter in nslookup then enter any address you want to see the info of. 
* ipconfig - This is used to show all associated network information for your current network adapters. Using this you can find things like your MAC address, your IP address, and subnet mask. You can also add /all to show a more detailed list of info. To use you just type ipconfig, or ipconfig /all.
* ping - Ping is used to test connectivity. Its used by typing ping and then entering a systems IP address. This sends packets along the path to reach the system and reports if it does or doesn't reach the system.
* tracert - Tracert is used to track the route a system takes when communicating with another system. To use this, similar to the ping command, you type tracert then the domain name or alias for the system you want to trace to.  

No problems were encountered while doing the lab, it all went very smoothly. For this lab, to open the command prompt, all that's needed to do is you must click the magnification glass on the bottom left of the VM/monitor, and then type in cmd and run the application that appears.

## Lab 2-1: Intro to Packet Tracer
To deploy switches you navigate to the network devices tab and then select the lower tab named switches the select one and click to place them down on the placement area. To add workstations you navigate to end devices on the upper tabs and select the PC, then place them the same way. To connect the devices you go to the Connections tab on the upper line and then pick what cable you need, then click what you want to connect to and then select a port, then do the same with the other device. To access CLI in a workstation, double click the PC, go to desktop and click on the Command Prompt app. 

## Lab 2-2: Observing LAN Activity
I found the Ethernet interface to use by using the interface name off of CLI and finding the one that matched. I filtered the packets on that interface by using the ICMP filter. I found the MAC addresses on layer 2 under Src: and Dst:. I had some issues deciding what MAC address was for what. I solved that by trying my pest to compare those addresses to the one I had and narrowing down the answers.

## Lab 3-1: ARP Observation
To clear a cache in Wireshark, click the stop button, then the start button and continue without saving. This clears Wireshark of all the packets its captured so far. You can use the ARP filter to only show the ARP packets in Wireshark.

## Lab 3-2: Observing ARP in Packet Tracer
To assign an IP address you go into the config tab in the PC, then click on FastEthernet1 on the left side then put in the IP where it specifies, or you can do the same in the IP Config app on the desktop tab. To enter admin mode on CLI you type enable in the interface. To view the mac address-table in CLI you type "show mac-address-table" into CLI while in admin mode.

## Lab 4-1: Simple Routing Lab
To connect to the router after setting up the OS all you do is plug an ethernet cable from the router into the computers ethernet port then configure the connection in the settings. To configure the router itself you look up the IP address tied to the router then set up the connection IPs as needed.

## Lab 5-1: IP/Subnet Mask Exercises
To convert an IP octet to binary, split the IP up, and subtract the numbers representing the 8 bits in an octet until the number reaches 0. For example the number 64. You can't subtract 128 from 64, making that value 0, but you can subtract 64 from 64 making the second bit a 1. Now, it's 0 and nothing else can be subtracted from it, meaning 64 equals 01000000 in binary. The network ID is the first 3 octets in the IP address and the host ID is the last octet. 

## Lab 5-2: Subnetting Charts
To subnet a network first you would find out how many total hosts you need per subnet. That would tell you what subnet mask you need to assign. Then you can assign IP addresses accordingly, avoiding the network and broadcast addresses. To find out the broadcast address and the range of useable IP's, you would look at the subnet mask to determine how many bits are used for hosts. That would tell you how many hosts there are per subnet. Allowing you to identify the broadcast address and then the range using that.

## Lab 6-1: Simple Subnet Design
The amount of subnets created are doubled per bit taken. For example, if you need 2 subnets, you take 1 bit, 4 subnets, 2 bits, so on and so forth.

## Lab 6-2: Simple Subnet Design - Packet Tracer
N/A

## Lab 12-1: Wireless Channels using IWLIST
TO BE ADDED

## Lab 12-2: Building WLAN in a Packet Tracer
In the lab we configured a WLAN and went through the steps of configuring wireless network security, using things like encryption and WPA2. We also focused on a little bit of ip addressing using a table and configuring ports. I ran into some issues near the end of the lab as I couldn't reach the webserver, but I utilized the ping command to see where the kink in the network was and it led me to find I addressed two ports backwards. After fixing that it reached the server no problem. 
