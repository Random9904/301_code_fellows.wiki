### Why it matters
Only so many public IP addresses available... yet more and more devices are connecting on the reg
\
Apart from IPv6, the conversion from many private IPs into a single public IP is the next best thing
\
From a security standpoint, masking your actual IP from the outside is a good move

### What is the main purpose for implementing NAT on a network?
[Allow](https://www.geeksforgeeks.org/network-address-translation-nat/) multiple devices to access the Internet through a single public address

### At what layer of the OSI model does NAT happen?
Network (3) and transport (4) given it also masks ports

### What happens to packets when NAT runs out of addresses in the pool of available IPs?
[The](https://www.geeksforgeeks.org/network-address-translation-nat/) packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent

### What disadvantage does using NAT pose for routers?
- Translation results in delay
- NAT is not supported by some apps
- IPSec tunneling is complicated