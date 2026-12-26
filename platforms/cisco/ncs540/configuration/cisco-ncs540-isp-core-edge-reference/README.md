# Cisco NCS 540 – ISP Core & Edge Router: Full Configuration and Operational Command Reference

This reference provides **both complete configuration and practical operational commands** for Cisco NCS 540 running Cisco IOS XR 7.10.x.

## GitHub-ready folder structure

```text
cisco-ncs540-isp-core-edge-reference/
│
├── README.md
├── cisco-ncs540-isp-core-edge-full-sanitized.cfg
├── COMMAND-REFERENCE.md
│
├── configuration-parts/
│   ├── 01-system-and-vrf.cfg
│   ├── 02-interfaces.cfg
│   ├── 03-prefix-sets.cfg
│   ├── 04-community-sets.cfg
│   ├── 05-route-policies.cfg
│   ├── 06-static-routing.cfg
│   ├── 07-bgp.cfg
│   └── 08-management-and-platform.cfg
│
└── command-reference/
    ├── 01-basic-cli-and-config-filtering.cfg
    ├── 02-interface-and-l2-l3-status.cfg
    ├── 03-vrf-route-and-forwarding.cfg
    ├── 04-bgp-summary-neighbor-and-policy.cfg
    ├── 05-bgp-advertise-receive-prefix-troubleshooting.cfg
    ├── 06-prefix-set-community-set-route-policy.cfg
    ├── 07-static-routing-and-connectivity.cfg
    ├── 08-commit-configuration-and-maintenance.cfg
    └── 09-qos-bandwidth-policer.cfg
```

---

## 1. Full configuration

[`cisco-ncs540-isp-core-edge-full-sanitized.cfg`](cisco-ncs540-isp-core-edge-full-sanitized.cfg)

The complete public-safe configuration is retained in one file. It includes the original configuration structure and all represented sections: VRFs, interfaces, prefix-sets, community-sets, route-policies, static routing, global and VRF BGP, management and platform settings.

## 2. Part-by-part configuration

The same configuration is split into eight sequential files for easier reading, study and navigation. The parts retain the original order; no configuration lines are intentionally omitted when splitting.

| Part | File | Coverage |
|---|---|---|
| 01 | [System & VRF](configuration-parts/01-system-and-vrf.cfg) | System settings and VRFs |
| 02 | [Interfaces](configuration-parts/02-interfaces.cfg) | Bundle-Ether, physical, management and subinterfaces |
| 03 | [Prefix Sets](configuration-parts/03-prefix-sets.cfg) | Prefix-set definitions |
| 04 | [Community Sets](configuration-parts/04-community-sets.cfg) | Community-set definitions |
| 05 | [Route Policies](configuration-parts/05-route-policies.cfg) | Route-policy definitions |
| 06 | [Static Routing](configuration-parts/06-static-routing.cfg) | Static routes |
| 07 | [BGP](configuration-parts/07-bgp.cfg) | Global BGP and VRF neighbors/address families |
| 08 | [Management & Platform](configuration-parts/08-management-and-platform.cfg) | SSH and hardware/platform settings |

## 3. Operational Command Reference

See the full index: [`COMMAND-REFERENCE.md`](COMMAND-REFERENCE.md).

The command reference contains nine categories, including a dedicated QoS, bandwidth, policer, shaping and queue-verification section.

| Part | Topic | File |
|---|---|---|
| 01 | Basic CLI, Running Config, Include / Exclude / Begin | [01-basic-cli-and-config-filtering.cfg](command-reference/01-basic-cli-and-config-filtering.cfg) |
| 02 | Interface, Bundle, LACP, ARP | [02-interface-and-l2-l3-status.cfg](command-reference/02-interface-and-l2-l3-status.cfg) |
| 03 | VRF, Routing Table, CEF | [03-vrf-route-and-forwarding.cfg](command-reference/03-vrf-route-and-forwarding.cfg) |
| 04 | BGP Summary & Neighbor Status | [04-bgp-summary-neighbor-and-policy.cfg](command-reference/04-bgp-summary-neighbor-and-policy.cfg) |
| 05 | BGP Received, Accepted & Advertised Routes | [05-bgp-advertise-receive-prefix-troubleshooting.cfg](command-reference/05-bgp-advertise-receive-prefix-troubleshooting.cfg) |
| 06 | Prefix-set, Community-set & Route-policy | [06-prefix-set-community-set-route-policy.cfg](command-reference/06-prefix-set-community-set-route-policy.cfg) |
| 07 | Static Route, Ping & Traceroute | [07-static-routing-and-connectivity.cfg](command-reference/07-static-routing-and-connectivity.cfg) |
| 08 | Commit, Rollback & Maintenance | [08-commit-configuration-and-maintenance.cfg](command-reference/08-commit-configuration-and-maintenance.cfg) |

| 09 | QoS, Bandwidth, Policer, Shaping & Queue Verification | [09-qos-bandwidth-policer.cfg](command-reference/09-qos-bandwidth-policer.cfg) |

### Important BGP commands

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

**Route visibility:** `received routes` displays pre-inbound-policy routes where supported and available; `routes` displays routes accepted after inbound policy; `advertised-routes` displays routes advertised after outbound policy. Exact availability and syntax can vary by IOS XR release and BGP configuration. Use contextual help (`?`) on the target router.

### Include দিয়ে configuration খোঁজা

```bash
show running-config | include neighbor
show running-config | include prefix-set
show running-config | include route-policy
show running-config | include 192.0.2.
show running-config | begin router bgp
show running-config router bgp
```

`include` filters matching lines and may not show the full configuration hierarchy/context. Use a specific section command such as `show running-config router bgp` when you need the complete stanza.

---

## Integrity and ordering

- The full configuration file is the master reference.
- The eight configuration parts are the same configuration divided by topic and sequence.
- The operational commands are kept separately from the configuration so that configuration examples and verification/troubleshooting commands are easy to distinguish.

## Public-safety and lab-validation notes

This is an anonymized educational reference based on a supplied Cisco IOS XR 7.10.2 configuration. Hostnames, service/customer labels, credentials, SNMP community, IP addresses, ASNs and community values have been generalized or replaced. The anonymized addressing does not preserve the original operational topology or routing behavior. Validate addressing, peerings, route-policy logic, prefix filtering, management access and platform support in a lab before adapting anything. This is not a deployable configuration.

Replace placeholders such as `<PEER-IP>`, `<VRF-NAME>`, `<PREFIX/LENGTH>` and `<COMMIT-ID>` with values from your own lab. Review potentially disruptive commands such as `clear bgp`, `commit confirmed` and rollback operations before use on a live router. Confirm exact syntax using `?` and the documentation for the installed IOS XR release.

Do not publish employer/client confidential data, credentials, or third-party-owned material.

## Licensing

Apply the repository's dual-license policy: MIT for original code/configuration examples and CC BY 4.0 for original explanatory documentation, subject to the license files and exclusions for third-party or confidential material.

## QoS / Policer technical source

The QoS examples and verification commands are based on the [Cisco Modular QoS Configuration Guide for NCS 540, IOS XR 7.10.x](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5xx/qos/710x/b-qos-cg-710x-ncs540.pdf). The supplied router configuration itself contains only the two hardware QoS profile statements; the policy-map and policer examples are additional lab references, not original configuration lines.
