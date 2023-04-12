# Milestone 7
# 7.2
### blue1-fw config
```
vyos@blue1-fw:~$ show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
set interfaces ethernet eth0 address '10.0.17.200/24'
set interfaces ethernet eth0 offload gro
set interfaces ethernet eth0 offload gso
set interfaces ethernet eth0 offload sg
set interfaces ethernet eth0 offload tso
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 offload gro
set interfaces ethernet eth1 offload gso
set interfaces ethernet eth1 offload sg
set interfaces ethernet eth1 offload tso
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dhcp-server global-parameters 'local-address 10.0.5.2;'
set service dhcp-server shared-network-name BLUE1 authoritative
set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 default-router '10.0.5.2'
set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 domain-name 'blue1.local'
set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 lease '86400'
set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 name-server '10.0.5.5'
set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 range BLUE1-POOL start '10.0.5.75'
set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 range BLUE1-POOL stop '10.0.5.125'
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.17.2'
set service dns forwarding name-server '10.0.17.4'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'blue1-fw'
set system name-server '10.0.17.4'
```
### Ansible

* [fw-blue1-vars.yaml](https://github.com/JackLeonard802/SYS-480/blob/main/ansible/fw-blue1-vars.yaml) stores the variables that are called in the playbook
* [vyos-blue.yml](https://github.com/JackLeonard802/SYS-480/blob/main/ansible/vyos-blue.yml) maps out the actions to be carried out on the target device
> Note: Ansible syntax is very important. Use 2 spaces instead of tabs, and check your spelling!!!

# 7.3 + 7.4
## Ansible
* [linux.yaml](https://github.com/JackLeonard802/SYS-480/blob/main/ansible/linux%20copy.yaml) stores the variables that are called in the Rocky and Ubuntu Playbooks
* [netplan.j2](https://github.com/JackLeonard802/SYS-480/blob/main/ansible/templates/netplan.j2) serves as a template file for the Ubuntu netplan configuration, and is called upon in the Ubuntu playbook
* [rocky-playbook.yml](https://github.com/JackLeonard802/SYS-480/blob/main/ansible/rocky-playbook.yml) maps out the actions to be carried out on the target Rocky systems
* [ubuntu-playbook.yml](https://github.com/JackLeonard802/SYS-480/blob/main/ansible/ubuntu-playbook.yml) maps out the actions to be carried out on the target Ubuntu systems
