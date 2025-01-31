# My Watch has Ended, but Yours Just Started!

## Objectives

**In this lab, you will complete the following tasks:**

1. Install Zeek on an Ubuntu Linux system.

1. Capture and analyze network traffic.

1. Configure Zeek using ZeekControl.

1. Utilize Zeek scripts for traffic analysis.

1. Analyze network traffic using Zeek and associated tools.

1. Optionally explore Zui for traffic analysis.

1. Reflect on your learning.

### Part 1: Installing Zeek

**Steps:**

1. Access the Ubuntu Linux System via SSH:

   `ssh username@192.168.56.201`

2. Add Zeek repository and install:

   `echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee 
   /etc/apt/sources.list.d/security:zeek.list`

   `curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg -- 
   dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null`

   `sudo apt update`

   `sudo apt install zeek-6.0`

3. Create a directory for traffic analysis:

   `mkdir ~/traffic`

4. Copy Zeek script from Kali to Ubuntu:

   `scp extract-all-files.zeek username@192.168.56.201:~/traffic`

5. Modify the .bashrc file and update PATH:

   `nano ~/.bashrc`

   Add at the end of the file:

   `PATH=$PATH:/opt/zeek/bin`

   `export PATH`

   Save and exit, then run:

   `source ~/.bashrc`

6. Verify installation:

   `zeek --version`

**Deliverable 1.1: Provide a screenshot showing the Zeek version.**

![zeekdeliv1](https://github.com/user-attachments/assets/4a5bce5d-9555-4ad0-bba6-885ff38f42b6)

### Part 2: Capturing and Analyzing Network Traffic

**To generate traffic we'll do a few tests:**

1. ping to google.com and champlain.edu

2. curl or wget to ashemery.com

3. Downloading the SysInternal suite

**Steps:**

1. Start capturing network traffic:

   `sudo /opt/zeek/bin/zeek -i <interface> -C -w goad.pcap`

2. Generate network traffic:

* Ping `google.com` and `champlain.edu`

* Run `curl` or `wget` to `ashemery.com`

* Download the SysInternal suite

3. Stop capturing traffic using Ctrl+C

4. Analyze the PCAP file:

`sudo /opt/zeek/bin/zeek -Cr goad.pcap`

5. Use the file command:

`file goad.pcap`

**Deliverable 2.1: Screenshot of the file command result.**

![zeekdeliv2](https://github.com/user-attachments/assets/406f545e-3c69-40f7-89f3-c0e54ff34a04)

**Deliverable 2.2: Number and purpose of the files.**

![zeekdeliv2-2](https://github.com/user-attachments/assets/262588c6-63b8-4e58-9ecf-cad4e142269e)

6. View the contents of conn.log:

`cat conn.log`

**Deliverable 2.3: Explain the headers (e.g., `ts`, `uid`, `id.orig_h`).**

![zeekdeliv2-3](https://github.com/user-attachments/assets/132f91d3-893f-4339-ba91-e457583dfb47)

7. Parse results with `zeek-cut`:

`cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto`

**Deliverable 2.4: Results and explanation of how to add duration and a unique identifier.**

![zeekdeliv2-4](https://github.com/user-attachments/assets/3a1ea2b0-21ee-4b64-ad82-f61e938a6d8c)

8. Locate domain details:

   * Identify where you found information about the domains accessed.

**Deliverable 2.5: Details for each of the three tests.**

![zeekdeliv2-5](https://github.com/user-attachments/assets/248c48df-fbe1-4adc-8cc1-b3c49401dc68)

### Part 3: Configuring Zeek using ZeekControl

**Steps:**

1. Start ZeekControl:

`sudo /opt/zeek/bin/zeekctl`

2. Check the deployment status:

`status`

**Deliverable 3.1: Status of Zeek, deployment type, where it’s running, and start time.**

![zeekdeliv3-1-1](https://github.com/user-attachments/assets/4d0a87ed-fe52-4122-ad0d-5a46eb9a9e87)

![zeekdeliv3-1-2](https://github.com/user-attachments/assets/657c00c3-1057-46aa-9b0b-460003676e86)

![zeekdeliv3-1-3](https://github.com/user-attachments/assets/12c76646-a224-43f9-8ef2-782ba837dabd)

![zeekdeliv3-1-4](https://github.com/user-attachments/assets/71296e26-e1ec-4141-9d1f-71b9c737b90d)

3. Explore commands using `help`

**Deliverable 3.2:**

* Disk usage stats
![zeekdeliv3-2-1](https://github.com/user-attachments/assets/35a22ecb-fc8e-4841-8082-6f65cfb32723)

* Loaded scripts
![zeekdeliv3-2-2](https://github.com/user-attachments/assets/885364cb-e499-4272-9127-565964c19411)

* Purpose of the deploy command

* Locations of zeekbase and zeekscriptdir

* Running version of Zeek

* Log storage location

### Part 4: Using Zeek Scripts

**Steps:**

1. Create directories for each PCAP file:

`mkdir ~/traffic/pcap1 ~/traffic/pcap2`

2. Run Zeek with the script:

`cd ~/traffic/pcap1`

`sudo /opt/zeek/bin/zeek -Cr 2018-05-24-Trickbot-infection-in-AD-environment.pcap extract-all-files.zeek`

**Deliverable 4.1: Changes in the directory after running the script.**



3. Check file types:

`file *`

**Deliverable 4.2: How can we check what file types are extracted?.**

4. Identify file origins:

   * Determine where each file came from.

**Deliverable 4.3: Explanation of file origins.**

![zeekdeliv4-3-1](https://github.com/user-attachments/assets/38d92187-8435-4492-af66-1f2010081a82)

### Part 5: Traffic Analysis using Zeek + Friends

1. Clear Windows Event Logs:

`for /F "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"`

2. Utilize CrackMapExec discovery:

`sudo crackmapexec smb 192.168.56.1/24`

**Deliverable 5.1: Screenshots and explanation of Zeek logs related to CrackMapExec traffic.**

![zeekdeliv5-1-1](https://github.com/user-attachments/assets/704bd7b6-cf36-405c-838f-183dc4cc6f2e)

**Deliverable 5.2: Windows Event Logs**

* Network Connections
![zeekdeliv5-2-1](https://github.com/user-attachments/assets/188e6000-8702-49f7-9462-5644ecf75fee)

* Null Sessions
![zeekdeliv5-2-2](https://github.com/user-attachments/assets/3fb3db72-1a3b-46be-9f20-09f36e717a29)

* User Enumeration
![zeekdeliv5-2-3](https://github.com/user-attachments/assets/017d18ca-5d11-4856-be8e-ac4b2bc3d415)

* Weird User Logon/Logoff
![zeekdeliv5-2-4](https://github.com/user-attachments/assets/9b150921-71e3-4faf-96ba-cb7569e71c28)

* Other findings?
![zeekdeliv5-2-5](https://github.com/user-attachments/assets/518bcf67-c60f-493a-bea2-02e2ff5a8a72)

3. Clear the logs:

Clear Zeek and Windows logs before proceeding. For Windows just repeat the process same as before, for zeek, enter the `/traffic` directory and delete all the `.log` files

4. Start Nmap scan

`sudo nmap -Pn -p- -sC -sV -oA full_scan_goad 192.168.56.10-12,22-23`

**Deliverable 5.3: Zeek logs related to Nmap traffic, with explanations and screenshots.**
![zeekdeliv5-3-1](https://github.com/user-attachments/assets/676c501a-1b85-4933-83b7-d1d4b33b5afb)

The major `.log` file I found showing evidence of the nmap scan was the conn.log file. It showed repetitive connection attempts across a huge amount of ports, which is large evidence of an nmap scan.

**Deliverable 5.4: Screenshots and explanations of Windows Event Logs (e.g., network connections, null sessions).**

* Network Connections
![zeekdeliv5-4-1](https://github.com/user-attachments/assets/0e370fa1-211a-43bc-b6cc-50e1043168d5)

* Null Sessions
![zeekdeliv5-4-2](https://github.com/user-attachments/assets/31bc9c17-5a16-4e5a-870a-07440710bb6a)

* User Enumeration
![zeekdeliv5-4-3](https://github.com/user-attachments/assets/6fb134ba-aff8-4425-a667-278544a715bb)

* Weird User Logon/Logoff
![zeekdeliv5-4-4](https://github.com/user-attachments/assets/d9d8caa6-4633-43f7-bedd-d385ff65809c)

* Other findings?
![zeekdeliv5-4-5](https://github.com/user-attachments/assets/adec8736-1535-4169-acd9-632d7c03fd7f)

### Part 6: Reflection