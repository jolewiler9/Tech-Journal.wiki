# Milestone 1: ESXi and Basic Networking
## Roadmap
**Part 1:** Installation of ESXI on your SuperMicro Server

The rough steps you will take, document, and test include:

- Access the server console iKVM
- Boot to an ESXi8 Installer USB Stick
- Install ESXi 8
- Configure the Management Network

**Part 2:** Configuration of Data Stores

Once ESXi is installed you will configure your extra disk as a repository for your Virtual Machines and ISOs

**Part 3:** Creating an Internal Virtual Network

We will create a virtual switch and portgroup for our own Enterprise Network

**Part 4:** Configuring your Firewall and Management System

Virtual resources also need to communicate externally, we will do this by creating a firewall with one leg on Freeman/CYBER and the other on your virtual LAN.

## Part 1
**Installing ESXi on SuperMicro**

1. Download Rufus to local system

![Screenshot 2024-08-28 121144](https://github.com/user-attachments/assets/f8401820-6a8f-4f76-b1c4-c9ca30629f56)

2. Select blank USB drive through Rufus

3. Select ESXi ISO, leave all options default, and format

4. Click "Yes" on any popups

5. Plug USB into SuperMicro 14 (number varies according to assigned micro)

6. Reboot and enter boot menu (F11)

7. Select the USB in boot menu

8. Set root password

9. Wait for install

![Screenshot 2024-08-28 115208](https://github.com/user-attachments/assets/f89ad441-af5d-4092-86fb-aa1c7bf1edbf)

**Initial Configuration for SuperMicro**

1. Select "Configure Management Network"

2. Configure IPv4 and DNS according to assigned addressing 

    * IP Address: 192.168.3.214/24 (assigned; therefore this is different)
    * Default Gateway: 192.168.3.250
    * DNS Address: 192.168.4.4-5
    * Hostname: Super14 (Also assigned, number will be different)

![Screenshot 2024-09-04 112610](https://github.com/user-attachments/assets/914b1613-14e6-4355-9da2-6b9378698d68)

![Screenshot 2024-09-04 112620](https://github.com/user-attachments/assets/4ee739af-12b6-4915-ad78-c36f83c17552)

3. Physically ensure networking cables are connected to the Micro

4. Go to Network Adapters

5. Select the connected port with space

![Screenshot 2024-09-04 113452](https://github.com/user-attachments/assets/63b7ad7f-ef2b-4450-81ac-64cf750cd304)

6. Ensure you can navigate to your IP on a browser for continued setup
 
## Part 2
**Configuring Datastores**

1. Access VSphere via web (https://192.168.3.x)

2. Navigate to the storage tab on the left panel

3. Select "New Datastore" on the top left

![Screenshot 2024-09-04 092807](https://github.com/user-attachments/assets/8f517e9e-4105-4b1c-9688-0216a3149fa7)

4. Keep everything default except name (e.g. datastore2-super14)
   
   > Be sure to rename datastore 1 as well

![Screenshot 2024-09-04 092822](https://github.com/user-attachments/assets/4a9b7b5e-f1ad-4ac0-95f1-759c2989112e)

5. On the top menu select "Datastore Browser"

6. Select datastore2 and select "Create directory"

7. Name the directory ISOs and import a pfsense and xubuntu ISO file from file share

![Screenshot 2024-09-04 092843](https://github.com/user-attachments/assets/662f25ea-ae4e-4e55-af17-e304871653f7)

## Part 3
**Creating Internal Virtual Network**

1. Navigate to the Networking tab on the left panel

2. Select "Virtual switches" at the top

3. Select to "Add standard virtual switch"

4. Keep default settings and name it 350-internal

Now the switch needs an assigned port group

1. Under the Networking tab go back to "Port groups" at the top

2. Select "Add port group"

3. Name it the same as the switch (350-internal), and select the switch as 350-internal

![Screenshot 2024-09-04 115352](https://github.com/user-attachments/assets/fb403c16-ab9c-41eb-9b62-0e8694ee3cbb)

4. Ensure the 350-internal port group is tied to the 350-internal vSwitch

![Screenshot 2024-09-04 101050](https://github.com/user-attachments/assets/f6982b95-5cab-4fb4-911f-c3e279e651f1)

## Part 4

**Configuring Firewall and MGMT systems**

  > Lets start first with the firewall system

1. Navigate to Virtual Machines on the left panel

2. Select to "Create/Register VM" 

3. Select Name and Guest OS

   * Name: fw-350
   * Compatibility: ESXi 6.5
   * Guest OS Family: Other
   * Guest OS Version: FreeBSD (64 Bit)

4. Select datastore2 for storage

5. Customize hardware

   * 2GB Memory
   * 12GB Hard Disk
   * 2 Network cards, #1 on VM Network and #2 on 350-internal
   * CD Drive pointing at pfSense ISO file

6. Confirm and boot

7. Wait for install

8. Set WAN interface IPs

   * WAN/em0
   * IP Address: 192.168.3.24/24 (This is mine, get your own)
   * IP Gateway: 192.168.3.250

9. Set LAN Interface IPs

   * IP Address: 10.0.17.2/24

**MGMT System Setup**

  > This is necessary to finish the firewall

1. Repeat VM creation (Xubuntu wasn't found so just make it Linux)

2. Set hardware

   * 5GB Memory
   * 2 CPU
   * 30GB Storage
   * Point CD at Xubuntu ISO

3. Start install
   > Create a generic user for recovery sake

4. Once install is finished reboot and remove CD

5. Put on 350-internal and address

   * IP Address: 10.0.17.100/24
   * IP Gateway: 10.0.17.2
   * DNS: 1.1.1.1

**Finishing up PF**
  > The rest of the setup is done over browser gui

1. On Xubuntu system, navigate to 10.0.17.2 through a browser

2. Go through the wizard and change the following:
   
   * Hostname: pfX, X being server number
   * Domain: *yourname*.local
   * DNS Server: 1.1.1.1
   * Uncheck block RFC1918
   * Create an admin password 

3. Ensure connectivity by pinging google from your Xubuntu box