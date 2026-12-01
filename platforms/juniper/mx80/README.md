# Juniper MX80 — Logical Systems and BGP Architecture Review

> **Publication status:** Sanitized architecture and review notes only. This page is not a device backup and contains no deployable configuration. The supplied source contained authentication hashes, addressing, peer details and operational identifiers, so the raw configuration is intentionally not published.

## Scope

This review is based on a Junos `set`-format configuration for a Juniper MX80 running a Junos 18.x release. It describes the configuration as supplied; it is not a live-device audit and does not prove current operational state.

The configuration contains four logical systems, extensive BGP policy, IPv4/IPv6 peering, logical-tunnel interconnects, firewall filters, policers, static routes and aggregate/discard routing.

## Architecture at a glance

| Area | Observed design |
|---|---|
| Logical systems | Four routing/service contexts: provider-facing, CDN, FNA and GGC roles |
| Interconnect | `lt-0/0/0` logical-tunnel units connect the master routing instance and logical systems, including LS-to-LS paths |
| Physical aggregation | `ae0` uses three 10G member interfaces with LACP; minimum-links is 1 |
| Routing | eBGP and iBGP are the dominant dynamic routing protocols; static routes are also present |
| Address families | IPv4 and IPv6 BGP/interface configuration |
| Policy controls | Import/export policy statements, prefix lists, firewall filters, policers and PBR |
| Monitoring/management | SSH, SNMP and a mirror-output interface are present in the source |

No OSPF or IS-IS configuration was identified in the supplied text. Do not infer that these protocols are absent from the live router or other configuration groups.

## Key technical review findings

These are review flags, not automatic change instructions. Validate intent and live state before changing production.

### 1. BGP peers with incomplete policy attachment — high priority

The supplied configuration includes individual BGP neighbors that appear to lack one or both of an explicit import/export policy. Examples include selected IPv4/IPv6 peers in the MAXHUB and client-facing groups.

On Junos, absent policy attachment can result in default BGP route handling rather than the intended explicit prefix control. This should be treated as a potential route-acceptance or route-advertisement exposure until verified.

**Review actions**
- Inventory every BGP neighbor and resolve its effective group-level and neighbor-level import/export policy.
- Confirm whether a missing direction is intentional.
- Apply explicit deny-by-default policies where appropriate, with narrowly scoped permitted prefixes.
- Check received, accepted and advertised routes before and after any change.

### 2. Logical-system route exchange policies — verify isolation intent

The master routing context references import policies for FNA and GGC routes. The corresponding policy statements contain deactivated terms followed by a default reject action.

If the intended design is to prevent those logical systems from injecting routes into the master table, this may be deliberate isolation. If route exchange is expected, the current active policy may prevent it.

**Review actions**
- Document the intended route-sharing matrix between the master table and each logical system.
- Check active policy terms, route table contents and BGP received/accepted route counts.
- Do not activate the disabled terms without confirming the security and routing implications.

### 3. PBR term ordering and overlapping match conditions — high priority

The source contains PBR terms that use the same source prefix-list but specify different next hops. In the displayed sequence, one term appears before another overlapping term.

Junos firewall filter terms are evaluated in order. A matching term's terminating action can prevent later terms from being evaluated. The precise effect depends on the complete term actions and live compiled configuration.

**Review actions**
- Confirm the actual term order on the router.
- Check whether the first matching term has a terminating action or uses `next term`.
- Confirm whether the later term is intended as failover, load sharing or a separate match.
- Test with representative source addresses and inspect filter counters before changing policy.

### 4. Broad route-policy acceptance — confirm intended feed scope

Some policies have a default accept after a limited set of explicit rejects, while another inbound policy appears to accept a broad IPv4 prefix range. These may be intentional for full-table or broad-feed peers, but they are not strict allow-lists.

**Review actions**
- Confirm the expected route feed from each peer.
- Compare accepted prefixes and prefix lengths against the provider/customer agreement.
- Prefer explicit permitted prefix-lists and maximum-prefix controls where supported and appropriate.
- Verify default-route handling separately from more-specific routes.

### 5. Primary/secondary path preference — verify symmetry

The configuration uses Local Preference values to prefer selected paths and uses MED and/or AS-path prepending in some outbound policies. Some prepend statements are deactivated, and the active metric behavior is not uniform across all primary/secondary policy pairs.

**Review actions**
- Build a per-service matrix of primary peer, backup peer, inbound Local Preference and outbound advertisement behavior.
- Confirm that inbound and outbound failover objectives match.
- Verify provider support and policy behavior for MED and AS-path prepending.
- Test failover and failback rather than assuming a configured preference guarantees the intended path.

### 6. RTBH signaling — upstream contract must be confirmed

An outbound RTBH policy appears to permit selected /32 host routes and set next-hop-self, with a default reject. A separate RTBH-related policy is defined but does not appear to be attached to a BGP group in the supplied text.

The source does not establish that the required upstream blackhole community or provider-specific signaling is configured.

**Review actions**
- Confirm the provider's documented RTBH community, next-hop and prefix-length requirements.
- Verify policy attachment and accepted route scope.
- Test only with provider-approved procedures and a controlled test prefix.

### 7. Management plane and time synchronization

The source disables the NTP process and does not show an NTP server configuration. SSH restrictions and SNMP client restrictions are present, but the supplied COPP-like filter appears to permit other protocol traffic by default and does not demonstrate comprehensive control-plane rate limiting.

**Review actions**
- Confirm the intended time source and whether time synchronization is provided elsewhere.
- Review SSH source restrictions and SNMP version/community security.
- Review control-plane protection against the platform's supported Junos feature set.
- Confirm logging, time accuracy and monitoring before relying on event timestamps.

## Design strengths visible in the source

- Logical-system segmentation separates multiple routing/service contexts on one platform.
- Logical-tunnel interfaces provide explicit inter-context connectivity.
- BGP import/export policies are used extensively.
- Primary/secondary routing intent is expressed through Local Preference and outbound attributes.
- Firewall filters and policers are used at selected service boundaries.
- Aggregate/discard routes and more-specific forwarding routes indicate deliberate route summarization/forwarding design.

These are observations about configuration structure, not claims that the live network is secure, optimal or currently healthy.

## Sanitization and publication controls

The raw source is deliberately excluded. Before any configuration excerpt is published, remove or consistently remap:

- Root and local-user authentication hashes, passwords, keys and tokens.
- SNMP communities and management allow-lists.
- Public/private IPv4 and IPv6 addresses, peer addresses and interface identifiers that reveal the real topology.
- Real ASNs, customer/provider names, hostnames, circuit IDs, descriptions and location labels where they identify an organization or service.
- Any comments, filenames or metadata that disclose internal operational details.

A safe example must use consistent documentation-only addressing and clearly labelled placeholder ASNs. Do not leave invalid strings such as `xxxx`, `AAAA` or `XX.XX.XX` in a purportedly executable configuration. This page intentionally does not claim that the source configuration has been transformed into a parseable lab configuration.

## Validation checklist

- [ ] Confirm device model and exact Junos release.
- [ ] Export and securely retain a fresh live configuration backup.
- [ ] Inventory all BGP neighbors and effective import/export policies.
- [ ] Review received, accepted and advertised route counts per peer.
- [ ] Verify logical-system route-sharing requirements.
- [ ] Check PBR filter term order, counters and next-hop reachability.
- [ ] Validate primary/backup behavior through controlled failover and failback.
- [ ] Confirm RTBH provider requirements and policy attachment.
- [ ] Verify NTP, SSH, SNMP, logging and control-plane protection.
- [ ] Use Juniper-supported commit check/commit confirmed procedures and a rollback plan.

## Important limitation

This is a static review of a supplied text export. It does not include device access, command execution, traffic testing, route-table inspection, commit validation or confirmation of the operational state. Findings should be treated as hypotheses to verify, not as authorization to change a production router.

---
*Prepared as a sanitized technical portfolio review. No customer configuration or live credentials are published.*
