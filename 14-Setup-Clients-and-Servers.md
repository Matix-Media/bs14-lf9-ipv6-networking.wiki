# Clients & Servers (Static IP Configuration)

In Packet Tracer, configure the static IPv6 addresses, default gateways, and DNS servers by clicking on the device and going to **Desktop** ➔ **IP Configuration** ➔ **IPv6 Configuration**.

---

## Static IPv6 Address Table

| End Device | Site | VLAN | IPv6 GUA Address / Prefix | Default Gateway | DNS Server |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Client-HH-1** | Hamburg | 10 | `2001:db8:1:10::10/64` | `2001:db8:1:10::1` | `2001:db8:3:50::10` |
| **Client-HH-2** | Hamburg | 20 | `2001:db8:1:20::10/64` | `2001:db8:1:20::1` | `2001:db8:3:50::10` |
| **Client-HL-1** | Lübeck | 30 | `2001:db8:2:30::10/64` | `2001:db8:2:30::1` | `2001:db8:3:50::10` |
| **Client-HL-2** | Lübeck | 40 | `2001:db8:2:40::10/64` | `2001:db8:2:40::1` | `2001:db8:3:50::10` |
| **DNS+WEB-Server** | Berlin | 50 | `2001:db8:3:50::10/64` | `2001:db8:3:50::1` | `2001:db8:3:50::10` |
| **WEB-Server** | Munich | 60 | `2001:db8:4:60::10/64` | `2001:db8:4:60::1` | `2001:db8:3:50::10` |

---

> [!NOTE]
> * **DNS Self-reference:** The DNS+WEB-Server in Berlin references its own static IP address (`::10`) as the DNS server. All other devices reference the Berlin server (`2001:db8:3:50::10`) to resolve names.
> * **HTTP Service Enable:** On both servers in Packet Tracer, go to **Services** ➔ **HTTP** and ensure that both **HTTP** and **HTTPS** are set to **On** so clients can load the web pages.
