# MX240 Source Inventory and NCS 540 Conversion Assessment

## Confirmed target platform

The user supplied live device output confirming:

- Platform family: Cisco NCS 540L
- Product ID: `N540X-16Z4G8Q2C-D`
- Hardware revision: VID V05
- Software: Cisco IOS XR 7.10.2 LNT
- CPU: C3708 @ 1.70 GHz
- Memory: 8 GB
- Chassis description: 16x10G + 4x1G copper + 8x25G + 2x100G

This supersedes the earlier provisional N540-28Z4C model assumption. All subsequent conversion work must target this exact PID and IOS XR 7.10.2, with feature support checked for this hardware.

## Target interface inventory supplied

`show interfaces summary` reports 47 interfaces:

| Type | Total | Up | Down | Admin down |
|---|---:|---:|---:|---:|
| Bundle-Ether | 1 | 1 | 0 | 0 |
| VLAN subinterfaces | 13 | 13 | 0 | 0 |
| GigabitEthernet | 4 | 0 | 1 | 3 |
| HundredGigE | 2 | 0 | 0 | 2 |
| Loopback | 1 | 1 | 0 | 0 |
| Ethernet | 1 | 0 | 1 | 0 |
| TenGigE | 16 | 3 | 0 | 13 |
| TwentyFiveGigE | 8 | 0 | 0 | 8 |

Inventory output lists installed optics at `TenGigE0/0/0/10`, `TenGigE0/0/0/4`, and `TenGigE0/0/0/5`. It does not identify which Juniper links they replace. The port map must be supplied/confirmed before interface configuration is generated.

## Source snapshot

The reviewed Juniper source is a Junos 18.2R3-S5.3 configuration snapshot. It contains a large set-style configuration with multiple logical systems and shared chassis/interface constructs.

A second later-looking snapshot was also present in the supplied files with a masked version string and a different context inventory. Before generating a definitive conversion, the source snapshot to treat as authoritative must be confirmed. This avoids combining incompatible snapshots.

## Main constructs identified

- Logical systems / routing contexts: examples include `BDIX_RT`, `GGC_RT`, `FNA-RT`, `CDN-RT`, and `BTCL-LC` across the available snapshots.
- Aggregated Ethernet: `ae0`, `ae1`, `ae2`.
- VLAN-tagged logical interfaces and numerous VLAN units.
- BGP groups with multiple external and internal peers.
- IPv4 and IPv6 routing policy.
- Policy statements with exact, longer, or prefix-length-range matching.
- Firewall filters, policers and forwarding-options constructs.
- Logical tunnel interfaces (`lt-`) connecting routing contexts.
- Static routing and shared/global routing constructs.

## Conceptual conversion map

| Juniper | IOS XR target concept | Conversion notes |
|---|---|---|
| `logical-systems NAME` | `vrf NAME` plus global routing context | Not a one-to-one mapping. Interface ownership, route leaking, shared resources and per-VRF BGP must be designed. |
| `ae0`, `ae1`, `ae2` | `Bundle-EtherX` | Member ports and bundle IDs must be assigned from the NCS 540 port map. |
| `aeX.unit VLAN` | `Bundle-EtherX.VLAN` | Use dot1q encapsulation and the correct VRF/address-family placement. |
| Junos BGP group | IOS XR neighbor configuration under `router bgp` | Peer-group structure, local AS, remote AS, update source, authentication and address families need explicit mapping. |
| Junos policy-statement | IOS XR `route-policy` | Preserve term order, match semantics and default actions. |
| Junos route-filter | IOS XR `prefix-set` / route-policy match | Translate exact/longer/orlonger/range semantics carefully. |
| Junos firewall filter | IOS XR ACL / route-policy / QoS policy | Depends on whether it filters packets, steers traffic or applies service policy. |
| Junos policer | IOS XR QoS class-map/policy-map/policer constructs | Rate units, burst, direction and hardware support must be checked. |
| Junos forwarding-options PBR | IOS XR policy-based routing feature | Requires supported NCS 540 feature and interface attachment design. |
| Junos `lt-` logical tunnel | Supported IOS XR tunnel/interface or alternate VRF interconnect | Must be redesigned; not a direct syntax conversion. |
| Junos `lo0` | IOS XR Loopback interface | Preserve addressing and routing-protocol use. |

## Why a final config is not yet generated

The target is now known, but the physical member mapping, current NCS configuration and authoritative MX240 snapshot still need confirmation. The source's Juniper physical port names do not establish the target Cisco port map.

The logical-tunnel design also needs to be reproduced intentionally. Blindly replacing each `lt-` interface with a bundle subinterface or a tunnel interface would be unsafe.

## Required target outputs

Please provide sanitized output from the target NCS 540:

```text
show running-config
show running-config router bgp
show running-config vrf
show running-config interface
show bundle
show lacp
```

Also provide the intended port map, for example:

```text
MX240 ae0 members -> NCS 540 TenGigE0/0/0/x and ...
MX240 ae1 members -> NCS 540 ...
MX240 ae2 members -> NCS 540 ...
```

Use actual ports; this is only a template. Avoid sharing authentication keys, local password hashes or other secrets. If a complete running configuration is shared for analysis, redact credential-bearing lines first.

## Security and publication

The source backups contain credential-bearing configuration lines, including encrypted local-account credentials and BGP authentication material; one snapshot also includes a plaintext console credential. No raw source file or secret value is reproduced here. Rotate credentials that may have been exposed and keep the unredacted source in a restricted location.

This assessment is a planning document, not a validated implementation. Final candidate files must be sanitized, reviewed and tested against the confirmed IOS XR 7.10.2 target before deployment.
