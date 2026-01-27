Hello.
Our goal is to create a bridge between two LAN networks in which Keenetic devices will act as routers.
We need third side server (VPS/VDS/Dedicated on any other). Third server OS will be Debian (I like Debian))).

01. First install and config Wireguard server on your VPS or VDS or another third side server.
[Here is a detailed article](https://wiki.debian.org/WireGuard).

```
apt update
apt install wireguard
```