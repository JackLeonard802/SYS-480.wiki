# Day 1 2/7/2023

## Deploying vCenter

* SSH into ESXI and pull down the ISO for vcenter using wget
* Open ESXi
* Right-click on xubuntu-wan
* Select "Edit settings"
* Select the vCenter ISO in the CD/DVD drive section
* Ensure to connect at power on
<img width="797" alt="Screenshot 2023-02-07 at 9 39 50 PM" src="https://user-images.githubusercontent.com/71239122/217432763-44edd194-2e3c-4e3b-84a7-bb8d2ec5a613.png">

* Navigate to `/media/jack/VMware\ VCSA/vcsa-ui-installer/lin64` in xubuntu-wan
* Run `./installer`
<img width="727" alt="Screenshot 2023-02-07 at 9 42 24 PM" src="https://user-images.githubusercontent.com/71239122/217432773-d22754c7-3a25-4e6b-b130-f17bc3e418da.png">

* Select "Install"
<img width="1021" alt="Screenshot 2023-02-07 at 9 42 54 PM" src="https://user-images.githubusercontent.com/71239122/217432796-9a1822b8-b257-4c04-9179-1d72269eda5c.png">

* Click "Next"
* Accept the EULA
* Input the ESXi server address and root credentials
<img width="1003" alt="Screenshot 2023-02-07 at 9 44 11 PM" src="https://user-images.githubusercontent.com/71239122/217432807-bb383728-8fd0-4086-9720-0283d372cd0b.png">

* Name the VM
* Set the root password
<img width="1006" alt="Screenshot 2023-02-07 at 9 45 09 PM" src="https://user-images.githubusercontent.com/71239122/217432811-6f217f43-1cb1-47a1-92d0-0a413730a7b0.png">

* Select "Tiny" deployment size
* Select the largest datastore
* Enable Thin Disk Mode
<img width="994" alt="Screenshot 2023-02-07 at 9 47 04 PM" src="https://user-images.githubusercontent.com/71239122/217432818-e7642df0-b87b-40e8-9623-f307ce826c64.png">

* Select the **480-WAN** network adapter
* Set the FQDN according to the DNS entry in dc1
* Enter the IP address/mask
* Set the default gateway to 480-fw IP
* Set the DNS to dc1 IP
<img width="915" alt="Screenshot 2023-02-07 at 9 48 44 PM" src="https://user-images.githubusercontent.com/71239122/217432830-5cb32d86-ba3f-4066-9871-605a6e4e72e2.png">

* Review settings
* Click finish and install
<img width="997" alt="Screenshot 2023-02-07 at 9 49 06 PM" src="https://user-images.githubusercontent.com/71239122/217432836-610de67f-3499-4f4d-a0f3-e71405906464.png">

## Installing vCenter

* Select "Synchronize time with the NTP servers"
* Enter "pool.ntp.org" in NTP servers field
* Deactivate SSH
<img width="1003" alt="Screenshot 2023-02-07 at 10 38 33 PM" src="https://user-images.githubusercontent.com/71239122/217432844-be8f29c0-235d-483a-9df6-f3323bc2aaed.png">

* Enter "vsphere.local" as SSO domain name
* Enter administrator password
<img width="973" alt="Screenshot 2023-02-07 at 10 39 05 PM" src="https://user-images.githubusercontent.com/71239122/217432857-46522a3b-aaf0-4bd2-bdc7-5383ea0b9ecc.png">

* Navigate to IP or FQDN and log in as administrator
<img width="1369" alt="Screenshot 2023-02-07 at 11 04 50 PM" src="https://user-images.githubusercontent.com/71239122/217432866-80b2324c-9aca-47a5-bf31-53581902b6c1.png">

## Creating a datacenter
* Right-click on "vcenter.jack.local"
* Select "New Datacenter..."
<img width="381" alt="Screenshot 2023-02-07 at 11 06 25 PM" src="https://user-images.githubusercontent.com/71239122/217432874-747dd1a8-a24e-414c-966a-7d823e492d45.png">

* Name the datacenter
<img width="573" alt="Screenshot 2023-02-07 at 11 06 36 PM" src="https://user-images.githubusercontent.com/71239122/217432880-434834ce-629d-4cc2-9575-ad1efedd308f.png">

## Adding the ESXi host
* Right-click on the new datacenter
* Select "Add Host..."
<img width="443" alt="Screenshot 2023-02-07 at 11 07 08 PM" src="https://user-images.githubusercontent.com/71239122/217432885-68509f08-59a3-4174-9bea-cc5c9d0e5c44.png">

* Enter the IP address of the ESXi server
<img width="1149" alt="Screenshot 2023-02-07 at 11 07 30 PM" src="https://user-images.githubusercontent.com/71239122/217432890-2efdd410-4062-4d80-b8c3-f87af82a40c2.png">

* Enter the root credentials
<img width="1148" alt="Screenshot 2023-02-07 at 11 08 09 PM" src="https://user-images.githubusercontent.com/71239122/217432901-451218cf-16c7-4ac2-949e-98ff3b30dc8d.png">

* Review the Host Summary
<img width="1146" alt="Screenshot 2023-02-07 at 11 08 38 PM" src="https://user-images.githubusercontent.com/71239122/217432910-bc93b8aa-427b-4074-b5cc-d3cec793641d.png">

* Assign license (skipped for now)
<img width="1146" alt="Screenshot 2023-02-07 at 11 08 53 PM" src="https://user-images.githubusercontent.com/71239122/217432918-f35ff685-05ee-4a0f-b206-6f6a3a197d4e.png">

* Disable lockdown mode
<img width="1147" alt="Screenshot 2023-02-07 at 11 09 06 PM" src="https://user-images.githubusercontent.com/71239122/217432927-d3d83de0-83ea-4289-9f4c-513ca70dea48.png">

* Select the datacenter
<img width="1145" alt="Screenshot 2023-02-07 at 11 09 22 PM" src="https://user-images.githubusercontent.com/71239122/217432935-d0af1702-3cd2-48d9-8df4-355257a31bdf.png">

* Give it time to refresh and add ESXi to the datacenter
<img width="291" alt="Screenshot 2023-02-07 at 11 09 55 PM" src="https://user-images.githubusercontent.com/71239122/217432945-d6397a45-4aa7-4e08-ba45-66a374302e9a.png">

**_Success!_**