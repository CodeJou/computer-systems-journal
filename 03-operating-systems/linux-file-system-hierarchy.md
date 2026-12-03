# Linux File System Hierarchy

## Learning Objetive

Understand the Linux directory structure and the purpose of important system directories.

## Understanding the Linux File System Hierarchy

Linux organizes files and directories within a unified tree structure starting at the root directory (/). File systems can be attached to this strukture at specific locations called **mount points**.

## Important System Directories

- */boot* - Systemstartdateien (Boot files)
- */etc*  - Systemkonfiguration (System configuration)
- */home* - Benutzerverzeichnisse (User home directories)
- */usr*  - Programme und Bibliotheken (Programs and libraries)
- */var*  - Veränderliche Daten (Variable data)
- */dev*  - Gerätedateien (Device files)
- */mnt*  - Temporärer Einhängepunkte (Temporary mount point)

## Practical Exploration

During my Arch Linux installation, I mounted [Btrfs](https://github.com/CodeJou/glossary/blob/main/entries/B.md#btrfs) [subvolumes](https://github.com/CodeJou/glossary/blob/main/entries/S.md#subvolume) at their designated mount points. The directory */mnt* served as the temporary root directory of my future system.

## Key Takeaways

- Understanding the Linux directory structure.
- Exploring important system directories.
- Understanding the concept of mount points.

## Sources

<sub>Linux Manual Pages - hier(7)</sub>
<sub>[ HERE ](https://man7.org/linux/man-pages/man7/hier.7.html)</sub>
