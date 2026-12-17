# ELVORA Technology Group: Enterprise Network

> **Intelligent Infrastructure. Secure by Design.**

A simulated enterprise network for a fictional company, **ELVORA Technology Group**, built and tested in **Cisco Packet Tracer**. The design covers a headquarters (HQ), a branch office, a data center, and a simulated Internet connection, with layered security applied throughout.

## Services the company provides
- Network Infrastructure & IT Management
- Cybersecurity
- Network Monitoring
- Security Monitoring & Alerts

## Technologies used
| Area | Technology |
|------|-----------|
| Switching | VLANs, Access Ports, 802.1Q Trunking |
| Routing | Inter-VLAN Routing (Layer 3 Switch SVIs), OSPF (Area 0), Default Routes |
| Services | DHCP (on the Core switch), DNS, HTTP Web Server |
| Security | Extended ACL, SSH v2, Port Security (sticky MAC), Password Encryption |
| Internet access | NAT / PAT (Overload) |

## Topology

```mermaid
graph TD
    INET[Internet-Server 8.8.8.8] --- ISP[ISP]
    ISP ---|203.0.113.0/30| R1[ELVORA-R1]
    R1 ---|10.10.200.0/30| R2[ELVORA-BRANCH-R2]
    R2 --- BSW[ELVORA-BRANCH-SW]
    BSW --- PCB[PC-BRANCH]
    R1 ---|10.10.100.0/30| CORE[ELVORA-CORE L3 Switch]
    CORE ---|Trunk| SW1[ELVORA-SW1]
    CORE ---|Trunk| SW2[ELVORA-SW2]
    SW1 --- HR[PC-HR / PC-FIN / PC-IT / PC-DEV]
    SW2 --- CY[PC-CYBER / PC-DATA / PC-GUEST / PC-MGMT]
    SW2 --- SRV[ELVORA-SERVER DNS + Web]
```

> Add a screenshot of the final Packet Tracer topology in `Screenshots/Topology.png`.

## Devices
| Device | Model | Role |
|--------|-------|------|
| ELVORA-R1 | Cisco 2911 | HQ edge router, NAT, OSPF |
| ELVORA-BRANCH-R2 | Cisco 2911 | Branch router |
| ISP | Cisco 2911 | Simulated Internet provider |
| ELVORA-CORE | Multilayer Switch 3560 | Inter-VLAN routing, DHCP, ACL |
| ELVORA-SW1 / SW2 | Switch 2960 | Access layer |
| ELVORA-BRANCH-SW | Switch 2960 | Branch access |
| ELVORA-SERVER | Server | DNS + HTTP |
| Internet-Server | Server | Simulated external host |

## VLANs and addressing (summary)
| VLAN | Department | Network | Gateway |
|------|-----------|---------|---------|
| 10 | HR | 10.10.10.0/24 | 10.10.10.1 |
| 20 | Finance | 10.10.20.0/24 | 10.10.20.1 |
| 30 | IT | 10.10.30.0/24 | 10.10.30.1 |
| 40 | Development | 10.10.40.0/24 | 10.10.40.1 |
| 50 | Cybersecurity | 10.10.50.0/24 | 10.10.50.1 |
| 60 | Data Center | 10.10.60.0/24 | 10.10.60.1 |
| 70 | Guest | 10.10.70.0/24 | 10.10.70.1 |
| 99 | Management | 10.10.99.0/24 | 10.10.99.1 |
| - | Branch LAN | 10.20.80.0/24 | 10.20.80.1 |

Full details: [`IP-Addressing/IP-Addressing.md`](IP-Addressing/IP-Addressing.md)

## Security highlights
- **Guest isolation:** Guests can only reach DNS and the Internet, never internal networks (Extended ACL).
- **Encrypted management:** SSH v2 only, Telnet disabled, management in a dedicated VLAN 99.
- **Port Security:** one sticky MAC per access port, violation mode `shutdown`.
- **NAT/PAT:** private addresses hidden behind a single public address.

Full details: [`Security-Policies/Security-Policies.md`](Security-Policies/Security-Policies.md)

## Testing
Nine end-to-end tests cover connectivity, services, and security controls.
See [`Testing-Reports/Testing-Report.md`](Testing-Reports/Testing-Report.md).

## Repository structure
```
ELVORA-Enterprise-Network
├── Network-Design
├── Packet-Tracer-Files
├── Device-Configurations
├── IP-Addressing
├── Security-Policies
├── Testing-Reports
├── Screenshots
└── README.md
```

## Notes
- This is a **lab project**. All credentials in the configuration files are sample values and have been replaced with `<hidden>`.
- Do not reuse these designs or credentials in production without a proper security review.
