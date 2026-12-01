# Juniper MX480 Configuration Reference

## Overview

This directory contains a sanitized, source-derived Junos set-format configuration reference identified as a Juniper MX480 example. The supplied source reports Junos **18.2R3-S5.3**.

The example retains the broad configuration structure for logical systems, routed VLAN interfaces, aggregated Ethernet, BGP groups, routing policy, static routes, firewall filters, policers, and chassis interface settings.

## Files

- [Sanitized MX480 set-format configuration](./mx480-junos-18.2R3-S5.3.set.example)

## Sanitization and privacy

This is not the original device backup. Before publication:

- Authentication users, password hashes, console credentials, and BGP authentication keys were removed.
- IPv4 addresses were replaced with synthetic addresses from the 198.18.0.0/15 benchmarking range; the default route 0.0.0.0/0 was retained.
- Autonomous-system numbers were remapped to private lab ASNs.
- Hostname, interface descriptions, provider/customer/site labels, and identifiable policy/group name fragments were neutralized.

The address and ASN substitutions preserve syntax and some repeated-reference consistency, but **do not preserve the original addressing plan, subnet relationships, routing intent, or operational reachability**. This file is a documentation reference only and must not be loaded into a live router.

## Compatibility and validation

- Source-reported Junos release: 18.2R3-S5.3
- Device family: MX480, as identified for this portfolio entry
- The configuration has not been checked with Juniper commit-check, Juniper vLabs, or physical hardware.
- Some statements depend on installed FPC/PIC hardware, licenses, interface inventory, peer configuration, and feature support.
- Review each feature against the target platform and release before using it in an isolated lab.

## Scope notes

This file is a large configuration reference rather than a minimal deployment template. It contains multiple logical routing contexts and a number of source-derived policies. The sanitization intentionally avoids claiming that the resulting synthetic configuration is deployable or functionally equivalent to the source.

---
