# OSPF Fundamentals to Advanced Enterprise Routing

**বাংলায় পড়তে চাইলে:** [বাংলা Beginner-to-Advanced ও Advanced Learning Guide পড়ুন](./ospf-fundamentals-enterprise-reference-bn.md)। বাংলা সংস্করণে সহজ ব্যাখ্যা, ধাপে ধাপে শেখার পথ এবং তিনটি Branch Office-সহ OSPF Topology Diagram রয়েছে।

**Technical reference | Multi-vendor configuration | Design | Verification | Troubleshooting**

This guide explains OSPF from first principles through enterprise design and fault isolation. It is written as a platform-aware reference for Cisco IOS, Juniper Junos, MikroTik RouterOS 6 and 7, and Huawei VRP.

> **Scope and safety:** All addresses, interface names, router IDs and topologies in this document are illustrative lab values. This is not a production configuration or a substitute for checking the exact device model, software release and feature support. Do not paste examples into a live network without reviewing dependencies, route policy, authentication, filtering and rollback.

## 1. OSPF at a glance

Open Shortest Path First (OSPF) is an open-standard link-state Interior Gateway Protocol (IGP). Routers in an OSPF domain exchange link-state information, build a Link-State Database (LSDB), and independently run the Shortest Path First (SPF) algorithm to calculate routes.

- OSPF runs directly over IP using **IP protocol 89**. It does not use TCP or UDP ports.
- OSPFv2 is commonly used for IPv4. OSPFv3 was designed for IPv6 and has address-family extensions that can also support IPv4.
- OSPF is classless and supports VLSM and CIDR.
- OSPF uses a cost metric; lower total path cost is preferred.
- OSPF supports hierarchical design using Areas, with Area 0 as the backbone.

### Why enterprises use OSPF

In a multi-site network, static routes can become difficult to maintain as links, branches and paths change. OSPF can learn topology changes dynamically, calculate alternate paths, support multi-vendor routing and reduce the need to maintain every remote prefix manually.

OSPF is an IGP, generally used within an organization or autonomous system. BGP is commonly used for inter-domain routing, ISP edge policy and larger-scale routing-policy control. The protocols solve different problems and can coexist.

## 2. How OSPF works

A simplified sequence:

1. Routers send Hello packets on OSPF-enabled interfaces.
2. Compatible routers discover one another and form neighbor relationships.
3. On links that require adjacency, routers synchronize database information.
4. LSAs are flooded within their defined scope.
5. Each router builds an LSDB for its Area.
6. SPF calculates the shortest-path tree.
7. Best OSPF routes are offered to the routing table, subject to route preference and other routing sources.

### OSPF packet types

| Type | Name | Purpose |
|---|---|---|
| 1 | Hello | Discover and maintain neighbors; support DR/BDR election |
| 2 | Database Description (DBD) | Summarize LSDB contents during synchronization |
| 3 | Link-State Request (LSR) | Request specific LSAs |
| 4 | Link-State Update (LSU) | Carry LSAs |
| 5 | Link-State Acknowledgment (LSAck) | Acknowledge reliable LSA flooding |

### Neighbor states

| State | Meaning |
|---|---|
| Down | No Hello has been received from the neighbor |
| Init | A Hello has been received, but it does not list this router's Router ID |
| 2-Way | Bidirectional Hello communication is confirmed |
| ExStart | Master/slave relationship and initial database exchange are negotiated |
| Exchange | DBD packets are exchanged |
| Loading | Missing or newer LSAs are requested and received |
| Full | Neighbor databases are synchronized |

On broadcast networks, two DROTHER routers can remain in **2-Way** with each other. This is normal; they generally form full adjacency with the DR and BDR, not with every other DROTHER.

### Router ID

The Router ID is a 32-bit identifier written in IPv4-address format. It identifies an OSPF router; it does not have to be a reachable interface address. Configure a unique, stable Router ID where possible. Duplicate Router IDs can cause confusing adjacency and LSDB behavior.

## 3. Areas and OSPF router roles

OSPF divides a large routing domain into Areas to limit LSA flooding and SPF scope. **Area 0** is the backbone. Normal non-backbone Areas should connect to Area 0, directly or through a valid virtual-link design.

| Role | Meaning |
|---|---|
| Internal Router | All OSPF interfaces belong to the same Area |
| Backbone Router | Has at least one interface in Area 0 |
| ABR | Connects multiple Areas and maintains Area-specific LSDBs |
| ASBR | Redistributes routes from another source into OSPF |

An ABR summarizes inter-area reachability using Type 3 LSAs. An ASBR introduces external routes into OSPF, commonly represented by Type 5 LSAs or Type 7 LSAs inside an NSSA.

## 4. DR and BDR election

On broadcast and NBMA network types, OSPF elects a Designated Router (DR) and Backup Designated Router (BDR) to reduce the number of adjacencies and organize LSA exchange.

Election order:
1. Highest eligible interface priority wins. The common default is 1; verify platform defaults.
2. If priorities tie, the highest Router ID wins.
3. The next eligible router becomes BDR.
4. Priority 0 makes an interface ineligible for DR/BDR election.

The election is non-preemptive: a router joining later with a higher priority does not automatically replace an existing DR. If the DR fails, the BDR normally takes over and a new BDR is elected. An OSPF process/interface reset or another event that restarts the election can also lead to a new election. Plan any reset carefully because it can interrupt adjacencies.

Cisco example:

```text
interface GigabitEthernet0/0
 ip ospf priority 100
```

DROTHER-to-DROTHER 2-Way state on a broadcast segment is expected and is not, by itself, a fault.

## 5. LSA types: what information is carried?

| Type | Name | High-level purpose |
|---|---|---|
| 1 | Router LSA | Describes a router's links within its Area |
| 2 | Network LSA | Describes routers attached to a multi-access segment; originated by the DR |
| 3 | Summary LSA | Advertises inter-area network reachability, originated by an ABR |
| 4 | ASBR Summary LSA | Describes how to reach an ASBR in another Area |
| 5 | AS External LSA | Advertises external routes throughout eligible areas |
| 6 | Group Membership LSA | MOSPF-related; not used in ordinary OSPF deployments |
| 7 | NSSA External LSA | Carries external routes originated inside an NSSA; may be translated to Type 5 by an ABR |

**Type 3 vs Type 4 example**

Suppose Area 10 contains network 192.168.20.0/24 and Area 20 needs to learn reachability to that network through Area 0. An ABR advertises inter-area network reachability using a Type 3 LSA.

Separately, suppose an ASBR is located in Area 10 and redistributes external routes. An Area 20 router may need reachability information toward that ASBR. The ABR uses a Type 4 LSA to describe how to reach the ASBR. Type 3 is about inter-area network reachability; Type 4 is about reachability to an ASBR.

## 6. OSPF Area types: Normal, Stub, NSSA and variants

Area types control which LSA types are allowed or originated. Exact configuration syntax and some behaviors vary by vendor and release. All routers in an Area must have compatible Area-type settings.

### Normal Area
Supports ordinary intra-area and inter-area routing and can receive external Type 5 LSAs.

### Stub Area
A Stub Area does not receive Type 5 external LSAs. The ABR normally injects a default route so routers inside the Stub Area can reach destinations outside it. Stub Areas cannot contain an ASBR that redistributes external routes into that Area.

**Use case:** A branch has a simple path toward the corporate core and does not need the full external routing table.

### Totally Stubby Area
A vendor extension that suppresses more inter-area summary information, typically leaving a default route as the principal path out of the Area. Totally Stubby Area configuration differs by vendor; for example, Cisco uses the `no-summary` keyword on the ABR-side Area configuration. Do not assume every vendor implements the exact same behavior or terminology.

### NSSA (Not-So-Stubby Area)
An NSSA combines Stub-like external-LSA restrictions with the ability to introduce external routes locally.

- External routes redistributed by an ASBR inside the NSSA are represented as Type 7 LSAs.
- An NSSA ABR can translate eligible Type 7 LSAs into Type 5 LSAs for the rest of the OSPF domain.
- Type 5 LSAs from outside are not flooded into the NSSA.
- Default-route behavior and Type 7 translation controls should be checked against the platform implementation.

**Use case:** A branch or regional site should not receive all external LSAs, but a local router still needs to redistribute a limited external route into OSPF.

### Totally NSSA
A vendor-specific extension of NSSA behavior that also suppresses inter-area summaries and typically uses a default route for destinations outside the Area. Cisco commonly uses `no-summary` with NSSA configuration. Validate exact behavior and syntax on the target platform.

### Quick comparison

| Area type | Type 5 from outside | Local external redistribution | Inter-area summaries |
|---|---|---|---|
| Normal | Allowed | Allowed | Allowed |
| Stub | Blocked | Not supported as an Area ASBR | Allowed |
| Totally Stubby | Blocked | Not supported | Generally suppressed; default route used |
| NSSA | Blocked | Type 7 | Allowed |
| Totally NSSA | Blocked | Type 7 | Generally suppressed; default-route behavior |

## 7. OSPF Virtual Link

A virtual link is a logical OSPF connection used to connect a partitioned backbone through a transit Area. It can also connect an Area that is not directly attached to Area 0 to the backbone, when the design meets OSPF requirements.

Key conditions:
- The virtual link is configured between two ABRs.
- Both ABRs must have OSPF reachability through the same transit Area.
- The transit Area cannot be a Stub Area.
- The transit Area must have a working route between the ABRs.
- The virtual link logically extends Area 0; it is not a generic IP tunnel.

Use virtual links sparingly. They can help restore backbone continuity during migration or repair, but a clean topology with direct Area 0 connectivity is usually easier to operate.

## 8. OSPF cost and path selection

OSPF selects the path with the lowest cumulative cost. Cost is often derived from reference bandwidth divided by interface bandwidth, but the exact default and calculation are platform-specific.

### Cisco reference-bandwidth gotcha

Cisco IOS commonly uses a 100 Mbps default reference bandwidth. With that default, fast interfaces such as 100 Mbps, 1 Gbps and 10 Gbps can all end up with cost 1. This can make links with very different capacities appear equal from OSPF's perspective.

Example adjustment:

```text
router ospf 1
 auto-cost reference-bandwidth 100000
```

This sets the reference bandwidth to 100,000 Mbps (100 Gbps). Under the common Cisco calculation, 1 Gbps then has cost 100 and 10 Gbps cost 10. Apply a consistent reference bandwidth across the OSPF domain. This is Cisco-specific behavior; Juniper and MikroTik defaults and configuration methods differ.

Manual Cisco interface cost:

```text
interface GigabitEthernet0/0
 ip ospf cost 50
```

### ECMP

When multiple paths have the same OSPF cost, a router may install multiple equal-cost routes (ECMP), subject to platform limits and configuration. Verify the actual forwarding behavior and hashing method on the device.

## 9. OSPF network types

| Network type | Typical environment | DR/BDR |
|---|---|---|
| Broadcast | Ethernet multi-access | Yes |
| Point-to-Point | Direct router-to-router link | No |
| NBMA | Non-broadcast multi-access networks | Usually yes; platform-specific neighbor handling |
| Point-to-Multipoint | Hub-and-spoke or emulated multi-point links | No |

Both ends of a link must use compatible OSPF network types and timers. A mismatch can prevent adjacency or create unexpected behavior. Do not choose a network type solely to make a neighbor come up; confirm the actual Layer 2/Layer 3 topology.

## 10. OSPFv2 and OSPFv3

| Topic | OSPFv2 | OSPFv3 |
|---|---|---|
| Original address-family focus | IPv4 | IPv6 |
| IP protocol | 89 | 89 |
| Router ID | 32-bit | 32-bit |
| Neighbor discovery | IPv4 multicast | IPv6 link-local multicast |
| Common multicast groups | 224.0.0.5 and 224.0.0.6 | FF02::5 and FF02::6 |
| Address-family support | IPv4 | IPv6; extensions also support IPv4 AF |

OSPFv3 uses IPv6 link-local addresses for neighbor communication on a link. The Router ID remains a 32-bit value written in dotted-decimal format. OSPFv3 separates topology information from addressing details in its LSA design and supports multiple instances on a link through Instance ID.

Multicast:
- `224.0.0.5`: All OSPF routers.
- `224.0.0.6`: OSPF DRs and BDRs.
- `FF02::5`: All OSPFv3 routers.
- `FF02::6`: OSPFv3 DRs and BDRs.

OSPFv3 authentication and security options differ from OSPFv2 and depend on implementation and extensions. Verify the supported mechanism and release documentation rather than assuming a single universal command.

## 11. Route redistribution, default routes and summarization

Redistribution imports routes from another routing source into OSPF. Common sources include connected, static, BGP and another IGP.

Design safeguards:
- Redistribute only the required prefixes.
- Use prefix filters or route policies.
- Set and document metric and external route type (E1/E2) intentionally.
- Avoid uncontrolled mutual redistribution between protocols.
- Prevent routing loops with tags, policy and clear ownership.
- Verify the resulting external LSAs and installed routes.

An ASBR may originate a default route into OSPF when the platform and configuration permit it. Cisco IOS example:

```text
router ospf 1
 default-information originate
```

This example normally requires a default route in the routing table unless the platform-specific `always` option is used. Understand the operational impact before advertising a default.

ABR summarization can reduce inter-area routing information. ASBR external summarization is separate and platform-dependent. Summarize only when the address plan supports it and the summary will not hide a real reachability failure.

## 12. Authentication and operational security

Use the authentication method supported by the platform and release, and configure compatible settings on all neighbors on the link. Protect management access, restrict routing protocol exposure to trusted links, and use control-plane protection where supported.

Do not publish:
- Real production router IDs if they reveal internal addressing plans.
- Public or private management IPs, customer prefixes or provider details.
- Authentication keys, passwords, shared secrets or raw device backups.
- Unredacted topology diagrams or screenshots.


### 12.1 Authentication types and what the password does

OSPF authentication is a shared-key mechanism used to reject OSPF packets that do not pass the configured authentication check. It helps prevent an unauthorized device on a link from forming an adjacency or injecting routing information. It does **not** encrypt OSPF packets or replace interface filtering, control-plane protection, or secure management access.

For OSPFv2, the commonly encountered authentication modes are:

| Mode | What it does | Security note |
|---|---|---|
| Null (Type 0) | No authentication | Default on many platforms unless configured otherwise |
| Simple / Plain-text (Type 1) | Carries the password in the OSPF packet | Not secure; a packet capture can expose the password |
| Cryptographic (Type 2) | Uses a keyed digest to validate the packet | Prefer a modern supported HMAC algorithm; legacy MD5 should not be the first choice |

**MD5 is not encryption.** It is a legacy keyed-digest mechanism and should be treated as compatibility support where stronger algorithms are unavailable. Prefer HMAC-SHA-256 or another currently supported strong algorithm when both peers and the platform release support it. Algorithm availability is vendor-, model-, and release-dependent.

Authentication can be configured at area or interface level depending on the vendor. The effective authentication type, key/secret and key identifier must be compatible on the two ends of each OSPF link. On shared multi-access segments, every participating router must use compatible settings.

### 12.2 Multi-vendor configuration examples

The following examples use illustrative secrets only. Replace the interface, key ID and secret with your approved values. Configure the matching method and secret on the peer before enabling authentication on a live adjacency. These examples are for OSPFv2; OSPFv3 authentication is implementation-dependent and is covered separately below.

**Cisco IOS / IOS XE — MD5 (legacy compatibility example)**

```cisco
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 LabOnly-ChangeMe
```

Where supported, Cisco IOS/IOS XE can use a key chain with a cryptographic algorithm instead of the legacy MD5 interface key. Check the exact platform and release command reference before deploying HMAC-SHA authentication.

**Juniper Junos — MD5**

```junos
set protocols ospf area 0.0.0.0 interface ge-0/0/0.0 authentication md5 1 key "LabOnly-ChangeMe"
```

Commit the configuration and apply the matching key ID and secret to the peer. Junos also supports key-chain-based options on supported releases; HMAC-SHA2 support is platform/release-specific.

**MikroTik RouterOS 6 — MD5**

```routeros
/routing ospf interface
add interface=ether1 authentication=md5 authentication-key="LabOnly-ChangeMe" authentication-key-id=1
```

RouterOS 6 uses the legacy `/routing ospf interface` menu and property names. Check the exact 6.x release and existing interface entries before adding or changing a row.

**MikroTik RouterOS 7 — HMAC-SHA-256**

```routeros
/routing ospf interface-template
add interfaces=ether1 area=backbone auth=sha256 auth-id=1 auth-key="LabOnly-ChangeMe"
```

RouterOS 7 uses interface templates. The current RouterOS documentation lists SHA-1 and SHA-2 HMAC options as well as MD5; choose a supported modern option and match `auth`, `auth-id` and `auth-key` on the peer.

**Huawei VRP — HMAC-SHA-256**

Interface-level example:

```text
system-view
interface 10GE1/0/1
 ospf authentication-mode hmac-sha256 1 cipher LabOnly-ChangeMe
commit
```

Huawei command support and syntax vary by product family and VRP release. Some platforms support the same authentication at OSPF area level; use the command reference for the exact device. Prefer `cipher` rather than storing a plain-text secret where the platform supports it.

### 12.3 Verification and troubleshooting

| Platform | Useful verification |
|---|---|
| Cisco IOS / IOS XE | `show ip ospf interface GigabitEthernet0/0` |
| Juniper Junos | `show ospf interface` and `show configuration protocols ospf` |
| MikroTik RouterOS 6 | `/routing ospf interface print detail` |
| MikroTik RouterOS 7 | `/routing ospf interface print detail` and `/routing ospf interface-template print detail` |
| Huawei VRP | `display ospf interface` and `display current-configuration` |

If a neighbor does not form after enabling authentication, check:

1. Both ends use the same authentication family/mode (for example, MD5 is not interchangeable with HMAC-SHA-256).
2. The shared secret is identical and has not been mistyped or truncated.
3. The key ID matches where the selected method uses a key ID.
4. Authentication is enabled at the intended scope (area or interface), with no conflicting override.
5. The interface is actually participating in the expected OSPF process, area and address family.
6. Logs and interface-level OSPF details show no authentication failure.

A mismatch can cause OSPF packets to be discarded and the adjacency to fail or expire. Do not troubleshoot it by disabling authentication on a production link without an approved change and rollback plan.

### 12.4 Key handling and OSPFv3 notes

- Use a unique, strong secret for each routing domain or link group; do not reuse administrator passwords.
- Store secrets in an approved password/secret manager and restrict who can read device configurations and backups.
- Never publish real keys in GitHub, screenshots, support tickets or chat. Use placeholders in documentation.
- Plan key rotation. If the platform supports overlapping keys/key chains, coordinate key IDs and activation times on all peers to avoid an adjacency outage.
- OSPF authentication provides packet authentication/integrity, not confidentiality. Use IPsec or another appropriate secure transport when confidentiality is required.
- OSPFv3 security is not identical across vendors. Depending on the implementation and feature set, authentication may use IPsec or OSPFv3 Authentication Trailer mechanisms. Do not copy OSPFv2 commands into OSPFv3; verify the exact platform and release documentation.

**References:** [Cisco OSPF authentication command reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/command/iro-cr-book/m_ospf-a1.html) · [Juniper: Configuring OSPF Authentication](https://www.juniper.net/documentation/us/en/software/junos/ospf/topics/topic-map/configuring-ospf-authentication.html) · [MikroTik: OSPF](https://help.mikrotik.com/docs/spaces/ROS/pages/331612216/routing%20ospf) · [Huawei: OSPF authentication troubleshooting and configuration](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ce/en/content/ce/12_edesk_dc_fail_to_establish_ospf_peer/edesk_dc_fail_to_establish_ospf_peer_edesk004.html)

## 13. Multi-vendor configuration examples

These examples use a simple lab:

- Router ID: `1.1.1.1`
- Router-to-router link: `10.10.10.0/30`
- Local LAN: `192.168.10.0/24`
- Backbone Area: `0`
- Router link: point-to-point
- LAN interface: passive
- Huawei example platform: VRP command-line syntax (confirm feature support on the exact product and release)

Each vendor snippet represents a separate, independent router. Do not combine them unchanged in one lab; assign unique IP addresses and Router IDs to every device. Use the actual interface names and IP addresses in your lab. These are illustrative snippets; verify syntax and feature support for the exact release.

### Cisco IOS

```text
interface GigabitEthernet0/0
 description ROUTER-TO-ROUTER
 ip address 10.10.10.1 255.255.255.252
 ip ospf 1 area 0
 ip ospf network point-to-point

interface GigabitEthernet0/1
 description LOCAL-LAN
 ip address 192.168.10.1 255.255.255.0
 ip ospf 1 area 0

router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/1
```

Alternative network-statement style:

```text
router ospf 1
 router-id 1.1.1.1
 network 10.10.10.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/1
```

The Cisco `network` command does not directly advertise a prefix as a standalone route statement. It matches interface IP addresses against the wildcard range, enables OSPF on matching interfaces and assigns those interfaces to the specified Area. The connected network on the matched interface can then be advertised according to OSPF rules and any applicable filtering.

A wildcard mask is the inverse of a subnet mask:
- /30 subnet mask 255.255.255.252 → wildcard 0.0.0.3
- /24 subnet mask 255.255.255.0 → wildcard 0.0.0.255

A LAN-facing interface is commonly passive: its connected prefix can be advertised, but OSPF Hellos are not sent out that interface.

### Juniper Junos

Illustrative configuration using a point-to-point router link and passive LAN interface:

```text
set interfaces ge-0/0/0 unit 0 family inet address 10.10.10.2/30
set interfaces ge-0/0/1 unit 0 family inet address 192.168.10.1/24

set routing-options router-id 1.1.1.2
set protocols ospf area 0.0.0.0 interface ge-0/0/0.0 interface-type p2p
set protocols ospf area 0.0.0.0 interface ge-0/0/1.0 passive
```

Junos configuration hierarchy and interface naming vary by platform. Review candidate configuration, commit checks and rollback behavior before applying changes.

### MikroTik RouterOS 6

```routeros
# Set the default OSPF instance Router ID
/routing ospf instance
set [find default=yes] router-id=1.1.1.3

# Enable OSPF for the router link and local LAN
/routing ospf network
add network=10.10.10.0/30 area=backbone
add network=192.168.10.0/24 area=backbone

# Set interface-specific behavior
/routing ospf interface
add interface=ether1 network-type=point-to-point
add interface=bridge-lan passive=yes
```

RouterOS 6 uses the OSPF `network` menu to select networks and the OSPF `interface` menu for interface-specific settings. Confirm that the selected networks match the intended interfaces and that the Area exists. The exact configuration may need adjustment for an existing instance or non-default Area naming.

### MikroTik RouterOS 7

```routeros
/routing ospf instance
add name=ospf-v2 version=2 router-id=1.1.1.4

/routing ospf area
add name=backbone instance=ospf-v2 area-id=0.0.0.0

/routing ospf interface-template
add interfaces=ether1 area=backbone type=ptp
add interfaces=bridge-lan area=backbone passive
```

RouterOS 7 uses interface templates. Here, `ether1` is the point-to-point router link and `bridge-lan` is passive. RouterOS 6 and 7 are not syntax-compatible. Verify the installed RouterOS release and current OSPF instance/area configuration before adapting the example.

### Huawei VRP

Illustrative Huawei VRP configuration using the same lab addressing plan. Huawei OSPF is enabled under the OSPF process and Area view with a wildcard mask. The point-to-point network type is configured on the interface. The `silent-interface` command suppresses OSPF packets on the LAN-facing interface while allowing its eligible network to be advertised; verify this behavior against the target VRP release and design.

```text
system-view

ospf 1 router-id 1.1.1.5
 area 0.0.0.0
  network 10.10.10.0 0.0.0.3
  network 192.168.10.0 0.0.0.255
 silent-interface GigabitEthernet0/0/1

interface GigabitEthernet0/0/0
 description ROUTER-TO-ROUTER
 ip address 10.10.10.2 255.255.255.252
 ospf network-type p2p

interface GigabitEthernet0/0/1
 description LOCAL-LAN
 ip address 192.168.10.1 255.255.255.0
```

In this example, `GigabitEthernet0/0/0` is the router link and `GigabitEthernet0/0/1` is the passive LAN. Replace interface names and addressing with the actual lab values. Huawei product families and VRP releases can differ in supported commands and configuration behavior; validate with the device command reference and `display current-configuration` before adapting.

### Multi-vendor interoperability checklist

- Same Area ID on the link.
- Compatible network type.
- Matching Hello and Dead intervals.
- Matching authentication configuration.
- Compatible MTU and ability to complete database exchange.
- Unique Router IDs.
- Compatible stub/NSSA Area settings.
- Compatible address family and interface addressing.
- No ACL/firewall rule unintentionally blocking IP protocol 89 or required multicast.
- On Huawei VRP, confirm the OSPF process, Area network statements and interface-level network type are applied to the intended interfaces.

## 14. Multi-Vendor OSPF Troubleshooting Playbook

This section is an operational fault-isolation guide for Cisco IOS, Juniper Junos, MikroTik RouterOS 6 and 7, and Huawei VRP. Huawei command availability and output can vary by product family and VRP release. The goal is to identify the failed stage before changing configuration. Use the same sequence on both ends of a link and compare the actual operational values, not only the saved configuration.

> **Troubleshooting discipline:** Capture interface state, neighbor output, OSPF interface details, LSDB and routing-table evidence before making a change. Change one variable at a time. Avoid clearing the OSPF process as a first response because it can interrupt every adjacency on that device.

### 14.1 Layered troubleshooting sequence

1. **Physical / L2:** Interface up, correct VLAN or bridge, no excessive errors, drops or flaps.
2. **IP / underlay:** Correct address and prefix, expected peer reachability, correct VRF/routing instance, no unintended ACL or firewall block.
3. **OSPF enabled:** The intended interface is actually participating in the correct OSPF process and Area. Check passive-interface settings.
4. **Hello compatibility:** Compare Area ID, Area type/options, Hello and Dead intervals, authentication, network type, subnet/mask where applicable, and address family.
5. **Neighbor state:** Identify the exact state and the packet-exchange stage where progress stops.
6. **Database synchronization:** Inspect DBD exchange, LSDB contents, LSA age/sequence and retransmissions.
7. **Route calculation / RIB:** Confirm the required LSA exists, the prefix is eligible, and OSPF wins route selection.
8. **Forwarding / application:** Verify next hop, outgoing interface, recursive resolution, firewall policy and end-to-end application reachability.

### 14.2 OSPF parameters: what they mean and what to compare

| Parameter | What it controls | Must it match? | Typical mismatch symptom / diagnostic clue |
|---|---|---|---|
| Router ID | Unique 32-bit identity of an OSPF router | Must be unique in the OSPF domain | Duplicate IDs can cause ignored Hellos, unstable or confusing LSDB/neighbor behavior |
| Area ID | Area in which the interface participates | Yes, on the shared link | Neighbor does not progress beyond discovery; inspect interface Area on both ends |
| Area type / Options | Normal, Stub, NSSA capability flags and permitted LSA behavior | Compatible Area-wide | Hello/options mismatch, adjacency rejection, or missing external/inter-area routes |
| Address family | OSPFv2 IPv4 or OSPFv3 address-family context | Must be compatible | No expected neighbor or route even though another OSPF family is active |
| Hello interval | How often Hello packets are sent | Yes, on a shared network | Neighbor is not accepted; Hello/dead mismatch indication or no stable adjacency |
| Dead interval | How long without valid Hellos before declaring neighbor down | Yes, on a shared network | Neighbor repeatedly expires; dead timer mismatch or missed Hellos |
| Authentication type / key / key ID | Validates OSPF packets | Authentication mode and credentials must be compatible; key-ID behavior is implementation-specific | Authentication errors, dropped Hellos, or no adjacency |
| Network type | Defines OSPF behavior: broadcast, P2P, NBMA, P2MP | Must be behaviorally compatible | Unexpected DR/BDR election, 2-Way state, or no adjacency |
| Subnet / mask | Identifies the shared IPv4 network on network types that check the mask | Normally same shared subnet/mask for broadcast/NBMA; P2P behavior differs | Hello rejected or neighbor absent due to network/mask mismatch |
| Interface MTU | Maximum IP packet size supported by the interface | Must permit successful DBD exchange; exact equality is not a universal Hello requirement | Common cause of ExStart/Exchange stuck state |
| Interface priority | DR/BDR election preference on broadcast/NBMA | No; it is an election input | Unexpected DR/BDR role; priority 0 means ineligible |
| Interface cost | OSPF metric contributed by an interface | No; values influence path selection | Neighbor is Full but traffic follows an unexpected path |
| Passive interface | Advertises eligible connected network without sending OSPF Hellos on that interface | Must reflect the intended topology | LAN prefix missing if not included; no neighbor if transit interface is passive |
| Retransmit interval | Wait before retransmitting an unacknowledged LSA | Not generally required to match as a Hello parameter | Repeated LSA retransmissions can indicate loss, congestion or MTU/adjacency issues |
| SPF / LSA throttling | Controls calculation and LSA origination pacing | Not a neighbor-forming parameter | Delayed convergence or repeated topology-change processing |
| BFD | Faster failure detection independent of normal Hello timer | Must be configured compatibly on both peers | BFD session down can bring OSPF adjacency down even when interface remains up |
| IP protocol 89 / multicast | Carries OSPF directly over IP and supports Hello discovery | Must be permitted by the underlay/security policy | No Hellos received; packet capture or counters show protocol/multicast filtering |

**Important distinctions**

- Hello and Dead intervals must match on a shared network. Defaults are commonly 10/40 seconds on broadcast and point-to-point links, but NBMA defaults and platform behavior can differ.
- Network type is not a text string that must be identical in every conceivable topology; the two ends must have compatible OSPF network behavior. For a normal Ethernet multi-access segment, use a consistent broadcast design. For a direct router-to-router link, point-to-point is often appropriate.
- MTU mismatch is most visibly associated with neighbors stuck in ExStart or Exchange during DBD negotiation. Do not reflexively configure an MTU-ignore workaround; first confirm the real path MTU and encapsulation overhead.
- DR/BDR priority is not expected to match. It is an election preference, not a neighbor compatibility parameter.
- Cost is not expected to match between ends. It is a local metric input and can intentionally be asymmetric.
- Router IDs must be unique, but they do not need to be in the same subnet as the OSPF interface.
- A passive LAN interface should normally still contribute its connected prefix to OSPF when included in the process/Area, but it will not form neighbors on that interface.

### 14.3 Neighbor state: symptom-to-cause map

| Observed state | What has happened | What to investigate next |
|---|---|---|
| No neighbor / Down | No valid Hello relationship is visible | OSPF enabled on correct interface, link/VLAN, IP protocol 89, multicast, ACL/firewall, interface address, Area and passive setting |
| Init | A Hello was received, but the local Router ID is not listed in the neighbor's Hello | One-way traffic, return path, multicast filtering, peer interface or control-plane filtering |
| 2-Way | Bidirectional Hello exchange exists | Normal between DROTHER routers on broadcast networks; otherwise check DR/BDR and network-type expectations |
| ExStart | Routers are negotiating DBD master/slave and initial sequence | MTU, duplicate Router ID, DBD negotiation, packet loss, unstable link |
| Exchange | DBD summaries are being exchanged | MTU, DBD retransmissions/sequence, packet loss, CPU/control-plane load |
| Loading | Missing LSAs are being requested | LSR/LSU delivery, missing or stale LSAs, retransmission queue, packet loss |
| Full | LSDB synchronization is complete | If route is missing, inspect LSA scope/type, Area boundaries, filters, summarization, route preference and RIB/FIB |

A Full adjacency proves database synchronization with that neighbor; it does **not** prove that every expected prefix is being originated, flooded, accepted into the routing table or forwarded correctly.

### 14.4 Cross-vendor command map

Use these commands to perform equivalent checks. Some command keywords and output fields vary by hardware family and software release.

| Diagnostic task | Cisco IOS | Juniper Junos | RouterOS 6 | RouterOS 7 | Huawei VRP |
|---|---|---|---|---|---|
| OSPF process / router ID | `show ip ospf` | `show ospf overview` | `/routing ospf instance print detail` | `/routing ospf instance print detail` | `display ospf` |
| OSPF interface parameters | `show ip ospf interface` | `show ospf interface detail` | `/routing ospf interface print detail` | `/routing ospf interface print detail` | `display ospf interface` |
| Neighbor state | `show ip ospf neighbor detail` | `show ospf neighbor detail` | `/routing ospf neighbor print detail` | `/routing ospf neighbor print detail` | `display ospf peer` |
| LSDB / LSA | `show ip ospf database` | `show ospf database` | `/routing ospf lsa print detail` | `/routing ospf lsa print detail` | `display ospf lsdb` |
| OSPF routes | `show ip route ospf` | `show route protocol ospf` | `/ip route print where ospf` | `/routing route print where protocol=ospf` | `display ospf routing` / `display ip routing-table protocol ospf` |
| Interface state / counters | `show interfaces <interface>` | `show interfaces <interface> extensive` | `/interface print stats` | `/interface print stats` | `display interface <interface>` |
| Routing protocol configuration | `show running-config \| section router ospf` | `show configuration protocols ospf` | `/routing ospf export` | `/routing ospf export` | `display current-configuration` (inspect OSPF and interface sections) |
| Logs | `show logging` | `show log messages` | `/log print` | `/log print` | `display logbuffer` |

RouterOS route filters and print selectors can differ by release. If a filtered route command returns no result, inspect the full route table and confirm the route's protocol/flags instead of assuming OSPF has no route.

### 14.5 Cisco IOS: focused diagnostic sequence

```text
show ip interface brief
show interfaces <interface>
show ip ospf
show ip ospf interface <interface>
show ip ospf neighbor detail
show ip ospf database
show ip route ospf
show ip protocols
show access-lists
show logging
```

Interpretation:
- `show ip ospf interface`: confirm process, Area, network type, cost, timers, authentication, priority and interface state.
- `show ip ospf neighbor detail`: confirm neighbor Router ID, state, dead timer and adjacency details.
- `show ip ospf database`: confirm the expected Router/Network/Summary/External LSAs exist.
- `show ip route ospf`: confirm OSPF routes are installed; compare administrative distance and competing routes if an expected prefix is absent.
- `show interfaces`: inspect MTU, errors, drops and link transitions.

### 14.6 Juniper Junos: focused diagnostic sequence

```text
show interfaces terse
show interfaces <interface> extensive
show ospf overview
show ospf interface detail
show ospf neighbor detail
show ospf database extensive
show route protocol ospf
show configuration protocols ospf | display set
show log messages | match OSPF
```

Interpretation:
- `show ospf interface detail`: check Area, interface type, timers, state, DR/BDR and interface parameters.
- `show ospf neighbor detail`: check neighbor state and adjacency progress.
- `show ospf database extensive`: inspect LSA origin, type, sequence, age and contents.
- `show route protocol ospf`: check routes learned through OSPF; use `show route <prefix> detail` to inspect route preference and next-hop resolution.
- Junos uses candidate configuration and commit semantics. Validate changes with `commit check`; use a planned confirmed commit/rollback strategy where appropriate.

### 14.7 MikroTik RouterOS 6: focused diagnostic sequence

```routeros
/interface print detail
/interface ethernet print stats
/ip address print detail
/ip firewall filter print
/routing ospf instance print detail
/routing ospf area print detail
/routing ospf network print detail
/routing ospf interface print detail
/routing ospf neighbor print detail
/routing ospf lsa print detail
/ip route print detail
/log print where topics~"ospf"
```

Interpretation:
- RouterOS 6 selects participating interfaces through `/routing ospf network` entries. Confirm the network statement covers the intended interface address and Area.
- Inspect `/routing ospf interface print detail` for interface-specific network type, timers, cost, priority, authentication and passive behavior.
- Inspect neighbor state and LSA output before changing the OSPF instance.
- Check firewall input rules for IP protocol 89 and the required OSPF multicast traffic on the relevant interfaces.

### 14.8 MikroTik RouterOS 7: focused diagnostic sequence

```routeros
/interface print detail
/interface ethernet print stats
/ip address print detail
/ip firewall filter print
/routing ospf instance print detail
/routing ospf area print detail
/routing ospf interface-template print detail
/routing ospf interface print detail
/routing ospf neighbor print detail
/routing ospf lsa print detail
/routing route print detail
/log print where topics~"ospf"
```

Interpretation:
- RouterOS 7 uses `/routing ospf interface-template` to select interfaces and apply Area/interface behavior. Confirm the correct instance and Area are referenced.
- Check the dynamically created OSPF interface and neighbor state, not only the template.
- Verify the OSPF route in the routing table and confirm it is active/selected. A learned route may exist but lose selection to a route with a better preference.
- Review firewall input policy for IP protocol 89 and multicast handling.

### 14.9 Huawei VRP: focused diagnostic sequence

```text
display ospf
display ospf peer
display ospf interface
display ospf lsdb
display ospf routing
display ip routing-table protocol ospf
display interface GigabitEthernet0/0/0
display current-configuration
display logbuffer
```

Use the commands in user view unless the device reference specifies otherwise. Optional process IDs and output keywords vary by release; check `display ospf ?` on the target device.

Interpretation:
- `display ospf peer`: inspect neighbor Router ID, state, interface and dead timer. A broadcast DROTHER-to-DROTHER 2-Way relationship can be normal.
- `display ospf interface`: verify Area, network type, timers, cost, priority, authentication and interface state.
- `display ospf lsdb`: inspect LSA type, Link State ID, advertising Router ID, sequence and age; compare the relevant Area and LSA scope.
- `display ospf routing` and `display ip routing-table protocol ospf`: compare OSPF-calculated paths with routes installed in the IP routing table.
- `display interface`: check physical state, MTU and interface errors. Use the exact interface name on the device.
- `display current-configuration`: confirm the effective OSPF process, Area network statements, silent-interface settings and interface-level OSPF commands.

### 14.10 Common fault scenarios and practical isolation

**Case A: No neighbor appears**

1. Confirm both interfaces are operational and in the intended VLAN/L2 segment.
2. Verify IP address/prefix and OSPF is enabled on the correct interface.
3. Confirm the interface is not passive.
4. Check Area ID, address family, authentication, Hello/Dead intervals and Area-type options.
5. Check firewall/ACL and packet counters for IP protocol 89.
6. On broadcast networks, verify multicast to 224.0.0.5 is not being blocked.

**Case B: Neighbor stuck in Init**

1. Confirm Hellos are received in both directions.
2. Verify the peer's Hello lists the local Router ID.
3. Inspect ACLs, multicast filtering, asymmetric L2 paths and control-plane policing.
4. Check for duplicate Router IDs and unexpected interface selection.

**Case C: Neighbor stuck in ExStart / Exchange**

1. Compare interface MTU and actual encapsulation/path MTU.
2. Inspect DBD retransmissions and interface packet drops.
3. Check duplicate Router IDs.
4. Confirm stable link and compatible network type.
5. Do not apply an MTU-ignore option until the real MTU issue and its impact are understood.

**Case D: Neighbor is Full, but a prefix is missing**

1. Confirm the origin router has the prefix in its routing table and the correct interface is participating in OSPF.
2. Confirm passive-interface behavior is intentional and the prefix is included.
3. Inspect the LSDB on the origin router and downstream router.
4. Identify the expected LSA type: Type 1/2 intra-area, Type 3 inter-area, Type 5 external or Type 7 NSSA external.
5. Check ABR/ASBR role, Area type, summarization, route filters and redistribution policy.
6. Check route preference/administrative distance, competing static/BGP routes and next-hop resolution.

**Case E: Route exists, but traffic fails**

1. Confirm the selected route and next hop in the RIB.
2. Verify recursive next-hop resolution and the actual FIB/forwarding entry.
3. Test each hop in both directions; check asymmetric routing.
4. Inspect ACL/firewall, NAT, policy routing, VRF, MTU/fragmentation and return path.
5. OSPF reachability does not automatically guarantee application reachability.

**Case F: Adjacency flaps intermittently**

1. Check physical errors, optic levels, interface resets and L2 events.
2. Compare Hello/Dead timers and CPU/control-plane utilization.
3. Inspect multicast loss, congestion, policing and firewall counters.
4. Check BFD state if BFD is enabled.
5. Review logs and timestamps across both peers; correlate the first event rather than only the final neighbor-down message.

### 14.11 Packet-level verification

OSPF runs directly over IP as protocol 89. It does not use TCP/UDP port 89.

Common OSPFv2 multicast destinations:
- `224.0.0.5`: All OSPF routers.
- `224.0.0.6`: All DR routers.

Common OSPFv3 multicast destinations:
- `FF02::5`: All OSPFv3 routers.
- `FF02::6`: All OSPFv3 DR routers.

A packet capture can establish whether Hellos are sent, whether they arrive at the peer, and whether DBD/LSR/LSU/LSAck exchange progresses. Capture on both ends when possible. A Hello visible on one side but absent on the other points toward an L2, multicast, ACL or underlay issue; a Hello received but rejected points toward parameter compatibility or protocol validation.

### 14.12 Change, validation and rollback checklist

Before change:
- Record both ends' interface, OSPF, neighbor and route outputs.
- Save configuration and identify the exact affected adjacency/Area.
- Confirm the maintenance scope, dependencies and rollback command/plan.
- Change one parameter at a time; avoid simultaneous timer, network-type and MTU changes.

After change:
- Confirm neighbor reaches the expected state (normally Full, except expected DROTHER-to-DROTHER 2-Way).
- Confirm LSDB synchronization and expected LSA presence.
- Confirm route installation, next hop and forwarding path.
- Test application reachability and failover/restoration.
- Record the root cause, evidence, corrective action and software versions.

**Never mark a command sequence as lab-tested or production-verified unless it has actually been executed on the stated platform and release.**

## 15. OSPF over GRE and GRE over IPsec: multi-vendor design

OSPF can run across a GRE tunnel because GRE provides a logical point-to-point IP link between tunnel endpoints. OSPF packets travel inside GRE. OSPF is IP protocol 89; GRE is IP protocol 47 and has no TCP/UDP port.

GRE over IPsec adds confidentiality, integrity and peer authentication to the GRE transport. In a common design, GRE carries multicast OSPF Hellos and routing traffic, while IPsec protects GRE packets between the underlay endpoints. Route-based IPsec using a virtual tunnel interface is a different design; multicast OSPF support depends on platform and tunnel mode.

### 15.1 Reference topology

All addresses are documentation-only examples:

| Item | Site A | Site B |
|---|---|---|
| Underlay endpoint | 198.51.100.10 | 203.0.113.20 |
| GRE tunnel address | 10.255.0.1/30 | 10.255.0.2/30 |
| OSPF Router ID | 1.1.1.10 | 2.2.2.20 |
| OSPF Area | 0.0.0.0 | 0.0.0.0 |

The tunnel addresses form the OSPF point-to-point link. The public endpoint addresses belong to the underlay. Do not use these documentation ranges as real endpoints.

### 15.2 Deployment sequence

1. **Underlay:** Verify each endpoint can reach the remote public endpoint using the intended route and source address. Check upstream NAT and firewall policy.
2. **GRE:** Configure tunnel source, destination and tunnel IP addresses. Confirm the GRE interface is operational and the remote tunnel IP is reachable.
3. **IPsec protection:** Protect GRE transport between the correct endpoint addresses. Verify IKE/IPsec security associations, selectors/proxy IDs, peer identity and packet counters.
4. **MTU/MSS:** Account for GRE, IPsec, NAT-T and outer IP overhead. Measure path MTU; set tunnel MTU and TCP MSS from design/measurement, not guesswork.
5. **OSPF:** Enable OSPF on the tunnel interface, normally point-to-point for a true two-endpoint GRE link. Match Area, address family, Hello/Dead timers and authentication. Keep the public WAN interface out of OSPF unless deliberately required.
6. **Route validation:** Verify neighbor state, LSDB, OSPF routes, selected RIB route, FIB/forwarding and return path.
7. **Resilience:** Test tunnel loss, IPsec rekey, underlay failover, OSPF reconvergence and restoration.

Do not configure OSPF on the public WAN interface merely because GRE/IPsec uses it. In this design, the OSPF adjacency forms over the tunnel subnet, not the public endpoint subnet.

### 15.3 Multi-vendor implementation and verification map

These are implementation patterns and diagnostic commands, not copy/paste production configurations. Exact syntax and feature support depend on model and software release.

| Platform | Tunnel / IPsec implementation pattern | Useful verification commands |
|---|---|---|
| Cisco IOS / IOS XE | Tunnel interface with source/destination and tunnel IP; IPsec profile can protect GRE using tunnel protection where supported | show interface Tunnel; show ip ospf interface; show ip ospf neighbor; show crypto ikev2 sa; show crypto ipsec sa |
| Juniper Junos | GRE interface commonly uses gr-; route-based IPsec commonly uses st0, which is distinct from a GRE interface. GRE protection/binding is platform-specific | show interfaces gr- extensive; show ospf interface; show ospf neighbor detail; show security ike security-associations; show security ipsec security-associations |
| MikroTik RouterOS 6 | GRE interface plus IPsec policy/peer protecting GRE protocol 47; NAT-T may be used when NAT is detected | /interface gre print detail; /ip ipsec active-peers print; /ip ipsec installed-sa print; /routing ospf interface print detail; /routing ospf neighbor print detail |
| MikroTik RouterOS 7 | GRE interface plus IPsec peer/identity/profile and policy protecting GRE; validate selectors and installed SAs | /interface gre print detail; /ip ipsec active-peers print; /ip ipsec installed-sa print; /routing ospf interface print detail; /routing ospf neighbor print detail |
| Huawei VRP | GRE tunnel interface and IPsec policy/profile binding; command hierarchy and supported protection methods vary across AR, NetEngine and CloudEngine families | display interface Tunnel; display ospf interface; display ospf peer; display ike sa; display ipsec sa |

**Platform caution:** Junos st0 route-based IPsec and a gr- GRE interface are different constructs. Do not assume multicast OSPF is supported over every IPsec virtual interface. Huawei VRP feature support varies across product families and releases. RouterOS 6 and 7 configuration menus differ. Confirm the exact target model, release and supported topology before implementation.

### 15.4 OSPF point-to-point IP mistakes and NAT

For a numbered IPv4 GRE point-to-point tunnel, both tunnel addresses must be unique and belong to the intended tunnel subnet. Example: Site A 10.255.0.1/30 and Site B 10.255.0.2/30 share 10.255.0.0/30.

Common mistakes include:
- Wrong tunnel IP or prefix length, duplicate tunnel IP, or endpoints configured from different tunnel subnets.
- OSPF enabled on the physical WAN instead of the GRE/tunnel interface.
- Area, address family, authentication or Hello/Dead mismatch.
- Tunnel source/destination recursively resolved through the tunnel itself.
- NAT unintentionally translating GRE outer packets or IPsec-protected traffic.
- NAT translating branch-to-HQ overlay traffic so the remote site sees an unexpected source and its return route or security policy no longer matches.

**Important NAT distinction:** An interface IP address is not itself NAT. NAT translates packets that traverse a NAT function. OSPF packets generated by a router for a directly connected neighbor are control-plane traffic and are not normally translated by an ordinary transit source-NAT rule. However, a NAT device between GRE/IPsec endpoints can translate the outer endpoint traffic; a broad or incorrectly ordered NAT rule can also translate user traffic crossing the router. A generic masquerade rule is not an OSPF fix.

If NAT exists between GRE endpoints:
- Prefer stable, reachable endpoint addresses and explicit NAT exemption/identity rules for traffic that must remain untranslated.
- Confirm the GRE outer source and destination seen by the remote endpoint.
- For IPsec, verify peer identity, IKE negotiation, selectors/proxy IDs, NAT-T and SA counters. IKE commonly uses UDP 500; NAT-T commonly uses UDP 4500. GRE is IP protocol 47, not a port.
- Ensure IPsec protects the actual GRE endpoint pair and that NAT exemption/order is correct for the platform.
- Confirm return traffic follows the intended security/NAT path.

### 15.5 NAT, wrong P2P IP and access-impact scenarios

| Scenario | Possible impact | Evidence to collect |
|---|---|---|
| Wrong tunnel P2P IP/prefix | Tunnel may be Up but OSPF Hellos are not accepted; neighbor may stay Down/Init or peer may appear off-link | Tunnel IP/prefix, connected route, Hello source/destination, OSPF interface detail |
| Wrong OSPF network statement/interface | Tunnel is Up but OSPF is not enabled on it, or wrong Area is used | OSPF interface list, process/Area configuration, capture on tunnel |
| NAT translates GRE outer traffic | GRE may fail or become one-way; remote endpoint may not recognize the translated source | Underlay capture, GRE protocol 47 counters, NAT translations, tunnel counters |
| NAT changes IPsec-protected traffic | IKE may establish but selectors/data SAs may not match; protected GRE packets may fail | IKE/IPsec SAs, selectors, encapsulation/decapsulation counters, NAT table |
| NAT translates branch LAN traffic toward HQ | OSPF can remain Full, but HQ sees an unexpected source; return routing, ACLs or application access may fail | Capture before/after NAT, NAT counters, remote route and ACL |
| Broad masquerade catches inter-site traffic | Branch-to-HQ traffic may be source-translated, breaking expected policy or return path | NAT rule order/hit counters, route lookup, captures in both directions |
| Incorrect default route or redistribution | Management, Internet or internal traffic can follow the wrong next hop; a site or device may become unreachable | RIB/FIB before/after, default-route origin, route policy/tags, out-of-band access |

**Can a wrong NAT or routing change block access completely? Yes.** A broad NAT rule, wrong default route, route leak, incorrect redistribution or firewall policy can break management and user traffic even while the OSPF neighbor remains Full. A remote change can lock the administrator out of the router or isolate a branch. Use an approved maintenance window, out-of-band/console access where possible, configuration backup, timed rollback/safe mode if supported, and a tested recovery plan. Never experiment with broad NAT, default-route or redistribution changes on a live branch.

### 15.6 Tunnel/OSPF is Up, but traffic does not pass

A tunnel interface Up and OSPF neighbor Full prove only that the tunnel interface and OSPF adjacency are functioning at their respective layers. They do not prove IPsec data-plane forwarding or application reachability.

Troubleshoot in this order:

1. **IPsec data plane:** Generate test traffic and check encapsulation/decapsulation counters. If counters do not increment, inspect selectors, policy binding, routing into the tunnel and firewall.
2. **Route selection:** Confirm the destination prefix exists in the LSDB, is installed/selected in the RIB, and appears in the FIB. Check competing static/BGP routes, route preference/distance and policy.
3. **Return path:** Confirm the remote site has a route back to the original source. Check asymmetric routing and policy-based routing.
4. **NAT:** Confirm inter-site traffic is exempt from unintended source NAT. Compare packet source addresses before and after NAT on both sites.
5. **Firewall/ACL:** Check forward/transit policy, input/control-plane policy, security zones and counters in both directions. Permitting OSPF does not automatically permit user traffic.
6. **MTU/fragmentation:** GRE and IPsec add encapsulation overhead. Small pings may work while larger packets or applications stall. Test with DF/packet-size probes where supported; inspect fragmentation and PMTUD; set MTU/MSS based on measurement.
7. **Application layer:** Verify DNS, service ports, server host firewall, gateway and application health after network forwarding is proven.

Use a test matrix: tunnel endpoint reachability, tunnel peer IP, remote LAN gateway, remote host and application port. Test both directions and record source, destination, packet size and result.

### 15.7 Multi-vendor fault-isolation command checklist

| What to verify | Cisco IOS | Juniper Junos | MikroTik RouterOS 6/7 | Huawei VRP |
|---|---|---|---|---|
| Tunnel interface | show interface Tunnel | show interfaces gr- extensive | /interface gre print detail | display interface Tunnel |
| OSPF over tunnel | show ip ospf interface Tunnel | show ospf interface detail | /routing ospf interface print detail | display ospf interface |
| OSPF neighbor / LSDB | show ip ospf neighbor detail; show ip ospf database | show ospf neighbor detail; show ospf database extensive | /routing ospf neighbor print detail; /routing ospf lsa print detail | display ospf peer; display ospf lsdb |
| IKE / IPsec | show crypto ikev2 sa; show crypto ipsec sa | show security ike security-associations; show security ipsec security-associations | /ip ipsec active-peers print; /ip ipsec installed-sa print | display ike sa; display ipsec sa |
| NAT / policy | show ip nat translations; show ip nat statistics; show access-lists | show security flow session; inspect NAT/security policies | /ip firewall nat print stats; /ip firewall filter print stats | display nat session; inspect ACL/security policy and NAT configuration |
| Routes / forwarding | show ip route prefix; show ip cef prefix | show route prefix detail | /ip route print detail (ROS6); /routing route print detail (ROS7) | display ip routing-table prefix |

Some command variants are release- and feature-dependent. Use CLI help and the target platform command reference; do not assume a command available on one Huawei family or Junos platform exists unchanged on another.

### 15.8 Safe change and rollback checklist

Before change:
- Save/export the current configuration and capture tunnel, IKE/IPsec, OSPF, route, NAT and firewall state.
- Confirm out-of-band/console access or an approved rollback timer/safe mode.
- Verify the underlay route to the remote public endpoint does not recurse through GRE/IPsec.
- Record existing NAT rule order, selectors, route preferences and default route.
- Change one layer at a time: underlay, GRE, IPsec, OSPF, then user-traffic policy.

After change:
- Confirm GRE endpoint reachability and tunnel counters.
- Confirm IKE/IPsec SAs are established and data counters increment in both directions.
- Confirm OSPF reaches the expected state and LSDB contains required prefixes.
- Confirm selected routes, next hops and return routes.
- Test small and large packets, both directions, representative applications and management access.
- Verify failover, rekey and rollback behavior.
- Document platform/model/software release and whether the configuration was lab-tested.

**Never apply broad NAT, route redistribution, default-route or firewall changes remotely without a verified recovery path.**
## 16. Design and change-management considerations

- Keep Area 0 contiguous and design Area boundaries intentionally.
- Use Stub/NSSA only when the routing requirements fit their LSA restrictions.
- Avoid unnecessary virtual links; treat them as a constrained design mechanism.
- Use summarization only when address allocation supports safe aggregation.
- Control redistribution with explicit route policy and prefix filters.
- Standardize reference bandwidth and document metric policy.
- Use stable unique Router IDs.
- Monitor neighbor changes, route churn, CPU, interface errors and convergence.
- Before a change: capture a baseline, back up configuration, document scope and dependencies, prepare rollback, obtain an approved window and define post-change validation.
- After a change: verify neighbors, LSDB, routing table, forwarding path and application reachability.

## 17. Static routing, OSPF and BGP: choosing the tool

| Protocol / method | Typical role | Strength |
|---|---|---|
| Static routing | Small or tightly controlled paths | Predictable and simple |
| OSPF | Internal enterprise routing | Dynamic topology learning and fast path recalculation |
| BGP | Inter-domain and policy-driven routing | Scalable policy control and path selection |

The choice depends on topology, scale, operational capability, convergence requirements and routing-policy needs. A network may use all three.

## 18. Lab learning checklist

- Build a two-router point-to-point OSPFv2 adjacency.
- Add a passive LAN and confirm its prefix is advertised.
- Observe Hello, DBD, LSR, LSU and LSAck behavior.
- Build a three-router broadcast segment and identify DR, BDR and DROTHER states.
- Create two Areas connected through Area 0.
- Compare Normal, Stub, Totally Stubby, NSSA and Totally NSSA behavior.
- Observe Type 3, Type 4, Type 5 and Type 7 LSAs in the LSDB.
- Test a virtual link in an isolated lab.
- Change cost and verify path selection and ECMP.
- Configure OSPFv3 for IPv6 and verify link-local neighbor formation.
- Redistribute a controlled lab prefix and filter it.
- Intentionally introduce a network-type, timer or MTU mismatch and document the symptoms.
- Test OSPF across GRE and GRE over IPsec in a lab.
- Intentionally configure an incorrect GRE point-to-point tunnel IP/prefix and document OSPF symptoms.
- Test NAT exemption and an intentionally broad NAT rule between tunnel endpoints; verify GRE/IPsec and overlay traffic behavior.
- Test the case where GRE and OSPF are Up/Full but IPsec data counters, routes, return path, firewall or MTU prevent application traffic.
- Practice a safe rollback for a route/NAT change that could remove remote management access.

## 19. Documentation standard

Every published lab or troubleshooting note should include:
- Objective and topology.
- Platform, model and exact software release.
- Addressing plan and sanitized interface names.
- Prerequisites and assumptions.
- Configuration steps.
- Verification commands and expected observations.
- Failure scenario, symptoms and root cause.
- Corrective action and rollback.
- Test status: planned, lab-tested or production-verified.

Do not label an example as tested unless it was actually run on the stated platform and release.

---

**Engineering principle:** A good Network Engineer does not just configure routing. They understand why a route exists, how it was learned, which LSAs support it, and what happens when the path fails.

---

## Authorship

The technical knowledge, configuration patterns and troubleshooting approaches shared in this repository are based on my own experience, study and understanding of vendor documentation and engineering guidelines. I take responsibility for the content I publish.


---

## Appendix — Automatic OSPF Router ID Selection

### 1. What happens when you do not configure a Router ID?

Every OSPF process needs a 32-bit Router ID. If an administrator does not set one explicitly, the operating system may select an identifier from the router's configured interface addresses. The selection order is **vendor-specific**. Do not assume every platform prefers the highest IP address or always prefers a loopback.

A Router ID is an identifier, not necessarily an address that must be reachable. A dedicated, stable loopback address is commonly used as the manually configured Router ID.

### 2. Vendor comparison

| Platform | Automatic selection when no explicit Router ID is configured |
|---|---|
| Cisco IOS / IOS XE | Prefer a loopback address. If multiple loopbacks exist, choose the highest loopback IP. If there is no loopback, choose the highest eligible interface IP. The selected ID is established when the OSPF process initializes. |
| Juniper Junos | By default, use the lowest configured physical interface IP. If a loopback is configured, use its address; if multiple loopbacks exist, use the lowest loopback IP. An explicitly configured routing-options router-id overrides automatic selection. |
| Huawei VRP | Prefer the highest IP among loopback interfaces. If no loopback exists, use the highest IP among other interfaces. After OSPF has selected an ID, it generally retains it until the Router ID is reconfigured and the OSPF process is restarted. Confirm exact behavior on the target VRP release. |
| MikroTik RouterOS 7 | The default OSPF instance uses the main routing identity unless another ID is specified. RouterOS dynamically derives that identity from router IP addresses; the default main selection uses the highest available IP in the main routing context. The /routing/id menu allows selection policies such as lowest, only-active and only-loopback. |
| MikroTik RouterOS 6 | If the OSPF instance Router ID is left unset, RouterOS derives it from a local router address. Do not assume Cisco-style loopback-first selection. Behavior and available controls differ from RouterOS 7; explicitly set the Router ID for predictable operation. |

**Important:** The table describes documented platform behavior, not a universal OSPF rule. Check the exact software release and configuration. RouterOS 6 and RouterOS 7 use different configuration models.

### 3. Worked example

Assume a router has these IPv4 addresses:

| Interface | Address |
|---|---|
| Loopback0 | 10.10.10.10/32 |
| Loopback1 | 10.10.10.20/32 |
| Ethernet0/0 | 192.0.2.2/30 |
| Ethernet0/1 | 198.51.100.2/30 |

With no manually configured Router ID, the expected selection under the documented rules is:

- **Cisco IOS:** 10.10.10.20 — highest loopback address.
- **Juniper Junos:** 10.10.10.10 — lowest loopback address.
- **Huawei VRP:** 10.10.10.20 — highest loopback address.
- **MikroTik RouterOS 7:** depends on the active /routing/id selection policy. With the default main dynamic selection, the highest eligible address may be selected; do not assume loopback preference. Inspect the selected dynamic ID.
- **MikroTik RouterOS 6:** inspect the OSPF instance's selected Router ID; configure it explicitly rather than relying on an assumed loopback preference.

This example demonstrates why an engineer must not memorize one vendor's selection order and apply it to every platform.

### 4. How to configure a stable Router ID

Use a unique, stable identifier for each router. A dedicated loopback address is a common choice, but the Router ID still needs to be explicitly configured in the routing protocol or routing identity.

**Cisco IOS / IOS XE**

    interface Loopback0
     ip address 10.10.10.10 255.255.255.255
    !
    router ospf 1
     router-id 10.10.10.10

Verify:

    show ip ospf
    show ip interface brief

**Juniper Junos**

    set interfaces lo0 unit 0 family inet address 10.10.10.10/32
    set routing-options router-id 10.10.10.10

Verify:

    show configuration routing-options router-id
    show ospf overview

**MikroTik RouterOS 6**

    /interface bridge
    add name=loopback
    /ip address
    add address=10.10.10.10/32 interface=loopback
    /routing ospf instance
    set [find default=yes] router-id=10.10.10.10

Verify:

    /routing ospf instance print detail
    /routing ospf neighbor print detail

**MikroTik RouterOS 7**

    /interface bridge
    add name=loopback
    /ip address
    add address=10.10.10.10/32 interface=loopback
    /routing ospf instance
    set [find name=ospf-v2] router-id=10.10.10.10

Verify:

    /routing/id/print detail
    /routing ospf instance print detail
    /routing ospf neighbor print detail

The OSPF instance name in the example must match the instance that exists on the router. If using the default dynamic identity intentionally, inspect /routing/id/print detail and confirm which address was selected.

**Huawei VRP**

    system-view
    interface LoopBack0
     ip address 10.10.10.10 255.255.255.255
    quit
    ospf 1 router-id 10.10.10.10

Verify:

    display ospf brief
    display current-configuration | include ospf

Huawei command availability and output can vary by VRP product and release. Verify the syntax on the target device.

### 5. Operational considerations

- Router IDs must be unique within the OSPF routing domain. Duplicate IDs can cause LSDB and adjacency problems.
- Prefer a stable loopback address over a transit-interface address for the Router ID.
- A loopback address does not automatically become the Router ID on every vendor. Configure the Router ID explicitly.
- Changing a Router ID on a running router can require an OSPF process restart or a platform-specific refresh. This may reset adjacencies and trigger LSA changes. Plan the change, check vendor guidance, use an approved window and prepare rollback.
- Do not confuse the Router ID with the interface address used as the OSPF neighbor transport address.
- Do not confuse Router ID selection with DR/BDR election. Router ID is only the tie-breaker after OSPF interface priority in the DR/BDR election.

### 6. NOC verification checklist

1. Identify the configured OSPF Router ID from the OSPF process/instance output.
2. Check whether it was explicitly configured or dynamically selected.
3. If dynamic, inspect the platform's selection policy and eligible interface addresses.
4. Check for duplicate Router IDs in the OSPF domain.
5. Confirm the ID is stable and documented.
6. Before changing it, assess adjacency impact and prepare a rollback plan.

**Engineering recommendation:** For enterprise networks, explicitly configure a unique Router ID, preferably using a dedicated loopback address. Automatic selection is useful for learning and simple labs, but it can produce unexpected identity changes when interface addresses or platform settings change.
