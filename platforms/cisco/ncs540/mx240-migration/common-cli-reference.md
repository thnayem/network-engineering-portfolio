# Common CLI Reference — Juniper MX240 and Cisco NCS 540

This is a practical command reference for common configuration operations. Confirm syntax on the device's exact software release before using it in production.

## 1. Enter and leave configuration mode

| Task | Juniper Junos | Cisco IOS XR |
|---|---|---|
| Enter configuration | `configure` | `configure` |
| Return to operational mode | `exit` / `quit` | `end` |
| Show active configuration | `show configuration` | `show running-config` |
| Show configuration as set commands | `show configuration | display set | no-more` | `show running-config` |

## 2. Add configuration

### Juniper

Junos commonly uses explicit `set` commands:

```text
configure
set interfaces ae0 unit 100 description CORE-MGMT
set interfaces ae0 unit 100 vlan-id 100
set interfaces ae0 unit 100 family inet address 192.0.2.1/30
show | compare
commit check
commit
```

### Cisco IOS XR

IOS XR uses hierarchical configuration:

```text
configure
interface Bundle-Ether10.100
 description CORE-MGMT
 encapsulation dot1q 100
 ipv4 address 192.0.2.1 255.255.255.252
commit
```

## 3. Remove configuration

### Juniper

Use `delete` for the exact hierarchy or statement:

```text
configure
delete interfaces ae0 unit 100 description
show | compare
commit check
commit
```

### Cisco IOS XR

Use `no` before the exact command in the relevant configuration hierarchy:

```text
configure
interface Bundle-Ether10.100
 no description
commit
```

To remove the entire subinterface, use the parent-level negation:

```text
configure
no interface Bundle-Ether10.100
commit
```

Be precise: removing a parent object can remove all child configuration.

## 4. Search / include / match configuration

| Purpose | Juniper Junos | Cisco IOS XR |
|---|---|---|
| Find a text string | `show configuration | match CORE1` | `show running-config | include CORE1` |
| Show a hierarchy/section | `show configuration interfaces ae0` | `show running-config interface Bundle-Ether10` |
| Display set-style lines | `show configuration | display set | match CORE1` | `show running-config | include CORE1` |
| Show BGP configuration | `show configuration protocols bgp` | `show running-config router bgp` |
| Show policy configuration | `show configuration policy-options` | `show running-config route-policy` |
| Show VRF configuration | `show configuration routing-instances` | `show running-config vrf` |

IOS XR pipe filters commonly include `include`, `exclude`, `begin` and `section`. Junos commonly uses `match`, `except`, `find` and `display set`.

Examples:

```text
! IOS XR
show running-config | include neighbor
show running-config | include prefix-set
show running-config | section router bgp
show running-config | begin router bgp

! Juniper
show configuration | match neighbor
show configuration | match prefix-list
show configuration protocols bgp
show configuration | display set | match policy-statement
```

## 5. Compare pending changes

| Task | Juniper Junos | Cisco IOS XR |
|---|---|---|
| Show candidate diff | `show | compare` | `show configuration` |
| Validate candidate | `commit check` | `commit check` |
| Commit | `commit` | `commit` |

## 6. Confirmed commit and rollback timer

**The timer units differ.**

### Juniper — timer is in minutes

```text
commit confirmed 5
```

This commits provisionally and automatically rolls back unless confirmed with a normal `commit` before the timer expires.

### Cisco IOS XR — timer is in seconds

```text
commit confirmed 300
```

This is a 300-second (5-minute) confirmed commit. If the change is good, issue:

```text
commit
```

before the timer expires. Confirmed-commit behavior and supported options can vary by IOS XR release; verify locally before a remote change.

## 7. BGP verification

### Cisco IOS XR

```text
show bgp ipv4 unicast summary
show bgp ipv4 unicast neighbors <PEER-IP>
show bgp ipv4 unicast neighbors <PEER-IP> routes
show bgp ipv4 unicast neighbors <PEER-IP> advertised-routes
show bgp vrf <VRF-NAME> ipv4 unicast summary
show bgp vrf <VRF-NAME> ipv4 unicast neighbors <PEER-IP> routes
```

### Juniper

```text
show bgp summary
show bgp neighbor <PEER-IP>
show route receive-protocol bgp <PEER-IP>
show route advertising-protocol bgp <PEER-IP>
show route table <ROUTING-INSTANCE>.inet.0
```

## 8. Routing-table verification

### Cisco IOS XR

```text
show route ipv4 unicast
show route <PREFIX>
show route vrf <VRF-NAME> ipv4
show cef ipv4 <PREFIX>
```

### Juniper

```text
show route
show route <PREFIX>
show route table <ROUTING-INSTANCE>.inet.0
show route forwarding-table destination <PREFIX>
```

## 9. Interface and LACP verification

### Cisco IOS XR

```text
show interfaces brief
show interfaces Bundle-Ether10
show bundle
show lacp
show running-config interface Bundle-Ether10
```

### Juniper

```text
show interfaces terse
show interfaces ae0 extensive
show lacp interfaces
show configuration interfaces ae0
```

## 10. Prefix matching translation

| Juniper route-filter | Meaning | IOS XR prefix-set concept |
|---|---|---|
| `exact` | Exact prefix and prefix length | Exact prefix entry |
| `longer` | More-specific routes, excluding exact route | Use a suitable `ge` range above the base length |
| `orlonger` | Exact route plus all more-specific routes | Base prefix with `le 32` for IPv4 |
| `prefix-length-range /29-/32` | Match prefix lengths /29 through /32 | `ge 29 le 32` when the base prefix permits it |

Example Juniper:

```text
set policy-options policy-statement EXAMPLE term 1 from route-filter 203.0.113.0/29 prefix-length-range /29-/32
```

Equivalent IOS XR route-policy prefix-set concept:

```text
prefix-set EXAMPLE
  203.0.113.0/29 ge 29 le 32
end-set
```

Use the exact network prefix and intended range. Do not add `le 32` or `ge` automatically; it changes route acceptance.

## 11. Safe change workflow

1. Capture the current configuration and operational state.
2. Confirm the device model, OS release, interface map and maintenance scope.
3. Make the smallest possible change.
4. Review the candidate diff and validate syntax.
5. Use confirmed commit for remote changes where supported.
6. Verify interfaces, LACP, VRFs, routes, BGP sessions and traffic.
7. Confirm the commit only after validation.
8. Keep a tested rollback plan and out-of-band access where possible.
