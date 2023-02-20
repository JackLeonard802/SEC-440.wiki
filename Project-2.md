# Implementation Plan

1. Configure OPT interface on vyos firewalls
1. Configure VRRP groups on vyos firewalls
1. Configure web02
1. Remove port forwarding on vyos firewalls for WAN>LAN
1. Configure port forwarding on vyos firewalls for WAN>OPT
1. Configure ha1
1. Configure ha2


# VyOS01 Configuration

```
vyos@vyos01-jack:~$ show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
set high-availability vrrp group langroup6 address 10.0.5.1/24
set high-availability vrrp group langroup6 interface 'eth1'
set high-availability vrrp group langroup6 priority '100'
set high-availability vrrp group langroup6 vrid '10'
set high-availability vrrp group optgroup6 address 10.0.6.1/24
set high-availability vrrp group optgroup6 interface 'eth2'
set high-availability vrrp group optgroup6 priority '100'
set high-availability vrrp group optgroup6 vrid '20'
set high-availability vrrp group wangroup6 address 10.0.17.106/24
set high-availability vrrp group wangroup6 interface 'eth0'
set high-availability vrrp group wangroup6 priority '100'
set high-availability vrrp group wangroup6 vrid '156'
set interfaces ethernet eth0 address '10.0.17.16/24'
set interfaces ethernet eth0 description 'SEC440 WAN'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'LAN'
set interfaces ethernet eth2 address '10.0.6.2/24'
set interfaces ethernet eth2 description 'OPT'
set nat destination rule 10 description 'HTTP->OPT'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.6.10'
set nat destination rule 10 translation port '80'
set nat destination rule 20 description 'SSH->WEB01'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '10.0.5.100'
set nat destination rule 20 translation port '22'
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
set protocols rip interface eth1
set protocols rip network '10.0.5.0/24'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set protocols static route 0.0.0.0/0 next-hop 10.0.17.16
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding allow-from '10.0.6.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos01-jack'
set system name-server '10.0.17.2'
```

# VyOS02 Configuration

```
vyos@vyos02-jack:~$ show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
set high-availability vrrp group langroup6 address 10.0.5.1/24
set high-availability vrrp group langroup6 interface 'eth1'
set high-availability vrrp group langroup6 priority '50'
set high-availability vrrp group langroup6 vrid '10'
set high-availability vrrp group optgroup6 address 10.0.6.1/24
set high-availability vrrp group optgroup6 interface 'eth2'
set high-availability vrrp group optgroup6 priority '50'
set high-availability vrrp group optgroup6 vrid '20'
set high-availability vrrp group wangroup6 address 10.0.17.106/24
set high-availability vrrp group wangroup6 interface 'eth0'
set high-availability vrrp group wangroup6 priority '50'
set high-availability vrrp group wangroup6 vrid '156'
set interfaces ethernet eth0 address '10.0.17.76/24'
set interfaces ethernet eth0 description 'SEC440 WAN'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth1 description 'LAN'
set interfaces ethernet eth2 address '10.0.6.3/24'
set interfaces ethernet eth2 description 'OPT'
set nat destination rule 10 description 'HTTP->OPT'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.6.10'
set nat destination rule 10 translation port '80'
set nat destination rule 20 description 'SSH->WEB01'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '10.0.5.100'
set nat destination rule 20 translation port '22'
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding allow-from '10.0.6.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos02-jack'
set system name-server '10.0.17.2'
```

# HA1 Configuration

* /etc/keepalived/keepalived.conf configuration
<img width="553" alt="image" src="https://user-images.githubusercontent.com/71239122/220012620-67c6077c-94e7-401a-8507-eedcf70803d7.png">

* /etc/haproxy/haproxy.cfg configuration
<img width="498" alt="image" src="https://user-images.githubusercontent.com/71239122/220013169-b2f59b28-fda8-40dd-9446-7120ded58417.png">

# HA2 Configuration

* /etc/keepalived/keepalived.conf
<img width="550" alt="image" src="https://user-images.githubusercontent.com/71239122/220013425-2bdd3cc2-f84e-48ee-9548-788a21863976.png">

* /etc/haproxy/haproxy.cfg
<img width="507" alt="image" src="https://user-images.githubusercontent.com/71239122/220013521-b8ab801c-e642-43ae-85fa-ec3007c0117a.png">


# Web01 Configuration

* `sudo vi /var/www/html/index.html`
```
web01-jack
```
* `systemctl restart httpd`

# Web02 Configuration

* `sudo vi /var/www/html/index.html`
```
web02-jack
```
* `systemctl restart httpd`

# netplan

* Example netplan config (ha2)
<img width="606" alt="image" src="https://user-images.githubusercontent.com/71239122/220013915-b4346104-82fa-457b-bed7-26418d19d2be.png">
