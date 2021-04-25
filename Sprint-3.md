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
## Configuring Interfaces
```yaml
enable
configure terminal
interface Gigabitethernet 1/0
ip address x.x.x.x 255.255.255.252
no shutdown
```
This is repeated for each interface on the router, changing the interface number and IP each time

## Configuring BGP
**Add a neighboring zone/peer:**
```yaml
enable
configure terminal
router bgp [AS Number]
neighbor [Peer IP] remote-as [Neighbor ASN]
```
Repeat for each peer directly connected to the router

**Advertising networks:**
```yaml
enable
configure terminal
router bgp [AS Number]
network [Network Address] mask [Subnet Mask]
```
Repeat for each network within the AS and each network the router is directly connected to.

## Configure NAT/PAT for LANs
We need to configure NAT/PAT on the cisco routers to allow for the internal LAN hosts to properly reach out.

```yaml
enable
configure terminal
interface fastethernet 0/0
ip nat inside
exit
interface gigabitethernet 1/0
ip nat outside
exit
ip nat pool [name] [Start IP] [End IP] netmask [255.255.255.252]
# Start IP/End IP should be the outside public IP twice in this case, eg. 192.168.1.2

access-list 1 permit [any]
ip nat inside source list 1 pool [name] overload
```

## False routes
As with the VyOS routers, I manually configured false routes. This is done by using the same commands to advertise networks above, but inserting a network address that is not directly connected to the router that you wish to impact.
However, the Cisco routers do not seem to advertise the false routes.

# Progress and review
I wanted to utilize the RPKI features built into Cisco IOS, however the routers and version I have access to do not have this. I would need a different router or different version of IOS, which would require a service agreement with Cisco.

I also found that the Cisco routers would not actually advertise false BGP networks or commit them to their own BGP tables. The false routes I configured showed up in the configuration correctly but would not actually show up in the BGP tables, even after clearing BGP or restarting the routers. I am unsure if this is an intended feature of Ciscos routers or if further configuration will allow it to advertise false routes.

Something I discovered is the ability to 'Set AS-Path'. This lets a router prepend a number of ASNs to BGP routes which can be used to influence traffic inbound or outbound. This could possibly used in conjunction with BGP hijacking to from a MiTM attack that forwards traffic to its true destination after  intercepting. I will investigate using this feature more.