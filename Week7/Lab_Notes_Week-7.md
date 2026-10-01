Lab Notes for (Week 7)

> **Environment:** Ubuntu Server (VirtualBox VM) | **Isolated Lab Network**  
> **Server IP:** `192.168.1.150` | **Domain:** `company.local`

---

## 📋 Table of Contents
1. [Overview & Objectives](#-overview--objectives)
2. [Phase 1: Static IP Configuration (Netplan)](#-phase-1-static-ip-configuration-netplan)
3. [Phase 2 & 3: BIND9 DNS Service Configuration](#-phase-2--3-bind9-dns-service-configuration)
4. [Phase 4: ISC DHCP Server Configuration](#-phase-4-isc-dhcp-server-configuration)
5. [Phase 5: Apache HTTP Intranet Server](#-phase-5-apache-http-intranet-server)
6. [Phase 6: FTP Service & UFW Firewall Security](#-phase-6-ftp-service--ufw-firewall-security)

---

## 🎯 Overview & Objectives
This project documents the deployment, configuration, troubleshooting, and verification of core Linux network services. The primary goal is to establish a functional local infrastructure providing name resolution, dynamic IP allocation, web hosting, file transfer, and firewall security.

---

## 🌐 Phase 1: Static IP Configuration (Netplan)
The server interface (`enp0s3`) was configured with a static IPv4 address to ensure stable service binding.

* **Configuration File:** `/etc/netplan/00-installer-config.yaml`
* **Snippet:**
  ```yaml
  network:
    version: 2
    ethernets:
      enp0s3:
        dhcp4: false
        addresses:
          - 192.168.1.150/24
        nameservers:
          addresses: [8.8.8.8, 8.8.4.4]
  ```
* **Command Applied:**
  ```bash
  sudo netplan apply
  ```

---

## 🗂️ Phase 2 & 3: BIND9 DNS Service Configuration
BIND9 was installed and configured as the authoritative primary nameserver for the local domain.

* **Packages Installed:** `bind9`, `bind9-utils`, `dns-root-data`
* **Key Configuration Files:**
  * **Zone Definition:** `/etc/bind/named.conf.local`
  * **Options File:** `/etc/bind/named.conf.options`
  * **Zone Database:** `/etc/bind/db.company.local`
* **Troubleshooting Note:** Disabled DNSSEC validation (`dnssec-validation no;`) inside `named.conf.options` to prevent root-server timeout queries (`SERVFAIL`) within the isolated lab environment.
* **Verification Output:**
  ```bash
  nslookup www.company.local 127.0.0.1
  # Output: Address: 192.168.1.150
  ```

---

## 💻 Phase 4: ISC DHCP Server Configuration
The ISC DHCP server was deployed to dynamically lease IP addresses to clients on the local network.

* **Package Installed:** `isc-dhcp-server`
* **Configuration File:** `/etc/dhcp/dhcpd.conf`
* **Subnet Scope & Range:**
  * **Subnet:** `192.168.1.0` (Netmask: `255.255.255.0`)
  * **Dynamic Pool:** `192.168.1.160` – `192.168.1.170`
  * **Default Gateway:** `192.168.1.1`
* **Service Management:**
  ```bash
  sudo systemctl restart isc-dhcp-server
  sudo systemctl status isc-dhcp-server
  ```

---

## 🌐 Phase 5: Apache HTTP Intranet Server
An Apache web server was configured to host a custom company intranet page.

* **Package Installed:** `apache2`
* **Web Root File:** `/var/www/html/index.html`
* **Deployed Web Content:**
  ```text
  Welcome to Company Intranet
  Server IP: 192.168.1.150
  ```
* **Local Verification:**
  ```bash
  curl [http://192.168.1.150](http://192.168.1.150)
  ```

---

## 🛡️ Phase 6: FTP Service & UFW Firewall Security
File Transfer Protocol (`vsftpd`) was bound to the static interface, and UFW was locked down to permit only essential administrative and service ports.

* **FTP Configuration (`/etc/vsftpd.conf`):**
  ```text
  write_enable=YES
  listen_address=192.168.1.150
  ```
* **UFW Firewall Rules:**
  ```bash
  sudo ufw allow 22/tcp  # SSH
  sudo ufw allow 53/tcp  # DNS
  sudo ufw allow 80/tcp  # HTTP
  sudo ufw allow 21/tcp  # FTP
  sudo ufw enable
  sudo ufw status
  ```

---
*Lab successfully completed, verified, and documented.*