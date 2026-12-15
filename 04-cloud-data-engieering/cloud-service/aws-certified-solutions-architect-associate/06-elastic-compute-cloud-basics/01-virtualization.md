# Virtualization

* EC2 provides virtualization as a service
* Virtualization is the process of running more than one operating system on a piece of physical hardware, a server

## Emulated virtualization

* The hypervisor mimics physical devices in software. The guest OS uses standard, unmodified drivers and doesn't know it's virtualized. Because every I/O operation passes through software emulation and host translation layers, CPU usage is higher and I/O throughput is slowe

## Para-Virtualization

* The guest OS, or its I/O drivers, is aware of the hypervisor and uses explicit hypercalls or shared memory queues instead of emulating legacy hardware. This avoids costly device emulation and reduces context-switching overhead, yielding much better I/O performance than full software emulatio

## Hardware Assited Virtualization

* CPUs include built-in virtualization extensions that add execution modes for the hypervisor and guests. Privileged or sensitive operations trap cleanly into the hypervisor in hardware rather than relying on heavy software binary translation or emulation. This lets unmodified operating systems run with strong isolation and much better CPU/memory efficiency

## SR-IOV

* A PCIe standard feature where a single physical device (like a NIC or GPU) presents one Physical Function (PF) and multiple Virtual Functions (VFs). Each VF acts like a lightweight hardware PCIe device that can be assigned directly to a VM. Bypassing the hypervisor's software I/O path delivers near-native throughput and low latency, at the cost of less flexibility (such as trickier live migration or fewer VFs than software virtual devices)
