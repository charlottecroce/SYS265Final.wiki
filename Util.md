Operating System: RockyOS

IP Address: 172.16.1.15

Notes:
* Domain Joined

Made the user deployer for Ansible. 

How to: 

![image](https://github.com/user-attachments/assets/ac266caa-0f44-4f02-89c6-e7b0dd69a6ca)

## Domain Joining the box

`yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python`

`realm join --user=[domain user account] [domain name]`

`realm list`




## Allow linux-admins group
![image](https://github.com/user-attachments/assets/c3c8da06-08fc-4a33-8aa4-5c64c706326d)

realm permit -g linux-admins@dark-evil.local

