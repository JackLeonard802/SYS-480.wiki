# Day 1 2/8/2023
## Milestone 4.1 Active Directory LDAPs SSO Provider

### Create a 480-DevOps OU

* Go to tools > Active Directory Users and Computers
* ![image](https://user-images.githubusercontent.com/71239122/217560063-95aa7ad1-0a87-4230-ba01-a9ce181dd84f.png)
* Right-click the domain > New > Organizational Unit
* ![image](https://user-images.githubusercontent.com/71239122/217560155-27d31081-24aa-417e-8afb-b6463de649f8.png)
* Create an OU called 480-DevOps
* ![image](https://user-images.githubusercontent.com/71239122/217560264-0e2f1e9f-0866-4fd4-bfab-71b301ec8601.png)

### Within the OU, create a service accounts OU and add the domain admin

* ![image](https://user-images.githubusercontent.com/71239122/217564421-fa525ad3-a3d7-4261-9975-3e282d4dd93e.png)

### Within the service accounts OU, create a vCenter LDAP user and a vCenter admins group
* ![image](https://user-images.githubusercontent.com/71239122/217564481-a873d35e-1c8d-4eb0-a0a9-274c9c682a25.png)
* Add your adm account to the vCenter admins group

### Installing ADCS
This needed to be done through a gui installation due to issues I encountered with the powershell installation. The following screenshots use the default configurations in the wizard, save for the name of the CA.
* ![image](https://user-images.githubusercontent.com/71239122/217595159-fc07551b-1046-4e11-b5bc-75dab9fbdef0.png)
* ![image](https://user-images.githubusercontent.com/71239122/217595352-b5efa151-d539-4630-a173-7e4890257d02.png)
* ![image](https://user-images.githubusercontent.com/71239122/217595471-096b09d1-f4ff-4a4c-8e65-6653f6a10b56.png)
* ![image](https://user-images.githubusercontent.com/71239122/217595571-44987ed5-3b6c-47fb-9a46-fdaae9bd4e8e.png)
* ![image](https://user-images.githubusercontent.com/71239122/217595768-b9db7fc3-7f3c-49e0-8351-61a0e9f8e12b.png)
* ![image](https://user-images.githubusercontent.com/71239122/217595875-fe02aa97-ffd5-4b78-a9c8-21453106e097.png)
* ![image](https://user-images.githubusercontent.com/71239122/217595955-a33a0a06-1c34-4e76-a711-e92e55eb1227.png)
* ![image](https://user-images.githubusercontent.com/71239122/217596003-b6e1b328-a274-4ad4-8297-54bfe41dde92.png)

* Run the command `openssl s_client -connect 10.0.17.4:636 -showcerts` to obtain the certificate. Save the certificate as ca.cert.
* ![image](https://user-images.githubusercontent.com/71239122/217600425-93f47edd-da15-41c5-a870-a7163a4491bc.png)

* Restart domain controller after running
* ![image](https://user-images.githubusercontent.com/71239122/217568456-9eceaa9a-ecc3-44b1-9328-0084794b5d48.png)
* Ensure to install ADCS Tools

### Configuring AD and SSO in vSphere
* ![image](https://user-images.githubusercontent.com/71239122/217576563-c20b9eff-c309-4d9b-a796-66c4cec5173f.png)
* Navigate to Administration > Single Sign-On > Configuration > Active Directory Domain in vSphere
* ![image](https://user-images.githubusercontent.com/71239122/217576840-06bbbc5f-17a8-4cda-9941-864a7db157c4.png)
* Enter the domain name and provide administrator credentials
* ![image](https://user-images.githubusercontent.com/71239122/217577808-0c835db4-40a9-41ff-bdd2-7c0e9bd746b3.png)
* Navigate to Administration > Deployment > System Configuration to verify that the domain has been joined
* ![image](https://user-images.githubusercontent.com/71239122/219068526-ae579607-df70-45a8-9c41-9ac218634f7e.png)
* Restart vCenter from the host console

# Day 2 2/15/2023

* ![image](https://user-images.githubusercontent.com/71239122/219069106-e13a5fbe-a9c8-42b6-a9ad-c5a48e715d5f.png)
* Navigate to Administration > Single Sign-On > Configuration > Identity Sources > Add in vSphere
* ![image](https://user-images.githubusercontent.com/71239122/219087789-93c0513f-1dc5-4b7a-97d6-236ff3a3610d.png)
* Enter the information as shown, ensuring to add the correct FQDNs for the Accounts group, and the vcenterldap username
* ![image](https://user-images.githubusercontent.com/71239122/219089191-02b6d346-8579-4f5a-a049-6500dff3cb78.png)
* Navigate to Administration > Single Sign-On > Users and Groups and edit the Administrators
* ![image](https://user-images.githubusercontent.com/71239122/219089640-cb27da35-ef3d-4570-a40b-534088319736.png)
* Add vCenter Admins group to Administrators
* ![image](https://user-images.githubusercontent.com/71239122/219089966-23f0954b-88e8-49dc-bd94-20c9daa0a3c4.png)
* Sign in to vSphere with domain admin credentials to verify functionality

# Day 3 2/22/2023
## Milestone 4.2 Powershell, PowerCLI and First Clone

### Installing Ansible and PowerCLI dependencies

#### Commands to install Ansible dependencies:
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```
* ![image](https://user-images.githubusercontent.com/71239122/220645768-59d8c95e-2e8c-4481-a44e-064882314f8f.png)
* ![image](https://user-images.githubusercontent.com/71239122/220646409-460b47ec-c27c-4b8d-b640-0aa45b29f717.png)
* Log out and log back in

#### Commands to install PowerCLI dependencies:
```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```
* ![image](https://user-images.githubusercontent.com/71239122/220647228-087f649f-68bf-4bd8-9874-493bd66f2f04.png)
* ![image](https://user-images.githubusercontent.com/71239122/220647525-401e7db9-847b-46ce-9043-8a3d84d593f5.png)

### Connecting to vSphere with PowerCLI
* Install the VMwaare.PowerCLI module
* `Install-Module VMware.PowerCLI -Scope CurrentUser`
* ![image](https://user-images.githubusercontent.com/71239122/220647962-42289b1e-3f5f-42fb-b615-44fe2a4bc155.png)

* Set the Invalid Certificate Action to Ignore
* `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore`
* ![image](https://user-images.githubusercontent.com/71239122/220657890-57508f1c-1b79-486e-8eb9-06eba87b6823.png)


* `Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false` to suppress Customer Experience Improvement Program 
* ![image](https://user-images.githubusercontent.com/71239122/220658289-9270018e-5ee6-49e1-822b-d34f9f7d0900.png)

* `$vcenter = "vcenter.jack.local"`
* `Connect-VIserver -server $vcenter` to connect to vcenter
* ![image](https://user-images.githubusercontent.com/71239122/220659234-f513ee19-01b5-4e05-9116-0618b3e53507.png)

### Creating a linked clone

* `$vm = Get-VM -Name dc-1`
* ![image](https://user-images.githubusercontent.com/71239122/220661288-177b927e-138d-4ad0-98fc-b2de2ca2e62f.png)

* `$snapshot=Get-Snapshot -Vm $vm -Name "Base"`
* ![image](https://user-images.githubusercontent.com/71239122/220663761-0a4b3700-a180-4a22-be19-402046995a23.png)

* `$vmhost=Get-VMHost -Name "192.168.7.15"`
* ![image](https://user-images.githubusercontent.com/71239122/220665504-2686bf9c-482f-4c27-81b2-10f67f1422cc.png)

* `$ds=Get-Datastore -Name "datastore1-super5"`
* ![image](https://user-images.githubusercontent.com/71239122/220666025-71ac185d-5857-4c81-bf9d-2a0291118f06.png)

* `$linkedClone= "{0}.linked" -f $vm.name`
* ![image](https://user-images.githubusercontent.com/71239122/220666204-08c9cf22-aa7e-4198-a575-6870ef5f3182.png)

* `$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`
* ![image](https://user-images.githubusercontent.com/71239122/220666444-0a2a01b8-862c-47d5-93dd-5b6b68cfdf08.png)

* `$newVM = New-VM -Name "server2019.gui.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds`
* ![image](https://user-images.githubusercontent.com/71239122/220669162-fd6f8f72-9cf7-4f06-bc61-f56a6f75d41f.png)

* `$newVM | New-Snapshot -Name "Base"`
* ![image](https://user-images.githubusercontent.com/71239122/220669696-38075c9e-61ff-4866-8637-4b32123513f1.png)

* `$linkedVM | Remove-VM`
* ![image](https://user-images.githubusercontent.com/71239122/220670825-401eed13-73b2-4be7-9a79-9c90f20df8e2.png)

* Cloner [Script](https://github.com/JackLeonard802/SYS-480/blob/main/docs/scripts/Cloner.ps1) can be used for automating the previous tasks

## Milestone 4.3 Ubuntu Server Base VM and Linked Clone

### Creating Ubuntu Server Base
* Create new VM and Template folders under the 480-DevOps folder titled BASEVM and PROD, and relocate the base/production VMs accordingly
<img width="281" alt="image" src="https://user-images.githubusercontent.com/71239122/220764508-1d032005-11e2-424a-8e17-953f5b7cf70e.png">

* Create an Ubuntu Server VM from an ISO file
<img width="771" alt="image" src="https://user-images.githubusercontent.com/71239122/220774667-1df0c99f-4ec3-4d6a-a6ed-ba570debb1a4.png">

* Install Ubuntu Server with mostly default settings
<img width="836" alt="image" src="https://user-images.githubusercontent.com/71239122/220778022-b8a367db-63d4-4745-94ea-9b18e1a16759.png">

* Update to the new installer
* Create named sudo user
* Install OpenSSH Server
* No Server Snaps
* Disable ipv6 with the following commands:
```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```
* Download and run this [script](https://github.com/JackLeonard802/SYS-480/blob/main/docs/scripts/ubuntuserv_initconfig.sh)
* Shut down, remove the CD drive, and take Base snapshot

### Creating AWX with PowerCLI script

* Use the following script to create the AWX VM:
```
# Prompt user for VM name
$vmName = Read-Host -Prompt "Enter VM Name: "
# Define VM variable from VM name
$vm = Get-VM -Name $vmName

# Prompt User for name of snapshot
$snapName = Read-Host -Prompt "Enter snapshot name: " 
# Take snapshot of VM
$snapshot = Get-Snapshot -Vm $vm -Name $snapName 

# Prompt user for IP of vmHost
$hostIP = Read-Host -Prompt "Enter IP of VmHost: "
# Define vmHost
$vmHost = Get-VMHost -Name $hostIP

# Prompt user for name of datastore
$dsName = Read-Host -Prompt "Enter datastore name: "
# Define Datastore
$ds = Get-Datastore -Name $dsName 

# Defines linked clone
$linkedClone = "{0}.linked" -f $vm.name

# Defines Linked VM
$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

# Promts user for network adapter name:
$adaptName = Read-Host -Prompt "Enter network adapter: "
# Assigns net adapter to linked VM
$linkedVM | Get-NetworkAdapter | Set-NetworkAdpater -NetworkName $adaptName

# Prompts user for clone name
$cloneName = Read-Host -Prompt "Enter clone name: "
# Defines new VM
$newVM = New-VM -Name $cloneName -VM $linkedVM -VMHost $vmhost -Datastore $ds

# Prompts user for name of new Vm snapshot
$newVMSnap = Read-Host -Prompt "Enter the name for the snapshot of the new VM"
# Takes snapshot of new Vm
$newVM | New-Snapshot -Name $newVMSnap

# Removes linked clone
$linkedVM | Remove-VM -DeletePermanently

# Displays VMs
Get-VM
```
* Enter the following information:
  * Enter VM Name: `Ubuntu.22.04.1.base`
  * Enter snapshot name: `Base`
  * Enter IP of VmHost: `192.168.7.15`
  * Enter datastore name: `datastore1-super5`
  * Enter network adapter: `480-WAN` (press Y when prompted)
  * Enter clone name: `awx`
  * Press Y when prompted

<img width="915" alt="image" src="https://user-images.githubusercontent.com/71239122/220802026-721e23f8-ba56-44bb-a87b-c44121ecf676.png">

* Run `Get-VM` to verify VM has been created
<img width="419" alt="image" src="https://user-images.githubusercontent.com/71239122/220802105-848e384b-4fae-4da1-abf7-9ce43032534f.png">

* Verify DHCP to ensure connectivity





