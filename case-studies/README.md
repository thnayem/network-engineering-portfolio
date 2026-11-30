# Network Infrastructure Case Studies

This section presents selected examples of enterprise WAN operations, data centre connectivity, routing and network troubleshooting.

The documents are organized by evidence type so readers can distinguish operational experience from independent lab examples.

## 1. Enterprise WAN Operations

**Multi-site NTTN Connectivity Operations**

Focus areas:
- Provider coordination and fault escalation
- Physical and logical handoff checks
- Routing and end-to-end reachability
- Incident tracking and restoration verification

[Read the case study](./multi-site-nttn-connectivity.md)

**Evidence type:** Sanitized production-experience summary.

## 2. Data Centre and Disaster Recovery

**Data Centre and Disaster Recovery Connectivity Operations**

Focus areas:
- Port, bandwidth and cross-connect coordination
- BGP, OSPF and VPN/tunnel connectivity checks
- Maintenance planning and change coordination
- Pre-change and post-change validation

[Read the case study](./dc-dr-connectivity-operations.md)

**Evidence type:** Sanitized operational-experience summary.

## 3. Routing and Overlay Networking

**OSPF over GRE for Multi-site Connectivity**

Focus areas:
- IP underlay and GRE overlay
- OSPF adjacency and route exchange
- MTU, routing policy and return-path checks
- Troubleshooting and operational risk controls

[Read the case study](./ospf-over-gre-multisite-routing.md)

**Evidence type:** Sanitized production-experience summary.

## 4. Independent Technical Lab

**OSPF over GRE: Complete Two-Router Lab Walkthrough**

Includes:
- Fictional topology and documentation-only IP addressing
- Cisco IOS-style configuration examples
- Underlay, GRE and OSPF verification
- Troubleshooting decision table
- MTU considerations and rollback planning

[Read the lab walkthrough](./ospf-over-gre-lab-walkthrough.md)

**Evidence type:** Independent lab/demo reference. Do not treat it as proof of a production configuration or physical-device test.

## Evidence and Disclosure

These documents describe operational experience, technical methods and independent examples. They do not publish employer configurations, internal network diagrams, customer information, credentials, provider records or confidential operational data.

Verification commands describe how a condition can be checked. They do not mean that a test was executed unless an actual result and test environment are recorded.

Measured performance, uptime, restoration time and failover results will only be included when supported by verifiable evidence and approved for disclosure.

---

**Authorship and AI assistance:** The operational experience, technical decisions and lab activity described are my own. I use AI as a writing and productivity aid for editing and organizing documentation. I review the technical content and take responsibility for what I publish.
