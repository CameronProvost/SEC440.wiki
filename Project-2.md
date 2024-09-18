## **Web Redundancy**
1. Configure NAT and DNS for OPT

## **Project Plan**


## **VYOS1 and VYOS2**

**NAT to OPT**
```VYOS
set nat source rule 20 description 'NAT FROM OPT to WAN'
set nat source rule 20 outband-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
```

**DNS**
```VYOS
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.6.1
```

## **HA1 and HA2 Configuration**

**Networking**
```
sudo nano /etc/netplan/00-installer-config.yaml
```
**HA1**
![ha1network](https://github.com/user-attachments/assets/d772dd52-8537-417d-a13e-a90c7991c230)
**HA2**
![hanetwork1](https://github.com/user-attachments/assets/e1a103d1-5a2e-4b2a-b2ab-e11e7913c54e)
