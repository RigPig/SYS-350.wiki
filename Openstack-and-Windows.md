I have Openstack configured and usable on my physical server in the Freeman lab. It needs to be able to support Windows boxes.
## IP Forwarding
- Enable IP forwarding on my linux box hosting microstack

`sysctl -w net.ipv4.ip_forward=1`

edit sysctl.conf 

`net.ipv4.ip_forward = 1`
## KVM
- KVM is needed to create and manage VMs like the Windows Server Image I implemented into microstack

`sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager`

`sudo systemctl is-active libvirtd`

`sudo virt-manager` -> KVM Virtual Machine Manager 
![image](https://github.com/user-attachments/assets/3b1f23f5-8423-4a8b-95d0-c620d85fc550)

## Image Creation
- Created a Windows Server 2019 VM through KVM, Installed CloudBase-Init and VirtIO tools, sysprepped the server image, and exported it as a qcow2 file.
 - VirtIO and CloudBase-Init allows the image to be compatible with openstack
![image](https://github.com/user-attachments/assets/a56f6a2b-f438-4f3a-bdcb-2774e249ee1b)
![image](https://github.com/user-attachments/assets/a4699ab3-4125-428a-a5e2-1a82f7b439af)
![image](https://github.com/user-attachments/assets/1d9b5aa6-3d0e-4ed8-a3c2-c687136b29d8)
## Image -> Microstack

- Uploaded the prepared qcow2 image to OpenStack using the CLI:
`microstack.openstack --insecure image create \
    --disk-format qcow2 \
    --container-format bare \
    --file ~/Desktop/win2019.qcow2 \
    --public winsrv2019
`
`microstack.openstack --insecure image list` to verify its activation
## Networking
- Created virtual networks, routers, floating IPs and security groups so the Windows Server VM can function properly
- Subnet range of 10.20.30.0/24

`microstack.openstack --insecure floating ip create external
`
-Ensured security group rules allowed RDP, SSH, and ICMP traffic.

## Launching the windows instance
- With all the created configurations needed for the image to launch an instance, launch the server VM!

`microstack.openstack --insecure server create \
    --flavor mediumbigsys350 \
    --image winsrv2019 \
    --network sys350 \
    --key-name sys350 \
    sys350-server19instance`

## Compare to vSphere 
**I'm just going to state I love vSphere so much more. It feels like it simplifed the processes of configuring VMs with really nice templates and GUI, and the network integration was easier to setup. OpenStack was fun to work with and I learned invaluable skills that I will never forget, but its manual configuration was a pain. I didn't actually mind its manual configuration alone per se, but the manual configuration of using openstack, a linux based virtualization technology, to host windows VMs, through manual configuration, is a pain.**