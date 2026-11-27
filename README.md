# Horizon Telecom — ISP Network Design & Administration

> Requirement analysis, capacity forecasting, hierarchical network design, and Cisco Packet Tracer implementation of a dual-stack regional Internet Service Provider (ISP).

## Project overview

Horizon Telecom is a proposed Tier 3 regional Internet Service Provider serving the fictional city of **Metropolis** (population: 850,000). The project develops a five-year network plan for residential broadband, enterprise connectivity, and wholesale mobile backhaul.

The work covers business and technical requirements, traffic and capacity forecasting, IPv4/IPv6 addressing, routing architecture, Packet Tracer implementation, ISP services, and verification planning.

**Important scope note:** Cisco Packet Tracer is used to validate the logical topology, routing, addressing, and selected services. It does not demonstrate the multi-terabit production throughput forecast. Some final residential DHCP, IPv6, RADIUS, NAT/PAT, and end-to-end checks are explicitly identified in the report as requiring recapture or re-testing against the updated final Packet Tracer file. See [Verification status](#verification-status).

## Project objectives

- Analyse the business requirements, constraints, and design trade-offs.
- Forecast residential, enterprise, and wholesale traffic requirements over five years.
- Design a hierarchical ISP architecture and growth-oriented addressing plan.
- Implement IPv4/IPv6 dual-stack routing using EIGRP.
- Summarize internal routes at the core and establish eBGP connectivity to a Regional ISP.
- Configure and document ISP services, including DNS, DHCP, NTP, HTTP, SNMP, SSH, and RADIUS-based wireless authentication.
- Verify the network using Packet Tracer evidence and router commands.

## Business scenario and five-year targets

| Service segment | Target / assumption | Network implication |
|---|---|---|
| Residential | 10,000 subscribers in Year 1, growing to 100,000 in Year 5 | Shared access, DHCP, oversubscription, customer-premises equipment |
| Enterprise | 150 corporate clients in Zones A and C | Dedicated symmetric 1:1 services and redundant access |
| Wholesale / mobile | Three mobile operators with 5G cell-site backhaul | Dedicated, low-latency transport |

The design divides Metropolis into three service zones:

- **Zone A — Downtown Core:** high-density commercial and financial district; enterprise-grade connectivity and redundant uplinks.
- **Zone B — Suburbs:** residential broadband, schools, retail, and wireless/FTTH access.
- **Zone C — Industrial Park:** factories, logistics, long-haul connectivity, and the ISP services data centre.

## Capacity forecast

The report uses a 30:1 residential contention ratio for its planning forecast, while enterprise and wholesale services are sized at 1:1.

| Segment | Year 1 | Year 5 |
|---|---:|---:|
| Residential (30:1) | 166.7 Gbps | 1,666.7 Gbps |
| Enterprise (1:1) | 260 Gbps | 425 Gbps |
| Wholesale / mobile operators (1:1) | 30 Gbps | 120 Gbps |
| **Aggregate demand** | **456.7 Gbps** | **2,211.7 Gbps** |
| **With 30% headroom** | **≈594 Gbps** | **≈2,875 Gbps** |

Residential packages are modelled at 500 Mbps downstream and 100 Mbps upstream. Enterprise packages range from 1 Gbps to 10 Gbps symmetric. Wholesale backhaul is modelled at 10 Gbps per operator at launch, increasing to 40 Gbps per operator by Year 5.

These are planning estimates from the report, not throughput measurements from Packet Tracer.

## Network architecture

The design follows a three-layer hierarchical model.

| Layer / domain | Devices or components | Responsibility |
|---|---|---|
| Core | CORE router (Cisco 1841) | Upstream eBGP, aggregation of distribution routers, route summarization |
| Distribution | L1, L2, R1, R2 (Cisco 1841) | Enterprise, data-centre, and residential connectivity |
| Enterprise access | EA-1 and EA-2 multilayer switches, access switches, endpoints | Dual-homed enterprise access |
| Residential access | Access switch, subscriber wireless routers, customer devices | Subscriber WAN access and separate household LANs |
| Data centre | DNS, NTP, HTTP, and SNMP services | Central ISP services |
| External provider | REGIONAL_IS router | Regional ISP / upstream autonomous system |

The Year 1 Packet Tracer topology provides the reference network. The Year 5 logical expansion retains the core and distribution design and adds access domains representing residential, enterprise, retail, school, market, campus, mobile backhaul, and smart-home/IoT environments.

### Topology diagrams

Add the exported topology images to `Network-Topology/` and update the paths below to match the uploaded filenames:

```markdown
![Year 1 network topology](Network-Topology/year-1-topology.png)

![Year 5 expanded access topology](Network-Topology/year-5-topology.png)
```

## Routing and addressing design

### Routing

- **EIGRP AS 100:** internal routing for IPv4 and IPv6 across the Horizon routers.
- **eBGP:** upstream peering between Horizon's core and the Regional ISP.
- **Horizon AS:** 65000.
- **Regional ISP AS:** 65001.
- **Route summarization at the core:**
  - IPv4: `10.0.0.0/13`
  - IPv6: `2001:DB8::/40`
- **Upstream peering segment:** `192.0.2.0/30`.
- The Regional ISP advertises the test loopback `198.51.100.1/32`.

### Addressing plan

| Function | IPv4 allocation | IPv6 allocation |
|---|---|---|
| Residential subscriber WAN | `10.0.0.0/15` reserved; DHCP scope starts at `/18` | `2001:DB8:1::/64` |
| Enterprise A | `10.3.0.0/24` (subnetted for two LANs) | `2001:DB8:3:1::/64`, `2001:DB8:3:2::/64` |
| Data centre | `10.4.0.0/24` | `2001:DB8:4::/64` |
| WAN point-to-point links | `10.5.0.0/16` (allocated as `/30` links) | `2001:DB8:5::/…` |
| Router loopbacks | `10.6.0.0/24` (allocated as `/32`) | `2001:DB8:6::/…` |
| Core–Regional ISP peering | `192.0.2.0/30` | Not specified in the report |

The residential DHCP growth plan expands the active scope as demand increases:

| Stage | Subscriber target | Active DHCP subnet |
|---|---:|---|
| Year 1 | 10,000 | `10.0.0.0/18` |
| Expansion 1 | 20,000+ | `10.0.0.0/17` |
| Expansion 2 | 40,000+ | `10.0.0.0/16` |
| Year 5 | 100,000 | `10.0.0.0/15` |

Customer household LANs are separate private networks behind customer wireless routers. The report gives `172.16.1.0/24` for Customer-A and `172.16.2.0/24` for Customer-B. Customer-edge NAT/PAT separates household LAN addressing from the ISP-facing subscriber WAN.

**Production consideration:** `10.0.0.0/15` is private IPv4 space. The report identifies upstream CGNAT/public IPv4 translation as a production requirement for Internet access unless that function is separately demonstrated.

The IPv6 prefix shown in the report (`2001:DB8::/40`) is documentation space for the lab/design; replace it with an appropriately assigned production prefix before any real deployment.

## ISP services

The report documents the following service placement and roles:

| Service | Address / location in the lab | Purpose |
|---|---|---|
| DNS | `10.4.0.3` | Name resolution; `cisco.com` resolves to `10.4.0.5` |
| DHCP | `10.0.0.2` | Residential subscriber-router WAN leases |
| NTP | `10.4.0.4` | Network-device time synchronization |
| HTTP | `10.4.0.5` | Test website reachable as `cisco.com` |
| SNMP | Manager in the data centre | Router and switch monitoring / MIB queries |
| SSH | Network devices | Secure remote administration |
| RADIUS | `10.0.0.3` | WPA2-Enterprise wireless authentication for Customer-A |

The residential access gateway is documented as `10.0.0.1`. The Year 1 residential DHCP scope is `10.0.0.0/18`, with the DNS server at `10.4.0.3`.

## Quality of Service design requirements

The report defines traffic classes for the production design, including:

- Financial transactions: critical handling (AF31 / CS3).
- Enterprise VoIP: expedited forwarding (EF / DSCP 46).
- Real-time gaming: AF41.
- Streaming video: AF21 / best effort.
- General web and bulk traffic: best effort.

**Scope clarification:** QoS marking and queuing are documented as production design requirements; the report states that they are not part of the Packet Tracer implementation.

## Verification status

The report's verification table distinguishes completed checks from items that still need evidence after the revised residential configuration is applied.

| Test | Status in the report |
|---|---|
| EIGRP IPv4/IPv6 neighbour checks | Completed |
| EIGRP route summary learned by distribution routers | Completed |
| eBGP session and test-prefix learning | Completed |
| DNS / HTTP access using `http://cisco.com` | Completed |
| SNMP MIB query (`sysName` on `10.6.0.3`, value `L2`) | Evidence recorded |
| Residential DHCP lease and Customer-B LAN addressing | Recapture after updated CPE/DHCP configuration |
| Customer-B IPv6 automatic configuration | Re-test after updated topology |
| Customer-A RADIUS wireless authentication | Recapture after updated CPE/RADIUS configuration |
| End-to-end ping to `198.51.100.1` from a customer PC | Re-test NAT and end-to-end reachability after updated topology |

Do not interpret planned or pending tests as passed. Update this table when the final `.pkt` file has been tested and fresh evidence has been captured.

## Repository contents

Suggested GitHub repository layout:

```text
Horizon-Telecom-Network-Project/
├── README.md
├── Documentation/
│   ├── Horizon_Telecom_Network_Report.pdf
│   └── Horizon_Telecom_Network_Report.docx
├── Presentation/
│   └── Horizon_Telecom_Network_Presentation.pptx
├── Network-Topology/
│   ├── year-1-topology.png
│   ├── year-5-topology.png
│   └── Packet-Tracer/
│       └── horizon-telecom-final.pkt
├── Configurations/
│   ├── Routers/
│   ├── Switches/
│   └── IP-Addressing/
└── Screenshots/
```

This is a suggested structure. Include only files that are actually available, and change filenames in this README to match the files you upload.

## Project deliverables

- Technical project report.
- Project presentation.
- Cisco Packet Tracer topology/project file.
- Router and switch running configurations.
- Network topology diagrams.
- Verification screenshots and test evidence.

## Limitations and production considerations

- Packet Tracer validates a logical model; it does not prove the forecasted 456.7 Gbps to 2.2 Tbps aggregate capacity.
- The lab models WAN links with serial interfaces; production capacity upgrades are described separately in the capacity plan.
- The Year 5 access diagram is a logical representation of additional service domains, not a measured production deployment.
- The report calls for final evidence to be refreshed for residential DHCP, IPv6, RADIUS, NAT/PAT, and end-to-end reachability.
- Production implementation requires validation of interface/VLAN mappings, non-overlapping routed prefixes, NAT boundaries, DHCP capacity, routing advertisements, ACLs, QoS, and upstream CGNAT.

## Documentation

Place the full report and presentation in the `Documentation/` and `Presentation/` directories. Add links here after uploading the files, for example:

- [Project report (PDF)](Documentation/Horizon_Telecom_Network_Report.pdf)
- [Project presentation (PPTX)](Presentation/Horizon_Telecom_Network_Presentation.pptx)

## Author and acknowledgements

**Project:** Horizon Telecom — ISP Network Design  
**Course:** CIT 3520 — Network Design & Administration  
**Author / Team:** _Add the names of the project contributors_  
**GitHub:** _Add your GitHub profile URL_

---

*This repository is an educational and professional portfolio project. It documents a proposed ISP design and a Packet Tracer lab implementation; it is not a claim of a live production ISP deployment.*
