# Project 1

## **VYOS Configure**

set system host-name <HOSTNAME>

markdown
Copy code

### **Setting Interfaces:**

set interfaces ethernet eth0 description WAN set interfaces ethernet eth1 description LAN set interfaces ethernet eth2 description OPT

markdown
Copy code

### **Setting Addresses:**

#### **VYOS 1**

set interface ethernet eth0 address 10.0.17.14/24 set interface ethernet eth1 address 10.0.5.2/24 set interface ethernet eth2 address 10.0.6.2/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 set system name-server 10.0.17.2

markdown
Copy code

#### **VYOS 2**

set interface ethernet eth0 address 10.0.17.74/24 set interface ethernet eth1 address 10.0.5.3/24 set interface ethernet eth2 address 10.0.6.3/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 set system name-server 10.0.17.2

markdown
Copy code

## **WEB01 Configuration**

NMTUI

markdown
Copy code

- **IP Address:** 10.0.5.100
- **Default Gateway:** 10.0.5.3
- **DNS:** 10.0.5.3