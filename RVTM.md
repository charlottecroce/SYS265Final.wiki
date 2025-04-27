Requirements Verification Traceability Matrix
|Requirement|Descrition|test|
|-|-|-|
|1|Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.|[1](https://drive.google.com/file/d/1sNSTqaQWx5d5_mV1Y8X2vo7mQuVhOLFh/view?usp=sharing&t=504)|
|2|DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.|[2](https://drive.google.com/file/d/1KXUz8p4ge3wPC22Q6uowe8A2-p_U4oDy/view?usp=sharing&t=76)|
|3|MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.|[2](https://drive.google.com/file/d/1KXUz8p4ge3wPC22Q6uowe8A2-p_U4oDy/view?usp=sharing&t=14)|
|4|Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook.|[3](https://drive.google.com/file/d/1HXsnFnFWaAZyI2XRNZB4Fgrp0GhXmLVE/view?usp=drive_link)|
|5|MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems.|[4](RVTM5) [4.1](https://drive.google.com/file/d/1MqruupoFY0anDZAL5UtEPVb5toPDbji6/view?usp=sharing)|
|6|Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).||
|7|Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)||
|8|Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.|[6](https://drive.google.com/file/d/1kus22Y5z-n4f9XXC266FTw-n3uJ0JZTt/view?usp=drive_link)|
|9|Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.|[6](https://drive.google.com/file/d/1kus22Y5z-n4f9XXC266FTw-n3uJ0JZTt/view?usp=drive_link)|
|10|Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.|[7](https://drive.google.com/file/d/12LGuDPIvrW_-DsvIiqL5WAUUl8tKo3-M/view?usp=drive_link)|
|11|Use Ansible to install an apt-package.|[5](https://drive.google.com/file/d/12mR_JpC0yj8r3MVWwBRRGr3Ut4DbsrfP/view?usp=sharing&t=8)|
|12|Use Ansible to install a yum package.|[5](https://drive.google.com/file/d/12mR_JpC0yj8r3MVWwBRRGr3Ut4DbsrfP/view?usp=sharing&t=33)|
|13|Use Ansible to add a new Linux local user can be an SSH user or one with a password.|[5](https://drive.google.com/file/d/12mR_JpC0yj8r3MVWwBRRGr3Ut4DbsrfP/view?usp=sharing&t=95)|
|14|Use Ansible to add a new Windows domain user.|[5](https://drive.google.com/file/d/12mR_JpC0yj8r3MVWwBRRGr3Ut4DbsrfP/view?usp=sharing&t=61)|
