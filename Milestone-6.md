# 480-Utils
## Creating Virtual Switch
* Parameters: VM Host
* This is a beefy bit of code, but it contains a number of features that are included simply to enhance the user experience.
```
function vSwitch([string] $vmHost)
# Creates a virtual switch in vCenter
{
    # prompts user
    $uInput = Read-Host "Would you like to create a new virtual switch? (y/n)"

    if ($uInput -eq "y" -or $uInput -eq "Y")
    {
        $switchName = Read-Host "Please enter the name of the new virtual switch"
        # Creates new switch
        $vswitch =  New-VirtualSwitch -VMHost $vmHost -Name $switchName
        
        # Prompts user
        $portPrompt = Read-Host "Create and assign port group? (y/n)"

        if ($portPrompt -eq "y" -or $portPrompt -eq "Y")
        {
            # calls protgroup function
            portGroup -vmHost $vmHost -vswitch $vswitch
        }
        elseif ($portPrompt -eq "n" -or $portPrompt -eq "N") 
        {
            # see ya
            Write-Host "goodbye"
            exit
        }
        else
        {
            # error message on invalid input
            Write-Host "No valid input detected" -ForegroundColor Yellow
        }
        }
        return $vswitch

    elseif ($uInput -eq "n" -or $uInput -eq "N") 
    {
        # see ya
        Write-Host "goodbye"
        exit
    }
    else
    {
        # error message on invalid input
        Write-Host "No valid input detected" -ForegroundColor Yellow
        vSwitch
    }
}
```
* Note that this function calls upon another function called "portGroup". This is an optional feature for this function, and can be isolated as an independent menu option.

## Creating a Port Group
* Parameters: VM Host, Virtual Switch
```
function portGroup([string] $vmHost, $vswitch)
# Creates a portgroup in vcenter and assigns it to a virtual switch
{
    # Gathering input
    $namePrompt = Read-Host "Enter the name of the new port group"
    $vlanPrompt = Read-Host "Enter the VLAN ID"

    # Assigns port
    Get-VMHost -name $vmHost | Get-VirtualSwitch -name $vSwitch.Name | New-VirtualPortGroup -name $namePrompt -VLanId $vlanPrompt

}
```
* This function is called upon by the vSwitch function in my code, but it can be isolated to work independently.

## Get VM Name, IP, and MAC
* Parameters: VM Name
```
function vmDetails([string] $vmName)
# Gets the details of a chosen VM
{
    # Gathering details
    $ip = (Get-VM -Name $vmName).Guest.IPAddress
    $mac = Get-VM -Name $vmName | Get-NetworkAdapter | Select-Object -ExpandProperty MacAddress

    # Prints Details
    Write-Host "VM Name: $vmName"
    Write-Host "VM IP Address: " $ip[0]
    Write-Host "VM MAC Address: " $mac[0]
}
```
## Starting a VM by name
* Parameters: VM Name
```
function startVM([string] $vmName)
# Powers on a VM
{
    # Checks if vm is on
    if (Get-VM -Name $vmName | Where-Object {$_.PowerState -eq "PoweredOn"})
    {
        Write-Host "VM is already powered on"
    }
    else
    {
        # Turns it on
        Start-VM -VM $vmName -Confirm
    }
}
```
## Setting the Network Adapter of a VM
* Parameters: VM Name
* This is another beefy bit of code, this time for ease of use and error handling. I use it within my my cloning function, but it can be called upon independently to change the network adapter of a VM at will.
```
function setNetwork([string] $vmName)
# Sets the network adapter of a VM
{
    # Clears selection
    $selected_adapter=$null

    # Gets adapters from VM
    $adapters = Get-VM -Name $vmName | Get-NetworkAdapter
    $index = 1
    foreach($adapter in $adapters)
    {
        # Lists each adapter for VM
        Write-Host [$index] $adapter.Name
        $index+=1
    }

    # Prompts user to pick adapter from index number
    $pick_index =  Read-Host "Which index number [x] do you wish to pick?"

    # Handles invalid index
    if ($pick_index -gt $index -1)
    {
        # Notifies user of invalid index
        Write-Host "Please select a valid network adapter" -ForegroundColor Yellow
    }else 
    {
        # Selects adapter that user specified
        $selected_adapter = $adapters[$pick_index -1]
        Write-Host "You picked " $selected_adapter.Name
        $hostPrompt = Read-Host "Enter the name of the virtual network to assign"
        Get-VM -Name $vmName | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName $hostPrompt -ErrorAction Stop
        Write-Host "Network adapter assigned" -ForegroundColor Green
    }

}
```

# Ansible
## Installing dependancies
* Run this as a bash script on the device hosting the Ansible playbooks
```
#!/bin/bash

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

## Inventory File
* Use the Get-IP function on a VM to obtain some of the information used here
* This file is a text document
```
[vyos]
10.0.17.103 hostname=blue1-fw mac=00:50:56:9c:21:e0 wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 nameserver=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
```

## Ansible Ping
* Run this command with an inventory file to test the connection to a system
```
ansible vyos -m ping -i blue1-fw-vars.txt --user vyos --ask-pass
```

## VyOS Config
* This is a jinja2 template file that will be called by the playbook to set a vyos configuration
```
interfaces {
    ethernet eth0 {
        address {{ wan_ip }}/24
    }
    ethernet eth1 {
        address {{ lan_ip }}/24
    }
    loopback lo {
    }
}
nat {
    source {
        rule 10 {
            outbound-interface eth0
            source {
                address {{ lan }}
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    static {
        route 0.0.0.0/0 {
            next-hop {{ gateway }} {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from {{ lan }}
            listen-address {{ gateway }}
            name-server {{ nameserver }}
            system
        }
    }
    ssh {
        listen-address 0.0.0.0
    }
}
system {
    config-management {
        commit-revisions 100
    }
    conntrack {
        modules {
            ftp
            h323
            nfs
            pptp
            sip
            sqlnet
            tftp
        }
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name {{ hostname }}
    login {
        user vyos {
            authentication {
                encrypted-password {{ password_hash }}
            }
        }
    }
    name-server {{ nameserver }}
    ntp {
        server time1.vyos.net {
        }
        server time2.vyos.net {
        }
        server time3.vyos.net {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
    }
}
```

## Playbook
* This is the meat of Ansible usage. The playbook calls upon the variables set in the inventory file, as well as the config template and applies them to the target system
```
# Performs the initial configuration for blue1-fw
- name: vyos network config
  hosts: vyos
  vars_prompt:

  - name: password
    prompt: enter your new vyos password
    private: true
  tasks:
    - name: set the password hash fact
      set_fact:
        password_hash: "{{ password | password_hash('sha512') }}"
    - name: load vyos config from template
      become: yes
      template: 
        src: ./config.boot.j2
        dest: /config/config.boot
        mode: "0775"
        owner: root
        group: vyattacfg
    - name: bounce and end
      become: yes
      shell: nohup bash -c "/usr/bin/sleep 5 && /usr/sbin/shutdown -r now" &
```

## Running the playbook
* Use the following command to run the ansible playbook on the target system
```
ansible-playbook -i blue1-fw-vars.txt --user vyos --ask-pass vyos-config.yml
```