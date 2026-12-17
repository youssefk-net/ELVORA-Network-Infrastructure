# IP Addressing Plan

## 1. VLANs (HQ)
| VLAN | Name | Network | Gateway (SVI on CORE) | DHCP Pool Range | Excluded |
|------|------|---------|-----------------------|-----------------|----------|
| 10 | HR | 10.10.10.0/24 | 10.10.10.1 | .21 – .254 | .1 – .20 |
| 20 | Finance | 10.10.20.0/24 | 10.10.20.1 | .21 – .254 | .1 – .20 |
| 30 | IT | 10.10.30.0/24 | 10.10.30.1 | .21 – .254 | .1 – .20 |
| 40 | Development | 10.10.40.0/24 | 10.10.40.1 | .21 – .254 | .1 – .20 |
| 50 | Cybersecurity | 10.10.50.0/24 | 10.10.50.1 | .21 – .254 | .1 – .20 |
| 60 | Data Center | 10.10.60.0/24 | 10.10.60.1 | Static only | n/a |
| 70 | Guest | 10.10.70.0/24 | 10.10.70.1 | .21 – .254 | .1 – .20 |
| 99 | Management | 10.10.99.0/24 | 10.10.99.1 | .21 – .254 | .1 – .20 |

DNS server handed out by DHCP: `10.10.60.10`

## 2. Point-to-point links
| Link | Network | Side A | Side B |
|------|---------|--------|--------|
| CORE ↔ R1 | 10.10.100.0/30 | CORE G0/1 = 10.10.100.2 | R1 G0/0 = 10.10.100.1 |
| R1 ↔ Branch R2 | 10.10.200.0/30 | R1 G0/1 = 10.10.200.1 | R2 G0/0 = 10.10.200.2 |
| R1 ↔ ISP | 203.0.113.0/30 | R1 G0/2 = 203.0.113.1 | ISP G0/0 = 203.0.113.2 |
| ISP ↔ Internet-Server | 8.8.8.0/24 | ISP G0/1 = 8.8.8.1 | Server = 8.8.8.8 |

## 3. Branch
| Item | Value |
|------|-------|
| Branch LAN | 10.20.80.0/24 |
| Gateway (R2 G0/1) | 10.20.80.1 |
| PC-BRANCH | 10.20.80.10 (static) |

## 4. Static hosts and management
| Device | Address | Notes |
|--------|---------|-------|
| ELVORA-SERVER | 10.10.60.10 | DNS + HTTP, SW2 Fa0/5 (VLAN 60) |
| PC-DATA | 10.10.60.11 | Static, VLAN 60 |
| ELVORA-SW1 (VLAN 99) | 10.10.99.11 | Default gateway 10.10.99.1 |
| ELVORA-SW2 (VLAN 99) | 10.10.99.12 | Default gateway 10.10.99.1 |
| ELVORA-CORE (SVI 99) | 10.10.99.1 | SSH management address |

## 5. Switch port map
**ELVORA-SW1**
| Port | VLAN | Device |
|------|------|--------|
| Fa0/1 | 10 | PC-HR |
| Fa0/2 | 20 | PC-FIN |
| Fa0/3 | 30 | PC-IT |
| Fa0/4 | 40 | PC-DEV |
| Fa0/24 | Trunk | to CORE Fa0/1 |

**ELVORA-SW2**
| Port | VLAN | Device |
|------|------|--------|
| Fa0/1 | 50 | PC-CYBER |
| Fa0/2 | 60 | PC-DATA |
| Fa0/3 | 70 | PC-GUEST |
| Fa0/4 | 99 | PC-MGMT |
| Fa0/5 | 60 | ELVORA-SERVER |
| Fa0/24 | Trunk | to CORE Fa0/2 |

## 6. OSPF
| Router | Router ID | Area | Advertised networks |
|--------|-----------|------|---------------------|
| ELVORA-CORE | 1.1.1.1 | 0 | All HQ VLANs, 10.10.100.0/30 |
| ELVORA-R1 | 2.2.2.2 | 0 | 10.10.100.0/30, 10.10.200.0/30 (+ default route) |
| ELVORA-BRANCH-R2 | 3.3.3.3 | 0 | 10.10.200.0/30, 10.20.80.0/24 |

## 7. DNS records
| Name | Type | Address |
|------|------|---------|
| www.elvora.com | A | 10.10.60.10 |
| server.elvora.com | A | 10.10.60.10 |
