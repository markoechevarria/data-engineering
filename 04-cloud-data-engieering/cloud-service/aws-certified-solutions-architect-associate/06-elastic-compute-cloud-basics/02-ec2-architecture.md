# EC2 Architecture

* EC2 instances are virtual machines (OS + resources)
* EC2 instances run on EC2 hosts (Nitro Hypervisor)
* EC2 hosts are either Shared (shared across different AWS customers), or Dedicated Hosts (paying for the entire host) or Dedicated Instace
* AZ resilient service

* Instances will be on the host until the host fails or if the instance is stopped and then started

## Architecture

1. Compute & Virtualization (The Nitro System)

* EC2 instances run on physical host servers inside a single AZ.
* AWS Nitro System: Offloads VPC networking, EBS storage, and security onto dedicated Nitro Cards, leaving a lightweight Nitro Hypervisor that delivers near bare-metal CPU/memory performance.
* Amazon Machine Images (AMIs) provide the pre-configured OS and root volume template to launch instances.

2. Networking & Security (VPC)

* A VPC spans a Region; Subnets and EC2 Instances are locked to a single AZ.
* ENI (Elastic Network Interface): Virtual network card attached to an instance in a subnet, holding private/public IPs and Security Groups (stateful, instance-level firewalls).
* NACLs: Stateless, subnet-level traffic filters.
* Placement Groups: Control physical placement—Cluster (low latency, single AZ), Spread (separate racks, max 7 instances/AZ), and Partition (isolated rack groups for large distributed workloads).

3. Storage: EBS vs. Instance Store

* Amazon EBS: Network-attached block storage in the same AZ as the instance; persists across stop/start and supports S3 snapshots.
* Instance Store: Physically attached host NVMe/SSD storage; ultra-fast, but ephemeral (data is lost on stop, hibernate, or termination).

4. Operations & High Availability

* Bootstrap & Identity: User Data runs startup scripts at launch; IMDSv2 (169.254.169.254) securely exposes instance metadata and temporary IAM role credentials.
* Resilience: Because an EC2 instance is AZ-bound, multi-AZ high availability requires distributing instances across multiple AZs behind an ELB with Auto Scaling.

## EC2 uses

* Traditional OS + Application Compute: maximum control over configuration and dependencies over the full guest OS
* Long running Compute: ideal for continuous workloads or short execution timeouts
* Server style applications: suited for always-listening network services (APIs, web servers, databases) running on a persistent host
* either burst or stead-state load: handles predictable baseline traffic as well as spiky traffic via Auto Scalling or burstable instance types
* Monolhitic application stacks: lets run an entire tightly coupled app stack on one or a few VMs without refactoring into microservices or containers first
* Migrated application workloads or Disaster Recovery: great for "lift-and-shift" moves from on-premises VMs to AWS, or standing up warm/pilot-light DR environments in AWS
