# Network Access Control Lists (NACLs)

* An optional layer of security for the VPC that acts as a firewall for controlling traffic in and out of one or more subnets
* NACLs are associated with subnets
* Each NACL contains two types of rules: 
    * Inbound: affect data which is leaving the subnet
    * Outbound: affect data which is leaving the subnet
* NACLs are stateless (they don't know if traffic is request or response)
* Rules match the destination IP range, destination port and protocol and ALLOW or DENY based on that match
