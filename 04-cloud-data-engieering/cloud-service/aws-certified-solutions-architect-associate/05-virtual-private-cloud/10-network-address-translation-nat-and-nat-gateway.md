# Network Address Translation (NAT) and NAT Gateway

## Network Address Translation (NAT)

* A set of different process which can adjust IP packets by actually changing their source or destinatin IP addresses
* Internet Gateway in AWS actually performs a type of NAT known as static NAT (it's how a resource can be allocated with a public Ipv4 address within a VPC)
* IP masquerading hides a whole private CIDR IP block behind a single public IP
* Gives Private CIDR range outgoing internet access, incoming access doesn't work
Outgoing connections can be initiated, and can receive response data, but connections from the public internet to these private IPs cannot be initiated
* A route table needs to point to the NAT Gateway

## Architecture

* Availability Mode
    * Zonal: Deploy the NAT gateway into a single AZ. The NAT gateway have to be deployed into each of the AZs where the workloads are
    * Regional: AWS manage the NAT gateway instances across multiples AZs, ensuring it's all highly available
* VCP Deployment
    * Regional: Pick the VPC and AWS manage it
    * Zonal: Have to pick the subnet that it is deployed to
* Connectivity Type
    * Public:
        * Zonal: Uses an elastic IP (Ipv4 addresses which are static and are allocated to the account in a region)
        * Regional: Uses public IP addressing, managed by AWS
    * Private:
        * Useful if the private address spaces overlap
        * Private traffic between VPCs or event between VPCs and on-premises networks
        * Only Zonal NAT gateways support private deployment mode
* Routing
    * It's needed in the private subnet with a default route pointing to the NAT gateway
        * Zonal: each AZ has its own route table pointing to the local NAT gateway
        * Regional: AWS manage that

## Key Considerations

* Managed, scales to 100 Gbps, charged for duration and data amount
* NAT gateways do not support security groups, NACL only
* Special case: we can deploy NAT to an EC2 instance (legacy)
* Helps with IPv6 to IPv4 (NAT64 and DNS64)
    * ::/0 Route + IGW for bi-directional connectivity
    * ::/0 Route + Egress-Only Internet Gateway - Outbound only
* Natively we don't need a NAT gateway for IPv6
