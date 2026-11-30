# Custom VPCs

* Regional Service and regionally resilient service
* Operates from all of the AZs within the region
* Allows create isolated networks
* Nothing IN or OUT without explicit configuration
* Flexible configuration, simple or multi-tier
* Hybrid Networking, allows to connect to other cloud platforms or other on-premises networks
* Default or Dedicated tenancy

## IP Addressing

* IPv4 Private CIDR blocks and Public IPs
* The CIDR block is the main method of IP communication for a VPC, for that private connectivity, everything use private IPv4 addresses. Public IPs are used when we want to make a resource in a VPC public 
* A VPC allocates a mandatory private IPv4 CIDR block 
* The CIDR block can use, at the smallest, a \/28 prefix (16 IPs), and at the most, a \/16 prefix (65,536 IPs)
* VPC IP Address Manager can be used to planning, allocating, tracking and monitoring addresses
* The default quota is five IPv4 CIDR blocks per VPC, including the primary. Service quotas can be requested to be incremented up to 50
* Optional IPv6 CIDR block (Amazon default is \/56)

## DNS

* DNS is provided by Route 53
* Inside the VPC is available on the base IP address of the VPC plus two (and 169.254.169.253)
* Critical options for DNS functions in a VPC
    * enableDnsHostnames: gives instances DNS hostnames
    * enableDnsSupport: enables DNS resolution in VPC. If it's enabled then instances in the VPC can use DNS IP addresses (VPC plus two IP address or the default link local address)
