## Roadmap
This milestone was dedicated to creating and deploying a Windows Server GUI image on OpenStack to confirm compatibility with Windows-based virtual machines.

## Part 1: Prerequisites and System Setup

**1. Enable IP Forwarding on OpenStack Host:**

* To support networking between instances, I enabled IP forwarding on the OpenStack host by updating sysctl settings:

`sudo sysctl -w net.ipv4.ip_forward=1`

* I edited /etc/sysctl.conf to persist the setting:

`sudo nano /etc/sysctl.conf`
* Uncommented: `net.ipv4.ip_forward = 1`

**2. Installing KVM Dependencies:**

* Ensured that KVM tools were installed on the OpenStack server for Windows virtualization by running:

`sudo apt upgrade`

`sudo apt install qemu-kvm libvirt-daemon-system bridge-utils virtinst virt-manager`

* **User Permissions:** Added my user to the libvirt group for permission to use KVM:

`sudo usermod -aG libvirt`

* After logging back in, I verified the group membership and started the `virt-manager` GUI.

## Part 2: Image Creation and Configuration

**1. Download ISO Files and VirtIO Drivers:**

* Downloaded VirtIO drivers and the Windows Server ISO to the `/var/lib/libvirt/images` directory:

    * VirtIO Drivers: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

    * Windows ISO: http://192.168.3.185/files

**2. Create Windows Server Base Image in Virt-Manager:**

* Configured a new virtual machine in virt-manager:

    * **CPU:** 2 CPUs

    * **Memory:** 4096MB

    * **Storage:** Created a 25GB disk with Raw format in /var/lib/libvirt/images.

    * **Customization:** Set disk bus to VirtIO and NIC to VirtIO.

* Added two CDROMs:

    * Primary: Windows Server ISO

    * Secondary: VirtIO ISO for driver installation during setup.

**3. Windows Installation and Configuration:**

* Booted the VM with the Windows Server ISO and completed setup:

  * Selected **Desktop Experience.**

  * Loaded VirtIO drivers for storage and network, ensuring compatibility with KVM.

  * Ran initial configurations via sconfig, including setting time to EST, manual updates, and enabling RDP:

    * `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`

  * Installed Cloudbase-Init for OpenStack integration and ran sysprep, allowing OpenStack to handle instance provisioning.

## Part 3: Importing and Deploying the Image on OpenStack

**1. Network and Security Group Configuration:**

* Created a new OpenStack network (`sys350`) with a subnet (`10.20.30.0/24`) and enabled DHCP.

* Configured security groups to allow **SSH**, **RDP**, and **ICMP**.

* Allocated a floating IP for external access and set up a keypair for SSH access.

**2. Importing the Windows Image:**

* Transferred the Windows Server 2019 image to my desktop, then imported it into OpenStack:

  * `microstack.openstack image create --disk-format raw --min-disk 0 --min-ram 0 --file ~/Desktop/win2019.img --public winsrv2019`

**3. Creating and Launching an Instance:**

* Defined a custom flavor with the required specs:

  * `microstack.openstack flavor create --ram 4096 --disk 30 --vcpus 2 mediumbigsys350`

* Launched an instance from the imported image:

  * `microstack.openstack server create --flavor mediumbigsys350 --image winsrv2019 --network sys350 --key-name sys350 sys350-server19instance`

* Added the instance to the sys350securitygroup to ensure it followed defined security protocols.

**4. Assigning Floating IP and Testing Connectivity:**

* Associated a floating IP with the instance to allow external RDP and ICMP access:

  * `microstack.openstack server add floating ip sys350-server19instance <floating_ip>`

Verified connectivity by pinging the floating IP and establishing an RDP session via Remmina.

## Reflection

This milestone provided a complex look at OpenStack’s process for creating and deploying a Windows Server instance. The experience highlighted the additional configuration and steps required when working with Windows on a Linux-based virtualization platform. Unlike the vSphere deployment, where Windows integration was more straightforward due to built-in support, OpenStack required manual VirtIO driver setup, IP forwarding, and additional image preparation to ensure compatibility.

**Networking Summary**

The virtual networking in OpenStack used for this deployment involves internal and external IPs. The sys350 network provides an isolated subnet for instance communication, while floating IPs facilitate NAT-based access for external traffic. This setup allows internal network security while still enabling remote access through OpenStack’s external network configuration.