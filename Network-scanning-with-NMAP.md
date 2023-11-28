### Why it matters
Makes networking possible; no ports = no networking

### What is a port? Describe it with an analogy that would help a family member understand.
A [virtual](https://www.varonis.com/blog/port-scanning-techniques) location where networking communication starts and ends.
In my opinion a port = door. This door leads to accounting, that door to Burger King, etc.

### What does a port scanner send to a port to check the current status?
A [network](https://www.varonis.com/blog/port-scanning-techniques) request to connect (packet) 

### When a port scanner sends a request to connect, what are the three possible responses? Describe them.
- [Open](https://www.varonis.com/blog/port-scanning-techniques), the receiver is open to network or communicate
- Closed as it is being used but can be reached
- Closed since it is completely blocked; no response

### What is the difference between TCP and UDP?
TCP is nice and [controlled](https://www.varonis.com/blog/port-scanning-techniques).
Error checking, makes sure everything is there, etc. Slower
\
\
UDP is faster and simply sends data, does not care if you got it or not.
\
\
Both have their use cases

### List and describe the ports used for the following:
- Telnet: 23
- SSH: 22
- DNS: udp 53
- SMTP: 25, 465, 587, 2525; depends on usage
- HTTP: 80
- HTTPS: 443
- RDP: 3389
- Ping: Part of ICMP therefore portless; it is an action part of a network protocol meaning layer 3 and not layer 4. You can try to ping a port 