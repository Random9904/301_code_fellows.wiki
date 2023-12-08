### Why it matters
Could be seen as hosting your backend on the cloud; all the improvements / savings / complexities associated come along

### How can one host within a VPC any services that need to be public?
To host public services within a [VPC](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/), configure a public subnet with a route to the internet using an internet gateway. Associate instances requiring public access with this subnet and allocate public IP addresses or use a Network Address Translation (NAT) gateway

### What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
Public: 
- Web servers 
- Load balancers
- DNS servers

Private:
- Databases
- Internal APIs

### What are the trade-offs of using a VPC vs traditional infrastructure?
VPCs offer improved security and network isolation compared to traditional infrastructure
\
Managing VPCs require more understanding and configuration, while traditional infrastructure may be simpler
\
VPCs may incur additional costs and can introduce complexity in networking configurations