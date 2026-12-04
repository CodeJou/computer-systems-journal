# Chroot Environment

## Learning Objective

Understand how chroot works and how it is used for system configuration and recovery in Linux.

## Understanding chroot

The [chroot](https://github.com/CodeJou/glossary/blob/main/entries/C.md#chroot) command changes the apparent [root directory](https://github.com/CodeJou/glossary/blob/main/entries/R.md#root-directory) of a process and its child processes.
This makes it possible to work within a different file system enviroment without booting into it.

## Understanding the Chroot Environment

A chroot environment uses the kernel of the currently running operating system. Unlike [virtualization](https://github.com/CodeJou/glossary/blob/main/entries/V.md#virtualization), it does not create a separate virtual machine.

## Working with arch-chroot

Arch Linux provides the [arch-chroot](https://github.com/CodeJou/glossary/blob/main/entries/A.md#arch-chroot) utility, which simplifies entering a chroot environment.

| Command | Purpose |
|---|---|
| `arch-chroot /mnt` | Enter the target system |
| `exit` | Leave the chroot [shell](https://github.com/CodeJou/glossary/blob/main/entries/S.md#shell) |

## Applications and Limitations

Chroot is commonly used for system installation, configuration and recovery. However, it does not provide complete security isolation.

## Practical Exploration

During my Arch Linux installation, I entered the installed base system from the [live system](https://github.com/CodeJou/glossary/blob/main/entries/L.md#live-system) using `arch-chroot /mnt`.
This allowed me to continue the system configuraton without restarting the computer.

## Key Takeaways

- Chroot changes the apparent root directory of a process.
- The currently running kernel remains unchanged.
- Chroot is useful for system installation and recovery.
- Chroot does not provide complete security isolation.

## Sources

[Linux Manual – chroot(2)](https://man7.org/linux/man-pages/man2/chroot.2.html)
[Arch Linux Manual – arch-chroot(8)](https://man.archlinux.org/man/arch-chroot.8.en)
