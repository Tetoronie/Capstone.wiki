# Sprint 3
## Deliverable Statement
Deploy and configure cisco routers into the GNS3 environment. Set up BGP on each router and have them automatically create routes to each other. Perform a simple BGP hijack attack by advertising false routes on a router. If possible, connect an RPKI validator to one of the routers to show how cisco routers work with RPKI.
## Objectives
* Deploy Cisco 7200 Routers
* Configure BGP on Cisco routers
* Demonstrate a simple BGP hijack
* Connect Cisco Router to RPKI Validator
# Documentation
I used a cisco 7200 router version 15.2(4)M7
## Connfiguring Interfaces
```
enable
configure terminal
interface Gigabitethernet 1/0
ip address x.x.x.x 255.255.255.252
no shutdown
```
This is repeated for each interface on the router, changing the interface number and IP each time

## Configuring BGP
**Add a neighboring zone/peer:**
```
enable
configure terminal
router bgp [AS Number]
neighbor [Peer IP] remote-as [Neighbor ASN]
```
Repeat for each peer directly connected to the router

**Advertising networks:**
```
enable
configure terminal
router bgp [AS Number]
network [Network Address] mask [Subnet Mask]
```
Repeat for each network within the AS and each network the router is directly connected to.

## 


# Progress and review
I wanted to utilize the RPKI features built into Cisco IOS, however the routers and version I have access to do not have this. I would need a different router or different version of IOS, which would require a service agreement with Cisco.
I also found that the Cisco routers would not actually advertise false BGP networks or commit them to their own BGP tables. The false routes I configured showed up in the configuration correctly but would not actually show up in the BGP tables, even after clearing BGP or restarting the routers.