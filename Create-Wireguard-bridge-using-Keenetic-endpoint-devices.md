Hello.
Our goal is to create a bridge between two LAN networks in which Keenetic devices will act as routers.
We need third side server (VPS/VDS/Dedicated on any other). Third server OS will be Debian (I like Debian))).

|Network|IPAddr|wgBridgeIP| WG keys (first line private, second public) |
|:--- |:--- |:--- |:--- |
| **wg01**| 133.133.133.133:62133|10.1.21.1| QKIznABRG3Det7+h1LvBPERCuhowz5lzbUBtCeA4t2U=  FxIm5XZqYpwsfwEhEHQAHmXdy3bc8iW2bhm3hpjslyI= |
| **kee01.net**| 192.168.88.0/24|10.1.21.10| uICsaRKm+hHhdYewodZ2NrtMPaWq/lNVr4OKtC17Z2s=  i/wL3Cm7hpkQ+NlQW/spA1gcyvxkCwfU3Qv75tMj4gw=|
| **kee02.net**| 192.168.99.0/24|10.1.21.20| iMoAM9/P0WEb06FcfEJ61lhQMNwfGraROCOrsU4fKm8=  ythr/gs5lL5A102rRoah/Zf+9BzrvQN0tp2FS6td6yY=|

### 01. First install and config Wireguard server on your VPS or VDS or another third side server.  
[Here is a detailed article](https://wiki.debian.org/WireGuard).

```
apt update
apt install wireguard
```
Then generate keys for all endpoints:  
```
wg genkey | tee /dev/tty | wg pubkey
```
About firewall. Type 
```
iptables -S
```
if you will see 
```
-P FORWARD ACCEPT
```
all good 
but if you will see
```
-P FORWARD DROP
```
you should enter command
```
iptables -P FORWARD ACCEPT
or
iptables -A FORWARD -i wg01 -o wg01 -j ACCEPT
```
for allowing packets walk between wireguard peers.  

### 02. Config wireguard interface.  
Below example of wg01 (/etc/wireguard/wg01.conf) interface:

```
[Interface]
PrivateKey = [wg01 interface private key]
Address = 10.1.21.1/24
ListenPort = 63662
SaveConfig = false

[Peer]
# keenet01.gateway
PublicKey = xPyPfvXceD6Tz17EfPH6tg6TzHbCAz27IamUWYanEQY=
AllowedIPs = 10.1.21.10/32
AllowedIPs = 192.168.88.0/24

[Peer]
# keenet02.gateway
PublicKey = lxIIcMtj/3KvcGiCtHTRMYsCDWIYzktmn8esuz4cuXg=
AllowedIPs = 10.1.21.20/32
AllowedIPs = 192.168.99.0/24

```

Then start wg01 interface

```
systemctl start wg-quick@wg01.service
or
systemctl restart wg-quick@wg01.service
```
also you can view interface state:
```
wg show wg01
```

#### 03. Config **kee01.net** gateway.  
We will use web interface. First check is Wireguard component is unstalled or not.  
Navigate to **[Management/System settings]** click on **[Component options]** and check if in section **[Network options]** checked (and installed) option **[WireGuard VPN]** . If not check it and install the component.  

Navigate to  **[Internet/Other Connections]**. In the section WireGuard click **[Add connection]**.  And set it content as bellow and after press **[Save]** :
<p align="center">
<a href="https://github.com/Montigomo/Linux-notes/blob/main/images/a_keenet01_wg_info.png"><img src="https://github.com/Montigomo/Linux-notes/blob/main/images/a_keenet01_wg_info.png" width="300"></a>  
</p>


Then add a route on kee01.net gateway. Navigate to **[Network rules/Routine]**, press **[Create route]** fill values as bellow and then press **[Save]**
<p align="center">
<a href="https://github.com/Montigomo/Linux-notes/blob/main/images/a_keenet01_route.png"><img src="https://github.com/Montigomo/Linux-notes/blob/main/images/a_keenet01_route.png" width="300"></a>  
</p>
Where:

- 01 - kee01.net wg private key
- 02 - kee01.net wgBridgeIp address
- 03 - wg01 vps interface public key  
- 04 - wg01 endpoit ip:port   
- 05 - wg01 bridge ip range (ip/mask)  
- 06 - kee02.net ip range  (ip/mask) for routing through bridge  
- 07 - kee02.net ip for route


#### 04. Config **kee02.net** gateway. 
Everything is the same as in point 03 exсept:
- 01 - kee02.net wg private key - iMoAM9/P0WEb06FcfEJ61lhQMNwfGraROCOrsU4fKm8=
- 02 - kee02.net wgBridgeIp address - 10.1.21.20/24
- 03 - wg01 vps interface public key - the same
- 04 - wg01 endpoit ip:port - the same   
- 05 - wg01 bridge ip range (ip/mask) - the same   
- 06 - kee01.net ip range  (ip/mask) for routing through bridge.  - 192.168.88.0/24
- 07 - kee01.net ip for route - 192.168.88.0
