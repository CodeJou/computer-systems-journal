# Bootable Media & Live Systems

## Learning Objective

Understand how bootable media and live systems work and learn how to prepare and use them for operating system installation and system recovery.

## Bootable Media Fundamentals

Bootable media allow a computer to start a system from an external storage device, such as a USB drive.
An ISO image contains a representation of a file system and may include the structures required for booting. Simply copying the [ISO file](https://github.com/CodeJou/glossary/blob/main/entries/I.md#ios-file) to a USB drive is generally not sufficient. A tool such as [*Rufus*](https://github.com/CodeJou/glossary/blob/main/entries/R.md#rufus) can be used to create bootable media from an ISO image.

## Understanding Live Systems

A live system allows an operating system to run directly from bootable media without being installed on the internal storage device. Live systems use [RAM](https://github.com/CodeJou/glossary/blob/main/entries/R.md#ram) for temporary data and are particularly useful for testing hardware compatibility, installing operating systems and troubleshooting technical problems.

## Practical Exploration

To prepare for *Arch Linux* installation, I created two bootable USB drives using Rufus in DD mode: one for the *Arch Linus* and one for *SystemRescure*.
DD mode writes the image directly to the storage device without modifying its original structure.
Using the [UEFI](https://github.com/CodeJou/glossary/blob/main/entries/U.md#uefi) boot menu, I started the *Arch* live environment and tested the keyboard and wireless network connection before proceeding with the installation.

*Side note:
Curiosity and **a little** fear of failure led me to explore ArchWiki in more detail. Having read about the challanges of installing Arch Linux, I wanted to be as well prepared as possible. During my research, I discovered Rufus.*

## Key Takeaways

- Understanding the purpose of bootable media.
- Creating bootable USB drives using Rufus in DD mode.
- Understanding the functionality of live systems.
- Testing hardware compatibility before installing an operating system.

### Sources

<sub>ArchWiki - USB flash installation medium.</sub>
<sub>[ArchWiki - USB flash installation medium HIER](https://wiki.archlinux.org/title/USB_flash_installation_medium)</sub>
   
