# Enterprise Multi-Area OSPF Network Design

This reference design illustrates a hierarchical enterprise OSPFv2 network with a redundant backbone, data-center and campus areas, and three branch areas. It is a conceptual lab/design example, not a production deployment or a representation of any customer's network.

## Topology

![Enterprise Multi-Area OSPF topology](./enterprise-multi-area-ospf-topology.svg)

[Open the topology SVG](./enterprise-multi-area-ospf-topology.svg)

## Design overview

| Segment | OSPF area | Role | Example prefix |
|---|---:|---|---|
| Enterprise backbone | Area 0 | Core and WAN edge connectivity | 10.255.0.0/16 (router IDs shown individually) |
| Data center | Area 10 | Servers, storage, backup | 10.10.0.0/16 |
| Campus | Area 20 | User, voice and wireless VLANs | 10.20.0.0/16 |
| Branch 01 | Area 30 | Branch LANs behind an ABR | 10.30.0.0/16 |
| Branch 02 | Area 40 | Branch LANs behind an ABR | 10.40.0.0/16 |
| Branch 03 | Area 50 | Branch LANs behind an ABR | 10.50.0.0/16 |

The diagram uses separate Area 0-facing links for clarity. In a real design, WAN transport may be Ethernet, leased line, MPLS L3VPN, or an overlay such as GRE/IPsec. The customer OSPF adjacency must be intentionally designed across that transport; a provider network does not automatically become part of the customer's OSPF domain.

## Key enterprise design principles

1. **Keep Area 0 contiguous.** Every non-backbone area must connect to the backbone through an ABR. Avoid discontiguous backbone designs; use a virtual link only as a carefully justified transitional mechanism.
2. **Use redundant core and WAN paths.** Dual devices and links reduce single points of failure, but verify that the physical paths are genuinely diverse. Tune OSPF cost to express preferred paths; do not assume equal-cost paths are always desirable.
3. **Place ABRs deliberately.** The DC, campus and branch ABRs connect their local area to Area 0. Summarize prefixes at area boundaries only when addressing is contiguous and the summary will not hide required reachability.
4. **Choose branch area type carefully.** Stub or totally stubby areas can reduce external/inter-area routing information at smaller sites. NSSA is appropriate when a branch must inject selected external routes. Area type must match on all routers in that area.
5. **Use passive interfaces by default.** Advertise LAN prefixes without forming OSPF adjacencies on end-user VLANs. Enable OSPF neighbors only on intended routed links.
6. **Control redistribution.** Do not redistribute all BGP, static, connected or default routes blindly. Use explicit route maps/policies, tags, metrics and filtering to prevent loops and route leaks.
7. **Secure the control plane.** Use supported OSPF authentication, infrastructure ACLs/control-plane policing, unique stable router IDs, and protected device management. Authentication does not encrypt OSPF packets.
8. **Operate and monitor.** Track neighbor state, LSDB changes, route count, SPF events, interface errors, latency, loss and path changes. Consider BFD only where supported and after timer/CPU impact review.

## Example routing roles

- **Core routers:** Remain in Area 0 and provide redundant backbone transit.
- **WAN edge routers:** Connect enterprise WAN circuits to the backbone. If they also connect a non-backbone area, they act as ABRs.
- **Data-center and campus ABRs:** Advertise their local area prefixes into Area 0 and receive eligible inter-area routes.
- **Branch ABRs:** Connect each branch area to Area 0. Use a branch-specific area where the operational and addressing model justifies it.

## Addressing and Router ID notes

The prefixes and Router IDs in the diagram are documentation examples. Use a consistent private addressing plan, allocate non-overlapping site summaries, and configure stable, unique Router IDs. Router IDs are 32-bit identifiers and do not have to be reachable interface addresses, although loopbacks are commonly used as stable sources.

## Failure and convergence scenarios to test

- Loss of one core router or one backbone link.
- Loss of a WAN circuit and recovery to the alternate path.
- ABR failure and the resulting reachability impact for its attached area.
- Incorrect area ID, authentication, MTU, timer or network-type settings.
- Summary route accidentally hiding a more-specific destination.
- Redistribution loop, route leak or unintended default-route propagation.
- OSPF adjacency Full while application traffic fails because of return path, ACL, NAT, MTU or downstream service issues.

## Change and validation checklist

- [ ] Confirm area boundaries, addressing, router IDs and intended ABRs.
- [ ] Confirm Area 0 continuity and physical path diversity.
- [ ] Review area type and matching settings on every router in each area.
- [ ] Back up configurations and record current neighbors/routes.
- [ ] Define maintenance window, rollback trigger and rollback commands.
- [ ] Validate neighbor state, LSDB, RIB/FIB and end-to-end application reachability.
- [ ] Test primary-path failure and restoration.
- [ ] Document observed convergence and route changes.

## Important scope note

This topology is a conceptual enterprise reference. It is not a tested configuration, vendor-specific implementation, or claim about a live production network. Before deployment, map the design to the actual platform, software release, WAN service, security policy, addressing plan and operational requirements.
