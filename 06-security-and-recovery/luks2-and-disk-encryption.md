
# LUKS2 & Disk Encryption

## Learning Objective

Understand how disk encryption protects stored data and how LUKS2 is used in Linux.

## Understanding Disk Encryption

[Disk encryption](https://github.com/CodeJou/glossary/blob/main/entries/D.md#disk-encryption) protects stored data by converting it into an unreadable form. The data can only be accessed in its original form using the correct encryption key.

## Understanding LUKS2

[LUKS2](https://github.com/CodeJou/glossary/blob/main/entries/L.md#luks2) is a standard for managing encrypted storage in Linux. It works with [dm-crypt](https://github.com/CodeJou/glossary/blob/main/entries/D.md#dm-crypt), the encryption mechanism provided by the Linux kernel.
An [encrypted container](https://github.com/CodeJou/glossary/blob/main/entries/E.md#encrypted-container) can contain a file system that becomes accessible after unlocking.

```mermaid
flowchart TD
    A[SSD] --> B[EFI System Partition]
    A --> C[LUKS2 Encrypted Container]
    D[Passphrase] --> E[Unlock Container]
    C --> E
    E --> F[Btrfs File System]
```

## Working with cryptsetup

[cryptsetup](https://github.com/CodeJou/glossary/blob/main/entries/C.md#cryptsetup) is a command-line utility used to create, unlock and manage encrypted storage.

## Practical Exploration

During my Arch Linux installation, I created a LUKS2 encrypted partition containing a [Btrfs](https://github.com/CodeJou/glossary/blob/main/entries/B.md#btrfs) file system.
Working with encryption also encouraged me to reconsider how I organise, store and protect my passwords. I am currently exploring alternative approaches to password management, including offline storage and hardware-based solutions, with the aim of reducing my dependence on a smartphone.

## Key Takeaways

- Disk encryption protects stored data against unauthorised access.
- LUKS2 manages encrypted storage in Linux.
- cryptsetup provides tools for managing encrypted devices.
- Secure password management is an important part of data protection.

## Sources

[Cryptsetup & LUKS – Official Project](https://gitlab.com/cryptsetup/cryptsetup)
[Linux Kernel Documentation – dm-crypt](https://docs.kernel.org/admin-guide/device-mapper/dm-crypt.html)
