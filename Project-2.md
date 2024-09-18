## **Web Redundancy**
1. Configure NAT and DNS for OPT

## **Project Plan**
1. VYOS OTP NAT & DNS Setup
2. HA1 & HA2 Setup
3. HAproxy Setup
4. Keepalived Setup
5. WEB02 Configuration
6. VYOS Nat Changes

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

**New User**
``` 
sudo hostanmectl set-hostname ha1-provost
sudo adduser cameron
sudo usermod -aG sudo cameron
```

**Networking**
```
sudo nano /etc/netplan/00-installer-config.yaml
```
**HA1**

![ha1network](https://github.com/user-attachments/assets/d772dd52-8537-417d-a13e-a90c7991c230)
**HA2**

![h2network](https://github.com/user-attachments/assets/0bea7bb6-8567-42b1-8502-0ca029866ccc)

```
sudo netplan apply
```

**HAproxy**

```
sudo apt install haproxy
```

**Config File:**
Edit the config file 
```
sudo nano /etc/default/haproxy
```
Make the following changes

![proxy1](https://github.com/user-attachments/assets/81aaa4b9-62f7-415d-8d91-007b09fc5715)

**Start HAproxy**
```
sudo systemctl enable haproxy
sudo systemctl start haproxy
```

**HA1 & HA2 Keepalived Configuration**

```
sudo apt install keepalived
```

Make the Following Configurations

HA1 

![ha1keepalived](https://github.com/user-attachments/assets/4b052e20-4e5c-4a3f-8a2a-6acf488585c2)


HA2

![ha2keepalived](https://github.com/user-attachments/assets/a49c3510-481a-4883-a34c-c00ac2415dc6)

Start keepalived

```
sudo systemctl enable keepalived
sudo systemctl start keepalived
```

## **WEB02**

**Network Settings**

![web02network](https://github.com/user-attachments/assets/98014f9d-378f-4f80-b355-266236e31fac)

**Hostname & User**
```
sudo hostnamectl set-hostname web02-provost
sudo useradd cameron
sudo usermod -aG s cameron
```
Firewall Rules

```
sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
sudo firewall-cmd --permanent --zone-public --add-port=22/tcp
sudo firewall-cmd --reload
```

httpd

```
sudo yum install httpd
nano /var/www/html/index.html
```

**VYOS NAT CHANGES**

```
delete nat destination rule 20
set nat destination rule 20 description HTTPtoHaVrrp
set nat destination rule 20 destination port 80
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.6.10
set nat destination rule 20 translation port 80
```