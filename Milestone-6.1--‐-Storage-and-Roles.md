# Overview
- Configure NFS File Share on Host

***
I am creating a new Datastore
- 192.168.3.190, Type 4.1, /var/nfs/share, no kerberos 
![image](https://github.com/user-attachments/assets/b0a2538f-3252-4089-b032-61e77384d1ad)
 - uploaded a .txt file to new NFS datastore
Second datastore for VMs
- 192.168.3.189, /mnt/student_vms
- Used Rocky VM template to deploy using this datastore as storage
# Access Control in Vcenter
Lets summarize this access control example I am doing
- I created users bob, charlie, alice in AD, and two new AD groups. Alice in one, the others in the other.
- Created folders in vcenter for them
- Added a permission to the alice folder:
![image](https://github.com/user-attachments/assets/5d381373-4b2f-49bc-b3b7-5cb3728f777b)
The specified group can can perform tasks related to the VMs in the folder

- I created a role in vcenter to disable power use of VMs. I can assign permissions to specific users/groups to have this role.
![image](https://github.com/user-attachments/assets/87788cab-4ae8-41a6-987d-bf897fb64916)
