# Cisco NCS 540 – ISP Core & Edge Router: Operational Command Reference

**Target:** Cisco IOS XR 7.10.x on NCS 540. This reference contains eight command categories (212 total lines across the eight `.cfg` files). Commands are practical examples; confirm syntax with `?` on the exact image/platform before production use.

## Command categories

| Part | Topic | File |
|---|---|---|
| 01 | Basic CLI, Running Config, Include / Exclude / Begin | [01-basic-cli-and-config-filtering.cfg](command-reference/01-basic-cli-and-config-filtering.cfg) |
| 02 | Interface, Bundle, LACP, ARP | [02-interface-and-l2-l3-status.cfg](command-reference/02-interface-and-l2-l3-status.cfg) |
| 03 | VRF, Routing Table, CEF | [03-vrf-route-and-forwarding.cfg](command-reference/03-vrf-route-and-forwarding.cfg) |
| 04 | BGP Summary and Neighbor Status | [04-bgp-summary-neighbor-and-policy.cfg](command-reference/04-bgp-summary-neighbor-and-policy.cfg) |
| 05 | BGP Received, Accepted and Advertised Routes | [05-bgp-advertise-receive-prefix-troubleshooting.cfg](command-reference/05-bgp-advertise-receive-prefix-troubleshooting.cfg) |
| 06 | Prefix-set, Community-set and Route-policy | [06-prefix-set-community-set-route-policy.cfg](command-reference/06-prefix-set-community-set-route-policy.cfg) |
| 07 | Static Route, Ping and Traceroute | [07-static-routing-and-connectivity.cfg](command-reference/07-static-routing-and-connectivity.cfg) |
| 08 | Commit, Rollback and Maintenance | [08-commit-configuration-and-maintenance.cfg](command-reference/08-commit-configuration-and-maintenance.cfg) |

| 09 | QoS, Bandwidth, Policer, Shaping & Queue Verification | [09-qos-bandwidth-policer.cfg](command-reference/09-qos-bandwidth-policer.cfg) |

## Important BGP commands

```bash
! BGP summary
show bgp summary
show bgp ipv4 unicast summary

! Received routes - before inbound policy (pre-policy)
show bgp ipv4 unicast neighbors <PEER-IP> received routes

! Accepted routes - after inbound policy (post-policy)
show bgp ipv4 unicast neighbors <PEER-IP> routes

! Advertised routes - after outbound policy
show bgp ipv4 unicast neighbors <PEER-IP> advertised-routes

! Specific VRF
show bgp vrf <VRF-NAME> ipv4 unicast summary
show bgp vrf <VRF-NAME> ipv4 unicast neighbors <PEER-IP> received routes
show bgp vrf <VRF-NAME> ipv4 unicast neighbors <PEER-IP> routes
show bgp vrf <VRF-NAME> ipv4 unicast neighbors <PEER-IP> advertised-routes
```

## Include দিয়ে configuration খোঁজা

```bash
show running-config | include neighbor
show running-config | include prefix-set
show running-config | include route-policy
show running-config | include 192.0.2.
show running-config | begin router bgp
show running-config router bgp
```

## BGP route visibility – important distinction

| Command | What it shows |
|---|---|
| `... neighbors <PEER-IP> received routes` | Routes received before inbound policy (pre-policy Adj-RIB-In), where supported/available |
| `... neighbors <PEER-IP> routes` | Routes accepted from the neighbor after inbound policy |
| `... neighbors <PEER-IP> advertised-routes` | Routes advertised to the neighbor after outbound policy |

For VRF peers, insert `vrf <VRF-NAME>` after `bgp`, as shown in the examples above.

## Placeholders and safety

Replace `<PEER-IP>`, `<VRF-NAME>`, `<PREFIX/LENGTH>`, `<COMMIT-ID>` and documentation IP addresses with values from your own lab.

- `show running-config | include` filters matching lines; it does not necessarily display the full hierarchy/context. Use a specific section command, such as `show running-config router bgp`, to inspect the complete stanza.
- `received routes` support and availability can depend on IOS XR release, platform and inbound route-storage/refresh behavior. If unavailable, check the exact release's CLI help and documentation; do not assume the peer sent zero prefixes.
- `clear bgp`, commit and rollback actions can affect live traffic or configuration. Review impact and follow the applicable change process before execution.
- Validate all commands with contextual help (`?`) on the target NCS 540 and installed IOS XR release before production use.

## QoS / Policer technical source

The QoS examples and verification commands are based on the [Cisco Modular QoS Configuration Guide for NCS 540, IOS XR 7.10.x](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5xx/qos/710x/b-qos-cg-710x-ncs540.pdf). The supplied router configuration itself contains only the two hardware QoS profile statements; the policy-map and policer examples are additional lab references, not original configuration lines.
