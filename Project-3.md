# **Web Application and Database Redundancy**

**U1, U2 & U3 Configuration**

```
Sudo adduser cameron
Sudo usermod -aG sudo cameron
Sudo hostnamectl set-hostname u1-cameron
Sudo nano /etc/netplan/00-installer-config.yaml
```

U1

![u1 net](https://github.com/user-attachments/assets/7e2b1aa6-5f44-4dbf-ad20-5431049daf6d)

U2

![u2 net](https://github.com/user-attachments/assets/191be7bc-3a23-4041-bf0d-54b1833f8310)

U3

```
Sudo netplan apply
Reboot
```

**Galera Installion and Configuration**

```
sudo apt update
sudo apt install mariadb-server mariadb-client galera-4 rsync -y

sudo systemctl enable mariadb
sudo systemctl start mariadb

sudo nano /etc/mysql/mariadb.conf.d/60-galera.cnf

```

U1

![u1gal](https://github.com/user-attachments/assets/e57eeaf4-691c-4175-ab0a-8b9a676af355)

U2

![u2gal](https://github.com/user-attachments/assets/2727ea9f-efca-46df-98eb-1df4d4eef401)


U3

![u3gal](https://github.com/user-attachments/assets/49a439fc-9bb5-443e-95a5-e07a5e43b827)

**Firewall Rules**

```
sudo ufw allow 3306/tcp      # MySQL/MariaDB
sudo ufw allow 4444/tcp      # Galera replication
sudo ufw allow 4567/tcp      # Galera communication
sudo ufw allow 4568/tcp      # Galera IST (incremental state transfer)
sudo ufw allow 22/tcp        # SSH
sudo ufw reload
```

**Initialize The Cluster**

On U1

```
sudo systemctl stop mariadb
sudo galera_new_cluster
```

On U2 & U3

```
sudo systemctl stop mariadb
sudo systemctl start mariadb
```


**Test Cluster**

```
Sudo mysql -u root -p 

Show status like ‘wsrep_cluser_size’;
```

![glaisowrking](https://github.com/user-attachments/assets/81bb8ee9-c93a-4c14-a47e-4b125fd5f792)


**Secure The Databases**

```
sudo mysql_secure_installation
```