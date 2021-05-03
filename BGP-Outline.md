## Packet Tracer Environment
* Create a simple BGP network with two separate LANS and a two separate BGP routes
### Test BGP network and routes
* Watching advertisements and packets traverse the routes and some initial BGP exploitation

## Research BGP protocol
* Read BGP RFC papers to understand the packets it sends and receives and their format

## Explore GNS3
* Explore and setup graphical network simulator 3, as an upgrade from packet tracer
### Migrate Packet Tracer Environment to GNS3
* Move simple network to GNS3 and expand on it to make it more complex and realistic

## BGP Route Hijacking
* With access to the routers, misconfigure them to advertise false BGP routes
* Should affect some routes into going towards the attacking router and never reaching the intended destination
* Will be performed on both VyOS and Cisco Routers

## Packet Crafting
* Using a Kali box and the combination of Python and Scapy, create malicious BGP packets that can interfere with the victim
* Create BGP Notifcation message to cease connection between peers
* Create BGP Update message to build false routes remotely.