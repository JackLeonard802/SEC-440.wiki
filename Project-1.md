# VyOS01 Configuration
```
vyos@vyos01-jack:~$ show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
set high-availability vrrp group SEC-440 address 10.0.5.1/24
set high-availability vrrp group SEC-440 interface 'eth1'
set high-availability vrrp group SEC-440 priority '200'
set high-availability vrrp group SEC-440 vrid '10'
set high-availability vrrp group SEC440-WAN address 10.0.17.106/24
set high-availability vrrp group SEC440-WAN interface 'eth0'
set high-availability vrrp group SEC440-WAN priority '200'
set high-availability vrrp group SEC440-WAN vrid '20'
set interfaces ethernet eth0 address '10.0.17.16/24'
set interfaces ethernet eth0 description 'SEC440 WAN'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'LAN'
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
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
set protocols rip interface eth1
set protocols rip network '10.0.5.0/24'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set protocols static route 0.0.0.0/0 next-hop 10.0.17.16
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos01-jack'
set system name-server '10.0.17.2'
```

# VyOS02 Configuration
```
vyos@vyos02-jack:~$ show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
set high-availability vrrp group SEC-440 address 10.0.5.1/24
set high-availability vrrp group SEC-440 interface 'eth1'
set high-availability vrrp group SEC-440 priority '100'
set high-availability vrrp group SEC-440 vrid '10'
set high-availability vrrp group SEC440-WAN address 10.0.17.106/24
set high-availability vrrp group SEC440-WAN interface 'eth0'
set high-availability vrrp group SEC440-WAN priority '100'
set high-availability vrrp group SEC440-WAN vrid '20'
set interfaces ethernet eth0 address '10.0.17.76/24'
set interfaces ethernet eth0 description 'SEC440 WAN'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth1 description 'LAN'
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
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
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos02-jack'
set system name-server '10.0.17.2'
```

# Google Authenticator MFA

## Installation
```
sudo apt-get update
sudo apt-get install libpam-google-authenticator
google-authenticator
```
Answer yes (y) to all defauklts

## OpenSSH Configuration
```
sudo nano /etc/pam.d/sshd
```
```
. . .
# Standard Un*x password updating.
@include common-password
auth required pam_google_authenticator.so nullok
```
```
sudo nano /etc/ssh/sshd_config
```
```
. . .
# Change to yes to enable challenge-response passwords (beware issues with
# some PAM modules and threads)
ChallengeResponseAuthentication yes
. . .
```
```
sudo systemctl restart sshd.service
```
```
sudo nano /etc/ssh/sshd_config
```
```
. . .
UsePAM yes
AuthenticationMethods publickey,password publickey,keyboard-interactive
```
```
sudo nano /etc/pam.d/sshd
```
```
. . .
# Standard Un*x authentication.
#@include common-auth
. . .
```
```
sudo systemctl restart sshd.service
```