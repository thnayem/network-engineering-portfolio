# Network Engineering Validation Register

This register separates hands-on production experience from independent lab validation, technical review and untested reference material. A procedure or command is not evidence that a test was executed.

## Status definitions

| Status | Meaning |
|---|---|
| Production experience (descriptive) | I have been involved in related operational work. This is not a claim that the public example reproduces a production configuration. |
| Lab tested | Executed in a named lab environment; record platform, release, date, method and observed result. |
| Reviewed | Reviewed for technical consistency, but not executed end-to-end. |
| Not yet validated | Documentation or proposed checks exist; execution evidence has not been recorded. |

## Current validation register

| Area / reference | Current status | Evidence available in this portfolio | What remains before claiming validation |
|---|---|---|---|
| Dual-ISP eBGP traffic engineering lab | Not yet validated in this register | Lab design and configuration guidance | Record actual router images/releases, test date, failover and route-selection observations |
| IKEv2 site-to-site IPsec lab | Not yet validated in this register | Lab walkthrough and verification guidance | Record negotiated IKE/IPsec state, traffic-selector checks and end-to-end traffic result |
| OSPF over GRE multi-site examples | Not yet validated in this register | Design notes and lab walkthrough | Record platform/release, tunnel state, adjacency, route installation and reachability observations |
| NTTN connectivity and DC/DR operations case studies | Production experience (descriptive) | Sanitized operational descriptions and checklists | Keep evidence private; add only a sanitized, authorized summary if shareable |
| Platform-specific vendor references | Not yet validated unless a page explicitly records execution | Model- and feature-oriented reference notes | Verify each command against the stated model and software release |

## Record a lab test

For each executed test, add a dated entry containing:

- **Reference:** page or feature tested
- **Environment:** vendor, model or virtual image, software release and relevant topology summary
- **Date:** when the test was run
- **Method:** short description of the test, including preconditions
- **Expected result:** what should happen
- **Observed result:** what actually happened
- **Evidence:** sanitized output, screenshot or test notes, with sensitive values removed
- **Limitations:** what was not tested or what differs from production

## Evidence and publication rules

- Do not publish employer configurations, real IP addresses, hostnames, credentials, customer/provider details or private topology.
- Do not describe a checklist as a completed test.
- Do not infer successful failover from interface state alone; verify routing and service reachability.
- State model and software release because feature support and command syntax vary.
- Keep raw evidence private where authorization or confidentiality is uncertain. Publish only a reviewed, sanitized summary.

_Last reviewed: 30 November 2026. This register is a documentation baseline, not a claim that the listed labs have already been executed._