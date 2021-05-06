Welcome to the Capstone wiki!

# Capstone Project

## Objectives
The first main objective for this project was to explore the vulnerability of the Border Gateway Protocol and BGP Hijacking. This was split between remote BGP hijacking with the use of packet crafting and using compromised routers to hijack BGP. Having access to the routers console as if they were 'compromised' allowing for the BGP configuration to be manipulated. 

The second main objective was to explore BGP security methods, mainly the Resource Public Key Infrastructure. I choose this as its a more standardized and public security solution that works consistently across networks. I explored setting up the RPKI in my private, virtual GNS3 environment.

I explored both of these objectives on VyOS and Cisco 7200 routers. This was with the goal of comparing their built-in security for BGP and their differences in other aspects as well.

## Outcomes
With access to a 'compromised' router, giving direct access to the BGP configuration, it is pretty simple to manipulate the BGP configuration to hijack BGP. With the VyOS routers, false routes would quickly be committed to the BGP routing table and would then begin propagating around the network, achieving the desired effect to disrupt the network. In the case of the Cisco 7200 routers, adding a false route would not be committed to the BGP tables and would not be advertised around the network, having no effect on the network.

Using packet crafting to remotely hijack BGP was a lot more difficult. I created 2 packets in Python with Scapy, a BGP Notification message and a BGP Update message. The packets compiled correctly and were indistinguishable from a real packet on the wire. However, they were often blocked by various TCP errors, like duplicate Acknowledgement numbers or unseen segments. The biggest difficulty with this is keeping track of the SEQ and ACK numbers and properly incrementing them when sending crafted packets. In addition, without access to the network scanning, one would have to guess the port, SEQ and ACK numbers of the target, making the packet crafting method much harder.

The Resource Public Key Infrastructure that I planned to setup ended up not working out. The RPKI is really designed to be a public thing and not privately hosted, much less virtually. There is little documentation to support setting it up in this way and after experimenting with for a while with no success, I moved on. 


## Outline

* [[BGP Hacking]]
  * [Outline](https://github.com/Tetoronie/Capstone/wiki/BGP-Outline)
  * [GNS3](https://github.com/Tetoronie/Capstone/wiki/GNS3)
  * [Abstract, Problem & Purpose](https://github.com/Tetoronie/Capstone/wiki/Abstract,-Problem-&-Purpose)
  * [[Background and History]]
  * [[Background, Significance, Constraints and Implications]]  
  * [[Implementation]]
  * [[Dependencies]]
  * [[Sprint 1]]
  * [[Sprint 2]]
  * [[Sprint 3]]
  * [[Sprint 4]]
  * [[Weekly Reflections]]
