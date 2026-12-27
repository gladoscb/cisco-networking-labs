# PBS Library Network Expansion

Design and configuration of a two-site network for a library expansion project. The scenario covers network segmentation, IP addressing, wireless access, VoIP, core network services, a DMZ and a site-to-site IPsec VPN.

## Objective

Plan, implement, test and document the network expansion of a library moving to a new building, so that it can support more devices, better security and new services such as VoIP.

## Repository structure

- `docs/`: addressing scheme and requirements
- `topology/`: physical and logical topology diagrams
- `configs/`: device configurations, with passwords removed
- `testing/`: connectivity test results
- `security/`: ACL and VPN policy summaries

## Results

All ten connectivity tests between user devices, servers and network devices returned successful connections. Details are in [testing/connectivity-test.md](./testing/connectivity-test.md).

## Skills demonstrated

VLAN design, subnetting and VLSM, inter-VLAN routing, DHCP, DNS, VoIP, wireless security, IPsec VPN, ACL filtering, service configuration and network documentation.
