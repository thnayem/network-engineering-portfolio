# Core Routing & NAT Infrastructure

# Technical Review — MikroTik RouterOS x86 Core NAT

## Source profile

- RouterOS release: 6.48.6
- Export timestamp: 29 April 2023
- Configuration type: RouterOS export (.rsc)
- Intended role: Core NAT, upstream routing and service-based traffic policy
- Evidence limitation: static export only; no live device access or counters

The file contains a broad configuration, not just a NAT ruleset. It includes Ethernet identity changes, VLAN handoffs, loopback addressing, BGP, static and blackhole routes, service address-lists, NAT, mangle route rules, SNMP and management settings.

## Configuration inventory

| Area | Count / state from export |
|---|---|
| Service address-list entries | 658 |
| Distinct address-list names | 23 meaningful lists (plus parser artifacts from wrapped lines) |
| NAT rules | 26 total: 15 enabled, 11 disabled |
| Mangle route rules | 9 total: all disabled |
| Static routes | 11 |
| BGP network statements | 8 |
| BGP peers | 3 total: 2 shown enabled, 1 disabled |
| OSPF | Disabled |
| BFD | Disabled |
| SNMP | Enabled, SNMPv2 trap version |
| Bandwidth server | Disabled |

Counts are derived from the supplied export. They describe configuration entries, not active traffic or session counts.

## Detailed review

### A. Physical and logical interface mapping

The export changes the default Ethernet interface names and creates VLAN interfaces on a physical Ethernet parent. This can be a valid way to align software interface names with cabling/documentation, but it creates a dependency on the actual NIC enumeration and MAC assignment.

Review points:
- Preserve a hardware-to-interface map: PCI slot, NIC port, MAC, RouterOS interface name, cable destination and VLAN role.
- Confirm the interface renaming remains stable after BIOS, NIC, driver or hardware changes.
- A VLAN interface shown disabled must be reconciled with any IP addresses, static routes and BGP peers that depend on it.
- The export contains two addresses on a loopback bridge, supporting stable router identity/endpoint use. Verify their routing and advertisement intent.

### B. BGP and route origination

The configuration sets one local AS. The BDIX peer uses the same remote AS, consistent with iBGP. Two additional peers use an external AS; one is disabled.

The route-origin section contains eight network statements. Static blackhole routes exist for several of the advertised blocks. This pattern can keep a prefix present locally while discarding traffic for unused destinations, but the precise aggregate/specific design must be checked.

Important policy observations:
- The upstream peer's inbound chain is named as an all-deny policy.
- Its outbound chain accepts two exact prefixes and then discards all remaining routes.
- Therefore, the outbound policy is restrictive by design; the other network statements are not automatically advertised to that peer.
- The BDIX input filter shown rejects a range covering the operator's own address space. The export does not provide enough evidence to establish the full intended inbound route policy, prefix ceiling or maximum-prefix protection.
- A peer can be configured but not operational. Session state, negotiated capabilities, received prefixes and advertised prefixes must be inspected live.
- The primary external peer is not marked disabled even though the related VLAN interface is disabled in the export. Treat this as a configuration inconsistency to investigate, not proof that the session was down at the time.

Required evidence:
```routeros
/routing bgp peer print detail
/routing bgp advertisements print
/ip route print detail
/log print where topics~"bgp"
```

Command availability and exact output vary by RouterOS release. Validate against RouterOS 6.48.6 before use.

### C. Static and blackhole routing

The export contains a default route through a core next hop, several specific routes through that next hop and multiple blackhole routes for public prefixes.

Review points:
- Confirm the default gateway is reachable through the intended L2/L3 handoff.
- Check for overlapping aggregate and more-specific blackhole routes.
- Ensure every BGP-originated prefix has an intentional local route and that the route remains present only when desired.
- Validate that blackhole routes cannot unintentionally suppress a more-specific service route.
- Check route distance, scope, target-scope and active/backup behavior during upstream failure.

### D. NAT behavior

The 26 NAT rules combine deterministic source NAT, destination NAT, netmap and masquerade. The rules include source-specific translations, destination-service classification and egress-interface matching.

The export shows:
- 15 enabled NAT rules;
- 11 disabled NAT rules;
- two enabled destination-NAT rules forwarding management-related ports to an internal target;
- several netmap rules using service address-lists;
- general source NAT policies for selected source lists.

NAT review must consider:
1. Rule order and first matching rule.
2. Connection tracking: NAT decisions are established on the first packet and retained for the connection.
3. Whether a rule matches source, destination, destination-list, source-list and egress interface as intended.
4. Public address ownership, routing and return-path symmetry.
5. Whether a more general NAT rule shadows a service-specific rule.
6. Whether disabled rules represent a retired path, a planned failover or a temporary maintenance state.

Do not copy the original address pools, public destinations or list entries into a public repository.

### E. Address-list driven classification

The export contains 658 address-list entries distributed across service-oriented lists. These lists are used to classify traffic for destination-based NAT policies and disabled PBR rules.

Strengths:
- Centralized classification can simplify service-specific routing/NAT policy.
- NAT rules can refer to a logical service list rather than duplicating every prefix.
- The design can separate service traffic from general traffic.

Risks:
- Static vendor/service IP ranges become stale.
- CDN and cloud address ranges can be shared by unrelated services.
- Overlapping lists can create order-dependent behavior.
- A large address-list does not prove classification accuracy.
- The source, owner, refresh date and approval process for each list are not documented in the export.

A maintainable implementation should keep list provenance, update cadence, validation and rollback under change control.

### F. Mangle and policy routing

Nine mangle rules use `action=route` to steer traffic based on destination prefixes, service address-lists or source networks. Every one is disabled in the supplied export.

This is a key distinction for the portfolio: the file demonstrates that PBR policy was configured, but it does not demonstrate that the PBR policy was active. A live review should inspect rule state and counters, routing marks/route decisions, next-hop reachability and fallback behavior.

### G. Firewall and management exposure

No `/ip firewall filter` section is present in the export. A RouterOS script is stored that would add an input allow rule for an address-list and a port-specific drop rule. The existence of a script does not establish that it was executed, scheduled or that its rules remain in the live firewall.

The export also contains:
- destination-NAT forwarding for TCP SSH and UDP SNMP to an internal host;
- SNMPv2 community configuration restricted to a management subnet;
- SSH service disabled in the service table;
- SSH forwarding behavior configured separately.

Validation priorities:
- Obtain the complete live filter and raw tables.
- Confirm source-address restrictions on management DNAT.
- Verify whether the internal SSH/SNMP services are intended to be reachable from external networks.
- Prefer SNMPv3 with authentication and privacy.
- Restrict management to a dedicated management plane and approved source ranges.
- Confirm that no script or scheduler silently reintroduces outdated rules.

### H. Platform performance dependencies

This export cannot tell us the CPU, NICs, memory, PCIe layout, storage, license or installation model. Those are essential to evaluate RouterOS forwarding performance on an x86 host.

For a meaningful benchmark, record:
- CPU model, core topology and per-core utilization;
- NIC chipset, driver/firmware, queue count, RSS and interrupt distribution;
- PCIe link width/generation and NUMA placement;
- connection-tracking table size and new-connection rate;
- packet-size distribution and packets per second;
- NAT/mangle rule hit counters;
- throughput, packet loss, latency and CPU headroom;
- behavior during link failure and BGP convergence.

A server with high RAM or many CPU cores is not automatically a high-throughput router. Packet processing, NIC queueing, interrupt handling, single-flow behavior and RouterOS support for the specific NIC matter.

## Recommended validation sequence

1. Establish exact RouterOS version, license and host platform.
2. Map physical NIC ports to RouterOS interfaces and switch ports.
3. Verify VLAN operational state and IP addressing.
4. Verify BGP session state and received/advertised prefixes per peer.
5. Review route table, default route, blackhole routes and failover.
6. Review NAT order and counters against an approved policy matrix.
7. Verify mangle/PBR state and actual route decisions.
8. Audit complete filter/raw tables, DNAT exposure, SSH and SNMP.
9. Benchmark throughput and PPS using representative traffic.
10. Test upstream failure and recovery with an out-of-band management path.

## Final assessment

The source reflects an advanced service-provider-style core NAT design with BGP, static route origination, multiple NAT methods and application/service-based classification. Its main weakness as a public technical artifact is not a lack of complexity; it is the gap between configured intent and proven live behavior.

A strong portfolio presentation must distinguish enabled from disabled rules, configured peers from established sessions, configured prefixes from advertised prefixes, and a stored firewall script from an active firewall policy. The sanitized overview and validation checklist preserve that distinction.
