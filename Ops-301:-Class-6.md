## Network Address Translation

### What is the main purpose for implementing NAT on a network?
- To allow multiple devices to access the Internet through a single public address
### At what layer of the OSI model does NAT happen?
- Layer 3, The Network Layer.
### What happens to packets when NAT runs out of addresses in the pool of available IPs?
-  The packets will drop, followed by an Internet Control Message Protocol (ICMP) "Host unreachable" packet to the destination will be sent. 
### What disadvantage does using NAT pose for routers?
- Translation results in switching path delays. 
 
- Certain applications will not function while NAT is enabled. 
 
- Complicates tunneling protocols such as IPsec. 


## Things I'd like to know more about