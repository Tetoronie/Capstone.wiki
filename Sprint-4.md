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
https://www.blackhat.com/presentations/bh-usa-03/bh-us-03-convery-franz-v3.pdf