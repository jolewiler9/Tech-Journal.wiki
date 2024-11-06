## Roadmap
In this lab, I worked to install Xubuntu on a SuperMicro host, configure Chrome Remote Desktop (CRD), and set up and access an OpenStack cloud environment using MicroStack. This required us to complete several tasks, from preparing a bootable USB installer to configuring OpenStack and launching an instance. Screenshots were captured to document CRD setup and the OpenStack Dashboard as deliverables.

## Tasks

**Task 1: Prepare USB Installer**

1. Downloaded the Xubuntu 22.04 ISO from the X:/ drive.
1. Created a bootable USB installer with Rufus, using default settings and a 16 KB block size.

**Task 2: Prepare SuperMicro for Installation**
1. Obtained the IPMI IP address.
1. Connected the USB installer to the SuperMicro.
1. Accessed the SuperMicro through IPMI, launching the iKVM interface.

**Task 3: Install Xubuntu on SuperMicro**
1. Rebooted the SuperMicro, accessed the boot menu with F11, and selected the USB drive (UDISK).
1. Installed Xubuntu, avoiding network-assisted installation and upgrade prompts.
1. Created a simple username, configured networking per assignment specifications, and installed Chrome Remote Desktop (CRD).
1. Verified the CRD service status with systemctl status chromeremotedesktop@{username} to ensure it was active.

**Task 4: Install OpenStack with MicroStack**
1. Installed MicroStack using the command:
`sudo snap install microstack --devmode --beta`
1. Initialized MicroStack with:
`sudo microstack init --auto --control`

**Task 5: Accessing OpenStack**
1. Retrieved the admin password for OpenStack with:
`sudo snap get microstack config.credentials.keystone-password`
1. Accessed the OpenStack web interface at http://10.20.20.1 and logged in.
1. Confirmed the presence of the CirrOS image and launched a test instance with:
`microstack launch cirros --name test`
1. SSH’d into the CirrOS instance using the generated command:
`sudo ssh -i /home/jared/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.220`

## Troubleshooting

**Chrome Remote Desktop:** Faced black screens regularly, refusing connection, and still haven't been able to figure out the issue