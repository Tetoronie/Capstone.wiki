# Sprint 1
**Deliverable Statement:**
Develop some BGP attack methods with both packet crafting and false BGP routes and gain a greater understanding of how they work. This will give a good information on how to proceed with the project and how to alter things if needed.

### Objectives:
* Create False BGP Routes
* Reroute traffic using BGP
* Craft packets that can be used to exploit BGP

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
To get a greater understanding of BGP at the packet level, I reset the bgp tables on a router and watched a packet capture to see what was happening. In Vyos, BGP tables can be cleared with _reset ip bgp all_. As the reset happens, a NOTIFICATION packet is sent to the peer, used to alert the peer of an error. In this case the error number is 6(cease), which terminates the connection. They then reconnect and become peers again after trading OPEN packets a few times. At this point, they can advertise their routes again using the UPDATE packets. In my capture, the reset router first sends out its UPDATE messages, then accepts the UPDATE messages of its peers. These UPDATE message contain the routes and networks that the peer knows. Each UPDATE message comes with generally 3 Path_Attributes: Origin, AS_Path, and Next-Hop. Origin defines where the path originated from, with values of IGP, EGP, or INCOMPLETE. AS_Path provides a specific path to another AS, by using the AS numbers(ASN) to that AS. Next-Hop specifies the IP address to go to next to follow that path. Occasionly, there is the field MULTI_EXIT_DISC. This is sometimes used to discrimate between multiple exits or valid routes. 

After the peers finish the UPDATE messages, it returns to normal operation, sending the occasion KEEPALIVE message.

In the next stages with packet crafting, it would seem a good idea to target NOTIFICATION messages, passing error code 6 to terminate the connection, or another error code if applicable. We can also target the UPDATE messages, putting fake/malicious routes into the AS_PATH field and NEXT-HOP field.

Another thing to note is that BGP uses TCP port 179 by default.

## Advertising False Routes
With direct access to a router, we could just simply create another route to advertise that does not actually exist on that network. This is known as a false route. On the attacker router, I advertise the entire network `172.16.0.0/16`. The router than propagates this route to its neighbors, and some neighbors will chose the false route as the new preferred route as it is closer than the legitimate route.

Here is a video demonstration of this false route attack:

[![Video Demonstration 1](http://img.youtube.com/vi/TXTPJmPZT3E/0.jpg)](http://www.youtube.com/watch?v=TXTPJmPZT3E)

When there is a larger network being advertised, say 255.255.0.0 size network, a more specific route could be advertised by the attacker within that range. With the legitimate network advertising `172.16.0.0/16`, the attacker could advertise `172.16.10.0/24` to effectively carve a chunk out of that network and send all traffic that falls within that smaller chunk to the attacker. BGP will always choose the more specific route whether the legitimate route is shorter or not

Here is a video demonstration of this false route attack:

[![Video Demonstration 2](http://img.youtube.com/vi/f5BAMcZtsYY/0.jpg)](http://www.youtube.com/watch?v=f5BAMcZtsYY)

Doing this attack is easy enough if you have access to a BGP router, but that's not often possible. Packet crafting can be done to have similar affects.

## Packet Crafting
Kali comes with the python tool Scapy which allows for modular packet crafting. It comes with and supports many different protocols with plenty of community support. We only need the BGP module for this. 

Creating a packet for scapy requires that you create the needed layers of the packet. First the IP layer is crafted where you must supply a destination address and protocol. It will autofill in other options if you leave them blank, but you may set those as well. Next the TCP layer is created where you specify source and destination port, as well as sequence and acknowledgment numbers, and any other flags. The last layer we need is the BGP layer. However because of how BGP works we have to create two layers, the BGP Header and then the BGP Message. The header's main purpose is to specify the 'type' of the next layer, which can be a UPDATE, NOTIFICATION, KEEPALIVE, etc. With the header crafted, the body can then be crafted whether that is a an UPDATE message or NOTIFICATION message, which then need to be crafted according to their standards outlined in the RFC.

For details on the created packets, go [here](https://github.com/Tetoronie/Capstone/tree/master/Sprint1).

For the attack to work, the victim has to be tricked into thinking that it is legitimate and sent within its session with its peer. This means that the sequence and acknowledgment numbers need to be known and also the source port. This project assumes these values can be found simply. Theses values are obtained by watching the communication between the two hosts to predict the next sequence and acknowledgment number and also see the source port being used.

However the issue I run into is the victim denies the connection with a TCP RST.



# Progress and review

During this sprint I learned a lot about how BGP works at the packet level by reading RFC 4217, and also by watching the connections between the routers to see the normal communication over the network. I saw how neighbors send KEEPALIVE packets to each other every 30 seconds, and also how they create a peering session and update each other with new routes.

Altering and advertising false routes on a router was successful and had the intended outcomes. Traffic would be routed to the rogue router advertising the false routes instead of the legitimate router, if it was closer.

During this sprint I also made good progress with understanding how to use the Scapy tool for packet crafting. I was able to create two BGP packets, one NOTIFICATION message designed to terminate a peering session, and a UPDATE message designed to insert a false route into the BGP routing table of the target. These packets are recognized as valid BGP packets and are formed correctly, however the victim does not accept them and responds with a TCP RST, killing the connection before the packet is accepted. I have tried mimicking the ports, sequence and acknowledgement numbers and the source mac address to trick the target, but it did not work. More research and work will need to be done to discover a way around this.

## Resources
* [Blind Data Attacks](https://www.hsdl.org/?view&did=825409)

* [Scapy Docs](https://scapy.readthedocs.io/en/latest/usage.html#starting-scapy)

* [BGP RFC](https://tools.ietf.org/html/rfc4271#section-4.2)