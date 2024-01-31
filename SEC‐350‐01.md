# Lab Entries for SEC-350
## Lab 1-1: Routing and DMZ

In the opening lab for SEC-350 we work on completing the starting configurations for RW01, FW01, WEB01, and LOG01. This is the roadmap for the lab:

**Rw01: This is the “road warrior” linux laptop.  A computer that sits outside your organization's network**
* Add sudo user
* Configure IP configuration (ip, mask, gateway etc.)
* Configure IP route to direct certain traffic to the organization’s DMZ

**Fw01: This is a vyos router/firewall that connects the SEC-350 (ISP), DMZ, and LAN networks**
* Add and set adapters in VSphere
* Configure hostname
* Configure ip address configuration per the 3 interfaces
* Set default routing rules
* Set DNS forwarding and forwarding rules
* Set NAT rules

**Web01: This is the organization's CENTOS web server in the DMZ**
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration (static) including Gateway and DNS
* Set firewall rules
* Configure as a web server
* Configure as rsyslog client

**Log01: This is the organization’s CentOS log server (in DMZ for now)**
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration (static) including Gateway and DNS
* Set firewall rules
* Configure as rsyslog server

### Configuring RW01

I started with the basic configuration of RW01. The steps were very straightforward, we changed the passwords for the default accounts using the `passwd` command. We also added a new sudo user to use for ourselves and reset the hostname for the system to represent its purpose. I then configured the IP addressing by going into the adapter settings within Ubuntu and manually adding the addresses that are needed, including the DNS, Gateway, and set IP.

### Configuring FW01

Moving to FW01, we utilized a vyOS system as a firewall for our network. **IMPORTANT NOTE** With vyOS all commands utilized in changing default configurations within the system must be committed to the system using the `commit` command and then saved to the overall boot configuration with the command `save`. We started by setting the hostname with `set system host-name`. Next we changed the network interfaces descriptions, to better understand which will be used for what. The major command used was to set the interfaces IP addressing, this was done with `set interfaces ethernet ethX address IP/MASK`. After we also needed to set the default gateway as well as the DNS server. `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` This tells the system when routing the next immediate hop to route traffic will be 10.0.17.2, the default gateway. `set system name-server 10.0.17.2` This command sets the same default gateway server as the server utilized when using DNS. 

### Configuring WEB01 and FW01

Web01 was one of the largest hurdles in early configuration. Its a web server being connected to a DMZ network to increase inner network security. Using `nmtui` we set the ip addressing including the DNS and gateway servers. After other basic configuration (hostname, sudo users, password changes) we needed to configure the FW01 further to allow it to properly route and receive traffic from the DMZ. To do so we needed to configure source NAT rules to apply to our WAN and DMZ addresses. The command used were:
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`: This just sets a description for the NAT rule in question
* `set nat source rule 10 outbound-interface eth0`: This sets the outbound interface as eth0, or the WAN interface
* `set nat source rule 10 source address 172.16.50.0/29`: This command defines the source address range that will be effected by this NAT rule
* `set nat source rule 10 translation address masquerade`: This command specifies that masquerade will be used in the translation for the source addresses, meaning it will use its own IP for the translation

This opens pinging by IP but still not hostname. 

### Configuring FW01 with DNS forwarding

This was done with just a handful of commands configuring the DNS forwarding service.
* `set service dns forwarding listen-address 172.16.50.2`: This sets the listening address for DNS forwarding, allowing DNS queries from this address specifically
* `set service dns forwarding allow-from 172.16.50.0/29`: This command specifies that DNS queries in general will only be allowed from the IP range of 172.16.50.0/29. Its a security method of restricting the service to only a specific set of IPs
* `set service dns forwarding system`: This command enables DNS forwarding on the system overall
* `commit`
* `save`

This opens the ability to use DNS to reach systems using their hostname ALONG with their IP.

### Configuring LOG01

Log01 is a basic Centos machine. Using `nmtui` configuring things like hostname and IP addressing is rather straightforward. I set the DNS and and the Gateway as the DMZ firewall address. After basic configuration the next step was getting and configuring HTTP and Firewalld on web01. The `yum` command was used to install HTTP and `systemctl` was used to enable and start the HTTP service. To properly configure Firewalld to allow HTTP traffic, I used the command `sudo firewall-cmd --add-service=http --permanent` to open the ports needed  for HTTP and allow them to stay open even after system reboots.

### Testing HTTP on RW01 (WAN system)

To do this we had to configure where the traffic meant for the DMZ network would be routed to, to properly reach its intended destination, the WEB01 server. This meant that traffic from the 10.0.17.0 network, needed to be routed from the 10.0.17.126 address on FW01. This was rather simple, as we just needed to go into the connection settings and add a specified route to our current connection. This route would be set to send anything addressed with the DMZ network addresses (172.16.50.0/29) would be routed to the WAN interface on the firewall (10.0.17.126). If configured correctly, I should be able to reach WEB01's HTTP test page from RW01

### Configuring rsyslog services on LOG01

The next step in our network was to configure rsyslog to receive log entries from WEB01 to LOG01. Once I got rsyslog installed onto the system, I had to open up ports 514 for TCP and UDP to allow for syslog traffic. I did this using a similar `firewall-cmd` command to the last one. `sudo firewall-cmd --add-port=514/(TCP or UDP) --permanent` allows port 514 to be open to TCP and UDP traffic for syslog. Even though we only utilize UDP in this lab, be sure to open both TCP and UDP for the future. After the ports are added, the syslog config file needs slight changes to enable it to operate. Uncomment the two lines below both "Provides UDP syslog reception" and "Provides TCP syslog reception". You can then check using the command `netstat -tupan | grep 514`. This will show you specifically the ports syslog is running on.

### Configuring syslog client on WEB01

The next step is to enable the logs to be sent by implementing a syslog client on the web server. This is done after installing syslog then creating a config file for it within /etc/rsyslog.d/sec350.conf. The contents of this file are simple, "user.notice @172.16.50.5. This allows notices to be sent to the system 172.16.50.5 (LOG01) using UDP, which is specified by the single @ symbol. Once this is finished, rsyslog should be fully configured between LOG01 and WEB01, allowing you to send a test message from WEB01 to LOG01.

### SSH testing

The last part of this lab was simply engaging in a layered SSH session from RW01 to WEB01 and finally to LOG01. Going from RW01 to WEB01 just input `ssh user@systemIP` and do the same with LOG01 after successfully starting the first SSH session.