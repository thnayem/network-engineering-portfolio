# Cisco IOS / IOS XE Network Engineering Examples

- [Cisco 7606-S Core Router](./7606s/)
- [Cisco 7600 Series Multi-VRF Review](./7600-series-review/)
- [Cisco ASR 920-24SZ-M](./asr920/)

This section presents hands-on Cisco routing and switching examples. The material focuses on design decisions, configuration structure, and operational practices. Public files use fictional identifiers and documentation-only addressing.

The 7606-S example covers multi-VRF service separation, 802.1Q subinterfaces, static EtherChannel, BGP IPv4/IPv6, route-maps, PBR, QoS policing, PVST, and management controls.

The 7600-series review documents a separate sanitized runbook analysis covering multi-VRF edge routing, client handoffs, static routing, per-VRF BGP, PBR/cache steering, QoS risks and change safety. It is a review of incomplete consolidated notes, not a verified device configuration.

The ASR920 example covers Ethernet service instances (EVC), bridge domains, BDI-based routed services, multi-VRF BGP, prefix-lists, route-maps, BGP communities, and QoS policing.

These are reduced technical demonstrations, not original device backups or deployment-ready configurations. Review each platform note and validate commands against the exact hardware and software release before lab use.

---

**A note on this documentation:** The technical work and experience behind these notes are mine. Some wording and the way I have organized the material have had AI assistance, mainly to make the writing clearer and save time. The examples, decisions and work described are not AI-generated. I check what I publish and stand behind it.
