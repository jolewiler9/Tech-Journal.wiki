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
   
   * Be sure to rename datastore 1 as well

![Screenshot 2024-09-04 092822](https://github.com/user-attachments/assets/4a9b7b5e-f1ad-4ac0-95f1-759c2989112e)

5. On the top menu select "Datastore Browser"

6. Select datastore2 and select "Create directory"

7. Name the directory ISOs and import a pfsense and xubuntu ISO file from file share

![Screenshot 2024-09-04 092843](https://github.com/user-attachments/assets/662f25ea-ae4e-4e55-af17-e304871653f7)

## Part 3
**Creating Internal Virtual Network**

## Part 4