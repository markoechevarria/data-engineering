# VPC Subnets

* Is a subnetwork of the VPC, within a particular AZ
* To design highly available solutions, is needed to put different components of the system into different subnets which are going to be located in specific availability zones
* Subnets cannot overlap with other subnets
* Subnets can optionally be allocated an IPv6 CIDR block (\/44 to \/64)
* Subnets can be dual stack (both IPv4 and IPv6 enabled)
* Subnets can communicate with other subnets in the VPC

## Subnet IP Addressing

* Reserved IP addresses (5 in total)
    * Network Address: the first address of any subnet
    * 'Network + 1': used by the VPC router (the logical network device that is responsible for moving data between subnets)
    * 'Network + 2': reserved for DNS
    * 'Network + 3': reserved future use
    * Broadcast Address: last iP in subnet

## Subnet Settings

* DHCP (Dynamic Host Configuration Protocol) options: configuration applied to the whole VPC. It's the system that allows devices in the VPC and subnets to get IP addresses automatically
* There's one DHCP set option applied to a VPC at any one time. Flows from VPC through Subnets. Controls servers, NTP servers, net buyer serves, etc
* Options set can be created, but can't be edited
* Two important allocation options
    *  Controls if resources in a subnet are allocated a public IPv4 address in addition to their private subnet address automatically
    * Resources deployed into a subnet are given an IPv6 address
