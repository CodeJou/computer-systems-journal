# Virtual Memory & Swap

## Learning Objective

Understand the concept of virtual memory and the purpose of swap in Linux.

## Understanding Virtual Memory
Virtual memory allowes processes to use their own virtual address space. The operating system manages the mapping between virtual addresses and physical memory *([RAM](https://github.com/CodeJou/glossary/blob/main/entries/R.md'ram))*.

## Understanding Swap

Swap is a area on a storage device where the operating system can move certain memory pages from RAM. Linux supports both swap partitions and swap files. Swap is slower than RAM and can also be used for hibernation.

## Practical Exploration

During my Arch Linux installation, I created a 20 GiB swap file within an separate [Btrfs](https://github.com/CodeJou/glossary/blob/main/entries/B.md#btrfs) [subvolume](https://github.com/CodeJou/glossary/blob/main/entries/S.md#subvolume). The configuration supports memory management and is intended to support [hibernation](https://github.com/CodeJou/glossary/blob/main/entries/H.md#hibernation) in the future.

## Key Takeaways

- Understanding virtual memory.
- Understanding the purpose of swap.
- Distinguishing between swap partitions and swap files
- Gaining practical experience with swap configuration.

## Sources

<sub>Linux Kernel Documentation - Memory Management</sub>
<sub>[ HERE ](https://docs.kernel.org/admin-guide/mm/concepts.html)</sub>

