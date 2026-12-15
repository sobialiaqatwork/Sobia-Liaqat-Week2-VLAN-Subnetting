# Sobia-Liaqat-Week2-VLAN-Subnetting
Week 2: FLSM/VLSM subnetting and VLAN configuration using Cisco Packet Tracer and GNS3
# Week 2: IP Addressing (FLSM & VLSM) and VLAN Configuration

**Name:** Sobia Liaqat
**Program:** Network Administration Internship, IT-SIMPLERA Institute
**Assigned by:** Jawad Qayum (Senior Network Administrator)

## About the project
This week I practised subnetting with FLSM and VLSM and built a VLAN lab with two switches. I created VLANs for IT, HR and Finance, assigned access ports, configured an 802.1Q trunk between the switches, and verified everything with IOS commands and ping tests. The same topology was also built in GNS3.

## What is covered
- 10 FLSM subnetting problems with calculations
- 5 VLSM design scenarios with proper IP allocation
- VLAN creation, access ports and trunk port configuration
- Verification using `show vlan`, `show interfaces trunk` and ping tests
- Topology diagram with VLAN IDs and IP addresses

## VLAN plan
| VLAN | Name | Port |
|------|------|------|
| 2 | IT | Fa0/1 |
| 3 | HR | Fa0/2 |
| 4 | Finance | Fa0/3 |
| Trunk | All VLANs | Fa0/4 |

## Tools
Cisco Packet Tracer 9.0.1, GNS3, PuTTY

## Files in this repository
- `Sobia_Liaqat_Week2_Report.pdf`: full weekly report
- Cisco Packet Tracer project (.pkt)
- GNS3 project
- Screenshots folder: verification screenshots
