# Testing Report

**Project:** ELVORA Enterprise Network  
**Tool:** Cisco Packet Tracer  
**Result:** 9 / 9 tests passed

| # | Test | Command / Action | Expected | Result | Evidence |
|---|------|------------------|----------|--------|----------|
| 1 | Inter-VLAN routing across switches (HR → Cybersecurity) | `ping 10.10.50.x` from PC-HR | Success | ✅ Pass | `01-HR-to-CYBER-ping.png` |
| 2 | HR to Data Center server | `ping 10.10.60.10` from PC-HR | Success | ✅ Pass | `02-HR-to-Server-ping.png` |
| 3 | DNS + Web server | Open `www.elvora.com` in browser on PC-HR | Page loads | ✅ Pass | `03-HR-web-browser.png` |
| 4 | Branch to HQ over OSPF | `ping 10.10.60.10` from PC-BRANCH | Success | ✅ Pass | `04-BRANCH-to-Server-ping.png` |
| 5 | NAT / PAT to Internet | `ping 8.8.8.8` from PC-HR, then `show ip nat translations` on R1 | Success + translation entry | ✅ Pass | `05-HR-to-8.8.8.8-ping.png`, `05-NAT-translations.png` |
| 6 | Guest blocked from internal network (ACL) | `ping 10.10.10.1` from PC-GUEST | Blocked (unreachable) | ✅ Pass | `06-GUEST-blocked-ACL.png` |
| 7 | Guest allowed to Internet and DNS | `ping 8.8.8.8`, `nslookup www.elvora.com` from PC-GUEST | Success | ✅ Pass | `07-GUEST-to-8.8.8.8.png` |
| 8 | SSH management | `ssh -l admin 10.10.99.1` from PC-MGMT | Login to ELVORA-CORE | ✅ Pass | `08-SSH-to-CORE.png` |
| 9 | Port Security violation | Connect unknown PC to SW1 Fa0/1 | Port goes err-disabled | ✅ Pass | `09-PortSecurity-violation.png` |

## Verification commands used
```
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip ospf neighbor
show ip dhcp binding
show access-lists
show port-security interface fastEthernet 0/1
show ip nat translations
show ip nat statistics
```

## Issues found and fixed during the build
| Issue | Cause | Fix |
|-------|-------|-----|
| PC could not ping its gateway | SVIs were not created on CORE | Created SVIs and enabled `ip routing` |
| Subnet mask reverted to 255.0.0.0 | Packet Tracer auto-fills the classful mask | Enter the IP first, then correct the mask |
| NAT showed 0 translations | Internet-Server IP/mask misconfigured | Corrected server IP settings |
