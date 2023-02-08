# Day 1 2/1/2023
## Active Directory Installation on dc1
### sysprepped Windows 2019 Server baseline

* Download and run this [script](https://raw.githubusercontent.com/JackLeonard802/SYS-480/main/docs/scripts/windows-prep.ps1) to prep the system for configuration
* Take a snapshot of dc1
  * Right click on dc1 > Snapshots > Take Snapshot
* Turn dc1 back on and set the admin password

### Networking

* Change dc1 to the 480-WAN segment
  * Right click dc1 > Edit Settings
  * Change network adapter to 480-WAN

### sconfig

* log into the console with ssh and use `sconfig`
* Select option 8
* Select option 1
  * IP: 10.0.17.4/24
  * Gateway: 10.0.17.2
  * DNS: 10.0.17.2

### ADDS/DNS

* `Add-WindowsFeature AD-Domain-Services`

![](https://github.com/JackLeonard802/SYS-480/blob/main/docs/images/Screenshot%202023-02-07%20at%204.32.49%20PM.png)

* `Install-ADDSForest -DomainName jack.local -InstallDns`

![](https://github.com/JackLeonard802/SYS-480/blob/main/docs/images/Screenshot%202023-02-07%20at%204.33.00%20PM.png)

* Reboot the system

# Day 2 2/7/2023
## DNS & DHCP Installation
### Reverse lookup zone creation & A/PTR Record creation

* Create a reverse look-up zone for DNS
    Add-DnsServerPrimaryZone -NetworkID “10.0.17.0/24” -ReplicationScope “domain”

* Create A and PTR records for vcenter, respectively
  * `Add-DnsServerResourceRecordA -Name "vcenter.jack.local" -ZoneName "jack.local" -AllowUpdateAny -IPv4Address "10.0.17.3"`
  * `Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "vcenter.jack.local"`

* Create A and PTR records for 480-fw, respectively
  * `Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "jack.local" -AllowUpdateAny -IPv4Address "10.0.17.2"`
  * `Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "480-fw.jack.local"`

* Create the A and PTR records for xubuntu-wan, respectively
  * `Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "jack.local" -AllowUpdateAny -IPv4Address "10.0.17.100"`
  * `Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "xubuntu-wan.jack.local"`

* Create a PTR record for dc1
  * `Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.jack.local"`

### Enable RDP
* `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`

### DHCP Configuration

* Install DHCP
  * `Install-WindowsFeature DHCP -IncludeManagementTools`

* netsh configuration
  * `netsh dhcp add securitygroups`

* Scope Configuration
  * `Add-DHCPServerv4Scope -Name “jack.local” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active`

* DHCP Domain Authorization
  * `Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain jack.local -DnsServer 10.0.17.2 -Router 10.0.17.2`

* Restart DHCP
  * `Restart-service dhcpserver`

### Named Domain Admin
```
$pw = Read-Host -Prompt 'Enter a Password for this user' -AsSecureString
New-ADUser -Name jack-adm -AccountPassword $pw -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members jack-adm
```



