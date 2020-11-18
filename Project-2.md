# GNS3 Environment
The second project will include moving the simulated network from Packet Tracer to GNS3 for more functionality. This inlcudes:
* Researching and exploring GNS3 functionality
* Creating the GNS3 environment comprised of multiple BGP routers and two small LAN Networks with 1 or 2 hosts
* More research on BGP Protocol
* Creating a system in GNS3 that can packet craft for BGP, likely with Kali


## Plan
* [Milestones](https://github.com/Tetoronie/Capstone/milestone/2)

*  [[Installed GNS3 Images]]
## GNS3 Environment
In packet tracer, I used cisco routers to connect the environment, but for GNS3 a image or .iso file is required for the router as they are being run virtually, not simulated. Cisco router images can be difficult to obtain and are not entirely legal or supported in GNS3. Therefore I have opted to use VyOS routers in this environment. VyOS is open-source and supported by GNS3 making it a better choice. VyOS is not as popular as Juniper and Cisco routers so this may prevent some of this work from being applied to the real world.


# Environment
![](https://github.com/Tetoronie/Capstone/blob/master/GNS3Environmentv1.PNG)
Stage 1 of the environment setup in GNS3. All routers use the VyOS operating system and are configured to use BGP for routing. They have no static routes. One of the obstacles with using VyOS was figuring out how to configure the networks to advertise. VyOS calls these address families, where the networks are set under the family for each AS the controls them. A Kali VM will be added to this environment in the future, and possibly a more complex network with more paths.