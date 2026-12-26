# MX240 Source Inventory and NCS 540 Conversion Assessment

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

The NCS 540 N540-28Z4C hardware and IOS XR release determine interface naming, breakout capability, supported features and syntax. The source's Juniper physical port names do not establish the target Cisco port map.

The logical-tunnel design also needs to be reproduced intentionally. Blindly replacing each `lt-` interface with a bundle subinterface or a tunnel interface would be unsafe.

## Required information

Please capture these outputs from the target NCS 540:

```text
show version
show inventory
show platform
show interfaces brief
show running-config router bgp
show running-config vrf
```

Also provide the intended port map, for example:

```text
MX240 ae0 members -> NCS 540 HundredGigE0/0/0/x and ...
MX240 ae1 members -> NCS 540 ...
MX240 ae2 members -> NCS 540 ...
```

Use the actual target ports; the example above is only a template.

## Security and publication

The source backups contain credential-bearing configuration lines, including encrypted local-account credentials and BGP authentication material; one snapshot also includes a plaintext console credential. No raw source file or secret value is reproduced here. Rotate credentials that may have been exposed and keep the unredacted source in a restricted location.

This assessment is a planning document, not a validated implementation. Final candidate files must be sanitized, reviewed and tested against the target IOS XR release before deployment.
