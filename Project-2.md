# Implementation Plan

1. Configure OPT interface on vyos firewalls
1. Configure VRRP groups on vyos firewalls
1. Configure web02
1. Remove port forwarding on vyos firewalls for WAN>LAN
1. Configure port forwarding on vyos firewalls for WAN>OPT
1. Configure ha1
1. Configure ha2


# VyOS01 Configuration

# VyOS02 Configuration

# HA1 Configuration

# HA2 Configuration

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

