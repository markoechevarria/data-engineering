# Stateful vs Stateless Firewalls

## How does TCP works

* TCP is a connection based protocol. A connection is established between two devices using a random port on a client and a known port on the server. Once established the connection is bi-directional. The "connection" is a reliable connection, provided via the segments encapsulated in IP packets
* Each side sends IP packets to each other. These IP packets have a source and destination IP and they are carried across local networks as well as the public internet
* Every "Connection" has a request and a response
* First, the client picks a temporary port known as an ephemeral port
* The client inititates a connection to the Server on a "well known" destination port number
* The server responds using source part the the destination ephemeral port picked by the client

## Requests and Responses

* Directionally depends of perspective
    * Cliente perspective:
        * Sending a request is outbound (leaving the client)
        * Receiving a response is inbound (entering the client)
    * Cliente perspective:
        * Receiving a request is inbound (entering the server)
        * Sending a response is outbound (leaving the server)
* How Source and Destination Flip on the Return Trip
    * During the Request (Client -> Server):
        * Source (SRC): The client's IP address and an ephemeral (temporary) source port
        * Destination (DST): The server's IP address and the service port (such as port 443 for HTTPS)
    * During the Response (Server -> Client):
        * Source (SRC): The server's IP address and service port (443)
        * Destination (DST): The client's IP address and the client's ephemeral por

## Stateless (Network ACLs & Network Firewall stateless engine): 
Evaluates every packet in isolation based on rules like IP addresses, ports, and protocols. Because no session state is stored, you must explicitly configure both inbound and outbound rules (including ephemeral ports for return traffic). Network ACLs (NACLs) apply at the subnet level, and AWS Network Firewall offers a stateless rules engine for fast packet filtering before forwarding or dropping traffic.

## Stateful (Security Groups & Network Firewall stateful engine): 
Remembers traffic flow and connection state. If an allowed request arrives on a port (such as HTTP port 80), return traffic is permitted automatically without needing a separate outbound rule. Security Groups operate at the instance/elastic network interface level, and AWS Network Firewall also provides a stateful rules engine for deeper traffic flow and session inspection.
