# File Systems & Btrfs

## Learning Objective

Understand the fundamental purpose of file systems and explore the features of [Btrfs](https://github.com/CodeJou/glossary/blob/main/entries/B.md#btrfs), particulary [subvolumes](https://github.com/CodeJou/glossary/blob/main/entries/S.md#subvolume), [snapshots](https://github.com/CodeJou/glossary/blob/main/entries/S.md#snapshot) and data compression.

## Understanding File Systems

A file system determines how data is organized, stored and retrieved on a storage device.
Its fundamental responsibilities include:
- Organizing files and directories.
- Managing available storage space.
- Storing file information and access permissions.
- Providing access to stored data.

Examples of file systems include NTFS, FAT32, ext4 and Btrfs.

## Understanding Btrfs

Btrfs **(B-tree File System)** is a modern file system for Linux based on the [Copy-on-Write](https://github.com/CodeJou/glossary/blob/main/entries/C.md#copy-on-write-cow) principle.
Copy-on-Write means that modified data is written to a new storage location instead of directly overwriting the original data.
The main features of Btrfs include:
- Subvolumes: Logically separated areas within a file system.
- Snapshots: Point-in-time representation of a subvolume.
- Data Compression: Transparent data compression to reduce storage requirements.
- Checksums: Detection of data corruption through checksums.

## Practical Exploration

I deliberately chose Btrfs because I wanted to design a flexible system and be prepared for potential mistakes.
During Arch Linux installation, I created several subvolumes to separate system files, personal data, snapshots, virsual maschines and swap space.
I find the possibility of restoring previous system states using snapshots particularly interesting. Given my enthusiasm for experimenting, this feature might prove quite useful!

Next I created a diagram with *Mermaid* to visualise my storage architecture:

```mermaid
flowchart TD
    

A("<br/>NVMe SSD<br/>256 GB<br/>&nbsp;") --> B("GPT Partition Table")
B --> C["EFI System Partition<br/>1 GiB - FAT32"]
B --> D
subgraph D["Linux Partition"]
 subgraph E["LUKS2 Encryption"]
  subgraph F["Btrfs File System"]

  direction TB
  
  
  G["@<br/>Root"]
  H["@home<br/>Personal Data"]
  I["@snapshots<br/>Snapshots"]
  J["@virtuelle_maschinen<br/>Virtual Maschines"]
  K["@swap<br/>Swap Space"]

  G ~~~ H ~~~ I ~~~ J ~~~ K 
  end
  end
  end
 
style A fill:#374151,stroke:#111827,color:#FFFFFF,stroke-width:4px,font-weight:bold
style B fill:#2563EB,stroke:#1E40AF,color:#FFFFFF,stroke-width:4px
style C fill:#E5E7EB,stroke:#6B7280,color:#111827,stroke-width:2px
style D fill:#E5E7EB,stroke:#6B7280,color:#111827,stroke-width:2px
style E fill:#C4B5FD,stroke:#8B5CF6,color:#111827,stroke-width:4px,stroke-dasharray:10 5
style F fill:#CFFAFE,stroke:#0E7490,color:#111827,stroke-width:2px

classDef subvolume fill:#047857,stroke:#065F46,color:#FFFFFF,stroke-width:2px
class G,H,I,J,K subvolume
```

## Key Takeaways

- Understanding the fundamental responsibilities of a file system.
- Exploring different file systems.
- Understanding the Copy-on-Write principle.
- Recognizing the benefits of subvolumes, snapshots and data compression.
- Gaining practical experience with Btrfs conficuration.
- Visualizing my storage architecture using Mermaid.

## Sources
<sub>IBM - File Systems</sub>
<sub>[ HERE ](https://www.ibm.com/docs/en/aix/7.2.0?topic=management-file-systems)</sub>

<sub>Btrfs - Official Documentation: Introduction</sub>
<sub>[ HERE ](https://btrfs.readthedocs.io/en/latest/Introduction.html)</sub>

<sub>Mermaid - Flowcharts: Basic Syntax</sub>
<sub>[ HERE ](https://mermaid.js-org/syntax/flowchart.html)</sub>
