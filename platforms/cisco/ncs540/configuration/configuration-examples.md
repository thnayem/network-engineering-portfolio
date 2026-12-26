# Cisco NCS 540 — IOS XR Configuration Examples

**Reference platform:** NCS 540L N540X-16Z4G8Q2C-D, IOS XR 7.10.2 LNT.

All IP addresses below are documentation examples. Interface IDs, ASNs, VRF names, VLANs and peer addresses are illustrative only.

## 1. Physical interface

    configure
    interface TenGigE0/0/0/4
     description UPLINK-TO-PEER
     no shutdown
    commit

## 2. VLAN subinterface

    configure
    interface TenGigE0/0/0/4.100
     description CUSTOMER-VLAN-100
     encapsulation dot1q 100
     ipv4 address 192.0.2.1 255.255.255.252
     no shutdown
    commit

## 3. Bundle-Ether and LACP

Confirm actual port mapping, speed and breakout support before applying.

    configure
    interface Bundle-Ether10
     description CORE-UPLINK-BUNDLE
     bundle maximum-active links 2
     no shutdown
    !
    interface TenGigE0/0/0/4
     bundle id 10 mode active
     no shutdown
    !
    interface TenGigE0/0/0/5
     bundle id 10 mode active
     no shutdown
    commit

## 4. VRF

    configure
    vrf CUSTOMER-A
     address-family ipv4 unicast
    !
    interface Bundle-Ether10.200
     description CUSTOMER-A-TRANSIT
     encapsulation dot1q 200
     vrf CUSTOMER-A
     ipv4 address 198.51.100.1 255.255.255.252
     no shutdown
    commit

## 5. IPv4 prefix-set

Exact prefix only:

    prefix-set CUSTOMER-A-PREFIX-IN
      203.0.113.0/24
    end-set

Base prefix and more-specific routes through /32:

    prefix-set CUSTOMER-A-PREFIX-IN
      203.0.113.0/24 le 32
    end-set

Only prefix lengths /25 through /32 within the base prefix:

    prefix-set CUSTOMER-A-MORE-SPECIFICS
      203.0.113.0/24 ge 25 le 32
    end-set

The le/ge operators change the set of matched routes. Use the intended prefix-length range deliberately.

## 6. Route-policy

    route-policy CUSTOMER-A-IN
      if destination in CUSTOMER-A-PREFIX-IN then
        pass
      else
        drop
      endif
    end-policy

## 7. BGP neighbor and inbound policy

    router bgp 65010
     bgp router-id 192.0.2.10
     address-family ipv4 unicast
     !
     neighbor 192.0.2.2
      remote-as 65020
      description TRANSIT-PEER
      address-family ipv4 unicast
       route-policy CUSTOMER-A-IN in
      !
     !

Define and review outbound policy before attaching it. Do not advertise routes without an explicit approved policy.

## 8. Static route

    router static
     address-family ipv4 unicast
      203.0.113.0/24 192.0.2.2

## 9. Verification

Use [Common CLI Commands](./common-cli-commands.md) for prefix-set and route-policy inspection, route lookup, BGP received/advertised routes, and interface/LACP checks. Removing an object requires checking references and dependent configuration first.