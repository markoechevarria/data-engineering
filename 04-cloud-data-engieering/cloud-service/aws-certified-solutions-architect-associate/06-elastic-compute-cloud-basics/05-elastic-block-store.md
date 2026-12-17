# Elastic Block Store (EBS)

* **Block Storage:** Raw block-level storage volumes that can be encrypted at rest using KMS
* **OS & File System:** Once attached to an EC2 instance, the OS sees it as a block device where you create and mount a file system (such as `ext4` or `XFS` on Linux, or `NTFS` on Windows)
* **AZ & Attachment:** Provisioned in a single Availability Zone (AZ) and attached to an instance in that same AZ (with **Multi-Attach** supported on Provisioned IOPS SSD types like `io1`/`io2` for multiple instances in the same AZ). EBS also supports **Multi-AZ volumes** (`gp3` and `io2`) for synchronous replication to a standby AZ
* **Persistence:** Data persists independently of an instance's lifecycle unless `DeleteOnTermination` is enabled, allowing volumes to be detached and reattached to another instance
* **Snapshots & Resilience:** Snapshots are incremental backups automatically replicated across AZs in the Region. You can create new volumes from snapshots in any AZ in the Region (or copy snapshots across Regions)
* **Volume Types:** Multiple SSD and HDD volume types offering different capacity limits, IOPS, throughput, and latency profiles
* **Pricing:** Billed per GB-month provisioned, plus provisioned IOPS and/or throughput depending on the volume type
