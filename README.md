# Network Engineering Documentation

**Multi-vendor Routing | Switching | WAN | VPN | ISP & Enterprise Networks**

This repository is a technical documentation workspace for enterprise and ISP networking. It contains selected platform references, routing and switching notes, troubleshooting methods, sanitized operational examples and independent labs.

Coverage includes Cisco, Juniper, MikroTik, Huawei, Nexus, Arista and BDCOM platforms, with topics such as BGP, OSPF, VLAN, VRF, PBR, GRE, IPsec VPN, QoS, WAN connectivity, remote troubleshooting and multi-site network design.

Company configurations, customer details and internal network diagrams are not published. Content is identified as a sanitized reference, lab/demo, design note or high-level operational example. Not every example represents a production configuration.

![Illustrative enterprise network overview](./docs/network-overview.svg)

## Repository guide

| Section | What it covers |
|---|---|
| [Platforms](./platforms/) | Vendor and device-family notes |
| [Routing](./routing/) | BGP, OSPF, PBR, routing policy and static routing |
| [OSPF Fundamentals to Advanced Enterprise Routing](./routing/ospf/ospf-fundamentals-enterprise-reference.md) | OSPF architecture, Areas, Stub/NSSA, Virtual Links, OSPFv2/v3, multi-vendor configuration and troubleshooting |
| [Dual-ISP BGP lab](./routing/bgp/dual-isp-traffic-engineering-lab.md) | eBGP, Local Preference, AS-PATH prepending, filtering and failover |
| [Switching](./switching/) | VLANs, trunks, RSTP, ACLs and Nexus references |
| [VPN](./vpn/) | Site-to-site, remote access and IPsec |
| [Tunnels](./tunnels/) | GRE, IPsec, L2TP and GRE over IPsec |
| [IKEv2 Site-to-Site IPsec Lab](./tunnels/ipsec-site-to-site-ikev2-lab.md) | IKEv2, ESP, traffic selectors, NAT-T and troubleshooting |
| [Connectivity and DC/DR operations](./connectivity-operations/) | Transport, provider coordination and DC/DR connectivity |
| [Case studies](./case-studies/) | Sanitized operational examples and lessons |
| [Troubleshooting scenarios](./case-studies/troubleshooting-scenarios.md) | Fault isolation, incident updates and change safety |
| [Network architecture](./network-architecture/) | Logical topology and segmentation examples |
| [GPON/OLT operations](./gpon-olt/) | Access-network troubleshooting |
| [Troubleshooting](./troubleshooting/) | Fault-isolation notes |

## Platform references

### Juniper
- [MX80](./platforms/juniper/mx80/) - logical systems, logical tunnels, multi-context BGP, route policy, PBR and operational review findings.
- [MX204](./platforms/juniper/mx204/) - logical systems, firewall filters, routing policy and service forwarding.
- [MX240](./platforms/juniper/mx240/) - logical systems, logical tunnels, BGP policy and chassis patterns.
- [MX480](./platforms/juniper/mx480/) - sanitized Junos configuration reference with logical systems, BGP, routing policy and chassis settings.

### Cisco
- [ASR 920](./platforms/cisco/asr920/) - EVC service instances, bridge domains, BDI, VRF-aware BGP, route policy and QoS.
- [NCS 540 (IOS XR 7.10.2)](./platforms/cisco/ncs540/configuration/cisco-ncs540-isp-core-edge-reference/) - complete sanitized ISP core/edge configuration, part-by-part configuration, BGP received/accepted/advertised route checks, VRF, prefix-set, route-policy, commit/rollback, QoS and operational command references.
- [7606-S](./platforms/cisco/7606s/) - VRFs, VLAN handoffs, EtherChannel, BGP, PBR and QoS.
- [Cisco 7600 Series review](./platforms/cisco/7600-series-review/) - sanitized multi-VRF edge-routing review covering BGP, PBR, cache steering, QoS risks and change safety.
- [Nexus core](./platforms/cisco/nexus-core-switch/) - MST, VLAN, LACP, trunk and SPAN references.
- [Nexus 3000](./platforms/cisco/nexus-3k-cybernet-core/) - switching references and STP/RSTP design notes.

### MikroTik
- [RouterOS x86 Core NAT](./platforms/mikrotik/x86-core-nat/) - BGP, VLAN handoffs, static/blackhole routing, NAT/netmap, service address-lists, PBR and security validation.
- [RouterOS 6/7](./platforms/mikrotik/) - CCR routing, BGP, OSPF, PBR, NAT, QoS and CRS switching.
- [CRS309](./platforms/mikrotik/crs309/) - VLAN-aware bridge, tagged trunks and bridge VLAN membership.

### Huawei, Arista and BDCOM
- [Huawei MA5800-X7](./platforms/huawei/) - GPON profiles, DBA, GEM mapping, service VLANs and ONT operations.
- [Arista DCS-7050S-52](./platforms/arista/dcs-7050s-52/) - EOS switching, VLANs, trunks, MSTP and LACP.
- [BDCOM access and POP switches](./platforms/bdcom/) - VLAN handoffs, trunk allow-lists, RSTP and uplinks.

## Operational engineering topics

The documentation includes examples and references for remote troubleshooting, multi-site connectivity, provider handoffs, OSPF over GRE, VPN and tunnel health, DC/DR connectivity, traffic engineering and change coordination.

Typical fault isolation starts with service impact and recent changes, then checks physical links, interface counters, VLAN and Layer 2 state, routing, tunnels, policy, MTU, remote endpoints and provider paths. For planned changes, document the scope, baseline, backup, maintenance window, rollback option and post-change validation.

## How to interpret the content

- **Sanitized reference:** A reduced or anonymized technical reference, not a raw device backup.
- **Lab/demo:** An independently prepared example for learning or demonstration.
- **Design note:** An explanation of topology, traffic flow, dependencies or design choices.
- **Operational example:** A high-level description of a technical scenario with sensitive details removed.
- **Verification note:** Commands and checks to confirm a result. A test is claimed only when the page states what was tested and on which platform/release.

Check the device model, software release and feature support before using an example. Commands that work on one platform or release may not work on another.

## Documentation and security

See the [documentation guide](./DOCUMENTATION-GUIDE.md) for writing and validation conventions, and [portfolio structure](./PORTFOLIO-STRUCTURE.md) for repository organization.

Do not publish raw backups, passwords, keys, customer/provider information, real management addresses, private topology or employer documents. Review screenshots, configuration snippets and changes before publication.

## Related technical repositories

- [System & Server Administration](https://github.com/thnayem/system-server-virtualization-portfolio)
- [Enterprise IT Operations](https://github.com/thnayem/enterprise-it-operations-portfolio)
- [Web Projects & Deployment](https://github.com/thnayem/app-web-design-development-deployment-portfolio)

[Professional Portfolio Website](https://thnayem.github.io/) · [LinkedIn](https://www.linkedin.com/in/thnayem/)

---
Maintained by [Md. Tanvir Hossain](https://github.com/thnayem).


## Licensing

This repository uses separate licenses by content type:

- **MIT License** ([LICENSE](./LICENSE)): applies to original configuration examples, CLI command examples, scripts, and software code authored by Md. Tanvir Hossain.
- **CC BY 4.0** ([LICENSE-CC-BY-4.0](./LICENSE-CC-BY-4.0)): applies to original technical documentation, tutorials, written explanations, and diagrams authored by Md. Tanvir Hossain. Reuse requires appropriate attribution and an indication of changes.

Copyright © 2026 Md. Tanvir Hossain. These licenses do not cover third-party content, trademarks, vendor materials, or assets whose rights belong to others. Such material remains subject to its respective rights and terms. The licenses apply only to original material that I am authorized to license.
