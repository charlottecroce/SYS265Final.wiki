|Name|IP|OS|Description|
|-|-|-|-|
|[[FW1]]|WAN: 10.0.17.25 \\ LAN gateway: 172.16.1.2|FreeBSD|PFSense Firewall between SYS265-WAN and GROUP-LAN|
|[[Docker]]|172.16.1.5|Ubuntu|Docker, Docker CMS|
|[[DHCP1]]|172.16.1.10|RockyOS|Redundant DHCP|
|[[DHCP2]]|172.16.1.11|RockyOS|Redundant DHCP|
|[[DC1]]|172.16.1.12|Server 2019 Core|Redundant ADDS and DNS Services|
|[[DC2]]|172.16.1.13|Server 2019 Core|Redundant ADDS and DNS Services|
|[[MGMT1]]|172.16.1.14|Server 2019 GUI|Server Manager|
|[[MGMT2]]|172.16.1.20|Ubuntu|Ansible/Network Management|
|[[W1]]|DHCP Client/Domain Joined .100-.150|Windows 10|Workstation 1|
|[[W2]]|DHCP Client/Domain Joined .100-.150|Windows 10|Workstation 2|
|[[DFS1]]|172.16.1.50|Server 2019 Core|Distributed File System that Stores Domain User Profiles & Desktop|
|[[DFS02]]|172.16.1.51|Server 2019 Core|Distributed File System that Stores Domain User Profiles & Desktop|
|[[Util]]|172.16.1.15|RockyOS|Domain Joined|