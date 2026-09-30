# IT 123 - Week 7 Configuring and Securing Network Services
**Names:** Marcelo, Franco B. & Barajas, Angela R.

## Part 6: Student Exercise Configurations

### 1. DNS Configuration (company.local)
* **`sudo nano /etc/bind/named.conf.local`**: Created the DNS zone for `company.local`.
* **`sudo nano /etc/bind/db.company.local`**: Configured the zone database file so `www.company.local` resolves to the server's IP.
* **`sudo named-checkzone company.local /etc/bind/db.company.local`**: Verified the DNS configuration syntax.
* **`dig @127.0.0.1 www.company.local`**: Tested and confirmed the domain resolves correctly.

### 2. DHCP Configuration
* **`sudo apt install -y isc-dhcp-server`**: Installed the DHCP server package.
* **`sudo nano /etc/dhcp/dhcpd.conf`**: Configured the DHCP pool to distribute IP addresses in the range of `192.168.1.160` to `192.168.1.170`.
* **`sudo systemctl restart isc-dhcp-server`**: Applied the new DHCP configurations.

### 3. HTTP Service (Apache)
* **`sudo apt install -y apache2`**: Installed the Apache web server.
* **`sudo nano /var/www/html/index.html`**: Replaced the default page with a custom "Welcome to Company Intranet" HTML page displaying the server's IP address.
* **`curl http://192.168.1.10`**: Verified the custom intranet page was actively hosting.

### 4. FTP Service (vsftpd)
* **`sudo apt install -y vsftpd`**: Installed the FTP service.
* **`sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak`**: Created a backup of the original FTP configuration.
* **`sudo nano /etc/vsftpd.conf`**: Configured local user access and write permissions.

### 5. Securing Services (UFW Firewall)
* **`sudo ufw allow 22/tcp`**, **`53/tcp`**, **`80/tcp`**, **`21/tcp`**: Opened specific ports for SSH, DNS, HTTP, and FTP.
* **`sudo ufw allow from 192.168.1.0/24 to any port 20,21 proto tcp`**: Restricted FTP access specifically to the local LAN network.
* **`sudo ufw enable`**: Activated the firewall.
* **`sudo ufw status numbered`**: Verified the active security rules.