# Overview
- Install and configure xubuntu ISO on server
- Install OpenStack

***
**Rufus** to put xubuntu on my USB, plug my USB into my super
![{4AAED902-3133-4A19-AC49-EDBC22D0A4CD}](https://github.com/user-attachments/assets/00bc6f1c-844b-4450-8aec-4ea18ff3fa4a)

Via iKVM, wipe my server
![{6C6A18D1-5B71-4456-A3BB-CED866A6260B}](https://github.com/user-attachments/assets/521ce01b-fd51-4824-a389-a3d7cce8a7b3)

... and install xubuntu
![{A3834948-2202-4D54-AD1A-6CC2CA620FBB}](https://github.com/user-attachments/assets/922e0542-9543-4efa-b905-3baf28cd5ad8)

Setup chrome remote desktop with simple [commands](https://remotedesktop.google.com/headless)
![{BD0C358E-C4AE-4F49-944D-1C93A2ED3205}](https://github.com/user-attachments/assets/18717420-55e7-4c29-84e0-efa61dbc5b2b)

# OpenStack
This command will install MicroStack from the beta channel

`sudo snap install microstack --devmode --beta` 

MicroStack needs to be initialized, so that networks and databases get configured. To do this, run:

`sudo microstack init --auto --control`

`sudo snap get microstack config.credentials.keystone-password`Gives me the admin password to use on the dashboard

`microstack launch cirros --name test` <- I launched a test VM from the CirrOS image present.
