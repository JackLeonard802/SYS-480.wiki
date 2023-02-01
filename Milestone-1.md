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