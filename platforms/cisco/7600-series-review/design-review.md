# Cisco Catalyst 7600 Series: Multi-VRF Edge Routing Review

## Scope and source quality

This page records a sanitized technical review of a consolidated Cisco 7600-series operations/runbook source. The source combines configuration fragments, client turn-up templates, migration notes, cache-prefix inventories and reconstructed examples. It is **not** a complete, verified `show running-config` export.

The exact chassis, supervisor, PFC/DFC, line cards and IOS release were not established by the supplied document. Therefore, this review distinguishes source-observed design patterns from items that require device-side verification. No live router was accessed and no commands were tested.

All customer labels, public and private addressing, ASNs, VLAN IDs, peer identities, cache prefixes and site references have been replaced or generalized. The examples are explanatory only.

## Architecture observed in the source

The runbook describes a multi-service edge design with:

- Multiple VRFs separating general Internet, an alternate upstream path, and content/cache services.
- 802.1Q routed subinterfaces on a Port-channel handoff.
- A VLAN-numbering convention for service classes, with at least one explicitly documented customer exception.
- Static routes for customer public prefixes, pointing to customer-side /30 next hops.
- Per-VRF BGP address-families and client peer-groups.
- Policy-Based Routing (PBR) for selected traffic classes.
- Separate cache-node prefix groups used as inputs to traffic-steering policy.
- QoS service-policies on selected client handoffs.
- A downstream Nexus trunk that must carry the service VLANs.

This is a useful architecture pattern, but the supplied source does not contain every policy object required to prove end-to-end forwarding.

## Critical review findings

### P1 — BGP advertisement cannot be proven from the supplied material

The source includes per-VRF BGP neighbor statements and static customer-prefix routes. However, the complete BGP process and peer-group definitions, remote-AS values, route-maps, prefix-lists, redistribution or network statements, and outbound filtering are not all present.

A static route existing in a VRF does not by itself prove that the prefix is advertised to the intended peer.

**Required checks**

- Inspect the complete BGP configuration and every referenced peer-group.
- Confirm each neighbor's remote AS, update source, activation and address-family.
- Confirm outbound route policy permits only the intended customer prefixes.
- Compare the VRF RIB with the neighbor's advertised-routes output.
- Check received/advertised prefix counts and session state before and after a change.

Do not infer successful advertisement from a neighbor stanza alone.

### P1 — PBR route-map and ACL dependencies are incomplete

The runbook references two PBR route-maps and associated ACLs, but their complete live definitions are absent. It also contains reconstructed cache-prefix ACL examples.

Without the actual route-map sequence, match clauses, set actions, next-hop behavior and fallback behavior, the intended traffic path cannot be validated. Reconstructed ACLs must not be copied into a live device.

**Required checks**

- Retrieve the complete route-map and every referenced ACL.
- Verify sequence order and whether a deny or unmatched packet falls through to normal routing.
- Confirm policy next hops are reachable in the correct routing context.
- Test both matching and non-matching traffic, including return traffic.
- Check counters to prove that the expected entries are being hit.

### P1 — QoS policer burst values need hardware-aware review

One source example pairs multi-gigabit policing rates with a committed and excess burst of only 1,000 bytes. That is a significant red flag: a very small token bucket can cause avoidable drops or throughput shortfall, depending on packet size, traffic pattern and the platform's policing implementation.

The correct burst values cannot be prescribed from the document alone. Cisco 7600 QoS behavior varies with supervisor/PFC/DFC, line card and IOS release; rate and burst support must be checked against the exact hardware.

**Required checks**

- Identify the supervisor, PFC/DFC mode, line card and IOS release.
- Confirm supported policing rates, burst granularity and minimum/maximum values for that hardware.
- Inspect policy counters, conform/exceed/violate statistics and interface drops under representative traffic.
- Test sustained and bursty traffic at more than one packet size.
- Confirm whether policing is per interface, per forwarding engine or otherwise distributed before assuming an aggregate rate.

Do not reuse the sample burst values as a production recommendation.

### P1 — Service-to-VLAN mapping has a documented exception

The general service VLAN convention is not universal in the source. One named customer case uses a different mapping and a different addressing pattern.

This exception is a real operational hazard: applying the generic template to that handoff could place a service in the wrong VRF or attach the wrong policy.

**Required checks**

- Maintain a per-customer service matrix approved before provisioning.
- Validate VLAN, VRF, interface address, static route, BGP peer-group and PBR mapping as one unit.
- Verify the downstream trunk allow-list independently.
- Do not derive a service mapping from VLAN number alone.

### P1 — One reconstructed next-hop correction is not production-verified

A worked example in the source was adjusted because the documented static-route next hop appeared to equal the router-side interface address rather than the client-side address. The corrected example is logically consistent with the /30 pattern described in the source, but it is still a reconstruction.

Confirm the connected subnet, ARP resolution and actual customer-side address on the live device before making any change.

## Additional P2 findings

### Migration sequencing and rollback

The source's upstream migration procedures were normalized to disable PBR, change the VRF/interface addressing, update static routes and BGP, verify, and only then re-enable PBR. This is a safer documented sequence, but it is not a complete rollback plan.

Before a migration, capture the exact interface, route, BGP neighbor, PBR and QoS state. Record the old and new values and define explicit rollback commands. “Run the opposite procedure” is insufficient if the original state has drifted.

### VRF reassignment on an interface

On Cisco IOS, applying or changing `ip vrf forwarding` can remove the interface IP address. The address must be re-applied in the correct order. The runbook includes this behavior in its migration pattern; verify the exact command behavior on the target release and ensure the interface is not left unnumbered.

### Static-route cleanup and BGP neighbor cleanup

The source contains examples where old upstream static routes and BGP neighbors must be removed during migration. Route deletion syntax must match the actual configured route, including its next hop and name where applicable. Verify the active route before deleting it; do not blindly paste cleanup commands.

### Missing ACL and QoS object definitions

The source references an inbound/outbound ACL and multiple QoS policy names without supplying all their definitions. A reference to an object is not evidence that the object exists or has the intended content.

Retrieve the complete ACLs, class-maps, policy-maps and interface attachments before treating the runbook as complete.

### VLAN migration cleanup

A VLAN-change example removes an old routed subinterface and creates a new one. The procedure must also account for old static routes, BGP neighbors, trunk allow-lists, monitoring references and any service-policy or ACL attachments. Confirm the new path before removing the old path where the change plan allows.

### Incomplete service-path coverage

Some service examples contain GGC/FNA handoffs and routes but do not show every corresponding service interface in the same section. Confirm that each service has a connected handoff, correct VRF, next hop, route and BGP policy. A partial worked example should not be treated as a complete customer build.

## Recommended pre-change workflow

1. Confirm exact chassis, supervisor, PFC/DFC, line cards, IOS image and licenses.
2. Save a timestamped configuration backup and capture current interface, route, BGP, PBR and QoS state.
3. Confirm the approved service matrix: VLAN, VRF, subnet, router IP, client IP, public prefix, BGP peer-group and policy.
4. Inspect all referenced ACLs, route-maps, prefix-lists, class-maps and policy-maps.
5. Confirm downstream trunk VLAN allowance and both ends of the Port-channel.
6. Agree on maintenance window, service impact, success criteria and explicit rollback steps.
7. Apply one logical change at a time.
8. Verify control plane, forwarding, customer reachability and policy counters.
9. Save the configuration only after acceptance checks pass.

## Verification command checklist

Commands below are starting points only. Syntax and feature availability vary by IOS release and hardware.

### Platform and interfaces

```text
show version
show module
show inventory
show platform
show interfaces status
show etherchannel summary
show interfaces port-channel <ID>
show running-config interface Port-channel<ID>.<VLAN>
```

### VRF, routing and BGP

```text
show ip vrf
show ip route vrf <VRF>
show ip route vrf <VRF> <PREFIX>
show ip bgp vpnv4 all summary
show ip bgp vpnv4 vrf <VRF> summary
show ip bgp vpnv4 vrf <VRF> neighbors <PEER> advertised-routes
show ip bgp vpnv4 vrf <VRF> neighbors <PEER> routes
```

### PBR, ACL and QoS

```text
show route-map
show ip access-lists
show ip policy
show ip interface Port-channel<ID>.<VLAN>
show policy-map
show policy-map interface
```

### Layer 2 handoff and reachability

```text
show interfaces trunk
show vlan brief
show arp vrf <VRF>
ping vrf <VRF> <CLIENT-NEXT-HOP>
```

Use the platform's supported command form; some commands may differ or be unavailable.

## Publication and use status

- **Document type:** Sanitized architecture and operational review.
- **Source status:** Consolidated notes with original fragments and reconstructed sections.
- **Live validation:** Not performed.
- **Deployment status:** Not deployment-ready.
- **Safe use:** Design discussion, study and preparation of a lab validation plan.
- **Unsafe use:** Direct copy/paste to a production router.

Before using any example, validate it against the actual chassis, forwarding hardware, IOS release and complete live configuration.

---

The technical observations are based on the supplied runbook. Wording and organization may have AI assistance; the source material has not been represented as a verified live configuration.
