# Juniper MX240 to Cisco NCS 540 Migration

**Target platform:** Cisco NCS 540L, PID `N540X-16Z4G8Q2C-D`, VID V05  
**Target OS:** Cisco IOS XR 7.10.2 LNT  
**Source platform:** Juniper MX240; reviewed source snapshot includes Junos 18.2R3-S5.3  
**Status:** Source assessment and CLI reference drafted. Full candidate configuration is pending topology and interface mapping; it is not yet validated or ready to paste.

This workspace documents a controlled migration from the supplied Juniper MX240 configuration to the confirmed Cisco NCS 540L platform. The source contains multiple routing contexts, VLAN subinterfaces, LACP bundles, IPv4/IPv6, BGP, routing policies, firewall filters, policers, static routing and logical-tunnel constructs.

## Confirmed target hardware

- Chassis: NCS 540 System with 16x10G + 4x1G copper + 8x25G + 2x100G
- PID: `N540X-16Z4G8Q2C-D`
- VID: `V05`
- IOS XR: `7.10.2 LNT`
- CPU: C3708 @ 1.70 GHz
- Memory: 8 GB

### Interface summary captured from the router

The supplied `show interfaces summary` reports 47 interfaces total:

| Interface type | Total | Up | Down | Admin down |
|---|---:|---:|---:|---:|
| Bundle-Ether | 1 | 1 | 0 | 0 |
| VLAN subinterfaces | 13 | 13 | 0 | 0 |
| GigabitEthernet | 4 | 0 | 1 | 3 |
| HundredGigE | 2 | 0 | 0 | 2 |
| Loopback | 1 | 1 | 0 | 0 |
| Ethernet | 1 | 0 | 1 | 0 |
| TenGigE | 16 | 3 | 0 | 13 |
| TwentyFiveGigE | 8 | 0 | 0 | 8 |

Inventory output confirms optics currently reported in `TenGigE0/0/0/10`, `TenGigE0/0/0/4`, and `TenGigE0/0/0/5`. Do not infer the MX240-to-NCS physical link mapping from optics inventory alone.

## Contents

- [Common CLI command reference](./common-cli-reference.md)
- [Migration assessment and conversion map](./migration-assessment.md)

## Important migration principles

1. Juniper logical systems are not a line-by-line equivalent of IOS XR VRFs. Each logical system must be mapped to an IOS XR VRF, with explicit decisions for interfaces, BGP, route leaking and shared resources.
2. Juniper `ae` interfaces map conceptually to IOS XR `Bundle-Ether`, but member ports, speed, breakout mode, LACP and NCS 540 hardware constraints must be confirmed on the actual chassis.
3. Juniper `lt-` logical tunnels are not automatically equivalent to IOS XR interfaces. The tunnel topology and supported encapsulation must be redesigned and tested.
4. Juniper firewall filters, policers and forwarding-options PBR require feature-by-feature translation to IOS XR ACL, QoS and policy-routing constructs. Do not mechanically convert them.
5. BGP import/export policies must preserve exact route matching, local preference, next-hop, communities, AS-path handling and default reject/accept behavior.
6. All candidate configuration must be syntax-checked against IOS XR 7.10.2 and the exact NCS 540 hardware feature set, then validated in a maintenance window with a tested rollback plan.

## Source-data handling

The source backup contains credential material and operational network information. It is intentionally **not** copied into this public repository. Do not publish the raw backup, password hashes, plaintext credentials, BGP authentication keys, customer/provider identifiers or unredacted addressing.

The source snapshot includes sensitive authentication lines. Rotate any credential that may have been exposed outside its intended secure storage, including console and BGP authentication credentials.

## Remaining information required for full conversion

The following target outputs are still needed:

```text
show running-config
show running-config router bgp
show running-config vrf
show running-config interface
show bundle
show lacp
```

Also provide the physical port mapping for the old MX240 links (`ae0`/`ae1`/`ae2` and other uplinks) to the NCS 540 ports. Do not assume Juniper port names map directly to Cisco port names.

## Validation status

| Workstream | Status |
|---|---|
| Source configuration inventory | Reviewed; multiple snapshots need authoritative-version selection |
| Target hardware and IOS XR release | Confirmed: N540X-16Z4G8Q2C-D / IOS XR 7.10.2 |
| Target interface status inventory | Received |
| IOS XR command reference | Drafted for review |
| Logical-system to VRF design | Pending confirmation |
| Physical interface and LACP mapping | Pending port map |
| BGP and routing-policy conversion | Pending target running config and peer validation |
| Firewall filter / PBR / QoS conversion | Requires feature redesign |
| Logical-tunnel conversion | Requires topology and feature validation |
| Full candidate configuration | Not generated / not approved |
| Lab or maintenance-window testing | Not performed |

**Do not paste an unvalidated candidate into a production router.**
