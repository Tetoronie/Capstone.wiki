# Sprint 4
# Documentation

  If the UPDATE message is received from an external peer, the local
   system MAY check whether the leftmost (with respect to the position
   of octets in the protocol message) AS in the AS_PATH attribute is
   equal to the autonomous system number of the peer that sent the
   message.  If the check determines this is not the case, the Error
   Subcode MUST be set to Malformed AS_PATH.


## Results
**BGP Reset with old/duplicate SEQ & ACK**

Causes an 'ACK Storm' of duplicate ACKs. Victim sends a notification message to end the session. Session is renegotiated shortly after.

Cisco routers also generate larger SEQ & ACK numbers making it harder to guess and keep up with.

# Progress and review

This project has left me with the conclusion that exploiting BGP with packet crafting or other remote methods is quite difficult. It requires the ability to guess and predict the sequence and acknowledgement numbers of the TCP session, which would really require traffic monitoring on the target network. With this network monitoring, it would mean you have some form of access to the network, which at the point it would likely be easier to compromise the target router instead. With access to the router, it would be much easier to just misconfigure the router, as there is no trust system without the RPKI to validate routes. The most prolific and impactful BGP attacks have come from routers being purposely misconfigured, whether compromised or not.

This project was performed in an environment with little security that would often be present in real world networks. Things like ingress filtering, DDoS protections, etc, would prove more challenging to overcome in the case of crafting packets, further making the case to strive for remote access of a router instead.

https://www.blackhat.com/presentations/bh-usa-03/bh-us-03-convery-franz-v3.pdf