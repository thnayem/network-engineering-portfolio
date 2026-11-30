# Case Study: Multi-site NTTN Connectivity Operations

**Focus:** Enterprise WAN operations, provider coordination, fault isolation and service verification  
**Environment:** Multi-site enterprise connectivity  
**Disclosure:** Sanitized summary; no provider, site, circuit, addressing or contract details are published.

## Operational context

Multi-site connectivity depends on the transport provider, physical handoff, local network equipment, routing, and the applications using the link. A fault may originate in the provider transport, the customer handoff, an interface or VLAN, routing, or the destination service.

My operational experience includes working with multi-site NTTN connectivity, coordinating with service providers, following up on faults and service levels, and supporting network-side troubleshooting.

## Operational responsibilities

- Coordinate link activation, service changes, fault follow-up and maintenance with NTTN/provider teams.
- Work with internal network and site stakeholders to establish impact, ownership and next actions.
- Review the physical and logical handoff, interface state, VLAN, addressing, routing and end-to-end reachability.
- Use available monitoring and device counters to help isolate loss, errors, latency or reachability problems.
- Track provider updates and agreed response/restoration commitments.
- Verify service from the network side after restoration and communicate any remaining issues.

## Fault isolation and coordination workflow

1. **Establish impact:** Identify affected sites and services, start time, business impact, recent changes and the incident owner.
2. **Check the local handoff:** Review equipment power, interface state, optics where applicable, errors/discards, VLAN handoff and physical dependencies.
3. **Check Layer 3:** Verify addressing, gateway reachability, routing adjacency, route selection and the expected return path.
4. **Compare evidence:** Correlate local monitoring and device observations with provider updates. Request transport-side investigation when evidence points beyond the customer demarcation.
5. **Coordinate the incident:** Maintain a timestamped timeline, assigned actions, escalation status and next communication time in approved internal records.
6. **Verify restoration:** Test bidirectional reachability and critical service paths, review monitoring for stability, and record any remaining corrective actions.

A link or interface returning to an up state is not, by itself, proof that the affected service has recovered.

## Operational controls

- Follow approved change and maintenance windows.
- Preserve current configuration and a rollback path before planned changes.
- Avoid changing multiple network layers at once during fault isolation.
- Confirm service restoration rather than relying only on a provider's closure message.
- Keep actual circuit IDs, contracts, provider contacts and topology in access-controlled internal systems.

## Outcome, evidence and limitations

This case study documents the operational scope and a repeatable fault-isolation method. It intentionally does not claim a specific uptime improvement, restoration time or SLA percentage. The checks above are a workflow description, not a claim that every check was performed for every incident.

To strengthen this evidence when disclosure is approved, add:
- A redacted topology showing only fictional site labels and documentation-only IP ranges.
- Sanitized interface, routing-neighbor or monitoring output.
- A redacted incident/change timeline with verified timestamps.
- A measured result only when supported by approved records.

## Skills demonstrated

Enterprise WAN operations, NTTN/provider coordination, incident ownership, routing and switching troubleshooting, service verification, SLA follow-up, stakeholder communication and change discipline.

---

**A note on this documentation:** The technical work and experience behind these notes are mine. Some wording and the way I have organized the material have had AI assistance, mainly to make the writing clearer and save time. The examples, decisions and work described are not AI-generated. I check what I publish and stand behind it.
