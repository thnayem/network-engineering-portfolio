# Juniper MX240 to Cisco NCS 540 Migration

**Target platform:** Cisco NCS 540, model N540-28Z4C  
**Target OS:** IOS XR (exact release pending device output)  
**Source platform:** Juniper MX240, Junos 18.2R3-S5.3 source snapshot  
**Status:** Assessment and command-reference stage. Production configuration is not yet validated or ready to paste.

This workspace documents a controlled migration from the supplied Juniper MX240 configuration to Cisco NCS 540 IOS XR. The source contains multiple routing contexts, VLAN subinterfaces, LACP bundles, IPv4/IPv6, BGP, routing policies, firewall filters, policers, static routing and logical-tunnel constructs.

## Contents

- [Common CLI command reference](./common-cli-reference.md)
- [Migration assessment and conversion map](./migration-assessment.md)

## Important migration principles

1. Juniper logical systems are not a line-by-line equivalent of IOS XR VRFs. Each logical system must be mapped to an IOS XR VRF, with explicit decisions for interfaces, BGP, route leaking and shared resources.
2. Juniper `ae` interfaces map conceptually to IOS XR `Bundle-Ether`, but member ports, speed, breakout mode, LACP and NCS 540 hardware constraints must be confirmed on the actual chassis.
3. Juniper `lt-` logical tunnels are not automatically equivalent to IOS XR interfaces. The tunnel topology and supported encapsulation must be redesigned and tested.
4. Juniper firewall filters, policers and forwarding-options PBR require feature-by-feature translation to IOS XR ACL, QoS and policy-routing constructs. Do not mechanically convert them.
5. BGP import/export policies must preserve exact route matching, local preference, next-hop, communities, AS-path handling and default reject/accept behavior.
6. All candidate configuration must be syntax-checked against the exact IOS XR release and validated in a maintenance window with a tested rollback plan.

## Source-data handling

The source backup contains credential material and operational network information. It is intentionally **not** copied into this public repository. Do not publish the raw backup, password hashes, plaintext credentials, BGP authentication keys, customer/provider identifiers or unredacted addressing.

The source snapshot includes sensitive authentication lines. Rotate any credential that may have been exposed outside its intended secure storage, including console and BGP authentication credentials.

## Required device facts before generating a paste-ready configuration

Run on the NCS 540 and provide sanitized output:

```text
show version
show inventory
show platform
show interfaces brief
show running-config router bgp
show running-config vrf
```

Also provide the physical port mapping for the old MX240 links (ae0/ae1/ae2 and other uplinks) to the NCS 540 ports. Do not assume Juniper port names map directly to Cisco port names.

## Validation status

| Workstream | Status |
|---|---|
| Source configuration inventory | Reviewed |
| IOS XR command reference | Drafted |
| Logical-system to VRF design | Pending confirmation |
| Physical interface and LACP mapping | Pending NCS inventory/port map |
| BGP and routing-policy conversion | Pending release-specific validation |
| Firewall filter / PBR / QoS conversion | Requires feature redesign |
| Logical-tunnel conversion | Requires topology and feature validation |
| Full candidate configuration | Not generated / not approved |
| Lab or maintenance-window testing | Not performed |

**Do not paste an unvalidated candidate into a production router.**
