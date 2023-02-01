# Day 1 (1/25/2021)

## ESXi Installation

* Navigate to IPMI address
* Enter credentials (provided by Devin in this case)
* Navigate to Remote Control > IKVM/HTML5
* Navigate to Power Control > Set Power On to turn on machine
* Navigate to boot menu (spam F11 at logo)
* Select UEFI: USB Disk
* Allow ESXi to install
* Accept EULA
* Install on first drive
* Follow defaults
* Set root password
* Accept defaults and continue installation
* Restart after installation is complete
* Plug in cable to production interface
* Press F2 and enter password
* Navigate to network adapters
* Disable IPMI interface and enable production interface
* Save changes and restart network
* Unplug IPMI interface
* Navigate to server IP address and log in

## ISOs and Networking

### ISO acquisition

* Navigate to Storage in ESXi
* Select New Datastore
* Create name for datastore and follow defaults in wizard
* Navigate to Datastore Browser > New Datastore > Create Directory
* Name it ISOs
* Go to Host > Actions > Services > Enable Secure Shell
* From terminal SSH into server as root
* `cd vmfs/volumes/datastore2-super5/isos`
* Navigate to ISO folder on web server from browser
* Copy links and use `wget` to download them to ESXi datastore

### Networking

* Navigate to Networking > Virtual Switches > Add New Standard Virtual Switch
* Name it and remove uplink
* Navigate to Port Groups > Add Port Group
* Name and save it

## 480-fw

* Navigate to Virtual Machine > Create / Register Virtual Machine
* Click Next
* Name it
* Select ESXi Version (7.0 in this case)
* Select OS (Debian 10 x64)
* Store on separate datastore from host OS
* Add network adapter
* 1 GB Ram
* 8 GB Storage, Thin provisioned
* Set both network adapters to VM Network
* Select VyOS ISO under CD (connect at power on)
![](https://github.com/JackLeonard802/SYS-480/blob/main/docs/images/Screenshot%202023-01-31%20at%2010.54.41%20PM.png)
* Power on
* Log in (vyos/vyos)
* `install image`
* Select defaaults
* Set generic password
* `reboot`
```
configure
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
set interfaces ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0
commit
save
exit
poweroff
```
* Set CDROM to host device

### Taking a snapshot

* Right-click VM > Snapshot
* Take Snapshot

### Continued VyOS configuration

* Change 2nd network to 480-WAN in VM settings
* Power on VM

#### Configuration Commands
```
vyos@480-fw:~$ show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
set interfaces ethernet eth0 address '192.168.7.45/24'
set interfaces ethernet eth0 description 'CYBERLAB'
set interfaces ethernet eth1 address '10.0.17.2/24'
set interfaces ethernet eth1 description '480-WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.17.0/24'
set nat source rule 10 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 192.168.7.250
set service dns forwarding allow-from '10.0.17.0/24'
set service dns forwarding listen-address '10.0.17.2'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name '480-fw'
set system name-server '192.168.4.4'
set system name-server '192.168.4.5'
```
* Use `ping` to test connection to internet (8.8.8.8 AND google.com)

## Xubuntu

### Create xubuntu VM

* Use steps above
* 2 CPU
* 3 GB RAM
* 30 GB storage (thin provisioned)
* 1 network adapter (VM network)
![](https://github.com/JackLeonard802/SYS-480/blob/main/docs/images/Screenshot%202023-01-31%20at%2010.54.16%20PM.png)
* Follow default installation steps
* Create generic username/password

### Xubuntu configuration

* Log in
* `sudo -i`
* Use `wget` to pull down the configuration [script](https://raw.githubusercontent.com/JackLeonard802/SYS-480/main/docs/scripts/xubuntu_initconfig.sh)
* `chmod +x xubuntu_initconfig.sh`
* Run the script
* Clean up leftovers from script
* `shutdown -h now`
* Disconnect CDROM
* Switch network adapter to 480-WAN
* Create secure username/password

# Day 2 (1/31/2023)

#### Creating static network configuration

* IP: 10.0.17.100/24
* Gateway: 10.0.17.2
* DNS: 10.0.17.2
* Search Domain: 480.local
![](https://github.com/JackLeonard802/SYS-480/blob/main/docs/images/Screenshot%202023-01-31%20at%2010.57.47%20PM.png)




