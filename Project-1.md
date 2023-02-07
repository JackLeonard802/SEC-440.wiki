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

# Reflection

I found this project to be pretty straightforward, and it was a nice introduction to concepts that I have learned in the past. In addition to this, I explored new concepts such as VRRP and MFA. I found that I was able to set both up with relative ease, however I did encounter some difficulties. The first problem I ran into was that MFA was not working properly. This was coupled with some SSH problems, which led me to believe that there was a misconfiguration in the network settings. This turned out to be accurate, as I had not changed the default subnet mask on xubuntu-lan from its default (/8) to the correct one (/24). This solved the issue.

Another issue I encountered was that I was unable to access websites from xubuntu-lan. This turned out to be an issue with dns forwarding. When I had configured VRRP, I had not adjusted the dns forwarding listen address on vyos1 to the new virtual address. Additionally, I had no dns forwarding configured on vyos2. Once I had configured this, I was able to connect to the internet properly.

The final issue I encountered was regarding web01 and http. I spent a lot of time troubleshooting issues I had accessing the web server from external devices. Eventually, I found that I hadn't ran the `firewall-cmd` commands needed to open port 80 on web01. As soon as I did this, I was able to access the web server without issue.