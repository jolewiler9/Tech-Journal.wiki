## Roadmap
This milestone was dedicated to creating and deploying a Windows Server GUI image on OpenStack to confirm compatibility with Windows-based virtual machines.

## Part 1: Prerequisites and System Setup

**1. Enable IP Forwarding on OpenStack Host:**

To support networking between instances, I enabled IP forwarding on the OpenStack host by updating sysctl settings. I edited /etc/sysctl.conf to persist the setting:

`sudo nano /etc/sysctl.conf`

Uncommented: `net.ipv4.ip_forward = 1`

**1. Installing KVM Dependencies:**

Ensured that KVM tools were installed on the OpenStack server for Windows virtualization by running:

`sudo apt upgrade`

`sudo apt install qemu-kvm libvirt-daemon-system bridge-utils virtinst virt-manager`

**User Permissions:** Added my user to the libvirt group for permission to use KVM:

`sudo usermod -aG libvirt`

After logging back in, I verified the group membership and started the virt-manager GUI.

## Part 2

## Reflection