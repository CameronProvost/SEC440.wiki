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