# Sprint 1
**Goal:**
Develop some BGP attack methods and gain a greater understanding of how they work. This will give a good information on how to proceed with the project and how to alter things if needed.

### Tasks:
* Create False BGP Routes
* Reroute traffic using BGP
* Attempt malicious BGP packet crafting
* Sprint update Meeting: 2/11/2021 12:45-1pm
* Sprint 1 Reporting Meeting: 2/25/2020 12:45-1pm
# Documentation
Before starting with the main goals of this sprint I introduced a task to further build out my network, adding more routers. This requires the repeative creation of BGP configuration on a handful of new routers with more interfaces. Below is the configuration used for one of the routers, which is then modified for each other router, using their own networks and interfaces.
```
bgp 1000 {
     address-family {
         ipv4-unicast {
             network 192.168.1.0/30 {
             }
             network 192.168.2.0/30 {
             }
             network 192.168.4.0/30 {
             }
             network 192.168.9.0/30 {
             }
             network 192.168.11.0/30 {
             }
         }
     }
     neighbor 192.168.1.2 {
         remote-as 1002
         update-source 192.168.1.1
     }
     neighbor 192.168.2.2 {
         remote-as 1050
         update-source 192.168.2.1
     }
     neighbor 192.168.4.2 {
         remote-as 1111
     }
     neighbor 192.168.9.2 {
         remote-as 1003
     }
     neighbor 192.168.11.2 {
         remote-as 1004
     }
 }

```
To get a greater understanding of BGP at the packet level, I reset the bgp tables on a router and watched a packet capture to see what was happening. In Vyos, BGP tables can be cleared with _reset ip bgp all_
# Progress and review