[How does RustDesk work?](https://github.com/rustdesk/rustdesk/wiki/How-does-RustDesk-work%3F)

[_Google AI answer_]  
RustDesk relies on two core backend services - the **Signal Server (hbbs**) and the **Relay Server (hbbr)** - to facilitate remote desktop connections across different network environments.  

### Signal Server (hbbs)  
The Signal Server, or **hbbs **(RustDesk ID/Rendezvous server), acts as the primary "address book" and coordinator for your clients.  

* **Registration:** Every RustDesk client constantly pings the signal server to report its current IP address and port, ensuring it can be located by other devices.
* **Connection Discovery:** When Client A tries to connect to Client B, it asks the signal server for Client B's location.
* **Hole Punching:** The signal server first attempts to facilitate a direct peer-to-peer (P2P) connection between the two devices using a technique called "hole punching". If successful, the signal server's job is done for that session, and data flows directly between the devices, minimizing latency. 

### Relay Server (hbbr)
The Relay Server, or hbbr, serves as a fallback "middleman" when a direct connection is impossible.  

* **Intermediary Role:** If firewalls or strict NAT (Network Address Translation) settings prevent Client A and Client B from talking directly, they both establish outbound connections to the relay server.
* **Traffic Proxy:** The relay server receives encrypted data from one client and forwards it to the other. In this scenario, all session traffic (screen updates, mouse/keyboard inputs) passes through the relay server.
* **Performance:** Because traffic must travel to the server and back, relayed connections may have slightly higher latency than direct P2P connections, depending on the server's proximity.  

### Key Differences & Port Requirements  

Both services are typically installed together but operate on different ports.   
| Service | Executable | Purpose | Common Ports (TCP/UDP) |
|:--- |:--- |:--- |:--- |
| **Signal**| hbbs | ID registration, discovery, and direct connection setup. | 21115 (TCP), 21116 (TCP/UDP), 21118 (TCP) |
| **Relay**| hbbr | Proxies traffic when direct connection fails. | 21117 (TCP), 21119 (TCP) |

### Summary of Workflow  

1. **Start:** Both clients register their IDs with the Signal Server (hbbs).  
2. **Request:** Client A requests a connection to Client B via the Signal Server.  
3. **Attempt:** The Signal Server tries to "hole punch" a direct path between A and B.  
4. **Fallback:** If direct path fails, the Signal Server tells both clients to meet at the Relay Server (hbbr) to exchange data.  

For self-hosting, you can find the latest setup guides on the [official RustDesk Documentation](https://rustdesk.com/docs/en/self-host/).




[_DeepSeek answer_]