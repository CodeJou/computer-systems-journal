# EFI System Partition & Bootloader

## Learning Objective

Understand the purpose of the EFI System Partition and the bootloader, and explore how they interact with [UEFI](https://github.com/CodeJou/glossary/blob/main/entries/U.md#uefi) to start an operating system.

## Understanding the EFI System Partition

The EFI System Partition (ESP) is a dedicated partition that stores bootloaders and other files required for the UEFI boot process. 
On modern systems, the ESP is tipically located on a storage device using [GPT (GUID Partition Table)](https://github.com/CodeJou/glossary/blob/main/entries/g.md#gpt) and formatted with the FAT32 file system.
The UEFI firmware accesses this partition to locate and execute the bootloader.

## Understanding Bootloaders

A bootloader is a program responsible for loading the operating system kernel and initiating its execution. Systemd-boot is a lightweight boot manager designed for UEFI systems. It allows users to select a boot entry and passes the required parameters to the Linux kernel.

## Practical Exploration

During the *Arch Linux* installation, I created a 1 GiB EFI System Partition on my ThinkPad, formatted it with FAT32 and mounted it at */boot*.
I chose systemd-boot as my boot manager and configured it to boot my encrypted *Arch Linux* system.
This practical experience helped me understand the relationship between UEFI, the EFI System Partition and the bootloader.

*Side note: As a beginner, I found it quite challenging to understand how all these components interact. So I grabbed a pen and some paper and started sketching. Apparently, understanding computer systems sometimes requires a little artistic effort!*

### Key Takeaways

- Understanding the purpose of the EFI System Partition (ESP).
- Understanding the role of a bootloader.
- Creating and configuring an EFI Systen Partition.
- Understanding the interaction between UEFI, the bootloader and the Linux kernel.

### Sources
<sub>ArchWiki - EFI system partition.</sub>
<sub>[ArchWiki - EFI System Partition HERE](https://wiki.archlinux.org/title/EFI_system_partition)</sub>

<sub>systemd-boot - A simple UEFI boot manager.</sub>
<sub>[Official systemd-boot Documentation HERE](https://www.freedesktop.org/software/systemd/man/latest/systemd-boot.html)</sub>

