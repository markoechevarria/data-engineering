# Stateful vs Stateless Firewalls

## How does TCP works

* TCP is a connection based protocol. A connection is established between two devices using a random port on a client and a known port on the server. Once established the connection is bi-directional. The "connection" is a reliable connection, provided via the segments encapsulated in IP packets
* Each side sends IP packets to each other. These IP packets have a source and destination IP and they are carried across local networks as well as the public internet
* Every "Connection" has a request and a response
* First, the client picks a temporary port known as an ephemeral port
* The client inititates a connection to the Server on a "well known" destination port number
* The server responds using source part the the destination ephemeral port picked by the client

## Requests and Responses
