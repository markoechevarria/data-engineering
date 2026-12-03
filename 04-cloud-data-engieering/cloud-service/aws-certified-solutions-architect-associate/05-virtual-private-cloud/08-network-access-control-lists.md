# Network Access Control Lists (NACLs)

* An optional layer of security for the VPC that acts as a firewall for controlling traffic in and out of one or more subnets
* NACLs are associated with subnets
* Each subnet can have one NACL (default or custom) but NACL can be associated with many subnets
* Each NACL contains two types of rules: 
    * Inbound: affect data which is leaving the subnet
    * Outbound: affect data which is leaving the subnet
* NACLs are stateless (they don't know if traffic is request or response)
* Rules match the destination IP range, destination port and protocol and ALLOW or DENY based on that match
* Rules are processed in order, lowest rule number first. Once a match occurs processing stops, * is an implicit DENY if nothing else matches

## Configuration

* NACL are STATELESS, both the REQUEST and RESPONSE PART of every communication need individual rules (1 INBOUND & 1 OUTBOUND)

## Default NACL

* Contains inbound and outbound rule sets that have default DENY, but also a catch-all ALLOW 
* So, all traffic is ALLOWED, the NACL has no effect
* AWS prefers people use security groups

## Custom NACL

* Custom NACLs can be created for a specific VPC and are initially associated with NO subnets
* Can be created for a specific VPC and are initially associated with NO subnets
* They only have 1 INBOUND rule (the implicit (\*) DENY) and 1 OUTBOUND rule (the implicit (\*) DENY)
