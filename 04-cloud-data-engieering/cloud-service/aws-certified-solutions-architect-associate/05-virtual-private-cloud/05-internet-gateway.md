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

## How IP Adressing Works

* 
