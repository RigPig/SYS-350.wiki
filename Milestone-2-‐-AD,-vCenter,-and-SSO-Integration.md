# Overview
* Configure ADDS on Server 2019 and configure DNS records
* Install Vmware Vcenter 8.0 and configure its basic settings
* Integrate Vcenter with ADDS for Single Sign-On
* Reflection 

***
## ADDS and DNS
My [SYS-255](https://github.com/RigPig/SYS-255-Tech-Journal/wiki/DNS---ADDS-Role) journal entry on configuring ADDS and DNS on windows server for any brushing up I need to do.

The difference here lies in the infrastructure - I accessed the server VM from the datastore on my hypervisor

During initial setup, I ran a script that: 
* Installs and configures OpenSSH 
* Configures powershell for SSH use
* prompt the user to create a local account named deployer and adds it to the local admin group 
* download Unattend.xml for sysprep 
* Overall automating tasks for SSH management and prepares the system for deployment via sysprep
![image](https://github.com/user-attachments/assets/febd054f-34fe-404f-bd98-a85b25270596)

Next i configured static network settings

![image](https://github.com/user-attachments/assets/cccf1362-94f4-4351-a14b-4075f93b71ec)

(DNS originally same as gateway, but changed once I finished server setup)

***
# Vcenter Install
Following the [video guide](https://drive.google.com/file/d/1IjURvaxPwUdoBzInhBUXNPHzI1FZfX9q/view) on installing and updating vcenter 

* Mount VCSA ISO to CD/ROM 
* Run through the installer and sign into the management console with admin account
* /lin64 for installation
* Created a SYS-350 datacenter and added my ESXi host 

***
# SSO Integration
* I need to integrate vCenter with my Active Directory for Single Sign-On
* In vCenter administration under configuration, add my kevin.local domain as an identity source 
* add my domain admin to the vcenter admin group 
![image](https://github.com/user-attachments/assets/c379f001-ae2a-4be2-bc01-97d18c0fced2)
![image](https://github.com/user-attachments/assets/362adf8a-025a-4d20-a100-0d2b25cc1dd6)

I had issues with NTP synchronization 

On my windows server, updated the NTP server with command:
`w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:YES /update`

![image](https://github.com/user-attachments/assets/e3c8e981-5347-4134-95d5-68ec7777fc38)

***
# Reflection

This milestone provides me with critical insights for IT admin and virtualization engineer roles. Working with AD, vCenter, and SSO integration are critical for managing an enterprise environment. Creating and managing a system for centralized management is essential for large organizations with many users that need different levels of access to different resources. 

Using scripts to automate setup tasks gives me ideas of best practices for scalability and management. 

My knowledge of creating a domain controller, DNS records, and AD users were reinforced 

NTP synchronization wasn't something I had thought about as deeply before. A consistent system time across all my infrastructure is critical for authentication, logging, and troubleshooting.

The use of sysprep and creating base snapshots introduced me to practices for coning and re-deploying systems quickly.


