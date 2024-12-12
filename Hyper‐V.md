I've worked with ESXi and Openstack hypervisors, now its time to see Microsofts version Hyper-V

# Configuring Windows Server
The bootable USB has been the starting point for all hyper-visor setups and this is no different. I use Rufus to created a bootable drive with a windows sever 2019 ISO and configured the OS on my server.

# Hyper-V
This is an easy install through the windows server GUI which I have a lot of experience with
- Add Roles & Features 
![image](https://github.com/user-attachments/assets/8b9e2592-b212-4038-9d11-ce78172f92f3)
 - It requires a server restart after installation

# Windows Admin Center
- This is an additional GUI for my windows server to control VM's and resources
- Installed from  https://aka.ms/WACDownload 
- Easy setup and configuration, uses OS admin creds
![image](https://github.com/user-attachments/assets/3b77f583-cd14-4f98-b175-a5253cc096e4)

# Configuring VMs
- The web server that houses the ISOs I want to use to create some VMs doesn't seem to be connecting, but the process is straightforward
![image](https://github.com/user-attachments/assets/f945512b-f117-4b5b-a00d-80575569a59f)
![image](https://github.com/user-attachments/assets/3e78b51d-aafa-45b1-8d9b-3f139a0342d6)
- Create a VM via the GUI, configure its resources, and network it.
