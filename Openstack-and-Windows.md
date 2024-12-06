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
