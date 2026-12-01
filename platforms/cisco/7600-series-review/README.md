# Cisco Catalyst 7600 Series: Multi-VRF Edge Routing Review

## Overview

This folder contains a sanitized review of a Cisco 7600-series multi-VRF edge-routing runbook. It focuses on routed VLAN handoffs, Port-channel subinterfaces, static routes, per-VRF BGP, PBR, cache traffic steering, QoS and change safety.

The supplied source was a consolidated runbook containing original fragments and reconstructed examples, not a complete verified device backup. The exact chassis, supervisor, forwarding hardware and IOS release were not confirmed.

## Documents

- [Architecture and technical review](./design-review.md) — design patterns, P1/P2 findings, missing dependencies and safe-use boundaries.
- [Logical service flow](./topology-and-packet-flow.md) — conceptual packet path and design dependencies.
- [Pre-change and post-change checklist](./verification-and-rollback.md) — verification commands, change controls and rollback requirements.

## Main review points

- BGP advertisement cannot be confirmed without complete peer-group and outbound policy definitions.
- PBR cannot be validated without the full route-maps and referenced ACLs.
- Very small policer burst settings require hardware-specific review.
- A documented VLAN/service mapping exception makes generic templates unsafe without a per-service matrix.
- Migration cleanup and rollback must use the exact current and previous configuration.

## Safety

All customer/provider identities, addresses, ASNs, VLAN IDs and cache prefixes have been omitted or generalized. No raw configuration is published. No live router was accessed and no command was tested.

These documents are for portfolio demonstration, study and lab planning. They are not deployment-ready configuration.
