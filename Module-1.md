# Milestone 1: ESXi and Basic Networking

## Roadmap

Installing ESXi

Review your [Super-Micro assignments](https://docs.google.com/spreadsheets/d/1k7VWVWzJVGOepuEVMNOV_6CoB2tBt4fOKAb3C6KyGyQ/edit?usp=sharing)

Create a bootable ESXI USB

Plug a ESXi installer USB into your Super

Access your Super via a browser using the IPMI IP Address

Creds will be emailed to you

Use the iKVM for the install - F11 allows you to boot to USB

Select smaller drive to install to

(you may only have 1 drive, in that case, select that one)

Mostly defaults during installation

Grab your DHCP IP

Configure with your static IP and DNS

Configuring Datastores

Access VSphere via web (Deliverable 1)

Add/Rename datastores so that they are “datastore1-superX” and  “datastore2-superX” where X is your super # (Deliverable 2)

(you may only be able to create 1 datastore if you only had 1 drive in your super, that’s fine!)

Create an ISO folder in Datastore 2

(or in datastore1 in the case that your super has 1 drive)

Upload xubuntu and pfsense ISOs from Cyber-Share X:

Create VSwitch

(Deliverable 3)

Create pFsense Firewall and LAN Management workstation

Start the pfSense VM install 

Create Management VM

Complete pfSense VM configuration

Deliverable 4