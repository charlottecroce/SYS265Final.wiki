WAN: 10.0.17.25

LAN gateway: 172.16.1.2

## How to setup Pfsense

1. Access the Pfsense server (fw01-SYS-255-01-firstname.lastname)
2. Scroll down to VM Hardware and click edit. 
3. Add a network adapter, set network adapter 1 to your WAN and network adapter 2 to the LAN. 
4. Power on and login to Pfsense. 
5. Gather the mac addresses of your 2 network adapters in your VM. 
6. Select option 1 in your VM, assign interfaces.
7. Dont configure the VLANs and set WAN to em0 and LAN to em1.
8. Select option 2 in the menu to set the interface IP.
* Select 1 again to pick the WAN interface
* Do not use DHCP for the WAN IPv4 address
* You are using a 24 bit subnet mask, 255.255.255.0
* Set the WAN to the upstream gateway, 10.0.17.25.
* Use the gateway as your IPv4 name server as well
* We will not be using IPv6, respond no when asked about DHCP.
* Press <ENTER> to bypass IPv6 configuration
* When asked about HTTP for the GUI, respond no (we want to use secure https)
9. Select option 2 in the menu to set the other interfaces IP.
* Select 2 to pick the LAN interface
* We are not using DHCP
* Your LAN IP Address is 172.16.1.2. 
* You are using a 24 bit subnet mask
* You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
* No DHCP
* Press <ENTER> to bypass IPv6 configuration
* Do not enable a LAN DHCP Server
* Do not revert to HTTP

## [Firewall Config](https://github.com/charlottecroce/SYS265Final/blob/main/config-fw02-darkevil.dark-evil.local-20250416165747.xml )

To add this config to your build go into the web interface of pfsense, go into diagnostics > Backup & Restore > Backup & Restore > restore backup. 