# Cisco 7600 Series: Pre-Change and Post-Change Checklist

## Before change

- [ ] Confirm exact chassis, supervisor, PFC/DFC, line cards, IOS release and licenses.
- [ ] Confirm maintenance approval, affected services and expected impact.
- [ ] Save the current configuration and a timestamped external backup.
- [ ] Capture interface, Port-channel, VLAN and trunk state.
- [ ] Capture VRF routes, static routes, BGP sessions and advertised prefixes.
- [ ] Capture route-map, ACL, prefix-list, class-map and policy-map definitions.
- [ ] Record PBR and QoS counters before the change.
- [ ] Confirm customer-side /30 addressing and ARP/next-hop reachability.
- [ ] Write explicit rollback commands using the actual current configuration.
- [ ] Confirm console or out-of-band access.

## During change

- [ ] Apply one service or policy change at a time.
- [ ] When changing VRF forwarding on an interface, re-check and reapply the IP address as required by the target IOS.
- [ ] Confirm the interface and Port-channel remain operational.
- [ ] Confirm the correct VLAN is allowed on the downstream trunk.
- [ ] Confirm the expected connected and static routes appear in the intended VRF.
- [ ] Confirm the correct BGP neighbor is established in the correct VRF/address-family.
- [ ] Confirm only intended prefixes are advertised.
- [ ] Re-enable PBR only after route and next-hop checks pass.
- [ ] Confirm QoS counters and drops after representative traffic.

## After change

- [ ] Test client next-hop reachability from the correct VRF.
- [ ] Test an application/service path, not only ICMP.
- [ ] Test traffic expected to match PBR.
- [ ] Test traffic expected to use normal routing.
- [ ] Check reverse path and return traffic.
- [ ] Check BGP advertised-routes and prefix counts.
- [ ] Check ACL, route-map and QoS counters.
- [ ] Check interface errors, drops and CPU/forwarding health.
- [ ] Obtain service-owner acceptance.
- [ ] Save the configuration only after all acceptance checks pass.
- [ ] Record actual result, time, impact and any deviation from plan.

## Rollback requirements

A rollback plan must contain the exact pre-change values for:

- Interface description, encapsulation, VRF and IP address.
- PBR attachment and policy next-hop behavior.
- Static routes, including VRF, prefix, mask, next hop and route name.
- BGP neighbor and address-family configuration.
- ACL and QoS attachments.
- Downstream trunk VLAN allowance.

Do not use a generic instruction such as “run the reverse procedure” without preserving the exact old state. If the original state cannot be reconstructed confidently, stop and escalate rather than improvising.

## Important limitations

This checklist is a documentation aid, not a substitute for a change plan approved by the service owner. Commands and behavior must be validated against the exact Cisco 7600 hardware and IOS release. No live validation is claimed.
