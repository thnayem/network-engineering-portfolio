# Common CLI Commands — Cisco NCS 540 / IOS XR

**Reference target:** NCS 540L N540X-16Z4G8Q2C-D, IOS XR 7.10.2 LNT.

Replace angle-bracket placeholders with actual values. Use CLI help (?) if a command is not accepted on the installed release.

## 1. Device and configuration

    show version
    show platform
    show inventory
    show running-config
    show running-config | include <KEYWORD>
    show running-config | exclude <KEYWORD>
    show running-config | begin router bgp
    show running-config | section router bgp
    show running-config interface <INTERFACE>
    show running-config router bgp
    show running-config vrf
    show running-config route-policy
    show running-config prefix-set

## 2. Configure and commit

    configure
    show configuration
    commit check
    commit

Confirmed commit example (timer in seconds):

    commit confirmed 300
    ! Verify service before timer expires
    commit

Use a tested rollback plan and out-of-band access for remote changes.

## 3. Interface and LACP

    show interfaces summary
    show interfaces brief
    show interfaces <INTERFACE>
    show interfaces <INTERFACE> description
    show running-config interface <INTERFACE>
    show bundle
    show bundle Bundle-Ether <BUNDLE-ID>
    show lacp
    show lacp Bundle-Ether <BUNDLE-ID>

## 4. VRF and route lookup

    show vrf
    show running-config vrf
    show route vrf <VRF-NAME> ipv4
    show route vrf <VRF-NAME> ipv6
    show route <PREFIX>
    show route ipv4 unicast <PREFIX>
    show route vrf <VRF-NAME> ipv4 <PREFIX>
    show cef ipv4 <PREFIX>

## 5. Prefix-set and route-policy checks

    show running-config prefix-set
    show running-config route-policy
    show running-config | include prefix-set
    show running-config | include route-policy
    show rpl prefix-set <PREFIX-SET-NAME>
    show rpl route-policy <ROUTE-POLICY-NAME>

A prefix-set appearing in the configuration does not prove that a route is accepted or advertised. Check where the route-policy is attached and verify the actual BGP route exchange.

## 6. BGP checks

    show bgp ipv4 unicast summary
    show bgp ipv4 unicast neighbors <PEER-IP>
    show bgp ipv4 unicast neighbors <PEER-IP> routes
    show bgp ipv4 unicast neighbors <PEER-IP> advertised-routes
    show bgp vrf <VRF-NAME> ipv4 unicast summary
    show bgp vrf <VRF-NAME> ipv4 unicast neighbors <PEER-IP> routes

## 7. Logs and filtered output

    show logging | include <KEYWORD>
    show running-config | include <TEXT>
    show running-config | exclude <TEXT>
    show running-config | begin <TEXT>
    show running-config | section <SECTION>

## 8. Post-change validation
Capture configuration and operational state before a change. After commit, verify interface state, Bundle-Ether/LACP, VRF routes, BGP sessions, received and advertised routes, and actual traffic flow.