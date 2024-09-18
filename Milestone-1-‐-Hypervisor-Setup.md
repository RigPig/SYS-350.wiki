#  1: Installation of ESXi 8 on SuperMicro Server

 Downloaded the ESXi 8 installer on a USB stick via [rufus](https://rufus.ie/en/)
- Specified the VMvisor ISO to be formatted and plugged the USB into my hypervisor on the server rack 
![image](https://github.com/user-attachments/assets/f40025ad-8932-4283-9d9f-45d52a34e33e)

# 2: Setting up ESXi
- Using the creds emailed to me, signed into the supermicro management console
![image](https://github.com/user-attachments/assets/8e5f5cc3-d0a9-41fe-b9c8-ecc864e29040)
- Set an IP, subnet, gateway, DNS and hostname for the ESXi host
![image](https://github.com/user-attachments/assets/c75c3e89-125f-4158-b6a0-5201543f3e81)
- I can now log into the hypervisor 
![image](https://github.com/user-attachments/assets/325f8b30-812f-4d8c-bc64-58b7866b7402)

# 3: Datastores
- Through the vsphere hypervisor web interface, I renamed the primary datastore 
![image](https://github.com/user-attachments/assets/40cfb95d-4bca-41f2-b038-400676d42f0e)

- Created a folder to hold all the VMs 

![image](https://github.com/user-attachments/assets/d804bcfc-2cb4-4e23-980a-92268b8f288c)

- Created a virtual switch for the internal LAN

![image](https://github.com/user-attachments/assets/0f92db4d-8a44-453e-a7c3-93993189a92c)
 
- Configured a port group and assigned it to the virtual switch

# 4:  pfSense Firewall and Management VM

- Uploaded the pfSense ISO file from the X: cyber drive to my datastore

![image](https://github.com/user-attachments/assets/7f69103f-eeba-47e2-9091-8fd7b0c01301)

- Set the pfSense WAN and LAN network assignments. 
![image](https://github.com/user-attachments/assets/c5c84b44-a12b-4f3d-8dae-a4db26f1c3b6)

[tech journal from SYS-255 on pfSense](https://github.com/RigPig/SYS-255-Tech-Journal/wiki/Virtual-Firewall-and-Windows-10-Configuration)

- Created the management VM (Xubuntu) and tested communication through the pfSense firewall to ensure connectivity to external networks

![image](https://github.com/user-attachments/assets/bac1b541-b4ef-4b77-b92e-a92dce11b949)

![image](https://github.com/user-attachments/assets/b1e50c1d-550a-4355-97f0-82ae7d6871aa)



