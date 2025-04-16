Operating System: RockyOS

IP Address: 172.16.1.11

Notes: 
* Redundant DHCP
* Controlled by Ansible via SSH/RSA Keys

Made the user deployer for Ansible. 

## How to make the deployer user:

![image](https://github.com/user-attachments/assets/60b83f3b-ed44-4799-b8f5-5886812dc2bd)

## Networking 

![image](https://github.com/user-attachments/assets/c1ffbac6-efcc-4a95-9594-bb084a75c994)

Use the command `nmtui` and get to this screen and make it look exactly like this:


## How to install DHCP

1. Install the DHCP Server Package

Use the dnf package manager to install the DHCP server 

`sudo dnf install dhcp-server -y`

2. Configure the DHCP Server

The main configuration file for the DHCP server is located at /etc/dhcp/dhcpd.conf. Edit this file to define your network settings:

`sudo nano /etc/dhcp/dhcpd.conf`

Add a configuration block similar to the following, adjusting the values to match your network setup:

text
default-lease-time 3600;       # Lease duration in seconds
max-lease-time 86400;          # Maximum lease duration
authoritative;                 # Marks this server as authoritative

subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.100 192.168.10.200; # IP range for clients
    option routers 192.168.10.1;        # Default gateway
    option subnet-mask 255.255.255.0;   # Subnet mask
    option domain-name-servers 8.8.8.8, 8.8.4.4; # DNS servers
}

Save and close the file.
3. Open Firewall Ports for DHCP

If firewalld is running, allow DHCP traffic (port 67/UDP):

`sudo firewall-cmd --add-service=dhcp --permanent`
`sudo firewall-cmd --reload`

4. Start and Enable the DHCP Service

Start the DHCP service and enable it to run at boot:

`sudo systemctl start dhcpd`
`sudo systemctl enable dhcpd`

Check the status of the service to ensure it is running:

`sudo systemctl status dhcpd`

5. Test the DHCP Server

Connect a client device to your network and confirm it receives an IP address from the configured range.

Optionally, check logs on the server to verify IP lease assignments:

`sudo tail -50 /var/log/messages | grep dhcpd`

By following these steps, you will have a fully operational DHCP server on Rocky Linux, capable of dynamically assigning IP addresses to devices on your network