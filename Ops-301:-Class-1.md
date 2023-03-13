# Readings: Network Traffic Analysis with Wireshark

### What does “OSI” stand for?
- Open Systems Interconnection
### List the 7 layers of the OSI model and what each one is responsible for.
- The Physical Layer, this layer is responsible for the actual physical connection between the devices.
- The Data Link Layer, which is responsible for the node-to-node delivery of a message.
- The Network Layer, this layer is responsible for the transmission of data from one host to the other located in different networks.
- The Transport Layer, which is responsible for providing services to the application layer and takes services from the network layer.
- The Session Layer, which is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security. 
- The Presentation layer, this layer is responsible for taking the data from the application layer. Which are extracted here and manipulated as per the required format to transmit over the network. 
- The Application Layer, implemented by network applications, produces data which is transferred over the network.
### Which layers are the “hardware layers”? What does that mean?
- Network, Data link, and Physical. Meaning, they operate in general on the more physical side of things. Tangibly.
### Which layers are the “software layers”? What does that mean?
- Transport, Session, Presentation, and Application. Meaning, operating in the space where we physically cant touch in a sense.

### What is Wireshark?
- A Network Protocol Analyzer, which captures packets from a network.
### What is a packet?
- A discrete unit of data in an ethernet network.
### What 3 high-level things does Wireshark accomplish?
- Packet Capture, getting massive amounts of data at a time.
- Filtering, being able to apply filters to said packets and find specific items you are looking for.
- Visualization, allows you to view full interactions on a network.

## Things I'd like to know more about