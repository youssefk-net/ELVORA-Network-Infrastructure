# Security Policies

## 1. Network segmentation (VLANs)
Each department is isolated in its own VLAN, so broadcasts stay local and traffic between departments passes through the Layer 3 switch where policies can be applied. Management traffic lives in a dedicated VLAN 99.

## 2. Guest access control (ACL)
**Goal:** Guests may use DNS and the Internet but must never reach internal networks.

Applied on `interface Vlan70`, direction **in**, on ELVORA-CORE:

```
ip access-list extended GUEST-ACL
 permit udp 10.10.70.0 0.0.0.255 host 10.10.60.10 eq 53
 permit udp any eq bootpc any eq bootps
 deny   ip 10.10.70.0 0.0.0.255 10.10.0.0 0.0.255.255
 deny   ip 10.10.70.0 0.0.0.255 10.20.0.0 0.0.255.255
 permit ip any any
```

| Rule | Purpose |
|------|---------|
| permit UDP 53 to DNS server | Guests can resolve names |
| permit DHCP | Guests can obtain an address |
| deny to 10.10.0.0/16 and 10.20.0.0/16 | Block all internal networks (HQ and Branch) |
| permit any any | Allow Internet access |

Order matters: the DNS permit comes before the deny because the DNS server is inside 10.10.0.0/16.

## 3. Secure remote management (SSH)
- SSH version 2 only; Telnet disabled (`transport input ssh`).
- Local user authentication (`login local`).
- RSA key generated (1024-bit in the lab; use 2048-bit or higher in production).
- Domain name: `elvora.local`.
- Passwords stored as hashes (`enable secret`, `username ... secret`) plus `service password-encryption`.
- Management addresses live in VLAN 99.

Lab credentials are sample values and are not published (`<hidden>`).

## 4. Port Security (access layer)
Applied on user-facing ports of SW1 and SW2 (never on trunks):

```
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
```

A second, unknown device on a port puts it into `err-disabled`, blocking rogue devices.

## 5. NAT / PAT
- Inside interfaces: R1 G0/0 and G0/1. Outside interface: R1 G0/2.
- `access-list 1` permits 10.10.0.0/16 and 10.20.0.0/16 to be translated.
- `ip nat inside source list 1 interface GigabitEthernet0/2 overload` shares one public address across all hosts.
- Default route to the ISP is advertised into OSPF with `default-information originate`.

## 6. Recommended hardening for production
- Use strong, unique passwords and AAA (TACACS+/RADIUS).
- Restrict SSH with an ACL to the management VLAN only.
- Shut down unused ports and place them in an unused VLAN.
- Enable DHCP Snooping and Dynamic ARP Inspection.
- Configure logging and a syslog/monitoring server.
