# Day 1 2/1/2023
## Active Directory Installation on dc1
### sysprepped Windows 2019 Server baseline

* Download and run this [script](https://raw.githubusercontent.com/JackLeonard802/SYS-480/main/docs/scripts/windows-prep.ps1) to prep the system for configuration
* Take a snapshot of dc1
  * Right click on DC1 > Snapshots > Take Snapshot
* Turn DC1 back on and set the Administrator password

### Networking

* DC1 need to be changed to the 480-WAN segment
  * Right click DC1 on the Navigator bar > Edit Settings
  * Change the Network Adapter to 480-WAN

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

* Reboot the system

# Day 2 2/7/2023

Reverse lookup zones & A/PTR Records

    First we need to create a reverse look-up zone for our DNS. You can do this with the following command
        Add-DnsServerPrimaryZone -NetworkID “10.0.17.0/24” -ReplicationScope “quentin.local”

    To create DNS A-records with PowerShell we are going to utilize the Add-DnsServerResourceRecordA command. To create DNS PTR-records we are going to utilize the Add-DnsServerResourceRecordPTR command

    To create the A and PTR records for vcenter use the following commands

Add-DnsServerResourceRecordA -Name "vcenter.quentin.local" -ZoneName "quentin.local" -AllowUpdateAny -IPv4Address "10.0.17.3" 
Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"

    To create the A and PTR records for 480-fw use the following commands

Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "quentin.local" -AllowUpdateAny -IPv4Address "10.0.17.2" 
Add-DnsServerResourceRecordPtr -Name "480-fw" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"

    To create the A and PTR records for xubuntu-wan use the following commands

Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "quentin.local" -AllowUpdateAny -IPv4Address "10.0.17.100" 
Add-DnsServerResourceRecordPtr -Name "xubuntu-wan" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"

    dc1 only needs a ptr record, use the following command to add it

Add-DnsServerResourceRecordPtr -Name "dc1" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "quentin.local"

Enable RDP

    To enable RDP via PowerShell, run the following command
        Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0 and (optionally) Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

DHCP

    Install the DHCP role
        Install-WindowsFeature DHCP -IncludeManagementTools

    Create a security group using netsh. When the following command is run, the DHCP Administrators and DHCP Users security groups are created in Local Users and Groups on the DHCP server.
        netsh dhcp add securitygroups

    Configure the Scope
        Add-DHCPServerv4Scope -Name “quentin.local” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active

    Authorize DHCP to run in Domain
        Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain quentin.local -DnsServer 10.0.17.2 -Router 10.0.17.2

    Add DHCP to DC (If not on DC already)
        Add-DhcpServerInDC -DnsName quentin.local -IpAddress 10.0.17.4

    Restart DHCP
        Restart-service dhcpserver

Named Domain Admin

    Import AD Module (if needed)
        Import-Module ActiveDirectory
    Create user and add to Domain Admins

$pw = Read-Host -Prompt 'Enter a Password for this user' -AsSecureString 
New-ADUser -Name q-adm -AccountPassword $pw -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members q-adm

