# Wireguard
## Installation
```
sudo apt-get update
sudo apt-get install wireguard
```
## Generating Keys
```
sudo -i
cd /etc/wireguard
wg genkey > privatekey
wg pubkey < privatkey > publickey
```
## Configuring Wireguard
### On AWS Ubuntu
```
sudo ip link add wg0 type wireguard
sudo ip addr add 10.0.101.1/24 dev wg0
sudo wg set wg0 private-key privatekey
sudo wg set wg0 listen-port 51900
sudo ip link set wg0 up
```
### On xubuntu-lan
```
sudo ip link add wg0 type wireguard
sudo ip addr add 10.0.101.2/24 dev wg0
sudo wg set wg0 private-key privatekey
sudo wg set wg0 listen-port 51900
sudo ip link set wg0 up
```
### Adding a peer (example key/IP)
#### AWS Ubuntu
`wg set wg0 peer CHOgWp7S4aBVvdk/8pYac9nfTYqvjWTVJLnupOHaulM= allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900`
#### xubuntu-lan
`wg set wg0 peer tBsGnPUqj7LaB9xZBrJ4905I6Rj0qioINpUagBW0418= allowed-ips 10.0.101.1/32 endpoint ec2-3-88-197-168.compute-1.amazonaws.com:51900`
### Save Config
`wg showconf wg0 | tee /etc/wireguard/wg0.conf`
### Add IP address to config (example)
```
[Interface]
ListenPort = 51900
# Private key redacted
PrivateKey = *****************************************************
# Add the line below
Address = 10.0.101.1

[Peer]
# Public key redacted
PublicKey = ******************************************************
AllowedIPs = 10.0.101.2/32
Endpoint = 10.0.5.6:51900
```
## Start, stop, and status
```
wg-quick up wg0
wg-quick down wg0
wg show
```
## IP Forwarding
### wg0.conf
```
[Interface]
ListenPort = 51900
# Private key redacted
PrivateKey = *****************************************************
Address = 10.0.101.1

# Add these lines using the correct interface in place of ens162
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens162 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens162 -j MASQUERADE


[Peer]
# Public key redacted
PublicKey = ******************************************************
AllowedIPs = 10.0.101.2/32
# Add the line below
AllowedIPs = 10.0.6.0/24
Endpoint = 10.0.5.6:51900
```
### Turn on forwarding
```
sysctl -w net.ipv4.ip_forward=1 
sysctl -p
```

## Reflection

This lab went very smoothly, save for one minor hiccup. I had some minor trouble with the IP forwarding portion of the assignment, however I found that these issues pretty much resolved themselves overnight. I think that Wireguard VPN is something that I will be implementing more often in the future due to it's simplicity and easy of configuration. One change I would make to the process undergone in this lab is that I would store the keypair in a more secure location.