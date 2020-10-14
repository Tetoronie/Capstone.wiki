# The topic
This capstone will feature the exploitation of the BGP protocol including BGP hijacking, spying and DDOS.

# Overview
Border Gateway Protocol(BGP) is a big part of the internet and is what allows us to route around the world on the internet with little trouble. Because it is used around the world by all nations, it can be exploited to disrupt the internet in areas or intercepted and rerouted to monitor traffic in these areas. I consider internet access a right and BGP hacking poses a threat to that. Nations could use it to disrupt the internet of others, censor their own nations or spy on and compromise the privacy of their nation or others. I want to see how exactly it can happen and analyze BGPs weaknesses.

# Description
I will start by creating a simple BGP network within Cisco Packet Tracer to familiarize myself with BGP and give myself a good starting point. Eventually I can migrate the network to GNS3 to get more advanced and in-depth. After figuring out how to re-route traffic to bad routes I can focus either on either a man in the middle based attack to snoop on traffic or terminate the traffic to create a DDOS. If possible I would also like to investigate BGP mapping of routes on the internet with the purpose of creating a map of the world with its BGP routes between nations.

[[BGP Outline]]

## Initial Packet Tracer Environment
To start the project, I created a small packet tracer environment to brush up on BGP and network configuration, and also to start seeing BGP in action in an easy to understand network. The network consists of two separated local area networks, each with their own edge router. These networks are then connected together by 2 independent routers, for a total of 4 routers in between the local machines on each network. The routers use BGP and OSPF to automatically build their routes. The LAN systems are able to ping each other without issue.
![](https://github.com/Tetoronie/Capstone/blob/master/CapstonePktEnv1.PNG)