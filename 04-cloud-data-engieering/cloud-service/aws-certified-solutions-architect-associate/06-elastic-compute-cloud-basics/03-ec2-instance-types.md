# EC2 Instance Types

* Raw CPU, Memory, Local Storage Capacity and Type
* Resource Ratios
* Amount of network bandwidth for storage and for data networking
* System Architecture / Vendor

## EC2 Categories

* General Purpose: Default, diverse workloads, equal resource ratio
* Computed Optimized: media processing, scientific modeling, gaming, they provide high-performance CPUs. More CPU is provided than memory for a dolar
* Memory Optimized: large in-memory datasets, some database workloads. More memory allocation for a dolar
* Accelerated Computing: hardware GPUs, field programmable gate array (FPGAs), machine learning
* Storage Optimized: Sequential and Random IO - scale-out transactional databases, data warehousing, search cache, analytics workloads
* HPC Optimized: tightly-coupled HPC workloads, simulations, visual effects rendering

## Decoding EC2 Types

* Instance Type: `R8gd.8xlarge`
* Instance Family: `R` First spot
* Intance Generation: `8` Second spot
* Instance Size: '8xlarge' after the dot
* Additional Options: between the Instance Generation and the Instance Size
