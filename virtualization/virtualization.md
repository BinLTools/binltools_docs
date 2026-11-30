*Source: https://drive.google.com/file/d/1MoPvvGWeZPNwmFpUluoz4KX75XIwAJlm/view?usp=sharing*

## Primary Reasons for Virtualization

1. **Improve Resource Utilization**
    - CAPEX → OPEX
    - Elasticity: adapt to changing resource requirements.
2. **Resource & Failure Isolation**
    - Monitor and limit resource usage (e.g., CPU).
    - Contain failures locally.
3. **Mixed-OS Environment**
    - Support multiple operating systems on a single hardware platform.
4. **Security Isolation**
    - Sandboxing: fully control resource access and possible actions of tenants.

## VMs

A **Hypervisor** is a **virtual machine monitor (VMM)** that implements the VM abstraction.
1. Software layer between OS and hardware
2. Functionally invisible to OS and apps
3. Multiplexes hardware among multiple VMs (hardware virtualization)

![hypervisor](/virtualization/images/hypervisor.png)

### Hardware virtualization

#### Popek and Goldberg Classified Hypervisors

Guest OSes are unaware of the type of hypervisor they run on!

1. **Type 1: Native / Bare metal**
    - Higher performance
    - E.g., VMWare ESX, KVM, Xen, Hyper-V

    ![type1_hypervisor](/virtualization/images/type1_hypervisor.png)

2. **Type 2: Hosted ("client hypervisors")**
    - Easier to install and use, cheaper
    - Leverages the host's device drivers
    - E.g., VMware Workstation, Parallels

    ![type2_hypervisor](/virtualization/images/type2_hypervisor.png)

### CPU Virtualization

Privileged Instructions are emulated by the VMM.

### Memory Virtualization

#### Traditional System

The OS assumes that it has full control over memory.
- **Management**: Assumes it owns it all
- **Mapping**: Assumes it can map any Virtual → Physical

![traditional_memory](/virtualization/images/traditional_memory.png)

#### VMs

VMs accomplish memory virtualization through abstractions.

There are 3 levels of abstraction:
1. **Logical**: process address space in a VM
2. **Physical**: abstraction of hardware memory. Managed by guest OS
3. **Machine**: actual hardware memory (e.g. 2GB of DRAM). Managed by VMM

![memory_virtualization](/virtualization/images/memory_virtualization.png)

### I/O virtualization

![io_virtualization](/virtualization/images/io_virtualization.png)

#### Filesystem

**"Virtual disks"**
- Type 1 VMM:
    - Store guest root disks and config information within file system provided by VMM as a disk image
- Type 2 VMM:
    - Store the same info as files in the host OS' file system

### VM Properties

- **Isolation**
    - Fault isolation, performance isolation, software isolation
- **Encapsulation and portability**
    - Cleanly capture all VM state (enables VM snapshots, clones)
- **Independent of physical hardware**
    - Enables migration of live, running VMs
- **Interposition**
    - Transformations on instructions, memory, I/O
    - Enables encryption, compression, ...

## Containers

![containers](/virtualization/images/containers.png)

### Why containers?

VMs have too much overhead
- I/O overhead
- OS-startup overhead per VM
- Memory / disk overhead (duplicate data)

Containers are lightweight, scalable, and isolated environments.

1. **Isolation and encapsulation**
    - Fault and performance isolation
    - Encapsulation of environment, libraries, etc.
2. **Low overhead**
    - Fast instantiation / startup
    - Small per-operation overhead (I/O, ...)
3. **Reduced portability vs. VM** (still portable within OS family)
4. **~~Interposition~~** (no hypervisor, containers directly communicate with kernel!) → **reduced security**

### Key Problems

#### How to isolate resource access

**Problem**: resource isolation
- (e.g., process IDs (PIDs), hostnames, users IDs (UIDs), interprocess communication (IPC))

**Solution**: namespacing
- Syscalls only show resources within own namespace
- Subprocesses inherit namespace

**Current implementation**: namespace implementation per resource type
- (PIDs, UIDs, networks, IPC)
- in Linux since 2006

**Practical implication**:
- Containers feel like VMs, can get root
- Security relies on kernel, containers make direct syscalls

#### How to isolate resource usage

**Problem**: enforce resource limits per container
- (e.g., memory usage, priorities for CPU and I/O usage)

**Solution**: usage counters for groups of processes (cgroups)
- Compressible resources (CPU, I/O bandwidth): rate limiting
- Non-compressible resources (Memory/disk space): require terminating containers (e.g., OOM killer per cgroup)

**Current implementation**: cgroups/kernfs, in Linux since 2013/2014

**Practical implication**:
- Efficiency: 1000s of containers on a single host
- Small overhead per memory allocation, and in CPU scheduler

#### How to provide efficient, per-container filesystems

**Problem**: efficient per-container filesystems without "virtual disk"

**Solution**: layering of filesystems (copy on write)
- Read-write ("upper") layer that keeps per-container file changes
- Read-only ("lower") layer for original files

**Current implementation**: OverlayFS, in Linux since 2014

**Practical implication**:
- Instant container startup
- "Upper" layer is ephemeral

## VM vs. Container

### VMs

- **Strengths:**
    - Strong isolation guarantees
    - Support different operating systems
    - Practical VM migration
- **Weaknesses:**
    - Slow OS startup
    - Disk and memory overhead
    - Hypervisor overhead

### Containers

- **Strengths:**
    - Fast startup times
    - Negligible I/O overhead
    - Very high density
- **Weaknesses:**
    - Weak security isolation

## Kubernetes

**App logical host**
- 1 → ∞ containers per pod (share storage/network)
- 1 → ∞ pods per node
- 1 → ∞ pods per service

**k8s worker**
- 1 → ∞ nodes per k8s cluster

### Load Balancing

- K8S knows about all the pods per service
- Applies load balancing for incoming requests across the available nodes.

### Automated rollout/rollback

- K8s can automatically handle your new configs perform and migrate to the new deployment.
- It can even fallback to a previous deployment if issues arise.

### Self-healing

- K8s knows the current state of managed deployments.

### Horizontal scaling

- More users? → More pods
- Can configure load balancer to dynamically handle this (called autoscaling).

## Wasm

**WebAssembly (Wasm)** is a portable, low-level binary instruction format designed to execute programs efficiently and securely across different platforms.

![wasm](/virtualization/images/wasm.png)

### Key Features

- **Portability:** The same Wasm binary can run across different CPU architectures and operating systems with compatible runtimes.
- **Security:** Runs inside a sandbox with restricted access to system resources.
- **Performance:** Near-native execution speed for many workloads.
- **Lightweight:** Small binary size and low resource overhead.
- **Fast startup:** Can start in under 1 ms in some environments.

### Java vs. Wasm

| Aspect | Java Applets | Wasm |
| --- | --- | --- |
| **Design Ideology** | Ported to the web | Web-first, web-native, zero trust |
| **Security** | Sandboxed, but wide attack surface due to privilege handling | Sandboxed, no direct access to system resources, restricted privileges (no dynamic requests) |
| **User Experience** | Poorly designed browser integration, constant headache | No installation required, runs natively in the browser |
| **Performance** | High resource consumption, slow startup, poor refreshing | Designed to be fast, supports real-time performance (e.g., Photoshop in the browser) |
| **Community** | Built and owned by a company, maintains tight control | Open from the start, future driven by a community with diverse interests |

### Container vs. Wasm

| Containers | Wasm |
| --- | --- |
| MBs to GBs | KBs to MBs |
| CPU architecture bound | Portable across heterogeneous environments |
| Some isolation and security | Sandboxed and secure by default |
| Starts in seconds | Starts in <1 ms |

## Edge computing

Edge computing **processes data closer to where it is generated**, reducing latency and enabling real-time decision-making.

![edge_computing](/virtualization/images/edge_computing.png)

### Virtualization helps with edge computing

- Workload isolation
- Efficient resource usage
- Scalability for dynamic workloads
- Centralized management
