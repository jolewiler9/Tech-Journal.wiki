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

**Deliverable 2.2: Number and purpose of the files.**

6. View the contents of conn.log:

`cat conn.log`

**Deliverable 2.3: Explain the headers (e.g., `ts`, `uid`, `id.orig_h`).**

7. Parse results with `zeek-cut`:

`cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto`

**Deliverable 2.4: Results and explanation of how to add duration and a unique identifier.**

8. Locate domain details:

   * Identify where you found information about the domains accessed.

**Deliverable 2.5: Details for each of the three tests.**

### Part 3: Configuring Zeek using ZeekControl

**Steps:**

1. Start ZeekControl:

`sudo /opt/zeek/bin/zeekctl`

2. Check the deployment status:

`status`

**Deliverable 3.1: Status of Zeek, deployment type, where it’s running, and start time.**

3. Explore commands using `help`

**Deliverable 3.2:**

* Disk usage stats

* Loaded scripts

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

**Deliverable 4.2: Explanation of file types.**

4. Identify file origins:

   * Determine where each file came from.

**Deliverable 4.3: Explanation of file origins.**

### Part 5: Traffic Analysis using Zeek + Friends

1. Clear Windows Event Logs:

`for /F "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"`

2. Utilize CrackMapExec discovery:

`sudo crackmapexec smb 192.168.56.1/24`

**Deliverable 5.1: Screenshots and explanation of Zeek logs related to CrackMapExec traffic.**

3. Clear the logs:

Clear Zeek and Windows logs before proceeding. For Windows just repeat the process same as before, for zeek, enter the `/traffic` directory and delete all the `.log` files

4. Start Nmap scan

`sudo nmap -Pn -p- -sC -sV -oA full_scan_goad 192.168.56.10-12,22-23`

**Deliverable 5.3: Zeek logs related to Nmap traffic, with explanations and screenshots.**

**Deliverable 5.4: Screenshots and explanations of Windows Event Logs (e.g., network connections, null sessions).**

### Part 6: Reflection