### Why it matters
In a simplistic view, OSI = Internet
\
No OSI model means no Internet but it is just used as a reference; TCP/IP is the actual internet
\
Wireshark is software used to look at packets being transmitted; packet sniffer

### What does “OSI” stand for?
Open System Interconnection

### List the 7 layers of the OSI model and what each one is responsible for.
- [Physical](https://www.geeksforgeeks.org/open-systems-interconnection-model-osi/): Physical connection between devices
- Data Link: Node-to-node delivery of the message; error free message thru the physical layer
- Network: Transmission of data from one host to another in different networks
- Transport: Provides services to the application layer and takes services from the network layer
- Session: Connections, maintenance of sessions, authentication, and security
- Presentation: Translates data from the application layer to the required format to transmit over the network
- Application: Helps in identifying the client and synchronizing communication

### Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
It is referring to the layers that mainly stick to the physical side of things aka *hardware* or the other aka *software*
\
Hardware:
- Physical
- Data Link

Software / Hardware:
- Network
- Transport
- Session

Software:
- Presentation
- Application

They could be argued one fits more into this one or the other, meaning it is somewhat subjective

### How can the OSI model be used in troubleshooting?
If you have a clue of what the problem may be, the OSI model could point you into the right direction
\
If no idea, the same model could give you a starting point and go from there

### What is Wireshark?
A [network](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it) protocol analyzer; a packet sniffer
\
It captures packets and gives it to you visually for better understanding
\
The visuals can be filtered to show only the information needed

### What is a packet?
A [discrete](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it) unit of data in a typical Ethernet network

### What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
- [Troubleshooting](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)
- Identify bursts of network traffic
- View the contents of suspect network transactions

**GOOD**: 
- Helps the IT technician do his job
- Gives cybersecurity an idea where the connections are coming from

**BAD**: 
- Allows personal information like passwords to be seen enroute to their destination
- Same but for banking information