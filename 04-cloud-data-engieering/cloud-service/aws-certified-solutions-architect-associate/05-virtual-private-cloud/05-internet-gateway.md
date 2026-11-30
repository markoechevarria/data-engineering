# Internet Gateway

* Region resilient gateway which can be attached to a VPC. One Internet Gateway cover all of the AZs in the region 
* A VPC can have 0 or 1 IGW. An IGW can be attached 0 or 1 VPC
* Runs from within the AWS Public Zone
* Gateways traffic between the VPC and the internet or AWS Public Zone (S3, SQS, SNS, etc)
* Managed by AWS which handles performance

## Configuration Steps

1. Create IGW: Provision a new Internet Gateway resource in your AWS account
2. Attach IGW to VPC: Connect the newly created Internet Gateway to your specific VPC (10.16.0.0/16)
3. Create custom RT: Create a new custom Route Table rather than modifying the VPC's default main route table (a security best practice so you don't accidentally expose all subnets)
4. Associate RT: Link this custom Route Table to the specific subnet (10.16.48.0/20) you want to make public
5. Default Routes => IGW: Add routes to the custom Route Table sending all non-local IPv4 (0.0.0.0/0) and IPv6 (::/0) traffic to the Internet Gateway
6. Subnet allocate IPv4: Configure the subnet settings to automatically assign public IPv4 addresses to instances launched inside it (since resources need a public IP address to actually communicate over the IGW)

## How IPv4 Adressing Works

1. A resource inside the network sends traffic outward using its private IP as the source address
2. As the traffic passes through the IGW, the gateway replaces the private source IP with the resource's mapped public IP before sending it out to the internet 
3. The external destination replies to that public IP
4. When the response arrives at the IGW, the gateway translates the public destination IP back into the resource's private IP and delivers it inside the network

Note: For IPv6, this translation step is unnecessary because IPv6 addresses are globally unique and publicly routable directly on the instance
