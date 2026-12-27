# PBS Library Network Expansion

Design and configuration of a two-site network for a library expansion project. The scenario covers network segmentation, IP addressing, wireless access, VoIP, core network services, a DMZ and a site-to-site IPsec VPN.

## Objective

Plan, implement, test and document the network expansion of a library moving to a new building, so that it can support more devices, better security and new services such as VoIP.

## Topology

- **Building 1 (existing site):** router, two Layer 3 switches, a Layer 2 switch, wireless controller and access point, and VoIP phones.
- **Building 2 (new site):** same structure as Building 1, with its own VLANs.
- **DMZ:** hosts the public-facing services: DNS, web server, e-mail server and FTP server.
- **Edge routers:** each building connects to the ISP through an edge router.

See the [addressing scheme](./docs/addressing-scheme.md) and the [connectivity test results](./testing/connectivity-test.md).

### Final logical topology (Assessment 3)

![Final logical topology](./topology/sa3-logical.png)

### Initial logical topology (Assessment 2)

![Initial logical topology](./topology/sa2-logical.png)

## Key configuration

- **VLAN segmentation:** six VLANs per building, separating customers, reception, BYOD devices, management and VoIP. A separate VLAN is used for the DMZ.
- **Addressing:** VLSM subnetting from the ISP block 200.3.16.0/20, with DHCP for the VLANs that require it.
- **Voice:** VoIP VLANs in each building, with four IP phones per site and external calls enabled between buildings.
- **Wireless:** WPA2-PSK on the BYOD SSIDs, with one wireless controller per building.
- **Core services:** DNS, FTP (with separate admin, reception and customer accounts), e-mail (SMTP and POP3 only, IMAP not configured) and a web server that accepts HTTPS only.
- **Security:** ACL blocking social media on the BYOD VLANs, router login protection (block after 3 failed attempts for 2 minutes) and unused interfaces turned off.
- **VPN:** site-to-site IPsec tunnels between Building 1, Building 2 and the DMZ, using crypto maps and matching access lists.

## Repository structure

- `docs/`: addressing scheme and requirements
- `topology/`: logical topology diagrams
- `testing/`: connectivity test results
- 
## Results

All ten connectivity tests between user devices, servers and network devices returned successful connections. Details are in [testing/connectivity-test.md](./testing/connectivity-test.md).

## Skills demonstrated

VLAN design, subnetting and VLSM, inter-VLAN routing, DHCP, DNS, VoIP, wireless security, IPsec VPN, ACL filtering, service configuration and network documentation.
