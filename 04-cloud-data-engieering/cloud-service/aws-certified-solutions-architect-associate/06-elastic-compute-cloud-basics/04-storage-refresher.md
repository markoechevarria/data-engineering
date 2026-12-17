# Storage Refresher

## Key Terms

* Direct (local) attached Storage: physical disks which are directly connected to the EC2 host
* Network attached Storage: volumes are created and attached to a device over the network (Elastic Block Store - EBS)
* Ephemeral Storage: Temporary storage
* Persistent Storage: Permanent storage, lives on past the lifetime of the instance 

## Storage Types

* Block Storage: Volume presented to the OS as a collection of addressable blocks, no structure provided. It create a file system on top of them monts it. Mountable. Bootable
* File Storage: Presented as a ready-made file system with a structured. Mountable. Not bootable
* Object Storage: Collection of objects flat. Not mountable. Not bootable

## Storage Performance

* IO block Size: is the chunk of data moved in a single read or write
* IOPS (Input Output Operations per Second): how many of those operations happen per second
* Throughput: total volume of data moved per second
* IO (block size) x IOPS = Throughput
