# Conventions

Standards and rules for the network project. Follow these to ensure a consistent setup and easy troubleshooting.

---

## 1. Naming Schema

All devices and networks are named using a standard format:

* **Routers:** `RT-[SITE]-[NUMBER]` (e.g., `RT-HH-01`, `RT-HL-01`, `RT-B-01`, `RT-M-01`)
* **Switches:** `SW-[SITE]-[NUMBER]` (e.g., `SW-HH-01`, `SW-HL-01`, `SW-B-01`, `SW-M-01`)
* **Clients:** `CLI-[SITE]-[VLAN]` (e.g., `CLI-HH-V10`)

*Site Abbreviations:* Hamburg = `HH`, Lübeck = `HL`, Berlin = `B`, Munich = `M`.

---

## 2. IPAM Guidelines

The global routing prefix for Streamline GmbH is `2001:db8::/32`.

### Site Prefixes (/48)
* **Hamburg (HH):** `2001:db8:1::/48`
* **Lübeck (HL):** `2001:db8:2::/48`
* **Berlin (B):** `2001:db8:3::/48`
* **Munich (M):** `2001:db8:4::/48`

### VLAN Subnets (/64)
The VLAN ID is coded into the 4th block (subnet ID) of the address:
* **VLAN 10 (HH-Users-A):** `2001:db8:1:10::/64`
* **VLAN 20 (HH-Users-B):** `2001:db8:1:20::/64`
* **VLAN 30 (HL-Users-A):** `2001:db8:2:30::/64`
* **VLAN 40 (HL-Users-B):** `2001:db8:2:40::/64`
* **VLAN 50 (Berlin-Server):** `2001:db8:3:50::/64`
* **VLAN 60 (Munich-Server):** `2001:db8:4:60::/64`

### WAN Transport Networks (ULA)
Point-to-point links over serial connections use the private ULA block `fd00::/8`. Each link gets a `/64` subnet:
* **HH ↔ HL Link:** `fd00:0:0:1::/64`
* **HH ↔ B Link:** `fd00:0:0:2::/64`
* **HH ↔ M Link:** `fd00:0:0:3::/64`
* **HL ↔ B Link:** `fd00:0:0:4::/64`
* **HL ↔ M Link:** `fd00:0:0:5::/64`
* **B ↔ M Link:** `fd00:0:0:6::/64`

### IP Allocation Rules
* **Default Gateways:** Always use `::1/64` (e.g., `2001:db8:1:10::1`).
* **Switches (Management SVI):** Always use `::2/64` (e.g., `2001:db8:1:10::2`).
* **Servers:** Static IPs starting from `::10` (e.g., DNS/Web Server Berlin: `2001:db8:3:50::10`).
* **WAN interfaces (Serial):** The alphabetically first site gets `::1`, the second gets `::2`. (For example, on the HH ↔ HL link: HH has `fd00:0:0:1::1` and HL has `fd00:0:0:1::2`).

---

## 3. Passwords & Access

* **Enable Secret:** `Str3amline!` (Encrypted privilege mode password)
* **Console Line:** `Consol3!` (Console port access password)
* **SSH User:** `admin` / `Adm1n!Secure` (Local account for remote administration)
* **Domain Name:** `baltic-networks.de` (Required for generating RSA keys)

### Security Rules:
1. `service password-encryption` must be enabled on all devices.
2. Telnet is disabled; only SSH is allowed (`transport input ssh`).
3. A standard login warning banner (MOTD) must be configured on all systems.
