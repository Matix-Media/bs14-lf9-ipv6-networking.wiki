# WAN Links (Serial Interfaces)

The 4 routers are connected in a full-mesh topology consisting of 6 point-to-point WAN links. Each link is assigned a `/64` subnet from the ULA (Unique Local Address) block `fd00:0:0:X::/64`.

> [!WARNING]
> Ensure you connect the correct serial interface ports in Packet Tracer to match the configuration below.

---

## Router WAN Configurations

### 1. RT-HH-01 (Hamburg)
```ios
interface Serial0/1/0
 description WAN to RT-HL-01 [Se0/1/0]
 ipv6 address fd00:0:0:1::1/64
 no shutdown

interface Serial0/1/1
 description WAN to RT-B-01 [Se0/1/1]
 ipv6 address fd00:0:0:2::1/64
 no shutdown

interface Serial0/2/0
 description WAN to RT-M-01 [Se0/2/0]
 ipv6 address fd00:0:0:3::1/64
 no shutdown
```

### 2. RT-HL-01 (Lübeck)
```ios
interface Serial0/1/0
 description WAN to RT-HH-01 [Se0/1/0]
 ipv6 address fd00:0:0:1::2/64
 no shutdown

interface Serial0/2/0
 description WAN to RT-B-01 [Se0/2/0]
 ipv6 address fd00:0:0:4::1/64
 no shutdown

interface Serial0/1/1
 description WAN to RT-M-01 [Se0/1/0]
 ipv6 address fd00:0:0:5::1/64
 no shutdown
```

### 3. RT-B-01 (Berlin)
```ios
interface Serial0/1/1
 description WAN to RT-HH-01 [Se0/1/1]
 ipv6 address fd00:0:0:2::2/64
 no shutdown

interface Serial0/2/0
 description WAN to RT-HL-01 [Se0/2/0]
 ipv6 address fd00:0:0:4::2/64
 no shutdown

interface Serial0/1/0
 description WAN to RT-M-01 [Se0/1/1]
 ipv6 address fd00:0:0:6::1/64
 no shutdown
```

### 4. RT-M-01 (Munich)
```ios
interface Serial0/2/0
 description WAN to RT-HH-01 [Se0/2/0]
 ipv6 address fd00:0:0:3::2/64
 no shutdown

interface Serial0/1/0
 description WAN to RT-HL-01 [Se0/1/1]
 ipv6 address fd00:0:0:5::2/64
 no shutdown

interface Serial0/1/1
 description WAN to RT-B-01 [Se0/1/0]
 ipv6 address fd00:0:0:6::2/64
 no shutdown
```

---

## Verification

Test the direct point-to-point connection immediately after configuring each link:
```ios
! Example: Ping HL from HH
RT-HH-01# ping fd00:0:0:1::2
```
If the ping fails, check `show ipv6 interface brief` to verify if the serial interface is `up/up`.
