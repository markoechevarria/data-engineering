# VPC Routing

* A VPC router is a highly available device present in every VPC (default or custom), and its job is to move traffic from somewhere to somewhere else. It's fully managed by AWS
* Has a network interface ('network + 1' address) in every single subnet
* Routes traffic between subnets by default
* Route Table is what instructs a router where it should send network traffic, whether subnets can talk to one another, whether they can talk to the internet, or maybe if they should be blocked (known as dropped)
* Main route table can be override per subnet
* A subnet can only be associated with one route table, whereas a route table can be associated with many differnet subnets

## How traffic is routed

• Destination matching: When a resource sends a packet, AWS evaluates the routes in the subnet's associated route table against the packet's destination IP
• Most-specific match wins: If multiple routes match a destination IP, AWS selects the most specific route (the longest prefix match)
• No matching route: If no route matches the destination, the traffic is dropped
