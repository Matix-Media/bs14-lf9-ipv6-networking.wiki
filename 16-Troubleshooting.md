# Troubleshooting

Solutions for common network configuration errors encountered during the simulation in Packet Tracer.

---

## 1. `%Invalid interface type and number`

* **Cause:** The ISR4331 routers in Packet Tracer use a three-level interface naming convention (e.g. `GigabitEthernet0/0/0`) instead of the older two-level convention (`GigabitEthernet0/0`).
* **Solution:** Verify the exact interface name using:
  ```ios
  show ip interface brief
  ```

---

## 2. Overlap Errors on Serial Interfaces

* **Cause:** Configuring interfaces with addresses like `fd00::1:1/64` and `fd00::2:1/64` puts them in the same `/64` subnet because the fourth block of the address is omitted (meaning it defaults to `0`).
* **Solution:** Explicitly define the subnet ID in the fourth block (e.g., `fd00:0:0:1::1/64` and `fd00:0:0:2::1/64`).

---

## 3. Ping Timeouts Between Sites

If you cannot ping a device at another site, follow these verification steps:

1. **Verify Route Existence:** Run `show ipv6 route` on both the source and destination routers.
2. **Test WAN Connectivity:** Ping the next-hop address of the directly connected neighbor router:
   ```ios
   ping fd00:0:0:X::Y
   ```
3. **Check Reverse Routes:** Ensure that a return path is configured on the remote router. Routing must be active in both directions for a ping to succeed.

---

## 4. Server Unreachable (But Router is Pingable)

If you can ping the local gateway but not the web server, check the following Layer 2 and Layer 3 settings:

1. **Switch VLAN Assignment:** Run `show vlan brief` on the switch and verify that the server's port is assigned to the correct VLAN.
2. **Trunk Port Status:** Run `show interfaces trunk` on the switch to verify that the uplink to the router is active as a trunk.
3. **Static IP Settings:** Check the Server ➔ Desktop ➔ IP Configuration to ensure the static IP, gateway, and DNS are correct.
4. **HTTP Service Status:** Go to Server ➔ Services ➔ HTTP and confirm that both **HTTP** and **HTTPS** are set to **On**.

---

## 5. SSH Disconnects Immediately (`Connection closed by foreign host`)

* **Cause:** The target device is configured to authenticate users locally but lacks the `login local` configuration on the VTY lines.
* **Solution:** Apply the following settings to the target switch or router:
  ```ios
  line vty 0 4
   login local
   transport input ssh
  ```

---

## 6. DHCPv6: Stateful & Stateless Conflict

* **Cause:** Configuring Stateful DHCPv6 on an interface where Stateless DHCPv6 is already running without clearing the previous pool.
* **Solution:** Remove the stateless pool and flag from the interface before applying the stateful configuration:
  ```ios
  interface GigabitEthernet0/0/0.10
   no ipv6 dhcp server HH-V10-POOL
   no ipv6 nd other-config-flag
  ```

---

## 7. ACL Blocks All Network Traffic

* **Cause:** The implicit `deny ipv6 any any` at the end of the ACL is blocking general traffic because the mandatory permit statement is missing.
* **Solution:** Ensure your ACLs end with an explicit permit rule:
  ```ios
  ipv6 access-list ACCESS-NAME
   ! ... your rules ...
   permit ipv6 any any
  ```
* **Verify Hits:** Run `show ipv6 access-list` to check the match counter on each rule.
