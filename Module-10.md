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

## Part 2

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


## Reflection