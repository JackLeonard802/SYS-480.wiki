# ESXi Installation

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

# ISOs and Networking

## ISO acquisition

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

## Networking

* Navigate to Networking > Virtual Switches > Add New Standard Virtual Switch
* Name it and remove uplink
* Navigate to Port Groups > Add Port Group
* Name and save it

