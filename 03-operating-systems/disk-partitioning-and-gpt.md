# Disk Partitioning & GPT

## Learning Objective

Understand the fundamentals of disk partitioning and explore how GPT is used to organize storage space on a storage device.

## Understanding Disk Partitioning

Disk partitioning is the process of dividing a physical storage device into separate logical sections called partitions.
Partitions can serve different purposes, such as storing operating systems, user data or files required for the boot process.
A partition table contains information about the location, size and type of each partition.

## Understanding GPT

GPT stands for **GUID Partition Table**. GUID means **Globally Unique Identifier**.
GPT is a modern partition table standard and is part of the [UEFI](https://github.com/CodeJou/glossary/blob/main/entries/U.md#uefi) specification.
Compared to the older MBR *(Master Boot Record)* partitioning scheme, GPT offers several advantages:
- Support for larger storage devices.
- Support for a greater number of partitions.
- Unique identification of individual partitions.
- Backup copies of important partition information.
- Detection of corrupted partition table data through checksums.

## Practical Exploration

During my Arch Linux installation, I manually created a GPT parttion table on my ThinkPad's [SSD](https://github.com/CodeJou/glossary/blob/main/entries/S.md#ssd).
I divided the storage device into two partitions: a 1 GiB EFI System Partition and a second partition for my encrypted Linux system.
For the first time, I had to decide how my computer's storage space should be organized. This helped me to understand that even the structure of a storage device is part of designing an operating system setup.

## Key Takeaways

- Understanding the fundamentals of disk partitioning.
- Understanding the purpose of a partition table.
- Understanding the difference between GPT and MBR.
- Recognizing the advantages of GPT.
- Gaining practical experience through manual disk partitioning.

## Source
<sub>UEFI Forum - UEFI Specification 2.11 Chapter 5:GUID Partition Table (GPT) Disk Layout</sub>
<sub>[ HERE ](https://uefi.org/specs/UEFI/2.11/05_GUID_Partition_Table_Format-html)</sub>


