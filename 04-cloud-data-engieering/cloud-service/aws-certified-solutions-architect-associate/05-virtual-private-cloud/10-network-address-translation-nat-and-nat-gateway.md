# Network Address Translation (NAT) and NAT Gateway

## Network Address Translation (NAT)

* A set of different process which can adjust IP packets by actually changing their source or destinatin IP addresses
* Internet Gateway in AWS actually performs a type of NAT known as static NAT (it's how a resource can be allocated with a public Ipv4 address within a VPC)
* IP masquerading hides a whole private CIDR IP block behind a single public IP
* Gives Private CIDR range outgoing internet access, incoming access doesn't work
Outgoing connections can be initiated, and can receive response data, but connections from the public internet to these private IPs cannot be initiated
* A route table needs to point to the NAT Gateway
