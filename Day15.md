# Amazon EBS, EBS Snapshots and Amazon EFS

An EC2 web server needs a disk to start Linux, a way to recover deleted files and sometimes a shared folder for other servers. **EBS** provides the disk, **EBS snapshots** provide backups, and **EFS** provides the shared folder.

## 1. Amazon EBS (Elastic Block Store)

### What is an EBS volume?

Amazon EBS is a **block storage service** for Amazon EC2. A volume is a virtual disk that you attach to an instance. Linux reads and writes data on that disk in small units called **blocks**.

EBS provides **persistent storage**. If you stop your EC2 instance and start it again, the files on its EBS volumes are still there.

### Root volume and additional volume

**Root volume**  
The root volume contains the operating system and the files needed to start the instance. On a typical Red Hat server, the root file system is mounted at `/`. Software installed on the server, such as Nginx, usually lives here.

**Additional volume (data volume)**  
An additional volume is a separate disk for application files, database files or logs. You can attach several data volumes to a running instance. Each one can have its own size, performance settings and backup schedule.

**Example**  
A web server might use a 10 GiB root volume for Linux and a 30 GiB data volume mounted at `/data`. If the application fills `/data` with logs, the root file system still has its own free space.

### How Linux uses an EBS volume

A standard single-zone EBS volume must be in the same **Availability Zone (AZ)** as its EC2 instance. Attaching the volume makes the disk visible to Linux. Mounting its file system makes the files available through a folder such as `/data`.

A new, empty disk needs a file system such as XFS or ext4. A disk restored from a snapshot may already have one. The command `lsblk -f` shows the disks, file systems and mount points.

### Managing an EBS volume

- **Stop and start** — The data stays on the volume.
- **Terminate** — AWS checks `DeleteOnTermination` for each volume. If it is `true`, AWS deletes the volume. If it is `false`, the volume remains available. Data volumes attached after launch are usually kept by default.
- **Move a data volume** — Once applications stop writing to the disk, you can unmount it, detach it and attach it to another compatible instance in the same Availability Zone.
- **Increase capacity** — You can expand a volume as data grows. Linux may also need a larger partition and file system to use the extra space.
- **Encrypt data** — EBS uses keys from AWS Key Management Service (AWS KMS) to protect encrypted volumes and their snapshots.

## 2. EBS volume types and performance

### SSD volumes for frequent reads and writes

Solid-state drives (SSDs) work well when an application frequently reads or updates small amounts of data. Common examples include operating systems, web servers and databases.

**General Purpose SSD**

- **`gp3`** includes 3,000 IOPS and 125 MiB/s of throughput. You can increase either without increasing the disk size. It is a good starting point for a small Nginx server.
- **`gp2`** is an older option. Its baseline IOPS depend on the size of the volume.

**Provisioned IOPS SSD**

Provisioned IOPS means you choose how many read and write operations per second the volume should support.

- **`io1`** supports applications that need consistently high disk performance.
- **`io2`** offers higher durability than `io1` and low latency for demanding workloads such as a busy payment database.

### HDD volumes for large files

Hard disk drives (HDDs) work best when an application reads or writes large amounts of data in sequence.

- **`st1` — Throughput Optimized HDD** suits frequent processing of large files, such as scanning server logs every night.
- **`sc1` — Cold HDD** suits large datasets that are rarely read, such as historical logs kept for occasional analysis.

Neither `st1` nor `sc1` can be used as an EC2 boot volume.

### IOPS, throughput and latency

**IOPS (Input/Output Operations Per Second)** tells you how many individual reads and writes finish in one second. A database updating thousands of small records often needs high IOPS.

**Throughput** measures how much data moves in one second. At a steady 125 MiB/s, reading a 500 MiB file takes about four seconds.

**Latency** measures how long one operation takes. If a disk takes 2 milliseconds to complete a read, that read has a latency of 2 ms.

> A database can make thousands of small reads while a backup job makes fewer, larger reads. The database may have higher IOPS while the backup moves more data per second.

## 3. EBS snapshots and recovery

### What is an EBS snapshot?

An EBS snapshot is a **point-in-time backup** of a volume. It captures the data written to the disk at a specific moment. Taking a snapshot before a software update gives you a recovery point if the update fails or a file is deleted.

AWS stores snapshots in Amazon S3 and manages the storage for you. You can find them under **EC2 → Snapshots**. They do not appear in your own S3 buckets.

### How incremental backups work

The first snapshot saves all the blocks written to the volume. Later snapshots save only new or changed blocks and reuse unchanged blocks from earlier snapshots.

**Example**  
A 100 GiB volume contains 20 GiB of written data. The first snapshot saves 20 GiB. If you add 5 GiB without changing the original data, the second snapshot stores only the extra 5 GiB.

**Restoring the second snapshot gives you all 25 GiB of data.** AWS handles the earlier blocks automatically.

### Recovering a deleted website file

Suppose you took a snapshot at 10 AM, updated `style.css` at 11 AM and accidentally deleted `index.html` at noon. Restoring the entire website to its 10 AM state would also undo the CSS update.

Instead, create a separate volume from the 10 AM snapshot in the EC2 instance's Availability Zone. Attach it and mount its existing file system at `/mnt/recovery`. Copy back only the missing `index.html` and check the page. The newer `style.css` stays in place.

**Recover one file and keep the newer CSS**

```mermaid
flowchart TD
    V["Live EBS volume at 10 AM"] -->|Take backup| S[("10 AM snapshot")]
    V -->|11 AM| C["Update style.css"]
    C -->|Noon| D["Delete index.html by mistake"]
    S -->|Restore to a new disk| R[("Recovery volume")]
    R -->|Copy only index.html| F["Live site with both files"]
    D -->|Keep the updated style.css| F
    classDef disk fill:#FFF0DB,stroke:#B45309,color:#71330A
    classDef live fill:#EAF2FF,stroke:#2563EB,color:#153869
    classDef result fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef loss fill:#FEE2E2,stroke:#B91C1C,color:#7F1D1D
    class V,C live
    class S,R disk
    class D loss
    class F result
```

> [!WARNING]
> Running `mkfs` creates a new file system and can overwrite the data you want to recover. Check the restored disk with `lsblk -f` before mounting it.

### Important backup details

- Deleting the original EBS volume leaves its existing snapshots available.
- A single snapshot can be used to create multiple volumes.
- Snapshots are regional resources. You can copy a snapshot to another AWS Region for disaster recovery.
- You can take a snapshot while EC2 is running. For a consistent backup, flush pending writes and pause new writes while starting the snapshot.

## 4. Amazon EFS (Elastic File System)

### What is Amazon EFS?

Amazon EFS is a **fully managed file storage service**. Multiple Linux servers can read and write files in the same shared folders at the same time.

The file system grows as you add files and shrinks as you remove them. You do not need to choose a fixed disk size in advance. Regional EFS stores data across multiple Availability Zones within one AWS Region.

### Why would two web servers need EFS?

Suppose a student uploads a profile photo to a website running on two EC2 instances behind an Application Load Balancer.

Server 1 receives the upload and saves `photo.jpg` on its own EBS volume. The next request goes to Server 2. The photo is missing because Server 2 has a different disk. Creating a folder called `/uploads` on both servers still leaves two separate folders.

When both servers mount the **same EFS file system** at `/uploads`, Server 1 can save `/uploads/photo.jpg` and Server 2 can open that same file. Each server keeps its own operating system on EBS.

**Two EC2 servers, separate root disks and one shared folder**

```mermaid
flowchart TD
    LB["Application Load Balancer"] -->|Upload photo| A["EC2 Server 1"]
    LB -->|View photo later| B["EC2 Server 2"]
    A --- RA[("EBS root disk 1")]
    A -->|Writes| E[("Amazon EFS /uploads/photo.jpg")]
    B -->|Reads| E
    B --- RB[("EBS root disk 2")]
    classDef network fill:#F3E8FF,stroke:#7E22CE,color:#581C87
    classDef compute fill:#EAF2FF,stroke:#2563EB,color:#153869
    classDef disk fill:#FFF0DB,stroke:#B45309,color:#71330A
    classDef shared fill:#DCFCE7,stroke:#15803D,color:#14532D
    class LB network
    class A,B compute
    class RA,RB disk
    class E shared
```

### How EC2 connects to EFS

- **NFS (Network File System)** is the protocol Linux uses to access files over the network. EFS uses NFS over TCP port `2049`.
- **Mount target** is the network endpoint inside the VPC that a server connects to. For Regional EFS, a common setup uses one mount target in each Availability Zone where the application runs.
- **Mount point** is the local folder on Linux where the shared files appear, such as `/uploads`.
- **Security groups** control the connection. The security group on the EFS mount target should allow inbound TCP `2049` from the EC2 security group. The EC2 security group must allow the matching outbound traffic.

### How to check that sharing works

Run `findmnt /uploads` on each server to check what is mounted there. Save a small test file on Server 1 and read it from Server 2. If both servers can read the same file, the shared folder is working. The application also needs permission to write there.

## Quick revision

**What is the difference between EBS and EFS?**  
EBS gives an instance a disk. EFS gives multiple servers a shared file system. A web application can use both at the same time.

**Can a snapshot replace a shared folder?**  
No. A snapshot preserves an earlier version of the data. New files saved after that point will not appear in it. Use EFS when both servers need the latest files in the same folder.

**Does shared storage protect against accidental deletion?**  
No. If a user deletes a shared file, it disappears for both servers. Shared access and backup solve different problems.

## AWS documentation

[Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) · [Volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html) · [Incremental snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/how_snapshots_work.html) · [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/how-it-works.html)
