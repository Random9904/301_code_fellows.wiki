### Why it matters
Gotta make sure to add just enough IP addresses available but not so many that it is inefficient nor a safety issue
\
Segmentation refers to separating, blocking off, etc. parts of the network on use basis, specific criteria or any other factor required.
Makes it more robust, prevents failures, and many other aspects

### What is CIDR notation? a CIDR block?
CIDR block is a range of IP addresses
\
The [notation](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15) helps represent it

### How many octets are found in an IPv4 address?
4 octets, as an example, 
\
0.0.0.0 
\
where each zero is an octet

### Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
0 to 255 meaning 
\
0.0.0.0 to 255.255.255.255 and all in between are possible

### What does the final digit after the “/” represent in an IPv4 address?
The [mask](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15) made up by such number of bits
\
\
Example 
\
0.0.0.0/16 only allows half the possible addresses
\
\
Larger the mask = smaller the range
\
\
32 - *mask size* = Y where 2^Y is the number of combinations available

### How many IP addresses are in the CIDR block 10.0.0.0/24?
2^8 = 256 addresses

*mask size* / 8 = *masked number*
\
\
In the previous example *masked number* = 3 so the first 3 numbers, 10.0.0, do not change

### In your own words, describe network segmentation.
Separate a / the network(s) in terms of use basis. This one for accounting, that one for finance, over here only printers. For the first network, block this port and not the other. For the second, block that one and not this one. The printers should use a mesh topology. 
\
\
Depending on usage, hardware, clients, risks, etc. the network should be made for the task

### Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?
No
\
\
As I was saying above, would you skip implementing fault tolerance on a network handling financial transactions? You sure could for writers at a magazine company but that would not roll for a banker...
\
\
Same applies for the firewall, bankers are all for the tight firewall but writers do not really care for it. Who wants to steal their work? Maybe if their work is really valuable... It adds unecessary expenses and hassles for the writer when he / she does not need it
\
\
Different strokes for different folks makes it reappearance 

### What is a screened subnet?
Best way to describe it, is a firewall that works similar to the DMZ line in Korea, or the inside of the perimeter line of a prison. Outside the line on one side is freedom (subjective) and on the other side slavery (again subjective). In between, you can interact with both sides in a controlled manner. Win-win if you want to keep a controlled environment

### Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
Physical security