# Network scanning with NMAP

## What is a port?
- Somewhere that networking communication begins and ends.
## What does a port scanner send to a port to check the current status?
- Port scanners send either TCP or UDP packets, as well as asks the port for their status.
## When a port scanner sends a request to connect, what are the three possible responses? Describe them.
- Syn SynAck and Ack. The threeway handshake of call, response, and acknowledgement.
## What is the difference between TCP and UDP?
- TCP is a more regulated and pristine packet providing protocol. Where as UDP will just send the packets and should one be lost, that packet is lost forever.

## List and describe the ports used for the following

### Telnet
- Port 23, used for remote device connectivity.
### SSH
- Port 22, almost identical to port 23. However, the information is encrypted.
### DNS
- Port 53, used to convert the name being typed in, into the IP address of the service.
### SMTP
- Port 25, server to server communication. Most often used for sending emails.
### HTTP
- Port 80, This sends information from the client to the server over a non-encrypted communications channel.
### HTTPS
- Port 443, Used for encrypted communication.
### RDP
- Port 3389, used to remotely visualize and access a device.
### Ping
- There is no listed port for pinging, it uses ICMP to echo the information requested.


## Things I'd like to know more about.