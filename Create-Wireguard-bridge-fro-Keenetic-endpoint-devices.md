Hello.
Our goal is to create a bridge between two LAN networks in which Keenetic devices will act as routers.
We need third side server (VPS/VDS/Dedicated on any other). Third server OS will be Debian (I like Debian))).

keenet01 [192.168.88.0/24] and keenet02 [192.168.99.0/24] is our LANs.

01. First install and config Wireguard server on your VPS or VDS or another third side server.
[Here is a detailed article](https://wiki.debian.org/WireGuard).

```
apt update
apt install wireguard
```
02. Config wireguard interface. Below example of wg01 interface:

```
[Interface]
PrivateKey = [wg01 interface private key]
Address = 10.1.11.1/24
ListenPort = 63662
SaveConfig = false

[Peer]
# keenet01.gateway
PublicKey = xPyPfvXceD6Tz17EfPH6tg6TzHbCAz27IamUWYanEQY=
AllowedIPs = 10.1.11.10/32
AllowedIPs = 192.168.88.0/24

[Peer]
# keenet02.gateway
PublicKey = lxIIcMtj/3KvcGiCtHTRMYsCDWIYzktmn8esuz4cuXg=
AllowedIPs = 10.1.11.20/32
AllowedIPs = 192.168.99.0/24

```

03. 

