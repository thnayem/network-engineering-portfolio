# Case Study: Data Centre and Disaster Recovery Connectivity Operations

**Focus:** DC/DR network connectivity, service coordination and maintenance verification  
**Environment:** Primary Data Centre and Disaster Recovery connectivity  
**Disclosure:** Sanitized summary; no facility, provider, rack, cross-connect, circuit, addressing or topology details are published.

## Operational context

Data Centre and Disaster Recovery services depend on reliable physical connectivity, correctly provisioned ports and bandwidth, cross-connects, routing, VPNs/tunnels, and coordination between facility, network, system and service teams.

My operational experience includes coordinating DC/DR connectivity requirements and maintenance activities involving ports, bandwidth, cross-connects, BGP/OSPF, VPNs and tunnels.

## Operational responsibilities

- Coordinate port, bandwidth, handoff and cross-connect requirements with relevant DC/DR and service-provider teams.
- Support routing and tunnel connectivity checks, including BGP, OSPF, VPN and GRE/IPsec-related paths where applicable.
- Work with network, system, application and facility stakeholders during planned maintenance and service incidents.
- Review service dependencies, maintenance impact, communication and rollback requirements.
- Perform or coordinate pre-change and post-change connectivity checks.

## Pre-change checks

1. Confirm the approved scope, affected services, stakeholders, maintenance window and change owner.
2. Record the baseline: port state, speed, optics where applicable, VLAN/handoff, interface counters and expected bandwidth.
3. Capture relevant routing state, advertised/received routes, next-hop reachability and return paths.
4. Check tunnel and VPN peer state, security associations and traffic counters where relevant.
5. Confirm the expected primary/backup path, dependencies, rollback trigger and recovery owner.

## Post-change verification

1. Re-check physical port and interface state, counters, VLAN/handoff and expected bandwidth.
2. Verify routing adjacencies, route advertisements, next-hop resolution and return paths.
3. Check tunnel/VPN peer state and traffic counters where relevant.
4. Test bidirectional reachability between the required DC/DR networks and approved service endpoints.
5. Confirm monitoring visibility and review for errors, loss or unexpected path changes.
6. Communicate verified results, outstanding risks and follow-up actions.
7. Store the change record, evidence and rollback notes in the organization's approved systems.

A successful link-level check does not establish application recovery. Application/service owners should confirm their own service-level checks where required.

## Risk and continuity controls

- Do not assume that a physically active link proves application-level service availability.
- Treat a DR path check and a full disaster-recovery exercise as different activities. Do not claim an RTO/RPO result or successful application failover unless an approved test record supports it.
- Confirm whether the planned activity is a connectivity test, a controlled path switch or a full service failover, and obtain the relevant service-owner approval.
- Check both directions and the expected primary/backup path.
- Confirm route filtering and failover behavior against the approved design.
- Coordinate facility-related work with the responsible DC/DR operations team.
- Do not make unapproved changes to production routing, security policy or cross-connects.
- Protect actual facility details, rack layouts, port maps and network diagrams.

## Outcome, evidence and limitations

This document describes operational responsibilities and a repeatable connectivity verification approach. It does not claim a particular DR test result, recovery time, uptime improvement or failover success rate. The checks listed here should not be interpreted as proof that a full DR exercise or application recovery was completed.

To add stronger proof, publish only approved and redacted material such as:
- A logical DC/DR diagram using fictional labels and documentation-only IP ranges.
- Sanitized BGP/OSPF neighbor and route verification.
- Redacted interface/tunnel status before and after a maintenance window.
- A change summary with verified checks and confirmed service-owner sign-off.
- Measured RTO/RPO or failover results only when supported by an approved test record.

## Skills demonstrated

Data Centre and DR connectivity coordination, routing operations, VPN/tunnel troubleshooting, vendor coordination, maintenance planning, risk awareness, service validation and stakeholder communication.

---

**Authorship and AI assistance:** The technical work, decisions, troubleshooting, lab activity and production experience described in this document are my own. I use AI as a practical writing and productivity aid for editing wording, organizing structure and preparing formal templates or disclaimers. AI does not replace or generate my technical skills, hands-on work or professional judgement. I review and take responsibility for what I publish.
