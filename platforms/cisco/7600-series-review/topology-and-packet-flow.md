# Cisco 7600 Series: Logical Service Flow

## High-level logical model

```text
                    Upstream path A
                          |
                    +-----------+
                    | Cisco 7600|
                    | VRF-aware |
                    | edge      |
                    +-----------+
                          |
                    Port-channel
                          |
              802.1Q routed subinterfaces
                          |
          +---------------+----------------+
          |               |                |
       Internet         Cache/CDN        Other service
        VRF(s)            VRFs              VRFs
          |               |                |
     Static routes   PBR / prefix       Static routes
     and BGP policy  classification     and BGP policy
          |               |                |
          +---------------+----------------+
                          |
                  Downstream trunk
                          |
                    Core switch
                          |
                    Customer edge
```

This is a conceptual view of the patterns described in the supplied runbook, not a verified physical topology. It intentionally omits real provider identities, addresses, VLAN numbers, customer names and site details.

## Packet-handling stages

1. **Layer 2 handoff:** Confirm the Port-channel state, 802.1Q tag and downstream trunk allowance.
2. **VRF selection:** The routed subinterface places the packet into the service routing table.
3. **Ingress policy:** Where configured, PBR classifies selected traffic and may choose a policy next hop.
4. **Route lookup:** Traffic not policy-forwarded uses the relevant VRF routing table. Static routes and BGP-learned routes must be checked independently.
5. **Service steering:** Cache/CDN traffic may be matched by ACL/prefix groups and directed according to the PBR policy.
6. **Return path:** Validate reverse routing and stateful dependencies; a successful forward path alone is not enough.

## Design dependencies

- A VRF name on an interface does not prove that the intended route is present in that VRF.
- A static route does not prove that BGP advertises the prefix.
- A BGP neighbor statement does not prove that the peer is established or that routes pass outbound policy.
- A PBR attachment does not prove that its route-map matches traffic or that its next hop is reachable.
- A VLAN configured on the router is not useful if the downstream trunk does not carry it.
- A QoS policy attached to an interface does not prove the intended rate is achievable on the installed forwarding hardware.

## Validation boundary

The source did not provide a complete physical topology, complete BGP peer-group policy, full PBR route-map/ACL bodies, all QoS definitions or live device outputs. Therefore this page explains dependencies, not measured packet paths or confirmed service behavior.
