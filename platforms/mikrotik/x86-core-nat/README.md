# Core Routing & NAT Infrastructure

## MikroTik RouterOS x86 Core NAT Configuration

## Overview

This technical reference documents a MikroTik RouterOS core NAT and traffic-engineering configuration running on an x86 server-class platform. The source is a RouterOS 6.48.6 export dated 29 April 2023. It is a software-router role intended for an x86 server-class platform, rather than a MikroTik-branded router appliance.

The configuration is suitable for documenting the architecture and reviewing design decisions. It is **not** a reusable production configuration: all provider, customer, public-address, ASN, interface-identity and service-specific details have been removed or generalized.

## Platform context

The configuration is a RouterOS software-router deployment on an x86 server-class host. The exact server hardware is not identified in the configuration export; hardware-platform discussion is kept separately in the System & Server portfolio.

| Layer | Source-supported description |
|---|---|
| Router software | MikroTik RouterOS 6.48.6 |
| Router role | Core NAT, upstream connectivity and service-based traffic policy |
| Platform | RouterOS software router on x86 server-class host; exact model not established |
| Layer 2 | VLAN subinterfaces over physical Ethernet interfaces |
| Layer 3 | IPv4 addressing, loopback interface, static and blackhole routes |
| Dynamic routing | BGP; OSPF and BFD are disabled in this export |
| Address translation | Source NAT, destination NAT, netmap and masquerade |
| Traffic classification | Static address-lists for application/service destinations |
| Policy routing | Mangle route rules are present but disabled |
| Management/monitoring | RouterOS services, SSH settings and SNMPv2 |

## Architecture at a glance

```text
             Upstream / Core Networks
                       |
              VLAN-based handoffs
                       |
            Physical Ethernet interfaces
                       |
        +-------------------------------+
        | x86 software-router host    |
        | RouterOS 6.48.6               |
        |                               |
        |  BGP + static routing         |
        |  Loopback addressing          |
        |  NAT / netmap policies        |
        |  Service address-lists        |
        |  Optional PBR (disabled)      |
        +-------------------------------+
                       |
              Downstream / Core LAN
```

The diagram is conceptual. It does not represent a verified physical cabling diagram or measured traffic path.

## Main technical areas

### 1. Interface and VLAN design

The export renames the default Ethernet interface identities and creates VLAN interfaces over a physical Ethernet parent. A loopback bridge carries stable router addresses. The configuration includes separate logical handoffs for core connectivity, BDIX and an Internet transit service.

One transit VLAN is administratively disabled while its IP addressing remains configured. The primary BGP peer associated with that transit is not marked disabled in the export. This is an important configuration-state mismatch to validate against live interface and BGP status.

### 2. Routing design

- One local BGP autonomous system is configured.
- A peer using the same AS is configured for the BDIX-facing session, consistent with an iBGP relationship.
- Separate upstream peers use an external AS.
- Static routes provide reachability to internal/core destinations.
- Blackhole routes are configured for selected public prefixes, commonly used to keep an aggregate or originated prefix present in the routing table while preventing loops for unused destinations.
- OSPF and BFD are disabled.

The export contains eight BGP network statements. The upstream outbound filter explicitly accepts only two exact prefixes and discards the remainder. Therefore, the presence of a network statement does not mean that every peer receives that prefix. Actual advertisements must be checked per peer.

### 3. NAT and service-based traffic policy

The source contains 26 NAT rules: 15 enabled and 11 disabled at export time. The rule set uses:

- `src-nat` for deterministic source-address translation;
- `dst-nat` for inbound service forwarding;
- `netmap` for address-to-address or prefix mapping;
- `masquerade` for interface-dependent source translation.

Address-lists classify traffic for services and platforms such as Google, Facebook, YouTube, TikTok, Zoom, Akamai, Tencent Games, BIGO and Likee. These lists are static configuration data from the export, not a current authoritative feed of provider-owned prefixes.

NAT is first-match and connection-tracking dependent. Rule order, overlapping source/destination lists, egress interface selection and connection state all affect the effective result. The documentation intentionally does not reproduce the original public IP pools or address-list entries.

### 4. Policy routing

Nine mangle rules use RouterOS route actions to steer selected destinations or source networks toward a designated next hop. All nine are disabled in the supplied export.

This means the design contains a prepared or historical PBR policy, but the export does not show it operating. Do not describe these rules as active traffic engineering without live-state evidence.

### 5. Management and monitoring

The export enables SNMP and configures an SNMPv2 community restricted to a management subnet. SNMPv2c does not encrypt community strings or management data, so a modern design should prefer SNMPv3 with authentication and privacy where supported.

SSH service access is disabled in the shown service configuration, while SSH port-forwarding behavior is configured separately. Two destination-NAT rules forward management-related ports to an internal host. Their source-address restrictions are not visible in the supplied rules and require review.

A stored RouterOS script contains commands to add input firewall rules. A script definition is not proof that it was executed. No `/ip firewall filter` rules are present in the supplied export, so the effective live input/forward firewall policy cannot be established from this file.

## Review findings and validation priorities

| Priority | Finding | Why it matters | Evidence needed |
|---|---|---|---|
| Critical | Disabled transit VLAN with a primary BGP peer not disabled | Interface state and routing-session intent may disagree | Live VLAN state, BGP session status, logs and peer reachability |
| Critical | No firewall filter section in export | Router input and transit protection cannot be established | Full live firewall filter/raw export and packet-flow review |
| High | Management port forwarding without visible source restriction | Could expose internal management services through a public destination | NAT counters, upstream ACLs, source restrictions and target-host firewall |
| High | Outbound BGP filter accepts only two prefixes | Other configured BGP networks are not permitted by that peer's shown outbound filter | Per-peer advertised-routes output and upstream route collector |
| High | BDIX input policy contains a narrow deny rule | The complete accepted-route policy and maximum-prefix protection are not demonstrated | Full peer policy, received-routes, prefix limits and routing table |
| High | Nine PBR rules are disabled | The configured policy does not prove active steering | Live mangle rule state, counters and route lookup tests |
| High | SNMPv2c used for monitoring | Community-based monitoring lacks encryption | Monitoring topology, ACLs and SNMP version/configuration |
| Medium | 26 NAT rules with 11 disabled | Historical and active policies coexist; order matters | Live NAT counters, connection tracking and intended policy matrix |
| Medium | Static service address-lists | Provider ranges can change and overlap | Ownership, freshness, source and update process for each list |
| Medium | OSPF and BFD disabled | No evidence of those protocols providing convergence/failure detection | Intended routing design and failover test results |

These are static-document findings, not proof that the router was misconfigured or that a security incident occurred.

## Performance and platform considerations

The configuration file alone cannot establish throughput, packet-per-second capacity, concurrent connection capacity or latency. A proper router capacity assessment also needs:

- CPU model, core count, clock behavior and AES/crypto features if relevant;
- NIC model, driver, firmware, queue count, RSS and interrupt distribution;
- PCIe generation/width and whether high-speed NICs share a constrained bus;
- memory capacity and pressure under connection tracking and routing workloads;
- RouterOS x86 licensing/platform details and the exact installation model;
- concurrent connection count, packet-size distribution, NAT rule hit ratios and real traffic mix;
- measured throughput, packet loss, CPU utilization and failover behavior.

Do not infer 10G/40G/100G capability from the fact that RouterOS is installed on a server. Benchmark the exact hardware and software combination.

## Safe validation checklist

Before treating a similar design as production-ready, collect and review:

1. `/system resource print`, `/system package print`, `/system license print` and hardware inventory.
2. `/interface ethernet print detail`, `/interface vlan print detail` and interface error counters.
3. `/routing bgp peer print detail`, peer state, received routes and advertised routes.
4. `/ip route print detail` and route lookups for representative destinations.
5. `/ip firewall nat print stats`, `/ip firewall mangle print stats`, and connection-tracking counters.
6. Full `/ip firewall filter` and `/ip firewall raw` configuration, including rule order.
7. SNMP, SSH, service exposure, management ACLs and logging configuration.
8. Controlled failover tests with measured packet loss and convergence time.
9. Throughput and PPS tests with representative packet sizes and realistic connection counts.
10. A documented rollback and out-of-band access path before any routing or firewall change.

Never run commands copied from an export on a live router without adapting them to the target device and reviewing the impact.

## Scope and limitations

- The source is a RouterOS 6.48.6 export, not a live diagnostic session.
- The export timestamp is 29 April 2023; it does not establish the current deployed state.
- No hardware inventory, live counters, BGP table, route advertisements, traffic captures or failover results were supplied.
- The original customer/provider names, IP addresses, ASNs, MAC address, host identity and service-specific address-list entries are intentionally not published.
- No exact production configuration is included.

## Further reading

- [MikroTik RouterOS BGP documentation](https://help.mikrotik.com/docs/spaces/ROS/pages/331612228/routing%20bgp)
- [MikroTik RouterOS firewall filter documentation](https://help.mikrotik.com/docs/spaces/ROS/pages/48660574/Filter)
- [MikroTik RouterOS v6 to v7 migration examples](https://help.mikrotik.com/docs/spaces/ROS/pages/30474256/Moving%20from%20ROSv6%20to%20v7%20with%20examples)

---

**Documentation note:** This case study is based on a configuration file supplied for review. It is a sanitized technical analysis, not a claim that the configuration was independently deployed, tested or validated on the live server. AI assistance was used to organize and edit the documentation; the source configuration and the experience it represents are the basis of the case study.
