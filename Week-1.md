# Milestone 1: ESXi Setup for 480 Environment

## Roadmap

### Part 1: Installation of ESXi on Your Physical Server

The steps to document, test, and implement include:

* Access the server console via iKVM.

* Boot to an ESXi 8 Installer USB Stick.

* Install ESXi 8.

Configure the Management Network with a static IP assignment.

### Part 2: Configuration of Data Stores

Once ESXi is installed, configure your secondary disk as a repository for your Virtual Machines and ISOs.

### Part 3: Creating an Internal Virtual Network

Create a virtual switch and port group to simulate your internal enterprise network.

### Part 4: Configuring Firewall and Management Systems

Deploy a firewall VM with one interface on the external WAN and another on your virtual LAN, and set up a management VM to finalize firewall configuration.

## Implementation

### Part 1: Installing ESXi on Your Server

**Preparing the Installation USB**

* Download Rufus from the Microsoft Store.

* Insert a blank USB drive into your workstation.

Launch Rufus and:

* Select your USB drive.

* Choose the ESXi 8 ISO file.

* Leave all other settings as default.

* Click "Start" and confirm any pop-ups.

Once the process completes, eject the USB drive safely.

**Installing ESXi**

* Plug the prepared USB drive into your assigned server.

* Access the server console via iKVM.

* Reboot the server and press F11 to access the boot menu.

* Select the USB drive as the boot source.

Follow the installation prompts:

* Accept the EULA.

* Select the server’s storage drive for installation.

* Set a root password.

Wait for the installation to complete, then remove the USB drive and reboot.

**Initial Configuration**

From the ESXi Direct Console Interface (DCUI), select Configure Management Network.

Configure IPv4 and DNS settings based on the course spreadsheet:

* IP Address: Assigned static IP 192.168.3.231

* Default Gateway: 192.168.3.250

* DNS Server: 192.168.4.4-5

* Hostname: super31 

Ensure the physical network cables are properly connected.

Verify connectivity by accessing the ESXi web interface from a browser (e.g., https://192.168.3.231).

### Part 2: Configuring Datastores
(_My machine had no second datastore, but if its needed_)

* Log in to the ESXi web interface.

* Navigate to the Storage tab.

Select New Datastore and:

* Choose your secondary disk.

* Name the datastore (e.g., datastore2-super31).

Rename the default datastore to reflect your environment.

Create an "ISOs" directory on datastore2 via the Datastore Browser and upload the provided pfsense and xubuntu ISO files.

Part 3: Creating an Internal Virtual Network

Navigate to the Networking tab.

Create a new Virtual Switch:

Name: 480-internal.

Add a new Port Group:

Name: 480-internal.

Associate it with the 480-internal virtual switch.

Confirm the port group and switch are correctly linked.

Part 4: Configuring Firewall and Management Systems

Deploying the Firewall VM

Navigate to Virtual Machines and select Create/Register VM.

Configure the VM:

Name: 480-fw.

Compatibility: ESXi 6.5 or later.

Guest OS Family: Other.

Guest OS Version: FreeBSD (64-bit).

Storage: datastore2.

Customize hardware:

Memory: 2GB.

Hard Disk: 12GB.

Network Adapters:

Adapter 1: VM Network.

Adapter 2: 480-internal.

CD Drive: Mount the pfsense ISO.

Complete the setup and power on the VM.

Configure the firewall:

WAN Interface (em0):

IP Address: 192.168.3.24/24.

Gateway: 192.168.3.250.

LAN Interface (em1):

IP Address: 10.0.17.2/24.

Deploying the Management VM

Repeat the VM creation process for the management system:

Name: xubuntu-wan.

Guest OS Family: Linux.

Guest OS Version: Ubuntu 64-bit.

Storage: datastore2.

Customize hardware:

Memory: 5GB.

CPU: 2 vCPUs.

Storage: 30GB.

Network Adapter: 480-internal.

CD Drive: Mount the xubuntu ISO.

Complete the installation and create a generic administrative user.

Configure network settings:

IP Address: 10.0.17.100/24.

Gateway: 10.0.17.2.

DNS: 1.1.1.1.